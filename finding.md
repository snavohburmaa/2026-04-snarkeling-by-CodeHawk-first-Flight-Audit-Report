## HIGH

### [H-1] Wrong variable in "already claimed" check allows unlimited reclaim of the same treasure. One valid proof drains the entire 100 ETH prize pool.

**Location:** `contracts/src/TreasureHunt.sol:35, 83, 88, 104`

## Description

The `TreasureHunt.claim` function is supposed to stop a user from claiming the same treasure twice, but the duplicate check reads the wrong storage key. It reads `claimed[_treasureHash]`, where `_treasureHash` is an immutable that is never assigned in the constructor, so its value is always the type default `bytes32(0)`.

```javascript
   bytes32 private immutable _treasureHash;   // declared but NEVER initialized
   ...
   function claim(bytes calldata proof, bytes32 treasureHash, address payable recipient) external nonReentrant() {
       ...
@> if (claimed[_treasureHash]) revert AlreadyClaimed(treasureHash);
       ...
       _markClaimed(treasureHash);   // correct hash is stored, but the check above never reads it
       ...
   }
```

Every call reads `claimed[bytes32(0)]`, which is always `false`. The "already claimed" guard never triggers. Meanwhile, `_markClaimed(treasureHash)` correctly writes the real hash into the mapping but that slot is never consulted during claim.

## Risk

**Likelihood:** High. Anyone with a single valid proof (i.e. any treasure finder) can trigger this. There is no edge case, no race condition, no precondition beyond having one valid claim tuple.

**Impact:** High . A participant with one valid proof can call `claim` up to `MAX_TREASURES = 10` times with the same `(proof, treasureHash, recipient)`. Each call sends `REWARD = 10 ether` to the recipient. One valid proof therefore drains the full 100 ETH prize pool to a single address. The rest of the finders get nothing.

## Proof of Concept

Put the following test :

```solidity
function test_DrainContractWithOneProof() public {
    (bytes memory proof, bytes32 treasureHash, address payable recipient) = _loadFixture();

    uint256 contractBefore = address(hunt).balance;
    uint256 recipientBefore = recipient.balance;
    console2.log("Contract balance before attack:", contractBefore);

    // Attacker uses the SAME proof 10 times.
    vm.startPrank(attacker);
    for (uint256 i = 0; i < 10; i++) {
        hunt.claim(proof, treasureHash, recipient);
    }
    vm.stopPrank();

    console2.log("Contract balance after attack:", address(hunt).balance);
    console2.log("ETH stolen:", recipient.balance - recipientBefore);

    assertEq(address(hunt).balance, 0);
    assertEq(recipient.balance - recipientBefore, 100 ether);
    assertEq(hunt.claimsCount(), 10);
}
```

Run:

```bash
forge test --match-test test_DrainContractWithOneProof -vv
```

Expected output:

```
Contract balance before attack: 100000000000000000000   (100 ETH)
Contract balance after attack:  0
ETH stolen:                     100000000000000000000   (100 ETH)
```

## Recommended Mitigation

Use the function parameter `treasureHash` in the duplicate check. Delete the unused `_treasureHash` immutable.

```diff
-   bytes32 private immutable _treasureHash;               // line 35
    ...
    function claim(bytes calldata proof, bytes32 treasureHash, address payable recipient) external nonReentrant() {
        ...
-       if (claimed[_treasureHash]) revert AlreadyClaimed(treasureHash);   // line 88
+       if (claimed[treasureHash]) revert AlreadyClaimed(treasureHash);
        ...
    }
```

---

### [H-2] Duplicate hash in `ALLOWED_TREASURE_HASHES` makes one treasure permanently unclaimable and leaves an inventory mismatch between the circuit and the deploy script.

**Location:** `circuits/src/main.nr:55-66` (duplicate at lines 64-65); `circuits/src/tests.nr:30`

## Description

The Noir circuit bakes in 10 allowed Pedersen hashes in `circuits/src/main.nr`. Indexes 8 and 9 are identical:

```rust
global ALLOWED_TREASURE_HASHES: [Field; 10] = [
    ...
    -961435057317293580094826482786572873533235701183329831124091847635547871092,  // index 8  <-- duplicate
    -961435057317293580094826482786572873533235701183329831124091847635547871092   // index 9  <-- duplicate
];
```

But `circuits/Prover.toml.example` and `contracts/scripts/Deploy.s.sol` both say the correct hash at index 8 should be:

```
-4417726114039171734934559783368726413190541565291523767661452385022043124552
```

Treasure **#9** (whose hash is `-4417726...`) is therefore **not in the allowed set** of the circuit. Anyone who physically finds treasure #9 cannot generate a valid proof and cannot claim the reward. The workaround is visible in `circuits/src/tests.nr:30`, where the test author uses treasure `10` twice and skips `9` entirely:

```rust
let treasures: [Field; 10] = [1, 2, 3, 4, 5, 6, 7, 8, 10, 10];
```

## Risk

**Likelihood:** High any time a finder of treasure #9 tries to claim, the circuit rejects their proof.

**Impact:** Medium. One physical treasure is bricked; the ETH allocated to treasure #9 is stranded. The circuit still reaches `MAX_TREASURES = 10` because treasure #10's hash matches both the duplicate entries

## Proof of Concept

The simplest way to show the bug is to try to generate a proof for treasure #9 using its real hash (`-4417726...`). The circuit's `is_allowed` check fails:

```rust
// circuits/src/tests.nr - append this test
#[test(should_fail)]
fn test_PoC_H2_Treasure9CannotBeProven() {
    let treasure: Field = 9;
    // The intended hash for treasure 9 per Prover.toml.example / Deploy.s.sol:
    let treasure_hash: Field =
        -4417726114039171734934559783368726413190541565291523767661452385022043124552;
    let recipient: Field = 2;
    main(treasure, treasure_hash, recipient);
}
```

Run:

```bash
cd circuits && nargo test --show-output
```

The test body is marked `should_fail` because `main()` will assert-fail at `assert(is_allowed(treasure_hash))` proving that treasure #9's real hash is not in the circuit's allowed set.

## Recommended Mitigation

Replace the duplicate at index 8 with the correct hash and regenerate the verifier via `./build.sh`. Restore the test to enumerate all 10 unique treasures.

```diff
global ALLOWED_TREASURE_HASHES: [Field; 10] = [
    ...
    8931814952839857299896840311953754931787080333405300398787637512717059406908,
-   -961435057317293580094826482786572873533235701183329831124091847635547871092,
+   -4417726114039171734934559783368726413190541565291523767661452385022043124552,
    -961435057317293580094826482786572873533235701183329831124091847635547871092
];
```

```diff
-   let treasures: [Field; 10] = [1, 2, 3, 4, 5, 6, 7, 8, 10, 10];
+   let treasures: [Field; 10] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
```

---

## MEDIUM

### [M-1] `Claimed` event emits `msg.sender` instead of `recipient`, so every off-chain indexer records the wrong payee.

**Location:** `contracts/src/TreasureHunt.sol:44` (declaration), `contracts/src/TreasureHunt.sol:107, 111` (emission)

## Description

The `Claimed` event is declared with a parameter named `recipient`, so every reader (block explorers, subgraphs, dashboards) will treat the second indexed topic as the address that received the ETH reward. But inside `claim()` the emission passes `msg.sender`, which is the submitter not the payee.

The declaration (line 44):

```javascript
event Claimed(bytes32 indexed treasureHash, address indexed recipient);
```

The function pays ETH to `recipient` on line 107 but emits `msg.sender` as the "recipient" topic on line 111:

```javascript
   function claim(bytes calldata proof, bytes32 treasureHash, address payable recipient) external nonReentrant() {
       ...
       (bool sent, ) = recipient.call{value: REWARD}("");   // ETH actually goes to `recipient`
       require(sent, "ETH_TRANSFER_FAILED");

@>     emit Claimed(treasureHash, msg.sender);              // event shows the submitter
   }
```

Because the protocol design explicitly forbids `recipient == msg.sender` at line 86:

```javascript
if (recipient == address(0) || recipient == address(this) || recipient == owner || recipient == msg.sender) revert InvalidRecipient();
```

the two addresses are **always different**. Every emitted `Claimed` event shows a different address from the one that received the ETH. There is no call path where the event is correct.

## Risk

**Likelihood:** High. The bug fires on every successful claim.

**Impact:** Medium. No on-chain fund loss, but:

1. Block explorers will attribute the reward to the submitter. Observers asking "who won treasure #3?" get the wrong answer.
2. Airdrops or reputation systems driven by `Claimed` logs will reward the wrong addresses.
3. Disputes cannot be resolved from logs alone.
4. When H-1 is exploited, 10 identical `Claimed` entries with the same submitter look like spam but actually reflect a full prize-pool drain.

## Proof of Concept

```solidity
// contracts/test/PoC.t.sol
event Claimed(bytes32 indexed treasureHash, address indexed recipient);

function test_PoC_M1_ClaimedEventEmitsWrongRecipient() public {
    (bytes memory proof, bytes32 treasureHash, address payable recipient) = _loadFixture();

    // Assert the emitted event will show `attacker` as the "recipient" topic
    // even though ETH actually goes to `recipient` from the fixture.
    vm.expectEmit(true, true, false, false, address(hunt));
    emit Claimed(treasureHash, attacker); // wrong on purpose: contract bug

    vm.prank(attacker);
    hunt.claim(proof, treasureHash, recipient);

    assertEq(recipient.balance, 10 ether); // real recipient got paid
}
```

Run:

```bash
forge test --match-test test_PoC_M1_ClaimedEventEmitsWrongRecipient -vv
```

The test passes, confirming the event's `recipient` topic equals `attacker` while the actual ETH goes to the fixture recipient.

## Recommended Mitigation

Emit the actual recipient:

```diff
-   emit Claimed(treasureHash, msg.sender);
+   emit Claimed(treasureHash, recipient);
```

If you also want an on-chain record of who submitted, add a third indexed field rather than overloading `recipient`:

```diff
-   event Claimed(bytes32 indexed treasureHash, address indexed recipient);
+   event Claimed(bytes32 indexed treasureHash, address indexed recipient, address indexed submitter);
    ...
-   emit Claimed(treasureHash, msg.sender);
+   emit Claimed(treasureHash, recipient, msg.sender);
```

---

### [M-2] `recipient == msg.sender` is rejected, forcing legitimate finders to use a second wallet or relayer with no added security.

**Location:** `contracts/src/TreasureHunt.sol:86`

## Description

The `claim` function explicitly rejects `recipient == msg.sender`:

```javascript
if (recipient == address(0) || recipient == address(this) || recipient == owner || recipient == msg.sender) revert InvalidRecipient();
```

The protocol already binds the proof to the recipient as a public input, which prevents front-running (an attacker cannot reuse the proof with a different recipient). Blocking `recipient == msg.sender` does not add any security property: a finder who wants to pay themselves can simply create a second EOA, use that as the submitter, and sidestep the check. The net effect is worse UX.

## Risk

**Likelihood:** High. Every legitimate single-wallet user hits this restriction on their first attempt.

**Impact:** Low. No fund loss; the friction pushes users toward relayers or second wallets. 

**Proof of Concept**

```solidity
function test_PoC_M2_SelfClaimReverts() public {
    (bytes memory proof, bytes32 treasureHash, address payable recipient) = _loadFixture();

    // Pretend msg.sender == recipient (the natural way to self-claim).
    vm.expectRevert(TreasureHunt.InvalidRecipient.selector);
    vm.prank(recipient);
    hunt.claim(proof, treasureHash, recipient);
}
```

Run:

```bash
forge test --match-test test_PoC_M2_SelfClaimReverts -vv
```

The test passes, confirming the revert.

## Recommended Mitigation

Remove the `recipient == msg.sender` 

```diff
-   if (recipient == address(0) || recipient == address(this) || recipient == owner || recipient == msg.sender) revert InvalidRecipient();
+   if (recipient == address(0) || recipient == address(this) || recipient == owner) revert InvalidRecipient();
```

---

## LOW

### [L-1] Public input `recipient` is unused inside the circuit body, producing a compiler warning.

**Location:** `circuits/src/main.nr:28-39`

## Description

The `main` function takes `recipient: pub Field` but never references it in any constraint:

```rust
fn main(treasure: Field, treasure_hash: pub Field, recipient: pub Field) {
    assert(is_allowed(treasure_hash));
    assert(std::hash::pedersen_hash([treasure]) == treasure_hash);
    // recipient is never used in any constraint
}
```

The compiler warns:

```
warning: unused variable recipient
   ┌─ src/main.nr:28:52
   │
28 │ fn main(treasure: Field, treasure_hash: pub Field, recipient: pub Field) {
   │                                                    --------- unused variable
```

Today, bb still includes unused public inputs in the proof's public input vector, so swapping `recipient` on the caller side still fails verification (`testFrontRunningClaimFails` confirms this). The comment in the code claiming "Noir enforces constraints on the public inputs" is misleading; the binding is implicit, not explicit, and depends on compiler behaviour that may change.

## Risk

**Likelihood:** Low. A future Noir/bb optimization or circuit recompile that prunes unused pub inputs would silently break recipient binding.

**Impact:** Medium if it ever happens (replay attacks across recipients would become possible), low today.

## Proof of Concept

`nargo check` demonstrates the warning on every build:

```bash
cd circuits && nargo check 2>&1 | grep -A3 "unused variable"
```

Expected output:

```
warning: unused variable recipient
   ┌─ src/main.nr:28:52
```

A defensive regression test in Noir:

```rust
#[test]
fn test_PoC_L1_RecipientIsBound() {
    let treasure: Field = 1;
    let treasure_hash: Field = 1505662313093145631275418581390771847921541863527840230091007112166041775502;
    let recipient: Field = 2;
    main(treasure, treasure_hash, recipient);
}
```

This passes today, but if a future compiler strips `recipient`, a follow-up Solidity test that calls `verifier.verify` with a different recipient would start passing too the signal you want is for that Solidity test to keep reverting.

## Recommended Mitigation

Add a trivial self-constraint so the compiler sees `recipient` is used and future Noir versions keep it wired in:

```diff
 fn main(treasure: Field, treasure_hash: pub Field, recipient: pub Field) {
     assert(is_allowed(treasure_hash));
     assert(std::hash::pedersen_hash([treasure]) == treasure_hash);
+    assert(recipient == recipient); // explicit no-op binding
 }
```

---

### [L-2] Custom errors are declared but most reverts use string `require` messages, so the declared errors are dead code.

**Location:** `contracts/src/TreasureHunt.sol:7-25` (declarations)

## Description

`TreasureHunt.sol:7-25` declares custom errors such as `OnlyOwnerCanFund`, `OnlyOwnerCanPause`, `NoFundsToWithdraw`, `HuntNotOver`, `InvalidAmount`. They are never used. The contract reverts with strings instead:

```javascript
   require(msg.sender==owner, "ONLY_OWNER_CAN_FUND");
   require(msg.value > 0, "NO_ETH_SENT");
   require(claimsCount >= MAX_TREASURES, "HUNT_NOT_OVER");
   require(balance > 0, "NO_FUNDS_TO_WITHDRAW");
```

## Risk

**Likelihood:** High every admin path and every revert uses strings instead of the declared custom errors.

**Impact:** Low. Higher gas on revert, larger bytecode, noisier ABI, tooling that parses error selectors cannot match the declared ABI.

## Proof of Concept

```solidity
function test_PoC_L2_FundUsesStringNotCustomError() public {
    // Non-owner call reverts with a STRING, not the declared OnlyOwnerCanFund selector.
    vm.expectRevert(bytes("ONLY_OWNER_CAN_FUND"));
    hunt.fund{value: 1 ether}();
}
```

Run:

```bash
forge test --match-test test_PoC_L2_FundUsesStringNotCustomError -vv
```

The test passes, confirming the custom error `OnlyOwnerCanFund` is declared but never selected.

## Recommended Mitigation

Switch every `require(..., "STRING")` to `if (!cond) revert CustomError();` using the already-declared errors. Example:

```diff
-   require(msg.sender==owner, "ONLY_OWNER_CAN_FUND");
+   if (msg.sender != owner) revert OnlyOwnerCanFund();

-   require(claimsCount >= MAX_TREASURES, "HUNT_NOT_OVER");
+   if (claimsCount < MAX_TREASURES) revert HuntNotOver();
```

---

### [L-3] `onlyOwner` modifier is declared but never applied; every admin function re-implements the check inline.

**Location:** `contracts/src/TreasureHunt.sol:53-56`

## Description

The modifier is declared but unused:

```javascript
   modifier onlyOwner() {
       require(msg.sender == owner, "ONLY_OWNER");
       _;
   }
```

Instead, `fund` (236), `pause` (245), `unpause` (254), `updateVerifier` (263), and `emergencyWithdraw` (273) each re-check `msg.sender == owner` inline with a little bit different error strings, duplicating the logic five times.

## Risk

**Likelihood:** Low the check is present.

**Impact:** Low 

## Proof of Concept

Grepping the contract shows the duplication clearly:

```bash
grep -n "msg.sender == owner\|msg.sender==owner" contracts/src/TreasureHunt.sol
```

Expected output:

```
54:        require(msg.sender == owner, "ONLY_OWNER");
70:        owner = msg.sender;
89:        if (msg.sender == owner) revert OwnerCannotClaim();
237:        require(msg.sender==owner, "ONLY_OWNER_CAN_FUND");
246:        require(msg.sender == owner, "ONLY_OWNER_CAN_PAUSE");
255:        require(msg.sender == owner, "ONLY_OWNER_CAN_UNPAUSE");
265:        require(msg.sender == owner, "ONLY_OWNER_CAN_UPDATE_VERIFIER");
275:        require(msg.sender == owner, "ONLY_OWNER_CAN_EMERGENCY_WITHDRAW");
```

Five redundant copies of the same check outside the declared modifier.

## Recommended Mitigation

Apply the modifier to every admin function and remove the inline checks:

```diff
-   function fund() external payable {
-       require(msg.sender==owner, "ONLY_OWNER_CAN_FUND");
+   function fund() external payable onlyOwner {
        require(msg.value > 0, "NO_ETH_SENT");
        emit Funded(msg.value, address(this).balance);
    }
```

Do the same for `pause`, `unpause`, `updateVerifier`, `emergencyWithdraw`, and `withdraw`.

---

### [L-4] `receive()` is public and unrestricted, completely bypassing the `OnlyOwnerCanFund` check on `fund()`.

**Location:** `contracts/src/TreasureHunt.sol:236-241` (fund) vs `contracts/src/TreasureHunt.sol:287-289` (receive)

## Description

`fund()` is owner-only:

```javascript
   function fund() external payable {
       require(msg.sender==owner, "ONLY_OWNER_CAN_FUND");
       require(msg.value > 0, "NO_ETH_SENT");
       emit Funded(msg.value, address(this).balance);
   }
```

But `receive()` accepts ETH from anyone and emits the same `Funded` event:

```javascript
   receive() external payable {
       emit Funded(msg.value, address(this).balance);
   }
```

A non-owner can send ETH directly to the contract address, deposit any amount, and trigger a `Funded` event bypassing the `ONLY_OWNER_CAN_FUND` restriction entirely.

## Risk

**Likelihood:** High. Very easy to transfer ETH directly.

**Impact:** Low. No one can steal but anyone can send ETH to the contract.

## Proof of Concept

```solidity
function test_PoC_L4_ReceiveBypassesOnlyOwnerFund() public {
    address stranger = makeAddr("stranger");
    vm.deal(stranger, 5 ether);

    // fund() requires owner:
    vm.prank(stranger);
    vm.expectRevert("ONLY_OWNER_CAN_FUND");
    hunt.fund{value: 1 ether}();

    // But receive() does not:
    uint256 balBefore = address(hunt).balance;
    vm.prank(stranger);
    (bool ok, ) = address(hunt).call{value: 1 ether}("");
    assertTrue(ok);
    assertEq(address(hunt).balance, balBefore + 1 ether);
}
```

Run:

```bash
forge test --match-test test_PoC_L4_ReceiveBypassesOnlyOwnerFund -vv
```

The test passes stranger's `fund()` call reverts, but their direct ETH transfer succeeds.

## Recommended Mitigation

Either restrict `receive()` with the same owner check, or delete it entirely and force all deposits through `fund()`.

```diff
    receive() external payable {
+       require(msg.sender == owner, "ONLY_OWNER_CAN_FUND");
        emit Funded(msg.value, address(this).balance);
    }
```

Or:

```diff
-   receive() external payable {
-       emit Funded(msg.value, address(this).balance);
-   }
```

---

### [L-5] `updateVerifier` accepts `address(0)`, letting the owner brick all future claims until they push a new update.

**Location:** `contracts/src/TreasureHunt.sol:263-269`; compare to constructor at `contracts/src/TreasureHunt.sol:68`

## Description

The constructor rejects a zero-address verifier:

```javascript
if (_verifier == address(0)) revert InvalidVerifier();
```

But `updateVerifier` does not reproduce that guard:

```javascript
   function updateVerifier(IVerifier newVerifier) external {
       require(paused, "THE_CONTRACT_MUST_BE_PAUSED");
       require(msg.sender == owner, "ONLY_OWNER_CAN_UPDATE_VERIFIER");
       verifier = newVerifier;
       emit VerifierUpdated(address(newVerifier));
   }
```

## Risk

**Likelihood:** Low. Requires an owner mistake.

**Impact:** Medium. If the owner accidentally passes `address(0)`, every future `claim()` reverts on the external call to the verifier. The contract is recoverable if owner can call `updateVerifier` again, but all in-flight claims fail and the hunt is effectively paused until the owner re-updates.

## Proof of Concept

```solidity
function test_PoC_L5_UpdateVerifierAcceptsZeroAddress() public {
    vm.prank(owner);
    hunt.pause();

    vm.prank(owner);
    hunt.updateVerifier(HonkVerifier(address(0))); // should revert but doesn't

    assertEq(hunt.getVerifier(), address(0));
}
```

Run:

```bash
forge test --match-test test_PoC_L5_UpdateVerifierAcceptsZeroAddress -vv
```

The test passes `updateVerifier(address(0))` is accepted.

## Recommended Mitigation

Match the constructor's guard:

```diff
    function updateVerifier(IVerifier newVerifier) external {
        require(paused, "THE_CONTRACT_MUST_BE_PAUSED");
        require(msg.sender == owner, "ONLY_OWNER_CAN_UPDATE_VERIFIER");
+       if (address(newVerifier) == address(0)) revert InvalidVerifier();
        verifier = newVerifier;
        emit VerifierUpdated(address(newVerifier));
    }
```

---

### [L-6] `emergencyWithdraw` forbids `recipient == owner`, so the owner cannot rescue funds to their own cold wallet.

**Location:** `contracts/src/TreasureHunt.sol:276`

## Description

The emergency withdraw function explicitly blocks sending back to the owner:

```javascript
require(recipient != address(0) && recipient != address(this) && recipient != owner, "INVALID_RECIPIENT");
```

An emergency typically means the owner wants to move funds to a safer wallet they directly control. Blocking the owner as recipient forces them to use a third address, which is precisely the wrong UX in a real emergency (suspected key exposure, active exploit).

## Risk

**Likelihood:** Low only triggered during an emergency withdraw attempt.

**Impact:** Low. Friction in emergency recovery; owner may have to deploy a temporary receiving contract or use another EOA, costing time during an active incident.

## Proof of Concept

```solidity
function test_PoC_L6_OwnerCannotEmergencyWithdrawToSelf() public {
    vm.prank(owner);
    hunt.pause();

    vm.prank(owner);
    vm.expectRevert(bytes("INVALID_RECIPIENT"));
    hunt.emergencyWithdraw(payable(owner), 1 ether);
}
```

Run:

```bash
forge test --match-test test_PoC_L6_OwnerCannotEmergencyWithdrawToSelf -vv
```

The test passes the owner is blocked from rescuing funds to their own address.

## Recommended Mitigation

Remove the `recipient != owner` restriction:

```diff
-   require(recipient != address(0) && recipient != address(this) && recipient != owner, "INVALID_RECIPIENT");
+   require(recipient != address(0) && recipient != address(this), "INVALID_RECIPIENT");
```

---

### [L-7] `Funded` event omits the sender, so you cannot tell whether a deposit came through `fund()` or `receive()`.

**Location:** `contracts/src/TreasureHunt.sol:45` (declaration); emitted at lines 240 and 288

## Description

The event has no `from` field:

```javascript
event Funded(uint256 amount, uint256 newBalance);
```

Because `receive()` is not owner restricted, deposits can come from any address. Downstream accounting that subscribes to `Funded` cannot tell owner top ups from unsolicited stranger deposits.

## Risk

**Likelihood:** High happens on every deposit.

**Impact:** Low. Accounting noise; dashboards and indexers cannot attribute funding correctly.

## Proof of Concept

```solidity
event Funded(uint256 amount, uint256 newBalance);

function test_PoC_L7_FundedEventOmitsSender() public {
    address stranger = makeAddr("stranger");
    vm.deal(stranger, 1 ether);

    // No `from` topic to filter on, so the subscriber cannot distinguish
    // this stranger deposit from an owner-initiated fund() call.
    vm.expectEmit(false, false, false, true, address(hunt));
    emit Funded(1 ether, address(hunt).balance + 1 ether);

    vm.prank(stranger);
    (bool ok, ) = address(hunt).call{value: 1 ether}("");
    assertTrue(ok);
}
```

Run:

```bash
forge test --match-test test_PoC_L7_FundedEventOmitsSender -vv
```

The test passes the event contains no sender data.

## Recommended Mitigation

Add an indexed `from` topic:

```diff
-   event Funded(uint256 amount, uint256 newBalance);
+   event Funded(address indexed from, uint256 amount, uint256 newBalance);
    ...
-   emit Funded(msg.value, address(this).balance);
+   emit Funded(msg.sender, msg.value, address(this).balance);
```

---

## INFO

### [I-1] `withdraw()` has no caller restriction.

**Location:** `contracts/src/TreasureHunt.sol:223-232`

## Description

The leftover withdraw can be called by any address after the hunt ends. Funds always go to `owner`, so this is not directly exploitable:

```javascript
   function withdraw() external {
       require(claimsCount >= MAX_TREASURES, "HUNT_NOT_OVER");

       uint256 balance = address(this).balance;
       require(balance > 0, "NO_FUNDS_TO_WITHDRAW");
       (bool sent, ) = owner.call{value: balance}("");
       require(sent, "ETH_TRANSFER_FAILED");

       emit Withdrawn(balance, address(this).balance);
   }
```

## Risk

**Likelihood:** High anyone can call the function once `claimsCount >= MAX_TREASURES`.

**Impact:** None in terms of funds. The function only serves as a mild griefing/UX surface: a stranger could trigger the withdrawal before the owner chose to, and if the owner is a contract with a reverting `receive`, the function reverts and the stranger can spam-fail it.

## Proof of Concept

```solidity
function test_PoC_I1_AnyoneCanTriggerWithdraw() public {
    // Warp the hunt to "over" using the H-1 bug.
    (bytes memory proof, bytes32 treasureHash, address payable recipient) = _loadFixture();
    vm.startPrank(attacker);
    for (uint256 i = 0; i < 10; i++) hunt.claim(proof, treasureHash, recipient);
    vm.stopPrank();

    // Stranger calls withdraw(); it does not revert on caller check.
    address stranger = makeAddr("stranger");
    vm.prank(stranger);
    vm.expectRevert(bytes("NO_FUNDS_TO_WITHDRAW")); // hit internal check, NOT an access control check
    hunt.withdraw();
}
```

Run:

```bash
forge test --match-test test_PoC_I1_AnyoneCanTriggerWithdraw -vv
```

The test reverts with `NO_FUNDS_TO_WITHDRAW`, never with an access-control error proving the caller gate is absent.

## Recommended Mitigation

Restrict to the owner:

```diff
-   function withdraw() external {
+   function withdraw() external onlyOwner {
```

---

### [I-2] Broad owner trust: `updateVerifier` + `emergencyWithdraw` together allow owner to drain the contract while paused.

**Location:** `contracts/src/TreasureHunt.sol:263-283`

## Description

With the contract paused, the owner can:

1. Replace `verifier` with any arbitrary contract via `updateVerifier` (line 263).
2. Send any amount of ETH to a third address via `emergencyWithdraw` (line 273).

The README states "owner is trusted," so this is informational. But the combination means a compromised or malicious owner can fully drain the prize pool, so the trust assumption should be load-bearing in operational plans.

## Risk

**Likelihood:** Low. Requires owner compromise or malicious intent.

**Impact:** High if it happens. Full prize pool drain.

## Proof of Concept

```solidity
function test_PoC_I2_MaliciousOwnerDrains() public {
    // With pause + emergencyWithdraw alone, owner can drain to a third party.
    address payable attackerSafe = payable(makeAddr("ownerAccomplice"));

    vm.prank(owner);
    hunt.pause();

    vm.prank(owner);
    hunt.emergencyWithdraw(attackerSafe, 100 ether);

    assertEq(attackerSafe.balance, 100 ether);
    assertEq(address(hunt).balance, 0);
}
```

Run:

```bash
forge test --match-test test_PoC_I2_MaliciousOwnerDrains -vv
```

The test passes 100 ETH leaves via `emergencyWithdraw` with no on-chain constraint beyond "owner" and "paused."

## Recommended Mitigation

Use a multisig or Gnosis Safe with a timelock for the owner role in production. Consider adding a minimum pause duration or per-withdrawal cap to `emergencyWithdraw`.

---

### [I-3] Constructor does not require funding.

**Location:** `contracts/src/TreasureHunt.sol:67-75`

## Description

```javascript
constructor(address _verifier) payable {
    if (_verifier == address(0)) revert InvalidVerifier();
    owner = msg.sender;
    verifier = IVerifier(_verifier);
    paused = false;
    // Owner should fund 100 ETH at deployment (10 treasures × 10 ETH).
}
```

The comment says the owner *should* send 100 ETH, but the constructor does not enforce it. A deployment with less than `REWARD = 10 ether` makes the first legitimate claim revert with `NotEnoughFunds`.

## Risk

**Likelihood:** Low. Requires a deployment script misconfiguration.

**Impact:** Low. Claim reverts, hunt cannot start until the owner tops up via `fund()`.

## Proof of Concept

```solidity
function test_PoC_I3_ConstructorAcceptsZeroFunding() public {
    HonkVerifier v = new HonkVerifier();
    TreasureHunt h = new TreasureHunt{value: 0}(address(v));  // allowed!
    assertEq(address(h).balance, 0);
}
```

Run:

```bash
forge test --match-test test_PoC_I3_ConstructorAcceptsZeroFunding -vv
```

The test passes a hunt is deployed with zero ETH.

## Recommended Mitigation

Require a minimum funding equal to the full prize pool:

```diff
    constructor(address _verifier) payable {
        if (_verifier == address(0)) revert InvalidVerifier();
+       require(msg.value >= REWARD * MAX_TREASURES, "INSUFFICIENT_FUNDING");
        owner = msg.sender;
        verifier = IVerifier(_verifier);
        paused = false;
    }
```

---

### [I-4] `pause()` and `unpause()` have no idempotence guard; calling while already in that state emits duplicate events.

**Location:** `contracts/src/TreasureHunt.sol:245-259`

## Description

Neither function checks the current state before emitting:

```javascript
   function pause() external {
       require(msg.sender == owner, "ONLY_OWNER_CAN_PAUSE");
       paused = true;
       emit Paused(msg.sender);
   }

   function unpause() external {
       require(msg.sender == owner, "ONLY_OWNER_CAN_UNPAUSE");
       paused = false;
       emit Unpaused(msg.sender);
   }
```

Calling `pause()` while already paused silently succeeds and emits a spurious `Paused` event. Same for `unpause()`.

## Risk

**Likelihood:** Low. Requires owner to call the function redundantly.

**Impact:** Low. Event subscribers may double-count pauses or miss meaningful state transitions.

## Proof of Concept

```solidity
function test_PoC_I4_PauseIsNotIdempotent() public {
    vm.prank(owner);
    hunt.pause();
    assertTrue(hunt.isPaused());

    // Second pause succeeds and emits a second Paused event (no guard).
    vm.prank(owner);
    hunt.pause();
    assertTrue(hunt.isPaused());
}
```

Run:

```bash
forge test --match-test test_PoC_I4_PauseIsNotIdempotent -vv
```

The test passes two consecutive `pause()` calls both succeed.

## Recommended Mitigation

Add state-change guards:

```diff
    function pause() external {
        require(msg.sender == owner, "ONLY_OWNER_CAN_PAUSE");
+       require(!paused, "ALREADY_PAUSED");
        paused = true;
        emit Paused(msg.sender);
    }

    function unpause() external {
        require(msg.sender == owner, "ONLY_OWNER_CAN_UNPAUSE");
+       require(paused, "ALREADY_UNPAUSED");
        paused = false;
        emit Unpaused(msg.sender);
    }
```

---

### [I-5] `Nargo.toml` uses `compiler_version = ">=1.0.0"` which drifts from the version the README pins.

**Location:** `circuits/Nargo.toml:5`

## Description

The circuit's `Nargo.toml` permits any Noir compiler version `>=1.0.0`:

```
compiler_version = ">=1.0.0"
```

The README and build script pin `1.0.0-beta.19`. The generated verifier is version-sensitive (Pedersen parameters, public-input ordering, etc.), so a contributor installing a later `nargo` could produce proofs the deployed verifier rejects with no compile-time warning.

## Risk

**Likelihood:** Medium. A future contributor with `nargo` auto-updated hits this silently.

**Impact:** Low. Proof generation fails or produces proofs that don't verify against the existing Solidity verifier.

## Proof of Concept

Attempting to execute the circuit with a non-matching compiler surfaces the problem (commands are illustrative; exact output depends on the installed version):

```bash
# Install a newer nargo
noirup -v 1.0.0-rc.1
cd circuits && nargo execute
# Regenerate the verifier against the new VK
cd scripts && ./build.sh
# Old fixtures now fail verification in forge tests.
forge test --match-test testClaimHappyPath
```

The `forge test` reverts with `SumcheckFailed` because the pre-generated fixture no longer matches.

## Recommended Mitigation

Pin a narrower range matching the README:

```diff
-   compiler_version = ">=1.0.0"
+   compiler_version = ">=1.0.0-beta.19, <1.1.0"
```

---

### [I-6] Deploy script does not verify `INITIAL_FUNDING >= REWARD * MAX_TREASURES`.

**Location:** `contracts/scripts/Deploy.s.sol:45-67`

## Description

The deploy script reads `INITIAL_FUNDING` from env and deploys with whatever value it gets:

```solidity
uint256 initialFunding = vm.envOr("INITIAL_FUNDING", DEFAULT_INITIAL_FUNDING);
...
hunt = new TreasureHunt{value: initialFunding}(address(verifier));
```

There is no check that `initialFunding >= REWARD * MAX_TREASURES` (100 ETH). A misconfigured `INITIAL_FUNDING=10` deployment silently under-funds the hunt.

## Risk

**Likelihood:** Low. Requires operator error.

**Impact:** Low. Claims revert with `NotEnoughFunds` after the contract runs out of ETH.

## Proof of Concept

```bash
INITIAL_FUNDING=10 forge script contracts/scripts/Deploy.s.sol \
    --rpc-url http://127.0.0.1:8545 --private-key $PRIVATE_KEY --broadcast
```

Deployment succeeds with only 10 wei in the contract, even though a single reward is 10 ether.

## Recommended Mitigation

Validate the funding before broadcasting the deployment:

```diff
    uint256 initialFunding = vm.envOr("INITIAL_FUNDING", DEFAULT_INITIAL_FUNDING);
+   require(initialFunding >= 100 ether, "UNDERFUNDED");
    ...
    vm.startBroadcast(deployerKey);
```

---

## GAS

### [G-1] Switch string `require` messages to custom errors.

**Location:** See L-2 for affected lines.

## Description

Custom errors are cheaper than string reverts in both deployment cost (no embedded string constants) and runtime cost (4-byte selector instead of ABI-encoded string). The contract declares custom errors (L-2) but uses strings everywhere. Moving to custom errors is a pure gas and bytecode win.

## Risk

**Likelihood:** Certain applies on every revert.

**Impact:** Low. Gas and deployment-size optimisation only.

## Proof of Concept

Benchmark difference between a string revert and a custom error revert:

```solidity
// Before
require(msg.sender==owner, "ONLY_OWNER_CAN_FUND");   // ~50 bytes embedded + ABI-encoded revert data

// After
if (msg.sender != owner) revert OnlyOwnerCanFund();  // 4-byte selector
```

Approximate savings per revert: ~50 gas at runtime and dozens of bytes of contract bytecode.

## Recommended Mitigation

Apply the same diff as L-2 across every `require(cond, "STRING")` in the contract.

---

### [G-2] `_markClaimed` and `_incrementClaimsCount` are single-line internal functions with only one caller.

**Location:** `contracts/src/TreasureHunt.sol:209-215` (definitions); called once from `claim` at lines 103-104

## Description

```javascript
   function _markClaimed(bytes32 treasureHash) internal {
       claimed[treasureHash] = true;
   }

   function _incrementClaimsCount() internal {
       claimsCount += 1;
   }
```

Each helper has exactly one caller (`claim`) and one line of logic. Inlining them saves a JUMP/JUMPDEST pair per call and makes the claim flow easier to read top-to-bottom.

## Risk

**Likelihood:** Certain applies on every claim.

**Impact:** Low. Small gas saving, readability improvement.

## Proof of Concept

Not applicable this is a pure optimisation, not a functional bug.

## Recommended Mitigation

Inline both helpers in `claim`:

```diff
-       _incrementClaimsCount();
-       _markClaimed(treasureHash);
+       claimsCount += 1;
+       claimed[treasureHash] = true;
```

Delete the unused helper functions.