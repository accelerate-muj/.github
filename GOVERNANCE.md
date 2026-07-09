# Governance

This is a plain-English summary of how Accelerate is run. The authoritative source is [`CONSTITUTION.md`](CONSTITUTION.md); where this summary and the Constitution disagree, the Constitution wins.

## Membership tiers (Article IV)

Four tiers in ascending order of responsibility:

| Tier | GitHub team | Role in the club | Voting rights |
|---|---|---|---|
| **Executive Board** | [`executive-board`](https://github.com/orgs/accelerate-muj/teams/executive-board) | Apex governance — 8 offices | Yes |
| **Core Committee** | [`core-committee`](https://github.com/orgs/accelerate-muj/teams/core-committee) | Operational leaders per vertical | Yes |
| **Junior Working Team (JWT)** | [`junior-working-team`](https://github.com/orgs/accelerate-muj/teams/junior-working-team) | Day-to-day work, mentored by Core / Board | No |
| **General Members** | [`general-members`](https://github.com/orgs/accelerate-muj/teams/general-members) | Enrolled students, participate in events and projects | No |

## Executive Board — the eight offices (Article V.1)

- **President** — chief executive; presides over Board meetings; casting vote; emergency powers
- **Vice President** — assists and stands in for the President; inter-club collaborations and guest liaison
- **General Secretary** — principal administrative officer; minutes, correspondence, membership register
- **Deputy Secretary** — attendance, event logistics, routine member communications
- **Treasurer** — accounts, budgets, disbursements, audit-ready ledgers
- **Deputy Treasurer** — verifies expense claims, petty cash, Annual Transparency Report data
- **Project Director** — portfolio of Club projects, resource allocation, project proposal evaluation
- **Technical Director** — senior technical authority; coding standards; licence selection; accessibility

## Current officers

As of 2026-07-10:

| Office | Holder |
|---|---|
| President | [@shashwat-deep](https://github.com/shashwat-deep) |
| Vice President | _vacant_ |
| General Secretary | [@06pratyush](https://github.com/06pratyush) _(invitation pending)_ |
| Deputy Secretary | _vacant_ |
| Treasurer | _vacant_ |
| Deputy Treasurer | _vacant_ |
| Project Director | [@TheQMLGuy](https://github.com/TheQMLGuy) |
| Technical Director | _vacant_ |
| Founder 1 | Vidha Singh Chauhan ([@Vidhaaaaaa](https://github.com/Vidhaaaaaa)) |
| Founder 2 | Bhoomi Tiwari |
| Founder 3 | Aadrika |

Founders are a separate ratification-signatory designation under Article XX, not a ninth Executive Board office — the three signature slots above ("Founder 1/2/3") appear in the Constitution's ratification page distinct from the officer signatures. Founder 2 and 3 are listed by name only for now — add their GitHub handles here once known.

Both current officers also hold the organization's Owner role — see [`SETUP_LOG.md`](SETUP_LOG.md) for why Owner is permanently capped at exactly these two offices rather than all eight.

## The Faculty Coordinator (Article VI.1)

A serving member of teaching faculty appointed by the Directorate of Student Welfare. Holds institutional-veto power (jointly with the President and Vice President) and emergency-suspension power. Serves as an ex-officio non-voting participant in Board meetings.

## Decision-making (Article IX)

- **Ordinary decisions**: simple majority of voting members present
- **Amendments to the Constitution**: two-thirds supermajority of total voting membership (Section 19.1)
- **Impeachment**: two-thirds majority (Section 7.3)
- **Casting vote**: President (or presiding officer) on ties
- **Quorum for Executive Board alone**: 50 % + 1
- **Quorum for joint Board + Core meetings**: two-thirds of combined voting members
- **General Body Meetings**: consultative only, no quorum

## Merge & code-review policy (Article XIV.3(e))

- **Preservation of authorship**: commit history, contributor graph, and documented credits shall not be rewritten or erased to the prejudice of any contributor
- PRs must go through review; direct pushes to `main` are blocked
- Merge strategies enabled per-repo: **squash** (single-author PRs) and **merge commit** (co-authored PRs); rebase-merge is off
- Merged branches auto-delete; PR history preserves every commit

## Annual transitions (Article VIII)

Every year:
1. Outgoing Board convenes formal transition meeting with the incoming Board and Faculty Coordinator
2. Each office prepares a written transition document
3. All digital credentials rotated; old personal devices de-provisioned
4. Signed inventory of transferred access retained by the General Secretary
5. Handover certified by joint declaration signed by outgoing and incoming Presidents

## Where to find things

- **Constitution** (full text): [`CONSTITUTION.md`](CONSTITUTION.md) · [`governance/CONSTITUTION_v1.pdf`](governance/CONSTITUTION_v1.pdf)
- **Code of Conduct**: [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)
- **How to contribute**: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- **Security disclosures**: [`SECURITY.md`](SECURITY.md)
- **Setup + audit log**: [`SETUP_LOG.md`](SETUP_LOG.md)
- **Annual Transparency Reports** (Article XVIII): [`transparency/`](transparency/)
- **Private records** (minutes, disciplinary files, internal audit): the private [`records`](https://github.com/accelerate-muj/records) repo (Executive Board access only)
