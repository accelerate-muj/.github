# Contributing to Accelerate

Thanks for the interest. This guide covers **how to contribute** to any Accelerate repository — the mechanics, the standards, the review process, and the accessibility and licensing rules the club is committed to.

## Who can contribute

Anyone. You do not need to be a member of the Club to contribute to a public repo. Club members get additional privileges (repo write access, project ownership, mentorship), described in [`GOVERNANCE.md`](GOVERNANCE.md).

## Ways to contribute

- **Report a bug** — [open an issue](https://github.com/accelerate-muj/.github/issues/new/choose) with the "Bug report" template
- **Request a feature** — [open an issue](https://github.com/accelerate-muj/.github/issues/new/choose) with the "Feature request" template
- **Propose a new project for Club backing** — [open an issue](https://github.com/accelerate-muj/.github/issues/new/choose) with the "Project proposal" template. It captures the seven fields required by Article XIII.2 of the Constitution.
- **Submit code** — open a pull request. Read the sections below first.
- **Improve documentation** — docs PRs are welcomed and reviewed with the same care as code

## Before you start coding

1. **Check for an existing issue.** Someone may already be working on it. Comment there to coordinate.
2. **Open an issue first for non-trivial work.** For anything beyond a typo or a small bug fix, discuss the change in an issue before opening a PR. This prevents wasted effort.
3. **Fork the repo, or ask for a feature branch.** External contributors: fork. Members: ask a repo maintainer to give you a branch.

## Pull request workflow

1. Create a topic branch off `main`: `git checkout -b fix/broken-link` or `feat/add-navbar`
2. Make focused commits — one logical change per commit where possible
3. Push and open a PR against `main`
4. Fill out the PR template — describe what changed and why
5. Address review comments; keep the PR up to date with `main`
6. A maintainer merges the PR once it passes review and status checks

**Merge strategy** — chosen per PR:
- **Squash merge** for solo-authored PRs (clean `main` history)
- **Merge commit** for co-authored PRs, to preserve every author on the contributor graph (required by Article XIV.3(e) of the Constitution)
- **Rebase merge is disabled** — it rewrites commit SHAs and violates the same clause

Your branch is auto-deleted on merge. The closed PR preserves every commit permanently.

## Commit hygiene

- Present-tense, imperative first line, 50 chars or less: *"Fix broken link in footer"* not *"Fixed" / "Fixes" / "Fixing"*
- If the commit needs more explanation, add a blank line then a body wrapped at 72 chars
- Reference issues with `Fixes #123` or `Refs #123` in the body
- **Do not force-push to `main`** — it's blocked, but also don't rewrite history on branches with open PRs unless you told your reviewers first

## Sign-off (DCO — encouraged, not enforced yet)

We follow the [Developer Certificate of Origin](https://developercertificate.org/). Adding `Signed-off-by:` to your commit is a lightweight way to certify that:

1. You have the right to submit this contribution
2. The contribution is your original work, or is legitimately based on prior work under a compatible licence
3. You understand the contribution will be redistributed under this project's licence

Add it automatically with:

```bash
git commit -s -m "Fix broken link"
```

This appends a line like `Signed-off-by: Your Name <you@example.com>` using your `user.name` and `user.email` git config.

**We do not require sign-off yet** — it's currently encouraged in this file and modelled by maintainers. When we grow past ~20 active contributors we plan to enforce it via a bot check. Article XIV.2(c) of the Constitution explicitly forbids contributor licence assignments that would strip authorship — DCO is compatible; CLAs (as typically written) are not.

## Code style and review

- Follow the style of the file you're editing. If the repo has a linter/formatter (`.editorconfig`, `.prettierrc`, `pyproject.toml`, `.eslintrc`), use it.
- Prefer readable names over clever ones.
- Keep functions small; keep the PR scoped.
- Update tests when you change behaviour; add tests when you add behaviour.
- Update documentation in the same PR.

## Accessibility — WCAG 2.1 checklist (Article III.2)

The Constitution treats accessibility as a first-class criterion in code review, not an optional add-on. For any user-facing work — websites, docs, presentations, workshop materials — verify:

- [ ] **Colour contrast** meets WCAG AA (4.5:1 for normal text, 3:1 for large text). Check with a tool such as [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).
- [ ] **Every image** has meaningful `alt` text. Decorative images use `alt=""`.
- [ ] **Every link's** text describes the destination. No "click here" or "read more" without context.
- [ ] **Every video** has captions; every audio has a transcript.
- [ ] **Keyboard navigation** reaches every interactive element, in a sensible order, with a visible focus ring.
- [ ] **Documentation is screen-reader friendly** — proper heading hierarchy (single `h1`, no skipped levels), semantic HTML, lang attribute set.
- [ ] **Forms** have visible labels associated with inputs, and error messages that name the field and the problem.

If your PR touches accessibility, mention how you tested (browser tools, screen-reader, keyboard-only).

## Licensing

- All Club-backed projects are licensed under an OSI-approved or FSF-recognised licence — MIT, BSD, Apache 2.0, GPL family, LGPL, AGPL, CC family (for docs/content), or CERN OHL (for hardware).
- The specific licence for each repo is chosen by the Technical Director per Article XIV.1 of the Constitution and shipped in a `LICENSE` file at the repo root.
- Your contribution is understood to be made under that licence.
- **We do not use CLAs that transfer or strip authorship rights** (Article XIV.2(c)).

## Getting help

- [`SUPPORT.md`](SUPPORT.md) — where to ask questions
- [Discussions](https://github.com/accelerate-muj/.github/discussions) — open Q&A
- The Club Discord — coming soon

## Reporting Code of Conduct issues

See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md). Serious reports (ragging, harassment) are escalated to the University's designated authorities per Article XVII of the Constitution.

## Reporting security vulnerabilities

**Do not open a public issue.** See [`SECURITY.md`](SECURITY.md) for the private disclosure process.
