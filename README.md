# CIVICO Improvement Proposals (CVIPs)

CVIPs are the standards for the CIVICO protocol. They describe how Points are
minted and used, how nodes join, and how outside systems connect through the
standard hooks.

Anyone may write a CVIP. The Federated Council reviews it, publishes it with
its reasons and adds its tests to the conformance suite. Each node decides
whether to adopt it. Nobody can force a node to adopt a CVIP.

Start with [CVIP-1](CVIPS/cvip-1-purpose-and-process.md), which defines the process itself.

## Index

| Number | Title | Type | Status |
|---|---|---|---|
| [1](CVIPS/cvip-1-purpose-and-process.md) | CVIP Purpose and Process | Process | Draft |
| 2 | Points token standard | Points | Idea |
| 3 | Two-key issuance and claim key | Core | Idea |
| 4 | Contribution event schema (hook ①) | Interface | Idea |
| 5 | Identity adapter and masked reference (hook ②) | Interface | Idea |
| 6 | Offer and slot standard (hook ④) | Interface | Idea |
| 7 | Act catalogue manifest format | Act | Idea |
| 8 | Private node with shared control and public proof | Node | Idea |
| [draft](CVIPS/cvip-draft-effort-method.md) | Relative effort factor method | Points | Draft, no number yet |
| [draft](CVIPS/cvip-draft-donation-honour.md) | Donation requests and donor honour | Core | Draft, no number yet |

## Writing a CVIP

1. Copy [`cvip-template.md`](cvip-template.md) to `CVIPS/cvip-draft-<short-title>.md`.
2. Fill in every section.
3. Open a pull request. An editor assigns a number and renames the file to `CVIPS/cvip-<number>-<short-title>.md`.

## Folder layout

```
cvips/
├── README.md            this file
├── cvip-template.md     template for new proposals
├── CVIPS/               one file per proposal
│   └── cvip-1-purpose-and-process.md
└── assets/              diagrams and files, one folder per CVIP
    └── cvip-1/
```

## Source documents

CVIPs implement the CIVICO design documents:

- CIVICO Whitepaper v0.7
- Philosophy and Manifesto v2.0
- Token Issuance and Dharmic Order Book v2.0
- Technical Architecture and Roadmap v2.0
- Governance Playbook v2.0
- Node Admission and Network Governance v2.0

If a CVIP conflicts with these documents, the documents win until a CVIP
explicitly changes them.
