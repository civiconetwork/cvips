---
cvip: 1
title: CVIP Purpose and Process
description: Defines what a CVIP is, the types of CVIP, their status flow and how they are adopted.
author: CIVICO Federated Council (draft)
discussions-to: <to be set>
type: Process
status: Draft
created: 2026-11-28
conformance-tests: not-applicable
---

## Summary

A CIVICO Improvement Proposal (CVIP) is a design document that proposes a new
standard, or a change to a standard, for the CIVICO protocol. CVIPs are the
main way to propose changes, collect input, record the reasons for decisions
and publish the rules that the conformance suite tests.

This CVIP defines the types of CVIP, the status flow, who can propose and
decide, the required format and the rules that every CVIP must respect.

## Motivation

CIVICO is an open protocol, not an organisation that rules its members
(Governance Playbook v2.0, rule 1). Standards are the only shared authority
(rule 2), and everything important must be published, including changes and
their reasons (rule 9).

Without one shared way to change standards, each node would change rules on
its own, and an integration built for one node would break on another. CVIPs
give every node, developer and community the same path to propose a change and
see how it was decided.

## Specification

### 1. What a CVIP is

A CVIP is a Markdown file in the `cvips` repository. It has a header and a
fixed set of sections (Section 6). Each CVIP has one number and one primary
author or group of authors. One CVIP covers one key proposal or idea.

### 2. Types of CVIP

| Type | Covers | Example |
|---|---|---|
| Core | Minting, the two-key rule, the ledger, the supply equation | Change to the claim key format |
| Points | Rate band, Points states, burn and redemption rules | Widen the effort factor band |
| Interface | Hooks, APIs and event schemas used by outside systems | Contribution event schema |
| Node | Requirements to join, tiers and gates, conformance | A new gate for Tier 2 |
| Act | Entries in the shared act catalogue | A 30-minute elder check-in |
| Process | How CVIPs and related processes work | This CVIP |
| Informational | Guidance with no change to any rule | Good practice for attestors |

Core, Points, Interface and Node CVIPs are **Standards Track** CVIPs. They
MUST include conformance tests before they can become Final.

### 3. Status flow

```
 Idea ─► Draft ─► Review ─► Last Call ─► Final ─► Superseded
                    │
                    └────► Withdrawn
```

| Status | Meaning |
|---|---|
| Idea | The idea is discussed but no file exists yet. |
| Draft | The file is merged into the repository and has a number. It may change. |
| Review | The author asks the Federated Council and the nodes for review. |
| Last Call | The final review window. It lasts at least 30 days for Standards Track CVIPs and 14 days for others. |
| Final | The CVIP is published as a standard. Only errata may change it. |
| Superseded | A later CVIP replaces this one. |
| Withdrawn | The author stops work on the CVIP. The number is not reused. |

A CVIP in Last Call goes back to Review if a material change is needed.

### 4. Roles

**Authors.** Anyone may write a CVIP: a node, a developer, a provider, a
community group or a citizen. No fee, sponsor or membership is needed.

**Editors.** Editors check that a CVIP is complete and well formed, assign a
number and merge status changes. Editors do not judge whether a proposal is
good. The Federated Council appoints the editors and publishes their names.

**Federated Council.** The Council reviews Standards Track CVIPs, moves them to
Final or returns them with published reasons, and adds their tests to the
conformance suite. The Council MUST publish its reasons for every decision.
The Council MUST NOT use a CVIP to admit, suspend, remove or rank a node, to
set the Points rates of a node, or to give itself power to mint, hold keys or
move Points (Governance Playbook v2.0, Table 2).

**Nodes.** A Final CVIP does not bind any node by itself. Each node decides
whether and when to adopt it, through its node lead and under its own law and
regulator. The conformance suite marks which CVIPs a node has adopted.

### 5. Adoption and the minimum standard

Some Final CVIPs form the minimum standard that every node must meet in order
to pass conformance. The minimum standard covers identity, security, privacy,
two-key verification, non-transferability and messaging (Governance Playbook
v2.0, rule 2).

A node MAY adopt rules that are stricter than the minimum standard. A node MUST
NOT adopt rules that are looser. When the minimum standard changes, the
Council MUST publish the change, its reasons and a notice period before the
conformance suite starts to test for it.

When rules conflict, the order is: law and the node's regulator first, then
the minimum standard, then the node's local rulebook.

### 6. Required format

Every CVIP MUST start with a YAML header:

```yaml
cvip: <number>
title: <44 characters or fewer>
description: <one sentence>
author: <names and contacts>
discussions-to: <link>
type: <Core | Points | Interface | Node | Act | Process | Informational>
status: <Draft | Review | Last Call | Final | Superseded | Withdrawn>
created: <YYYY-MM-DD>
requires: <optional list of CVIP numbers>
replaces: <optional CVIP number>
conformance-tests: <required | not-applicable>
```

Every CVIP MUST include these sections, in this order:

1. Summary
2. Motivation
3. Specification
4. Rationale
5. Backward compatibility
6. Security and privacy
7. Conformance tests (required for Standards Track)
8. Reference implementation (optional)
9. Copyright

Files are named `CVIPS/cvip-<number>-<short-title>.md`. Diagrams and other files go in
`assets/cvip-<number>/`. The template is in `cvip-template.md`.

### 7. Rules every CVIP must respect

A CVIP that breaks any of these rules MUST be rejected. Editors MUST NOT merge
it beyond Draft.

1. **Changes look forward.** No CVIP may reduce Points already earned or
   change the terms of Points already minted.
2. **Care comes first.** No CVIP may disrupt clinical care.
3. **No cash, no transfer.** No CVIP may add a transfer, sale, cash value,
   yield or fee tied to Points.
4. **Two keys always.** No CVIP may allow Points to be minted with fewer than
   two keys from different institutions.
5. **No personal data on any ledger.**
6. **Nobody governs by holding Points, money or keys.** No CVIP may tie
   influence to Points issued, population served or funds given.
7. **Whoever pays does not control.** No CVIP may give funders a say over
   eligibility, issuance or verification.
8. **Everything is published,** including the reasons for each decision.

## Rationale

The process follows Ethereum's EIP-1, which Ethereum has used since 2015 to
coordinate many independent client teams. Unlike an EIP, a Final CVIP does not
go live on its own. CIVICO nodes are sovereign and answer to their own
regulators, so each node decides when to adopt. The Federated Council improves
standards and does not rule nodes, as the Governance Playbook requires.

The fixed rules in Section 7 come from the design rules in the Whitepaper, the
Token Issuance document and the Governance Playbook. They are written into
CVIP-1 so that a later CVIP cannot weaken them without first changing CVIP-1
in public.

## Backward compatibility

This is the first CVIP. It changes no existing rule. Standards already
described in the CIVICO design documents remain in force until a CVIP replaces
them.

## Security and privacy

A CVIP is a public document. Authors MUST NOT include personal data, keys or
details of an unfixed vulnerability in a CVIP. Vulnerabilities go through the
security advisory process of the Federated Council first, and a CVIP follows
after a fix is available.

## Conformance tests

Not applicable. CVIP-1 defines a process, not a protocol rule.

## Copyright

Released under CC0 1.0.
