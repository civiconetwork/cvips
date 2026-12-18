---
cvip: <number, assigned by an editor>
title: Donation requests and donor honour
description: Defines how a donation of money to a certified organisation is requested, confirmed by separate parties and recorded as a deed in the dharmic registry, and how the donor receives an honour that is never Points.
author: CIVICO Federated Council (draft)
discussions-to: <to be set>
type: Core
status: Draft
created: 2026-12-19
requires: 1, 2, 3, 6
conformance-tests: required
---

## Summary

A person or an organisation gives money to a certified organisation. The
donation moves through the dharmic order book and goes through the same checks
as an act: proof, the receiver's confirmation and two keys from different
institutions. The finished donation is then recorded as a deed in the dharmic
registry, and the donor receives a public donor honour.

A donation never mints Points. The node never holds money. The honour shows no
amount.

The dharmic order book holds what is in progress. The dharmic registry holds
what is finished and checked. One record in the registry is called a deed. This
CVIP adds a third kind of deed beside a care act and a delivered offer.

The donor honour comes from the node, by rule. It is not the honour that an
authority grants under CVIP-2.

## Motivation

People and organisations that give money to public causes have no recognition
in CIVICO today. The same checks that make an act trustworthy can make a
donation trustworthy.

Money is the main risk for a protocol that has no money in it. If a donation
minted Points, a person could turn money into Points and then into a haircut.
Points would then have a money value, which CVIP-1 forbids. So this CVIP keeps
donations and Points fully apart.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in
RFC 2119 and RFC 8174.

### 1. Words

| Term | Meaning |
|---|---|
| Dharmic order book | The order engine. It holds offers and bookings, donation requests and pledges, each with a status that moves. |
| Dharmic registry | The final record. It holds deeds only. |
| Deed | One record in the dharmic registry: a care act, a delivered offer or a donation, after all checks. |
| Certified receiver | An organisation that the node council has approved to receive donations. |
| Donation request | A public record in which a certified receiver says what it needs money for. |
| Pledge | A donor's answer to one donation request. |
| Donation | A bank transfer from a donor to a certified receiver, for one request. |
| Net gift | What a donor gave a receiver in the last 12 months, less what came back to the donor or to a party linked to the donor. |
| Donor honour | A public certificate from the node that says a certified receiver confirmed a donation. |
| Authority honour | The certificate or honorary title of CVIP-2, state H, which an authority grants by its own decision. |
| Node council | The council of a node, as defined in the relative effort factor method CVIP. |

### 2. Who gives and who receives

| Role | Who | Condition |
|---|---|---|
| Donor | A person or an organisation | Has an account in the node |
| Receiver | A certified receiver only | On the node's public list, with its key |

A person MUST NOT be a receiver.

The donor and the receiver MUST NOT be the same party. Nobody gives to
themselves.

### 3. Certified receiver

Before it certifies an organisation, the node council MUST check that:

1. the organisation is legally registered;
2. it does its own legal checks on donors;
3. it publishes yearly accounts;
4. its owners and directors are known to the council.

Further rules:

1. At least three of five council members MUST agree.
2. The node MUST publish the application for at least 30 days before the
   decision.
3. A member who is linked to the organisation MUST NOT vote on it.
4. The node MUST publish each certified receiver with its public key, a start
   time and, when set, an end time. The record MUST NOT contain names of
   people.
5. The council MAY suspend or remove a certified receiver and MUST publish its
   reasons. A donation that is confirmed after the suspension or removal MUST
   NOT earn an honour.
6. A certified receiver that signs a false confirmation MUST be removed.

### 4. Stages

A donation follows the same stages as an offer.

| Stage | Offer (CVIP-6) | Donation |
|---|---|---|
| 1. Published | Provider lists an offer | Certified receiver publishes a donation request |
| 2. Taken | Holder books | Donor pledges |
| 3. Done | Provider delivers | Donor sends a bank transfer |
| 4. Confirmed | Holder confirms | Receiver signs "received" |
| 5. Checked | Attestor and verifier sign | Attestor and verifier sign |
| 6. Deed | Recorded in the dharmic registry | Recorded in the dharmic registry |
| 7. Result | Points | Donor honour |

An offer says "I can give this". A donation request says "I need this". They
are two different records.

A care act has no first stage. The source sends the finished act.

Stages 1 to 5 happen in the dharmic order book, where the status of a booking
or a pledge moves. Stage 6 is final. A deed MUST NOT be edited or deleted.

### 5. Donation request

A donation request MUST record the certified receiver, a short purpose, a start
time and an end time.

1. Only a certified receiver MAY publish a request.
2. A request MUST be public before any pledge is made.
3. A request MUST NOT promise the donor any good, service, Points or influence.

### 6. Flow

```
 Request ─► Pledge ─► Donor gives ─► Receiver signs
                                          │
                                          ▼
 Node checks ◄─ Verifier signs ◄─ Attestor checks
      │
      ▼
 Net gift above zero? ── no ──► No honour
      │ yes
      ▼
 Deed in the dharmic registry ─► Donor honour
```

1. The donor pledges to one request.
2. The donor sends the money by bank transfer, straight to the receiver.
3. The receiver signs a confirmation that says the money arrived and that its
   legal checks on the donor are done.
4. The attestor checks in the receiver's bank statement that the money
   arrived. The attestor checks that the donor and the receiver share no owner
   or director. The attestor checks that the net gift is above zero.
5. The verifier checks the receiver's signature. The verifier MUST belong to a
   different institution from the attestor.
6. The node checks both keys, as CVIP-3 requires for a mint.
7. The node records the deed in the dharmic registry and grants the donor
   honour.

A stop at any step means no honour.

### 7. Rules for money

1. The node MUST NOT hold, move or forward money.
2. Only a bank transfer counts. Cash MUST NOT count.
3. A donation record MUST NOT contain an amount, a currency, an account number
   or any bank detail. It holds proof items only, each with a type, a pointer
   and a hash, as an act does.
4. The attestor MUST refuse a donation when the donor and the receiver share an
   owner or a director.
5. The attestor MUST refuse a donation when the net gift is zero or less.
6. The attestor and the verifier MUST NOT belong to the receiver's
   organisation.
7. The receiver MUST publish a use report for each request, as a pointer and a
   hash, within a time that the node fixes. The council compares the report
   with the request.

### 8. Donor honour

The donor honour and the authority honour are two separate things.

| | Donor honour | Authority honour (CVIP-2) |
|---|---|---|
| Who grants | The node, by rule | An authority, by its own decision |
| For | One deed of the kind donation | A person's record |
| Uses Points | No | Yes, committed and then closed |
| MAY be refused when the checks pass | No | Yes |

A donor honour MUST NOT be shown as an honour from a government or from any
other authority. An authority MAY read donor honours when it decides its own
honours. The node MUST NOT promise that it will.

1. A donation MUST NOT mint Points and MUST NOT change any Points state of
   CVIP-2.
2. The donor honour is a separate record. It points to its deed. It MUST NOT be
   usable, MUST NOT enter any state of CVIP-2 and MUST NOT be accepted by any
   offer.
3. The donor honour MUST NOT count toward lifetime Points or toward any
   recognition level that is computed from lifetime Points.
4. The donor honour MUST NOT give the donor any vote, seat, priority or say
   over eligibility, issuance or verification.
5. The honour text MUST say only that the certified receiver confirmed a
   donation for the named request. It MUST NOT show an amount. It MUST NOT say
   that the node checked the source of the money.
6. Donor honours MUST NOT be ranked by amount.

### 9. Cancelling an honour

A donor honour is a certificate. An independent review MAY cancel it when a
court or a regulator finds that the money was unlawful, or when the
confirmation is proven false. The node MUST publish cancelled honours on its
public cancelled list, with the reason. The deed stays in the dharmic registry
and is not edited.

This rule covers donor honours only. It gives nobody a way to change Points.

## Rationale

**Honour only.** Money that mints Points gives Points a money value. People
with money would then get more recognition than people who give time. Both
break the design rules of CVIP-1.

**No amount.** An honour that shows an amount becomes a ranking by wealth. The
attestor sees the amount in the bank record and attests only that the net gift
is above zero.

**Certified receiver.** A known receiver has something to lose. One false
confirmation ends its certificate. The council knows its owners, so a donor
that shares an owner is seen.

**Request first.** The request is public before money moves. The donor sees who
asks and for what, and the use report can be compared with the request.

**Three separate parties.** The donor, the receiver and the attestor each give
their own proof. One party cannot earn an honour alone.

**Same pattern as supporter recognition.** CVIP-2 already has a record that is
not Points, for providers. The donor honour follows the same pattern.

**Open questions.**

- Whether a node operator may be a certified receiver in its own node. The
  council would then certify its own operator, which is a conflict of interest.
- Which office attests donations.
- The time allowed for the use report.
- Donation law differs by country. A node MUST take legal advice in its own
  country before it adopts this CVIP. No country's law has been checked for
  this draft.

## Backward compatibility

This CVIP adds a new kind of deed. It changes no Points, no state and no
rule for acts or offers. A node that does not adopt it is not affected.

## Security and privacy

| Threat | Example | Mitigation |
|---|---|---|
| Circle | A gives 100 to B, and B gives 100 back to A | Net gift rule over 12 months |
| Shared owner | Donor and receiver belong to the same people | Council knows the owners; attestor refuses |
| False receipt | Donor makes a false bank receipt | Receiver's signature and the attestor's check of the bank statement |
| Unlawful money | Money looks clean after an honour | Certified receivers do legal donor checks; honour text makes no claim; honour can be cancelled |
| Money passes through | Receiver sends the money on at once | Use report, compared with the request |
| Influence for money | Large donor asks for a say | Section 8, rule 4 |

Limits:

- A donor, a receiver and an attestor can still cheat together. This needs
  three organisations.
- A node cannot do anti-money-laundering checks. It depends on the receiver's
  own checks.
- A common owner that is hidden behind a third company is hard to see.

Personal data: a deed for a donation holds opaque account IDs, the receiver's
ID, the request ID and proof items (type, pointer, hash). It MUST NOT hold
names, amounts or bank details. Bank records stay with the bank, the receiver
and the attestor.

## Conformance tests

A node passes when:

1. No call sequence that starts from a donation can mint Points or change a
   Points state.
2. A donation to a receiver that is not certified, or that is suspended, earns
   no honour.
3. A donation without the receiver's valid signature earns no honour.
4. A donation with an attestor and a verifier from the same institution earns
   no honour.
5. A donation with an attestor or a verifier from the receiver's organisation
   earns no honour.
6. A donation record with an amount, a currency or a bank detail is refused.
7. A request from a body that is not a certified receiver is refused.
8. A pledge to a request that is not yet public is refused.
9. A donor honour cannot be used for any offer and does not change lifetime
   Points.
10. A cancelled honour appears on the public cancelled list with its reason.
11. The honour text contains no amount.
12. A deed for a donation with a result in Points is refused.
13. A donation in which the donor and the receiver are the same party is
    refused.
14. A deed cannot be edited or deleted after it is recorded.

## Reference implementation

Types only, in the `civico` repository: `DonationRequest`, `Pledge`, `Deed` and
`Honour`. No rules yet.

## Copyright

Released under CC0 1.0.
