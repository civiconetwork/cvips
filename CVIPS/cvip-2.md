---
cvip: 2
title: Points token standard
description: Defines Points as non-transferable, single-use, self-describing recognition tokens, with their states, supply equation, state commitment and ledger interface.
author: CIVICO Federated Council (draft)
discussions-to: <to be set>
type: Points
status: Draft
created: 2026-11-28
requires: 1, 3, 8
conformance-tests: required
---

## Summary

Points are the recognition tokens of CIVICO. A node mints Points to one
verified person when a contribution is recorded in a Digital Public Good and
confirmed by two independent keys. Each award adds the same amount to the
person's lifetime Points and to their usable Points.

Points cannot be transferred, sold or exchanged for money, and they never
expire. Each usable Point can be used once, either to receive a good or
service through the dharmic order book or for a public honour.

This CVIP defines what a Point is and the words used for it, the data and
states of Points, the daily supply check, who can read Points data, the state
commitment used for public proof, and the ledger interface. CVIP-3 defines
how Points are minted. CVIP-8 defines how state roots are anchored on a
public chain.

## Motivation

The Token Issuance and Dharmic Order Book v2.0 document describes the token,
but nodes need one exact definition so that:

- every node stores and reports Points the same way;
- apps and dashboards can read any node's ledger with one interface;
- the conformance suite can test that no node adds a transfer, sale, cash or
  override path;
- a node run by a government can keep its data private while anyone can check
  that no record was changed in secret.

Existing token standards do not fit. ERC-20 and ERC-721 are built around
transfer and approval, which Points must not have. ERC-5192 marks a token as
non-transferable but has no idea of single use, states or a lifetime record.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in
RFC 2119 and RFC 8174.

### 1. Name and unit

The token is called **Points**. "Point" and "token" mean the same thing in the
CIVICO documents, and apps MUST show the word "points" to people.

Points are whole numbers. A Point MUST NOT be divided. Amounts are stored as
unsigned integers with no decimal places.

### 2. Words

Points record recognition and have no money value. Specifications, apps and
public documents MUST use the terms below and MUST NOT describe Points with the words spend,
spendable, buy, pay, price, cost, balance, wallet, cash, earnings or income.

| Term | Meaning |
|---|---|
| Lifetime Points (L) | All Points ever awarded to a person, less any revoked. The permanent record of contribution. |
| Usable Points (A) | Points available to use now. |
| Use | Commit usable Points to receive a good or service, or to an honour. |
| Points needed | The number of Points an offer or honour requires. |
| Close | Retire Points after a delivery is confirmed or an honour is granted. Code MAY name this function `close`. |
| Record | A person's Points shown together: lifetime, usable, reserved, on hold, used and honour. |
| Community offers | What the app calls the dharmic order book. |

The earlier CIVICO documents use "spendable balance", "redemption burn" and
"honour burn". In CVIPs these become "usable Points", "use closed" and "honour
closed".

### 3. Properties

| Property | Rule |
|---|---|
| Bound to one person | Points are minted only to an identity-bound account. Account recovery MUST keep the same account and MUST NOT create a second record. |
| Non-transferable | The ledger MUST NOT expose any transfer, approve, gift, loan, pledge, wrap or bridge function. |
| No cash value | No party, including the node, may exchange Points for money. |
| Single use | Each Point reaches at most one final state: used, honour or revoked. |
| Never expires | Points MUST NOT expire or lose value over time. |
| Local | Points are minted and used inside one node. They are not fungible across nodes. |
| Self-describing | Each batch of Points records its node, act, rate version and rules (Section 4). |
| Forward-only changes | A later rule or rate change MUST NOT change Points already minted. |
| No override | Nobody, including the node operator or a government, can add, remove or move Points outside the transitions in Section 6. |

### 4. Lots

Points are minted in **lots**. One mint creates one lot for each account it
pays. A team act (CVIP-3) creates one lot per team member from one claim key.

A lot MUST record:

| Field | Type | Meaning |
|---|---|---|
| `lotId` | bytes32 | `keccak256(claimKey, account)`. Unique for each account under one claim key. |
| `claimKey` | bytes32 | The claim key `k` of the mint (CVIP-3). |
| `account` | bytes32 | The holder's opaque account ID. Never a name or national ID. |
| `node` | bytes32 | The ID of the node that minted the lot, as listed in the registry contract. |
| `act` | bytes32 | The act type from the act catalogue. |
| `rateVersion` | uint32 | The version of the rate in the node's parameter register. |
| `amount` | uint64 | Number of Points minted. |
| `rulesVersion` | uint32 | The version of this standard the lot follows. |
| `mintedAt` | uint64 | Ledger time of the mint. |
| `evidenceHash` | bytes32 | Hash of the evidence held in the DPG. Not the evidence itself. |

A lot MUST NOT contain personal data, health data or free text.

Lot fields MUST NOT change after the mint. The node tracks how many Points of a
lot are in each state (Section 5) separately from the lot record.

### 5. States

Every minted Point is in exactly one of six states.

| Symbol | State | Meaning |
|---|---|---|
| A | Available | Usable now. The only state from which the holder can act. |
| R | Reserved | Committed to a booking, or to an honour while the authority decides. |
| F | On hold | Held for independent review after a dispute or fraud flag. |
| U | Used | Closed after a good or service was delivered and both sides confirmed. Final. |
| H | Honour | Closed for a certificate or honorary title granted by an authority. Final. |
| X | Revoked | Removed after an independent finding of fraud or error. Final. |

### 6. Transitions

Only the transitions below are allowed. Any other change MUST be rejected.

```
 mint ──► A
 A ──► R      holder books an offer, or commits Points to an honour
 R ──► A      booking cancelled before cut-off, timed out or not delivered;
              honour declined or withdrawn
 R ──► U      delivery confirmed by holder and provider
 R ──► H      authority grants the honour
 A ──► F      dispute or fraud flag
 R ──► F      dispute or fraud flag
 F ──► A      review clears the Points
 F ──► U      review confirms the delivery
 F ──► X      review makes a proven finding
```

U, H and X are final. A Point MUST NOT leave a final state.

A booking close (R to U) and an honour close (R to H) MUST NOT both succeed
for the same Point.

Each transition MUST be made by the controller that owns it:

| Transition | Controller |
|---|---|
| mint to A | Issuance controller (CVIP-3) |
| A to R, R to A, R to U for bookings | Order book controller |
| A to R, R to A, R to H for honours | Honour controller |
| A or R to F, F to A, F to U, F to X | Review controller |

A controller is a contract address set in the node's parameter register. The
holder starts A to R by signing a request. The holder alone MUST NOT be able
to move Points to U or H.

**No override.** The ledger MUST NOT contain any admin, operator, government or
emergency function that changes amounts or states outside this section. When
something goes wrong, it is corrected through the normal paths:

| Problem | Correction |
|---|---|
| Source app failed to send events | The DPG re-sends the original events, which go through the normal two-key mint (CVIP-3). |
| Source app sent wrong data | The DPG sends a correction event, which the two keys check again (CVIP-3). |
| Same event sent twice | The claim key returns the first receipt. Nothing changes. |
| Fraud or dispute | A to F or R to F, then independent review (F to A, U or X). |
| Provider did not deliver | R to A through the order book controller. |
| Attack or fault | Pause (Section 7). A pause cannot move Points. |

### 7. Supply equation and pause

For one account, let M be the total Points ever minted to it. Then:

```
M = A + R + F + U + H + X
L = M − X
L ≥ A + R + F
```

- **M** is the total minted.
- **L** is lifetime Points. Using Points and honours do not lower it. Only a
  revocation (X) lowers it.
- **A** is usable Points.

The same equations MUST hold for the node as a whole, summed across all
accounts.

Recognition levels and honour eligibility MUST be computed from L, never
from A.

The node MUST check the node-wide equation at least once a day. If the two
sides differ, the node MUST pause minting and closing until the difference is
explained and fixed, and MUST publish the incident.

A pause MAY stop minting, booking or closing. A pause MUST NOT change any
amount or state, and the node MUST NOT unpause without publishing the cause.

### 8. Supporter recognition

Providers who deliver offers receive **supporter recognition**. It is a
separate record, not Points. It counts deliveries on the lifetime side only.
It MUST NOT be usable, MUST NOT enter any state in Section 5 and MUST NOT be
accepted by any offer.

### 9. Visibility

A node MAY run on a private ledger whose data is not public. A node run by a
government SHOULD do so. Access to Points data MUST follow these rules:

| Who | Can read |
|---|---|
| Holder | Their own record, lots, history and leaf proof (Section 10). Nothing about anyone else. |
| Node roles | What their role needs. Controllers read the states they move. |
| Reviewers and auditors | The records a case or audit needs, under the node's rulebook and local law. |
| Public | State roots, event counts and node totals per state. Never an account, lot or record. |

On a private ledger, read access MUST be enforced at the node's RPC and API
gateway, because contract view functions alone cannot hide data from whoever
runs the ledger.

### 10. State commitment

So that anyone can check that no record changed in secret, every node MUST
commit to its Points state in the same way.

**Events.** Every mint and every transition is an event with a sequence number
`seq`. `seq` starts at 1 and goes up by exactly 1 for each event. It MUST NOT
skip, repeat or go backwards.

**Account leaf.** For each account, after event `lastSeq`:

```
leaf = keccak256(abi.encode(
    account, M, A, R, F, U, H, X, L, lastSeq
))
```

**State root.** The leaves, sorted by `account`, form a binary Merkle tree
with keccak256. Its root is the `stateRoot`. An account with no Points has no
leaf.

**Event root.** The events in `seq` order form a hash chain:

```
eventHash[0] = 0x00…00
eventHash[n] = keccak256(eventHash[n−1], encodedEvent[n])
```

`eventRoot` is `eventHash[lastSeq]`.

A holder's app MUST be able to fetch the holder's leaf and Merkle path and
check them against the latest anchored `stateRoot`. CVIP-8 defines how often
roots are anchored, where, and who co-signs them.

### 11. Ledger interface

A node's Points ledger MUST implement the read interface below. Apps
use it, through the node's gateway, to read records without knowing how
the node is built.

```solidity
// SPDX-License-Identifier: CC0-1.0
pragma solidity ^0.8.24;

interface ICivicoPoints {
    enum State { Available, Reserved, OnHold, Used, Honour, Revoked }

    struct Lot {
        bytes32 lotId;
        bytes32 claimKey;
        bytes32 account;
        bytes32 node;
        bytes32 act;
        uint32  rateVersion;
        uint64  amount;
        uint32  rulesVersion;
        uint64  mintedAt;
        bytes32 evidenceHash;
    }

    // Reads (access enforced by the node, see Section 9)
    function lifetimeOf(bytes32 account) external view returns (uint64);
    function amountOf(bytes32 account, State state) external view returns (uint64);
    function mintedOf(bytes32 account) external view returns (uint64);
    function lot(bytes32 lotId) external view returns (Lot memory);
    function leafOf(bytes32 account) external view returns (bytes32 leaf, uint64 lastSeq);

    // Public reads
    function totals(State state) external view returns (uint64);
    function totalMinted() external view returns (uint64);
    function lastSeq() external view returns (uint64);
    function stateRoot() external view returns (bytes32);
    function eventRoot() external view returns (bytes32);
    function standardVersion() external pure returns (uint32);

    // Events
    event Minted(uint64 indexed seq, bytes32 indexed lotId, bytes32 indexed account, uint64 amount, uint32 rateVersion);
    event Moved(uint64 indexed seq, bytes32 indexed account, State from, State to, uint64 amount, bytes32 ref);
    event Reconciled(uint64 indexed day, bool matched);
    event Paused(bytes32 scope, bytes32 reason);
    event Unpaused(bytes32 scope);
}
```

`Moved` MUST be emitted for every transition in Section 6. `ref` is the
booking ID, honour application ID or review case ID that caused it.

The interface MUST NOT include `transfer`, `transferFrom`, `approve`,
`allowance`, `safeTransferFrom`, `setApprovalForAll`, `permit`, or any
function that changes the account that holds Points or changes amounts or
states outside Section 6.

State-changing functions are not part of this standard. Each controller
defines them in its own CVIP (CVIP-3 for minting, CVIP-6 for bookings).

### 12. Display

Apps SHOULD show the holder:

- lifetime Points (L);
- usable Points (A);
- Points reserved (R) and on hold (F), with the reason;
- claims pending in their challenge window, with the date each window closes. Pending claims are not Points yet and are outside the supply equation;
- the history of lots and events;
- whether their leaf matches the latest anchored state root.

Apps MUST NOT show any money value, exchange rate or price trend for Points,
and MUST follow the words in Section 2.

## Rationale

**Two amounts from one mint.** The record of what a person gave is the honour
itself and should never shrink when they use their Points. Keeping L separate
from A lets people use Points without losing recognition, as the Token
Issuance document requires.

**Lots instead of one number.** Each lot carries its own node, act and rate
version, so anyone can check where Points came from, and a rate change never
rewrites old awards. The lot ID includes the account so that one team act can
pay several members.

**Reserved before closed.** Points are committed first and closed only after
delivery or a signed grant. A no-show or a declined honour returns Points in
full.

**On hold as its own state.** Disputed Points stay visible and counted, but
cannot be used until an independent review decides. This keeps revocation
rare and checkable.

**No override.** An override power, even a logged one, would let the operator
create or remove Points by decision, and people would have to trust the
operator instead of the rules. Each problem listed in Section 6 already has a
normal path: the source app re-sends or corrects its events, or an
independent reviewer decides.

**Private data, public commitment.** A government node may not publish its
data. The state root and event root let anyone detect a secret edit, a
deleted event or a fake record shown to a holder, without seeing any data.

**Non-money words.** Words like spend, balance and price make Points look like
currency, which invites trading and can change how regulators classify the
token.

**Whole numbers.** The mint formula rounds down to whole Points, and offers
need whole Points. Decimals would only add rounding errors.

## Backward compatibility

This is the first Points standard. No node has minted Points yet, so there is
nothing to migrate. Later versions of this standard MUST raise
`standardVersion` and MUST NOT change lots minted under an earlier version.

The terms in Section 2 differ from the earlier CIVICO PDF documents. Where
they differ, this CVIP is the reference for implementations.

## Security and privacy

- **No market.** With no transfer function, stolen or bought Points have no
  use, which removes the main reason to attack accounts.
- **No override.** The operator cannot change Points by decision. A secret
  change outside the ledger would break the state root or event root.
- **Personal data.** Accounts are opaque IDs. Lots hold hashes and catalogue
  IDs only. Personal data MUST stay in the DPG and the identity source.
- **Private reads.** Records are not public. The node enforces read access at
  its gateway, and the public sees only roots and totals.
- **Holder checks.** Each holder can check their own leaf against the anchored
  root, so the node cannot show a holder a false record.
- **Controller keys.** A compromised controller could move Points between
  states within its own transitions. Controllers MUST be set through the
  node's upgrade process (3 of 5 custodians and a 48-hour timelock) and MUST
  NOT be able to mint.
- **Pause.** The daily reconciliation pause stops a fault from spreading
  without changing any Points.
- **Limit.** A commitment proves that data did not change after it was
  committed. It does not prove the original events were true. That depends on
  the two-key mint (CVIP-3) and random field audits.

## Conformance tests

A node's Points ledger passes when:

1. The contract exposes none of the functions listed in Section 11 as banned.
2. No call sequence can change the account of a lot.
3. Every allowed transition succeeds when called by its controller, and every
   other transition fails.
4. No function, including admin, upgrade and pause functions, can change an
   amount or state outside Section 6.
5. No call sequence can move a Point out of U, H or X.
6. The same Point cannot reach both U and H.
7. After a random sequence of 10,000 transitions, the equations in Section 7
   hold for every account and for the node.
8. A failed reconciliation emits `Paused` and blocks minting and closing, and
   no amount or state changes during the pause.
9. Lot fields cannot be changed after the mint.
10. L never decreases except through a move to X.
11. A lot contains no field outside Section 4.
12. `seq` increases by exactly 1 per event, with no gaps or repeats.
13. `leafOf`, `stateRoot` and `eventRoot` match an independent rebuild from
    the event log, using the formats in Section 10.
14. A holder's leaf and Merkle path verify against `stateRoot`.
15. App strings for Points contain none of the banned words in Section 2.

## Reference implementation

None yet.

## Copyright

Released under CC0 1.0.
