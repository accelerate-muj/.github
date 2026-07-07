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

## 2026-07-07 — Settings audit and reconciliation session

**Participants**: TheQMLGuy (President/Owner), via Claude Code with `gh` CLI, decisions made interactively and confirmed one-by-one rather than pre-decided in batch.

### Baseline observation

Before this session, verified against live GitHub state (not assumed from the 2026-07-06 log) that several items the prior session recorded as decided were never actually applied:

- Branch protection on `main`: **not present** on any repo (all returned 404 "Branch not protected").
- Team → repo permissions: **all four teams had zero repositories assigned** — the "executive-board = admin, core-committee = admin, jwt = write, general-members = triage" matrix from decision #16/final bullet of 2026-07-06 was intent, not fact.
- The three API-unwritable settings (2FA, member repo deletion, member repo visibility-change) were still at their original permissive defaults — the manual UI steps from the prior session were never carried out.

Also newly confirmed: base permission `read` (2026-07-06 decision #6) applies to **all** repositories including private ones (checked against current GitHub docs) — meaning the private `records` repo would leak read access to any future non-Executive-Board member under that setting, contradicting records' own "Executive Board access only" description and the Article V §5.4 confidentiality clause.

### Decisions ratified (with rationale)

| # | Decision | Rationale |
|---|---|---|
| 25 | Owner role permanently tied to **President + Project Director** offices (currently `TheQMLGuy`, `shashwat-deep` — office mapping to be confirmed once officers are formally elected) | User: "the owners (president and project director are the ones with every permission)". Caps Owner at 2 regardless of Executive Board size (8 offices), so no single office-bearer outside these two can delete the org, remove a person, or bypass any other setting in this log. |
| 26 | Base permission changed `read` → **`none`** | The only way to keep `records` actually confidential rather than confidential-by-description, now that base permission is confirmed to apply to private repos too. All access now comes from explicit team grants (#27). |
| 27 | Team → repo access matrix set explicitly: Executive Board = **Admin** on all 4 repos (incl. `records`); Core Committee = **Write** on the 3 public repos; Junior Working Team = **Write** on the 3 public repos; General Members = **no explicit grant** | Executive Board gets full operational control without needing the Owner bit. Core Committee/JWT get Write per Article VIII §8.3's explicit "write access" language for successor-maintainers — **not** Admin, correcting the 2026-07-06 intent of Admin for Core Committee (user confirmed: Core Committee are "maintainers and coders," not repo-settings administrators). General Members get no grant — they are assigned contributors ("working on projects assigned to them... aren't the maintainers," per user), and contribute via fork+PR, which needs no grant on a public repo. This also corrects the 2026-07-06 intent of Triage for General Members. |
| 28 | Executive Board team membership must also be added as **team maintainer** (not just member) on Core Committee, Junior Working Team, and General Members teams | User: Executive Board are "the ones that have permission to add stuff" — i.e., add newly recruited/promoted people to lower-tier teams, matching Article IV's Executive-Board-driven recruitment process. GitHub has no "inherit maintainer status" mechanism between teams — **this must be a manual checklist step every time a new Executive Board member is added**, not a one-time setting. `shashwat-deep` added as maintainer to `core-committee`, `junior-working-team`, `general-members` this session (was maintainer of `executive-board` only). |
| 29 | Member privileges: **disable** repo deletion and repo-visibility-change by admins (org-wide) | Corrects 2026-07-06 decisions #8/#9, which were recorded as decided but never actually applied (still API-unwritable — see Manual steps). Reasoning unchanged: Article X §10.5(c) perpetual public availability. |
| 30 | Member privileges: restrict **team creation** to Owners only (`members_can_create_teams` → `false`) | Not covered in the 2026-07-06 log. Article IV defines an exact 4-tier structure; open team creation would let anyone create teams outside it. |
| 31 | `members_can_invite_outside_collaborators` **left at `true`, reaffirmed** | Matches 2026-07-06 decision #10 exactly (same conclusion, independently reached this session before the prior log was discovered) — kept as-is by explicit user choice even after the tradeoff (routes around the Article VI §6.2.3(a) collective-approval step) was pointed out. |
| 32 | Two-factor authentication: **require org-wide** (reaffirms 2026-07-06 decision #5) | Re-verified `GET /orgs/accelerate-muj/members?filter=2fa_disabled` returns empty — still safe to enforce, no one removed. Still blocked by the same API limitation as 2026-07-06; still pending manual action (see below). |
| 33 | Retroactively enabled secret scanning, push protection, secret-scanning validity checks (partial — see Result), Dependabot alerts, and Dependabot security updates on all 4 **existing** repos | 2026-07-06 decisions #11/#12 set the org-level "for new repositories" defaults, which do **not** apply retroactively to repos that already existed at the time. This was not previously noticed. `records` (private) cannot get secret scanning/push protection without GitHub Advanced Security (paid) — user confirmed this gap is acceptable given records' narrow, all-Executive-Board-Admin access list; Dependabot alerts/security-updates applied successfully there regardless since those don't require Advanced Security. |
| 34 | Branch protection applied to `main` on `.github`, `website`, `resources`: PR required, **1 approval**, **dismiss stale reviews on new commits**, **enforced for admins (no bypass)**, force-push blocked, deletion blocked | Matches 2026-07-06 decision #19's intent exactly, this time actually applied and verified live (previously 404 "not protected" on all three). `records` cannot get branch protection at all on the Free plan for private repos (confirmed via 403); accepted as-is by user given records' narrow access list. |
| 35 | Actions: kept allowed-actions restricted to GitHub-owned + verified-creator only (reaffirms 2026-07-06 decision #15); kept default `GITHUB_TOKEN` permissions read-only, cannot approve PRs (least privilege, not explicit in the 2026-07-06 log) | Same reasoning as before; workflow-token permissions were verified already correct and needed no change. |
| 36 | SHA-pinning for Actions (requiring exact commit-SHA references instead of movable tags like `@v4`): **enabled** | Not covered in the 2026-07-06 log — newer GitHub org setting. User opted to turn it on now rather than defer, after the SHA-vs-tag mechanism was explained. |
| 37 | Merge strategy (squash + merge commit allowed, rebase off): **left open, not yet re-confirmed by the user this session** — matches 2026-07-06 decision #17 exactly, so no actual setting change is implied either way | Flagged here so a future session doesn't re-litigate this from scratch — the current live configuration already matches what both sessions independently reasoned toward. |

### Manual (web-UI) steps still required — reconfirmed, still outstanding a day later

Same three settings identified in the 2026-07-06 log are still unapplied. This session confirmed via GitHub's REST API reference docs (not just empirical retry) that `two_factor_requirement_enabled`, `members_can_delete_repositories`, and `members_can_change_repo_visibility` are documented as **read-only fields on the org GET response and are not listed as parameters on the Update-an-organization PATCH endpoint at all** — this isn't a plan restriction or a deprecation in progress, these three have never been API-settable.

| Setting | UI URL | Target value |
|---|---|---|
| Require two-factor authentication | `https://github.com/organizations/accelerate-muj/settings/security` | ✅ enabled |
| Allow members to delete or transfer repositories | `https://github.com/organizations/accelerate-muj/settings/member_privileges` | ❌ disabled |
| Allow members to change repository visibilities | `https://github.com/organizations/accelerate-muj/settings/member_privileges` | ❌ disabled |
| Enable "Validity checks" under Secret scanning | Settings → Code security, on each of `.github`, `website`, `resources` individually | ✅ enabled (API silently no-ops on this field too — same pattern) |

### Result

All decisions in the table above except #37 (left open) were applied and verified live via `gh api` immediately after being decided, with one exception: two API calls (`-f` instead of `-F` for boolean fields) initially failed silently before being caught and corrected — see this session's full transcript for detail. The four manual UI steps above remain the only gap between decided-state and live-state as of session end.

This file itself was updated via PR rather than a direct push to `main`, because decision #34 (branch protection, enforced for admins) now blocks direct pushes to `main` on this repo — including for Owners. A second Executive Board member's approval is needed to merge this entry.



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
