# CIVICO Improvement Proposals (CVIPs)

CVIPs are the standards for the CIVICO protocol. Anyone may write one. The
Federated Council reviews it and publishes its reasons. Each node decides
whether to adopt it.

Start with [CVIP-1](CVIPS/cvip-1-purpose-and-process.md), which defines the
process.

## Index

| Number | Title | Type | Status |
|---|---|---|---|
| [1](CVIPS/cvip-1-purpose-and-process.md) | CVIP Purpose and Process | Process | Draft |
| [draft](CVIPS/cvip-draft-effort-method.md) | Relative effort factor method | Points | Draft, no number yet |
| [draft](CVIPS/cvip-draft-donation-honour.md) | Donation requests and donor honour | Core | Draft, no number yet |

## Writing a CVIP

1. Copy [`cvip-template.md`](cvip-template.md) to `CVIPS/cvip-draft-<short-title>.md`.
2. Fill in every section.
3. Open a pull request. An editor assigns a number and renames the file to
   `CVIPS/cvip-<number>-<short-title>.md`.

Diagrams and other files go in `assets/cvip-<number>/`.

## Source documents

CVIPs implement the CIVICO design documents. If a CVIP conflicts with them,
the documents win until a CVIP explicitly changes them.

- CIVICO Whitepaper v0.7
- Philosophy and Manifesto v2.0
- Token Issuance and Dharmic Order Book v2.0
- Technical Architecture and Roadmap v2.0
- Governance Playbook v2.0
- Node Admission and Network Governance v2.0
