# Org Setup Log

Chronological record of every decision, action, and result during initial setup of the `accelerate-muj` GitHub organization. This is the audit trail required by Article VIII.2(d) of the Constitution (records of digital-access transfer and administrative actions).

Format per entry:

- **Date/time** — UTC or IST as noted
- **Decision** — what was decided
- **Rationale** — why (with Article references where applicable)
- **Action** — the command / API call / UI step
- **Result** — success, partial, or blocked

---

## 2026-07-06 — Initial org setup session

**Participants**: TheQMLGuy (owner), automated via Claude Code with `gh` CLI.

### Baseline observation

- Org `accelerate-muj` created on 2026-07-06 (same day).
- Plan: Free. Filled seats: 2 (`TheQMLGuy`, `shashwat-deep`). Billing email: `deepshashwat@gmail.com`.
- Owners at start: `TheQMLGuy` only.
- All security defaults OFF: 2FA not required, no Dependabot, no secret scanning, no push protection.
- All permissive defaults ON: members could create repos, delete repos, change repo visibility, invite outside collaborators.

### Decisions ratified (with rationale)

| # | Decision | Rationale |
|---|---|---|
| 1 | Public org email → `theqmlguy@gmail.com`; billing email stays `deepshashwat@gmail.com` (unchanged) | GitHub allows one public email; billing is separate and private |
| 2 | Public URL → `https://instagram.com/accelerate.muj` | Only club-owned public presence at this stage |
| 3 | Location → `Manipal University Jaipur, India` | Constitution names the institution explicitly |
| 4 | Description → `Open source club at Manipal University Jaipur` | Concise, discoverable, states what + where |
| 5 | 2FA required for all members | Article XV.4(c) endorses MFA where feasible; club rotates leadership annually — safest to enforce early |
| 6 | Default repo permission → `read` | Members see all repos (aligns with Article II.1 open-work) but write is per-repo |
| 7 | Members cannot create repositories | Prevents repo sprawl; enforces Article XIII proposal process |
| 8 | Members cannot delete repositories | Deletion is irreversible; Article X.5(c) mandates perpetual public availability |
| 9 | Members cannot change repo visibility | Public repos stay public (Article X.5(c)) |
| 10 | Members CAN invite outside collaborators | Aligns with FOSS-community collaboration ethos (Article I) |
| 11 | Dependabot alerts + security updates → ON by default | Standard OSS hygiene, free on public repos |
| 12 | Secret scanning + push protection → ON by default | Prevents accidental leaks; free on public repos; teaches good habits |
| 13 | Pages → allowed for all members, public + private | Enables project sites (Article XII, XIII outputs) |
| 14 | Discussions → enabled on new repos | Article II.1 mandates open coordination visible to members |
| 15 | Actions policy → Restricted (local + verified creators only) | Reduces supply-chain risk; sufficient for club needs |
| 16 | Team structure → four teams matching constitutional tiers | Article IV mandates 4 tiers; teams mirror them for clean annual rotation |
| 17 | Merge strategy → squash + merge commit, rebase off | Article XIV.3(e) requires authorship preservation; rebase rewrites SHAs |
| 18 | Auto-delete head branches after merge | History preserved in PR record; branches are pointers, not history |
| 19 | Branch protection on `main` → PR required, 1 review, dismiss stale reviews, block force-push, block deletion | Article XIV.3(e) + Article II.1 open-work |
| 20 | Repo licences → GPL-3.0 for `.github` and `website`, CC-BY-SA-4.0 for `resources` | Article XIV.1 vests choice in Technical Director per project; provisional pending Board appointments |
| 21 | DCO → encouraged in `CONTRIBUTING.md`, enforcement deferred | Article XIV.2(c) rules out CLAs; DCO is compatible; enforce later when club is bigger |
| 22 | Meeting minutes / records → private `records` repo | Article II.2.3 requires 5-year retention; git history satisfies this |
| 23 | Promote `shashwat-deep` to Owner | Billing owner should have full admin control |
| 24 | Pinned repos: `.github`, `website`, `resources` | Highlights what the club produces on the org homepage |

### Actions performed via `gh` API

Order of operations:

1. **Token scope expansion**: user ran `gh auth refresh -s admin:org,write:org` interactively. Result: scopes now `admin:org, gist, repo, workflow`.
2. **Org profile PATCH** (`PATCH /orgs/accelerate-muj`): description, location, email, blog set. `members_can_create_repositories=false` applied (and cascaded to `_public_` and `_private_`). Dependabot alerts, security updates, dependency graph, secret scanning, push protection → all `true`.
3. **Actions permissions** (`PUT /orgs/accelerate-muj/actions/permissions`): `enabled_repositories=all`, `allowed_actions=selected`; then selected-actions PUT sets `github_owned_allowed=true`, `verified_allowed=true`.
4. **Promotion**: `PUT /orgs/accelerate-muj/memberships/shashwat-deep` with `role=admin`. shashwat-deep now Owner.
5. **Teams created** (`POST /orgs/accelerate-muj/teams`): `executive-board`, `core-committee`, `junior-working-team`, `general-members` — all `privacy=closed`.
6. **Team memberships**: TheQMLGuy and shashwat-deep added as `maintainer` of `executive-board`.
7. **`.github` repo created** (`POST /orgs/accelerate-muj/repos`): public, GPL-3.0, discussions on, squash + merge commit on, rebase off, auto-delete branches on.
8. **Community-health files added**: `profile/README.md`, `README.md`, `GOVERNANCE.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `SETUP_LOG.md` (this file), issue and PR templates, transparency template, `CONSTITUTION.md`, `governance/CONSTITUTION_v1.pdf`.

### Manual (web-UI) steps still required

The GitHub REST API silently ignores three org settings on the Free plan (returns HTTP 200 with `Deprecation: 2026-03-10` header but does not apply the change). These must be flipped by an org owner via the web UI:

| Setting | UI URL | Target value |
|---|---|---|
| Require two-factor authentication | https://github.com/organizations/accelerate-muj/settings/security | ✅ enabled |
| Allow members to delete or transfer repositories | https://github.com/organizations/accelerate-muj/settings/member_privileges | ❌ disabled |
| Allow members to change repository visibilities | https://github.com/organizations/accelerate-muj/settings/member_privileges | ❌ disabled |

Verified before enforcement: `GET /orgs/accelerate-muj/members?filter=2fa_disabled` returned an empty list, so enforcing 2FA will not remove any member.

### Additional actions (in progress or subsequent)

- `website` repo (Astro scaffold, GPL-3.0)
- `resources` repo (CC-BY-SA-4.0)
- `records` repo (private, Executive Board access only)
- Branch protection on `main` for each repo (PR required, 1 review, block force-push/deletion)
- Standard OSS label set applied to each repo
- Team permissions assigned per repo (executive-board = admin, core-committee = admin, jwt = write, general-members = triage)
- Pinned repos on org homepage: `.github`, `website`, `resources`

---

## Template for future entries

```markdown
## YYYY-MM-DD — Session title

**Participants**: names, roles.

### Decision
What was decided.

### Rationale
Why — with Article references from the Constitution.

### Action
Commands or steps taken.

### Result
Success / partial / blocked, and any follow-ups.
```
