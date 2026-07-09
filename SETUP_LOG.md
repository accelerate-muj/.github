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

**Participants**: TheQMLGuy (Project Director/Owner), via Claude Code with `gh` CLI, decisions made interactively and confirmed one-by-one rather than pre-decided in batch.

### Baseline observation

Before this session, verified against live GitHub state (not assumed from the 2026-07-06 log) that several items the prior session recorded as decided were never actually applied:

- Branch protection on `main`: **not present** on any repo (all returned 404 "Branch not protected").
- Team → repo permissions: **all four teams had zero repositories assigned** — the "executive-board = admin, core-committee = admin, jwt = write, general-members = triage" matrix from decision #16/final bullet of 2026-07-06 was intent, not fact.
- The three API-unwritable settings (2FA, member repo deletion, member repo visibility-change) were still at their original permissive defaults — the manual UI steps from the prior session were never carried out.

Also newly confirmed: base permission `read` (2026-07-06 decision #6) applies to **all** repositories including private ones (checked against current GitHub docs) — meaning the private `records` repo would leak read access to any future non-Executive-Board member under that setting, contradicting records' own "Executive Board access only" description and the Article V §5.4 confidentiality clause.

### Decisions ratified (with rationale)

| # | Decision | Rationale |
|---|---|---|
| 25 | Owner role permanently tied to **President + Project Director** offices — office mapping confirmed at decision #47 as **President = `shashwat-deep`**, **Project Director = `TheQMLGuy`** | User: "the owners (president and project director are the ones with every permission)". Caps Owner at 2 regardless of Executive Board size (8 offices), so no single office-bearer outside these two can delete the org, remove a person, or bypass any other setting in this log. |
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

### Decisions ratified, continued (same session, after further discussion)

| # | Decision | Rationale |
|---|---|---|
| 38 | Merge strategy explicitly reconfirmed: squash + merge commit both allowed, rebase off | No change from live config, but now an explicit confirmed choice rather than merely untouched. |
| 39 | Topics added: `.github` → `open-source`, `student-organization`, `manipal-university-jaipur`, `community-health-files`; `website` → `open-source`, `astro`, `github-pages`, `landing-page`; `resources` → `open-source`, `learning-resources`, `education`; `records` → none (private, no discoverability need) | Discoverability. Applied and verified via `PUT /repos/{owner}/{repo}/topics`. |
| 40 | Org profile README "Reach us" section: replaced personal emails (`theqmlguy@gmail.com`, `deepshashwat@gmail.com`) with the official `accelerate.muj@gmail.com` | Article XV §15.1(b): formal correspondence through the Club's official address, not personal inboxes. The org's structured profile *email field* already correctly used the official address — only the README's free text didn't match it. |
| 41 | Org URL/blog field: left empty (no change) | User chose to wait until `website` is actually deployed to GitHub Pages rather than point the org's URL at Instagram as an interim measure. **Open item**: `website` repo's own description claims "deployed to GitHub Pages" but Pages is not actually enabled (confirmed 404 on the Pages API, `has_pages: false`) — this is a deployment task, not a settings decision, flagged here so it isn't lost. |
| 42 | Third-party OAuth app access: restrict to Owner-approved apps only | A member-authorized OAuth app could otherwise read org data (including private `records`) without an Owner ever reviewing it. **Not yet applied** — no REST endpoint found to read or write this policy; added to manual steps below. |
| 43 | Fine-grained PAT access to organization resources: require Owner approval | Same reasoning as #42 — least-privilege, explicit-grant philosophy applied consistently. **Not yet applied** — same API gap; added to manual steps below. |
| 44 | Team privacy: kept `closed` for all 4 teams (no change) — but clarified this is **not** the same as public/internet visibility | GitHub's team privacy has exactly two states: `secret` (visible only to team members + Owners) and `closed` (visible to all *organization members*, never to the public). There is no GitHub setting that makes a team roster visible outside the org. Genuine public visibility of leadership is handled instead by decision #47 below (a published table, not a permission). |
| 45 | Core Committee per-vertical sub-teams: deferred | Only 1 person is on Core Committee currently; sub-teams would start empty. Revisit once there are enough people and defined verticals — an Owner can create them at that point (team creation is Owners-only per decision #30). |
| 46 | **Correction to decision #28**: both Owners removed from Core Committee, Junior Working Team, and General Members teams; now listed only on Executive Board | User caught that both Owners appeared as members of every tier, including General Members — conflating the "can administer this team" capability with actual tier membership. Verified empirically: after removing both Owners from the 3 lower teams, `gh api` calls to read team settings and repo grants for `general-members` still succeeded under the same Owner-authenticated session — confirming org Owners retain full management access to every team regardless of their own membership in it. Decision #28's underlying policy (Executive Board members added as team maintainers on the 3 lower teams so they can add recruits) still stands, but now understood to apply only to **non-Owner** Executive Board members (the other 6 offices, once filled) — Owners never need it, since Owner status already grants that access. |
| 47 | Officer mapping confirmed: **President = `shashwat-deep`**, **Project Director = `TheQMLGuy`** | Resolves the open item from decision #25. Published as a "Current officers" table in `GOVERNANCE.md` (the other 6 offices marked vacant), which is how public leadership visibility is actually achieved (see #44) — GitHub team privacy was never going to be the right lever for that. |

### Manual (web-UI) steps still required — reconfirmed, still outstanding a day later

The same three settings identified in the 2026-07-06 log are still unapplied, plus two new ones found this session. This session confirmed via GitHub's REST API reference docs (not just empirical retry) that `two_factor_requirement_enabled`, `members_can_delete_repositories`, and `members_can_change_repo_visibility` are documented as **read-only fields on the org GET response and are not listed as parameters on the Update-an-organization PATCH endpoint at all** — this isn't a plan restriction or a deprecation in progress, these three have never been API-settable. The OAuth app and PAT policies (#42, #43) hit a similar wall — no readable/writable endpoint was found for either.

| Setting | UI URL | Target value |
|---|---|---|
| Require two-factor authentication | `https://github.com/organizations/accelerate-muj/settings/security` | ✅ enabled |
| Allow members to delete or transfer repositories | `https://github.com/organizations/accelerate-muj/settings/member_privileges` | ❌ disabled |
| Allow members to change repository visibilities | `https://github.com/organizations/accelerate-muj/settings/member_privileges` | ❌ disabled |
| Enable "Validity checks" under Secret scanning | Settings → Code security, on each of `.github`, `website`, `resources` individually | ✅ enabled (API silently no-ops on this field too — same pattern) |
| Restrict OAuth App access to Owner-approved apps | `https://github.com/organizations/accelerate-muj/settings/oauth_application_policy` | ✅ restricted |
| Require Owner approval for fine-grained PATs on org resources | `https://github.com/organizations/accelerate-muj/settings/personal-access-tokens` | ✅ required |

### Result

All decisions in both tables above except #41 (deliberately left as no-change) were applied and verified live via `gh api` immediately after being decided, with a couple of hiccups along the way: two API calls initially failed silently from using `-f` instead of `-F` for boolean fields, and decision #28's original application (before its correction at #46) briefly left both Owners listed as members of every tier before being caught and fixed. The six manual UI steps above remain the only gap between decided-state and live-state as of session end.

This file itself was updated via PR rather than a direct push to `main`, because decision #34 (branch protection, enforced for admins) now blocks direct pushes to `main` on this repo — including for Owners. A second Executive Board member's approval is needed to merge this entry.

### Reviewed and confirmed not applicable

Checked so nothing is silently skipped — none of these needed a decision:

| Area | Finding |
|---|---|
| Verified & approved domains | Org doesn't own a custom domain yet (`is_verified: false`); revisit once `website` has a real domain. |
| GitHub Copilot (org-level) | 0 seats, unconfigured, `plan_type: business` shown but nothing purchased — paid per-seat feature, not relevant to a volunteer club's free-tier org. |
| SSH certificate authorities | Enterprise Cloud-only feature; not available on this Free-plan org. |
| SAML single sign-on | Enterprise Cloud-only feature; not available on this Free-plan org. |
| Self-hosted Actions runners | None configured (`total_count: 0`) — nothing to secure/restrict yet. |
| Custom repository properties | None defined — newer GitHub feature, no current use case for a 4-repo org. |
| Org webhooks | Could not fully audit — the authenticated token lacks the `admin:org_hook` scope, and granting it requires an interactive `gh auth refresh`. No evidence of any webhook-dependent integration in use; revisit if one is ever added. |
| GitHub Packages | No org-level policy beyond what's already covered by repo/team permissions; nothing to configure until a package is actually published. |
| Audit log retention | Free-plan orgs have limited audit log retention/export — **do not rely on GitHub's own audit log** to satisfy Article II §2.3(b)'s 5-year minutes-retention requirement. That requirement is actually met by this file plus the private `records` repo's git history, both of which persist independent of GitHub's audit log window. |

---

## 2026-07-10 — Re-audit, Founders team, and unblocking active setup

**Participants**: TheQMLGuy (Project Director/Owner), via Claude Code with `gh` CLI. Two corrections to the 2026-07-07 entry above, both now fixed in place there rather than left standing: (1) it mislabeled its own session date — it used the org's creation date plus one day rather than checking the actual current date, so it undercounted how much time had actually passed; (2) its opening line called `TheQMLGuy` "President," and decision #25's parenthetical listed `TheQMLGuy` immediately after "President + Project Director" in a way that implied the same — both wrong. Confirmed at decision #47, and per the user directly: **President = `shashwat-deep`**, **Project Director = `TheQMLGuy`**. The President "has the supreme authority" per the user's own words; Project Director is specifically "everything regarding projects."

### Baseline observation — re-verified live, not assumed from the prior entry

- The 4 manual UI steps logged as outstanding on 2026-07-07 are now **3/4 done**: 2FA is required org-wide, member repo deletion is disabled, member repo visibility-change is disabled. **Still outstanding**: secret-scanning validity checks remain disabled on `.github`/`website`/`resources`.
- The org gained a **third member**, `Sahil-Jayasingh` (role: `member`, not Owner), added to Core Committee — the club's first real recruitment. Verified the access model designed on 2026-07-07 worked correctly with zero manual intervention: they automatically received Write on the 3 public repos and no access to `records`, purely from the team-repo grant already in place.
- A **new GitHub team, "Founders,"** was created outside this session (not the GOVERNANCE.md table row added on 2026-07-07) — `closed` privacy, one member (`shashwat-deep`), zero repos assigned.
- [PR #1](https://github.com/accelerate-muj/.github/pull/1) had **not been approved** — `shashwat-deep` left a `COMMENTED` review (not `APPROVED`) with inline feedback on `GOVERNANCE.md` requesting additional names be added, including a General Secretary appointment. This, in practice, was the actual friction behind decision #48 below: with only 2 people capable of reviewing and neither able to approve their own PR, the 1-approval gate was blocking all forward progress, not just this one PR.

### Decisions ratified

| # | Decision | Rationale |
|---|---|---|
| 48 | `enforce_admins` disabled on branch protection for `.github`, `website`, `resources` (applied and verified) | User: "remove the require approval to make a commit because we are still setting up things on our own (and then when everything is done turn that on)." Owners (both of whom are repo admins) can now push/merge directly without a second approval. Everything else in the rule stays intact — PR still required, 1 approval still required, force-push and branch-deletion still blocked — for anyone **without** admin permission, meaning Sahil-Jayasingh and future non-owner contributors remain fully covered by Article XIV's review/history-preservation requirements. **This is explicitly temporary** — re-enable `enforce_admins` (`PATCH .../branches/main/protection/enforce_admins` with `enabled: true`, or the equivalent Settings UI toggle) once initial setup is done. |
| 49 | `06pratyush` (real name Pratyush) invited to the org and to the Executive Board team, role `member` | Fulfills `shashwat-deep`'s PR feedback requesting them as General Secretary. Added via team-scoped invite (`PUT .../teams/executive-board/memberships/06pratyush`), which sends a combined org + team invitation — **state is `pending`** until accepted. Correctly given org role `member`, not `admin` — does not affect the Owner cap of exactly 2 (decision #25/47). |
| 50 | Founders team: **no repo access granted** (0 repos, matches its current already-correct state) | User confirmed: Founders is a historical/symbolic Article XX ratification designation, not an operational role — anyone who is *also* a current officer already has access through that office. No API action needed; this formalizes the existing state as a deliberate choice. |
| 51 | TheQMLGuy **not** added to the Founders team | User's explicit call — Founders stays as currently set (`shashwat-deep` only) rather than being expanded by assumption. |
| 52 | GOVERNANCE.md updated: General Secretary row filled in (`@06pratyush`, marked invitation-pending); Founder 1/2/3 rows **left open** | `shashwat-deep`'s PR comment supplied "Founder 1: Vidhaaaaaa" — this reads as a probable typo (repeated trailing letters) rather than a real name, so it was **not** committed to the governance record as-is. Waiting on confirmation of the actual name (and ideally a GitHub handle, to match the linked-@mention style used for every other entry in this table) before adding it. |
| 53 | Founder 1/2/3 confirmed by the user directly (not via the PR thread): **Vidha Singh Chauhan**, **Bhoomi Tiwari**, **Aadrika** | Added to `GOVERNANCE.md` as three separate rows (Founder 1/2/3) matching the Constitution's own ratification-page framing, rather than one combined "Founders" cell. **Correction, see #54**: this entry originally claimed "Vidhaaaaaa" from decision #52 was confirmed as a typo — that was wrong; see #54. |
| 54 | **Correction to #52/#53**: `Vidhaaaaaa` was never a typo — it is Founder 1's actual GitHub username, verified against `GET /users/Vidhaaaaaa` (returns real name "Vidha Singh Chauhan," matching exactly what the user separately confirmed). The user pointed this out directly. `GOVERNANCE.md`'s Founder 1 row updated to link `[@Vidhaaaaaa](https://github.com/Vidhaaaaaa)` alongside the full name, matching the linked-handle style used for every other officer. Founder 2/3 remain name-only — no handles supplied yet. | Decision #52's caution ("reads as a probable typo") was reasonable given the information available at the time (repeated trailing letters, no other context), but should have been checked against the GitHub Users API immediately rather than deferred to the user — the same verify-don't-assume standard applied everywhere else in this log. Pushed directly to `main` (no PR) since #48 already made that possible for exactly this kind of small, uncontroversial fix during active setup. |

### Result

All decisions #48–54 applied and verified live, or (for #53/54) committed to `GOVERNANCE.md` as documentation. PR #1 merged with complete content; the #52/#53 username mistake was caught and corrected afterward with a direct push to `main`, consistent with this session's "verify against the live/authoritative source, don't assume" standard.

### Full-organization re-audit — user asked directly: "is there anything we have not decided?"

Re-pulled every org setting, all 4 repos' full config, all 5 teams' members and repo grants, and org membership, comparing against this log line-by-line rather than trusting the log's own claims. Found two real gaps and three previously-unknown open issues:

| # | Finding | Resolution |
|---|---|---|
| 55 | **Decision #36 (SHA-pinning) was logged as "enabled" but never actually applied** — the API call was never made after the user agreed to it; `sha_pinning_required` was still `false`. Root cause: `PUT /orgs/{org}/actions/permissions` requires re-sending the *entire* permissions object each time, and the field was simply omitted from the payload. | Applied properly this time (`sha_pinning_required: true`, verified via GET). This is exactly the "documented ≠ applied" failure mode this log exists to catch — it should have been caught sooner by this same log's own standards. |
| 56 | Three **open issues** existed on `.github` that weren't in this log at all: #2 "Revise Constitution by removing signature section," #3 "Update contact email for President in Code of Conduct," #4 "Update contact email for vulnerability reports" — all filed by the user on 2026-07-09, all still open. #3 and #4 turned out to be the *same* President/personal-email mistake as the profile README fix (decision #40), just in `CODE_OF_CONDUCT.md` and `SECURITY.md`, which hadn't been checked. #2's target section was confirmed to be entirely unfilled template blanks (no real names/dates) before removing it — nothing signed was erased. | All three fixed and closed via direct commits to `main` (`Fixes #2`/`#3`/`#4`): both files now point to `accelerate.muj@gmail.com` instead of `theqmlguy@gmail.com` (President)`; `CONSTITUTION.md`'s empty signature block replaced with a pointer to `GOVERNANCE.md`'s officer table and a note that the PDF/physical instrument is the authoritative signed record. |
| 57 | **Billing anomaly, not fixed**: `plan.filled_seats` reads `6`, but actual membership is 3 active + 1 pending invitation = 4. Not a setting we control or that maps to any decision in this log — flagged for awareness only. Free-plan orgs don't bill per seat in a way this would affect, but worth a support ticket if it looks wrong on an eventual plan upgrade. | No action taken. |

**Confirmed still-genuinely-outstanding** (nothing new found beyond what was already known): secret-scanning validity checks on the 3 public repos, and the OAuth-app / fine-grained-PAT policies — all three remain UI-only, no API path found despite repeated attempts across sessions.

**Everything else re-verified as matching this log exactly**: org settings (base permission, 2FA, creation rights, deletion/visibility restrictions), all 4 repos' security settings and branch protection state, all 5 teams' membership and repo grants (Founders correctly has none; Sahil-Jayasingh's Core Committee access is exactly what the matrix specifies; General Members and JWT correctly empty).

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
