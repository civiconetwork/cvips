---
cvip: <number, assigned by an editor>
title: Relative effort factor method
description: Defines how a node sets the effort factor of each act from four fact questions, a median answer and a comparison with the average act, so that the average factor is always 1.0.
author: CIVICO Federated Council (draft)
discussions-to: <to be set>
type: Points
status: Draft
created: 2026-12-19
requires: 1, 2, 3, 7
conformance-tests: required
---

## Summary

The Points for an act are hours × 10 × effort factor. The effort factor is the
only part of this formula that people decide.

This CVIP defines one method to decide it. A node council answers four fact
questions about each act. The middle answer counts. A public formula turns the
answers into a score and compares the score with the average act of the node.
The average effort factor of a node is always 1.0.

No person chooses an effort factor as a number. The Federated Council sets no
factor for any node. Each node's own council gives the answers, and the formula
gives the factor.

## Motivation

A small mistake in an effort factor creates many Points. As an example with
assumed figures: 10,000 active people who each give 4 hours a week for 50 weeks
give 2,000,000 hours a year. At factor 1.0 this mints 20,000,000 Points. A
factor that is wrong by 0.1 for all acts mints 2,000,000 extra Points a year.

Community offers cannot take up extra Points. So the average factor of a node
must not grow over time.

A single authority that picks a number has three weak points:

- It can favour one act or one group.
- It cannot explain why an act has 1.4 and not 1.3.
- It can raise every act a little each year.

The existing documents say who approves a rate (the node proposes, and the node
lead and the programme authority approve). They do not say how the number is
found. This CVIP adds the method and keeps the approvers.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are to be read as described in
RFC 2119 and RFC 8174.

### 1. Scope

This CVIP defines how a node finds the effort factor of an act. CVIP-3 defines
how the factor is used in a mint. CVIP-7 defines the act catalogue.

### 2. Node council

A node that uses this method MUST have a node council of five members.

The council SHOULD have these seats:

| Seat | Who |
|---|---|
| 1 | A person who gives acts in the node |
| 2 | A person who speaks for receivers |
| 3 | The node lead, or a person the node lead names |
| 4 | A person from the programme authority |
| 5 | A person who is independent of the node operator |

The node MUST publish the names of the seats and how each seat is filled.

The council is a body of the node. It is not the Federated Council. The
Federated Council MUST NOT answer the questions in Section 3 for any node and
MUST NOT set, approve or refuse the effort factor of any node.

A node MAY give the same council other duties under other CVIPs, such as the
approval of offices, sources and certified receivers.

### 3. The four questions

The council answers four questions about each act. Each answer is 0, 1 or 2
marks. The questions are about the kind of act, not about the person who gives
it.

| Question | It asks | 0 marks | 1 mark | 2 marks |
|---|---|---|---|---|
| Training | Did the giver need to learn first? | None | Short course | Certificate |
| Body work | How tired does the body get? | Sitting | Standing or walking | Lifting people or heavy things |
| Risk | Can the giver get hurt or sick? | None | Some: sick people, outdoor work | High: disaster, infection |
| Time | When is the act done? | Day | (not used) | Night or public holiday |

Example: home care by day needs a short course (1), lifting a person (2) and
work near sick people (1), in day hours (0). The total is 4 marks.

A node MUST use these four questions and these marks. A change to the questions
or the marks needs a new CVIP.

### 4. Answers

1. Each council member MUST answer alone. A member MUST NOT see the answers of
   other members before all answers are given.
2. A member who has an interest in an act MUST NOT answer for that act. An
   interest includes giving that act, or leading or owning a body that gives
   it.
3. At least three members MUST answer for each act.
4. For each question, the answer of the council is the median of the members'
   answers. When the number of answers is even, the lower middle answer counts.

### 5. Score

```
score(act) = 1 + 0.1 × (training + body + risk + time)
```

The lowest score is 1.0. The highest score is 1.8.

### 6. Effort factor

Let `h(act)` be the share of all hours in the node that were given in this act
during the last full review year. The shares add up to 1.

```
average  = Σ h(act) × score(act)        over all acts of the node
effort(act) = score(act) ÷ average
```

1. The node MUST round `effort(act)` to one decimal place.
2. The result MUST stay inside the effort factor band of the minimum standard
   (0.5 to 2.0). A result outside the band is set to the nearest end.
3. In the first review of a node, no hours data exists. The node MUST use equal
   shares for all acts.

Worked example, with assumed shares of hours:

| Act | Marks | Score | Share of hours | Effort factor | Points for 1 hour |
|---|---|---|---|---|---|
| Help desk | 0 | 1.0 | 20% | 0.8 | 8 |
| Tree planting | 3 | 1.3 | 20% | 1.0 | 10 |
| Haircut | 3 | 1.3 | 10% | 1.0 | 10 |
| Home care, day | 4 | 1.4 | 50% | 1.1 | 11 |

The average score is 0.2 × 1.0 + 0.2 × 1.3 + 0.1 × 1.3 + 0.5 × 1.4 = 1.29.
Home care is 1.4 ÷ 1.29 = 1.085, rounded to 1.1.

### 7. Yearly review

A node MUST run one review a year, on a date that it publishes in advance.

```
 Proposal ─► Council answers ─► Median ─► Formula ─► Public 30 days
                  ▲                                        │
                  │ yes                                    ▼
                  └────────────── Objection upheld? ───────┤
                                                           │ no
                                  New rates start ◄─ Members sign
```

1. Anyone MAY propose a new act, or say that an answer is wrong.
2. The council answers as Section 4 says.
3. The node calculates scores and effort factors as Sections 5 and 6 say.
4. The node MUST publish all answers of all members, the medians, the shares of
   hours, the scores and the effort factors for at least 30 days.
5. Anyone MAY object during these 30 days. An objection MUST name the act, the
   question and the fact that is wrong.
6. The council decides each objection and publishes its reasons. When it
   upholds an objection, the council answers that question again.
7. The council members who answered MUST sign the result with their own keys.
   The node lead and the programme authority MUST approve it, as the existing
   documents require.
8. The node publishes the result as a new rate version in its parameter
   register. The new version starts on the published date.

### 8. Rules for rates

1. A rate version MUST NOT be edited or deleted. A change is a new rate version
   with a later start date.
2. A new rate version MUST NOT start earlier than 30 days after it is
   published.
3. A mint MUST use the rate version that was valid when the act started.
4. A new act that is added between two reviews MUST have effort factor 1.0
   until the next review.
5. A node MUST NOT change effort factors between reviews for any other reason.
6. The person who publishes a rate version MUST NOT be able to change any
   number in it. The node MUST check the council signatures before it accepts a
   rate version.

### 9. Before the first review

Before its first review, a node MUST use effort factor 1.0 for every act.

## Rationale

**Facts, not opinion.** Each question has an answer that anyone can check: a
course exists or not, the giver lifts or not. A question such as "how important
is this act?" has no answer that can be checked.

**Median.** One member cannot move the middle answer of five. A mean would let
one extreme answer move the result.

**Compare with the average.** When the factor is the score divided by the
average score, the average factor is 1.0 by arithmetic. A council that raises
every act changes nothing. Total Points of a node are total hours × 10, whatever
the answers are.

**Once a year.** A fixed date removes changes made for one group in the middle
of a year.

**Known methods.** The method joins three techniques that are in wide use:
point-factor job evaluation, median voting and normalisation to an average.

**Alternatives.** Pairwise comparison (AHP) is closer to "relative" in a strict
sense. It needs many comparisons, it is harder to explain and a small group can
steer it. Measured energy values (MET tables) could replace the council's
answer to the body work question. This is left to a later CVIP.

**Open questions.**

- The time question depends on the single act, not on the kind of act. Night
  work needs its own entry in the act catalogue, or a rate that depends on the
  hour.
- Easy acts get fewer than 10 Points an hour. Some people may find this unfair.
- The seats in Section 2 are a proposal.

## Backward compatibility

Changes look forward. Points already minted keep their rate version. No lot
changes.

A node that already has rates keeps them until its first review under this
CVIP. The approval by the node lead and the programme authority stays.

## Security and privacy

| Threat | Mitigation |
|---|---|
| One strong member pushes a number | Median of five |
| Members copy each other | Answers are given alone and published together |
| Council raises all acts | Average factor is always 1.0 |
| Member answers for own act | Section 4, rule 2 |
| Number changed after approval | Members sign; the node checks signatures |
| Old rate edited | Rate versions are never edited or deleted |
| New high rate for past acts | 30 days notice; a mint uses the rate valid at the start of the act |
| Secret change | All answers public for 30 days |
| Change for one group in mid-year | One review a year |
| New act invented with a high factor | New act starts at 1.0 |

Limits:

- Three of five members can still agree on a false answer. The answer is public
  and moves a score by 0.1.
- The marks and the step of 0.1 are choices. The method makes them public and
  equal for all. It does not make them true.
- Rounding to one decimal place can leave the average at 1.01.

Answers and signatures name council seats. A node MUST NOT publish other
personal data of council members with them. No data of givers or receivers is
used.

## Conformance tests

A node passes when:

1. Before its first review, every act has effort factor 1.0.
2. For a published review, the scores and effort factors match an independent
   calculation from the published answers and shares of hours.
3. The average effort factor, weighted by the shares of hours, is between 0.95
   and 1.05.
4. Every effort factor has one decimal place and is inside the band 0.5 to 2.0.
5. No rate version changed after it was published.
6. No rate version started earlier than 30 days after it was published.
7. A rate version with a missing or wrong council signature is refused.
8. A mint for an act uses the rate version valid when the act started.
9. An act added between reviews has effort factor 1.0.
10. A review with fewer than three answers for an act is refused.

## Reference implementation

None yet. The reference node uses effort factor 1.0 for all acts.

## Copyright

Released under CC0 1.0.
