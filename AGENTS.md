# AGENTS.md

## 1. What this repository is

Small category-based DNS blocklists in hosts format (`0.0.0.0 <domain>`), one file per category (`youtube.txt`, `social.txt`, `games.txt`), published to be consumed as filter lists by DNS blockers. No build, no code: content changes are edits to the list files or this documentation.

## 2. Repository conventions

At the start of every session, read `docs/core.md` in the organization's conventions repository before proposing or making changes; the core is authoritative. The safety net below is a generic fallback for a transient fetch failure only, and never overrides the core.

Safety net (subset of the core):
- Requirements live in issues; new requirements follow the standard shape (user flow / behaviour checklist / implementation notes / dependencies). Keep PRs small and single-purpose.
- All changes go via feature branch plus squash-merged PR; direct pushes to `main` are bootstrap/repair only. Squash heading = PR title; squash body = bullets of the actual changes. Delete the head branch immediately after merge. Rebase stale PRs rather than merging `main` into them; no force-pushing shared branches.
- Content stays public-safe: no personal or identifying details anywhere; generic placeholders in examples. The blocklist domains themselves are the repo's content and fine to name.
- This repository has no build artifacts and nothing to dispatch.

## 3. Repo-specific facts

- Not tracked on the org project board; board conventions do not apply until it joins.
- No test suite and no automated review gate; PR review is by the operator, whose sign-off is the merge backstop.
- File format: hosts format, one domain per line; entries block the domain and its subdomains in the common blockers. One line per registrable domain.

## 4. Current state

Bootstrap revision: `youtube.txt`, `social.txt`, `games.txt`, README, and this file. Verify changes by reading the raw list URLs and checking the consuming blocker's blocked-domain count.
