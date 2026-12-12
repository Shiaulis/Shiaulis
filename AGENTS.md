# AGENTS.md

Shared rules for all telbin.dev repos (git, naming, decisions) live in [telbin-home](https://github.com/Shiaulis/telbin-home) (`AGENTS.md`, `docs/`). This file holds only what is specific to this repo and wins for work inside it.

The owner's GitHub profile repo. GitHub renders `README.md` at the top of [github.com/Shiaulis](https://github.com/Shiaulis), and that page is the whole product. There is nothing to build, test or deploy.

This file describes the setup; update it in the same commit that changes the setup.

## Fixed by GitHub

- **The name stays `Shiaulis`.** GitHub shows a profile README only from a public repo named exactly like the account, with `README.md` at the root. This is the one repo exempt from the `<product>-<component>` naming rule; never rename it, move the README or make the repo private.

## Editing rules

- **A push to `master` is live at once.** No CI, no deploy step, no preview: the public profile changes the moment the push lands. Show the owner the new text and get an OK before pushing a change to `README.md`.
- `README.md` is the profile text, not repo documentation. Everything in it shows on the profile, so keep it short and personal: no run, deploy or Related sections, no notes for developers or agents. Those belong in this file.
- Keep the facts in line with [telbin.dev](https://telbin.dev) (role, employers, years of experience). The website repo, [Website-telbin.dev](https://github.com/Shiaulis/Website-telbin.dev), is the source: when they differ, the website wins.
- GitHub strips scripts, styles and most HTML attributes from a profile README. Use plain Markdown.
- No third-party badges, stats cards, trackers or remote images without the owner's approval.

## Git workflow

- The default branch is `master`. It predates the `main` convention and isn't renamed ad hoc.

## Shared rules

Copied from [telbin-home](https://github.com/Shiaulis/telbin-home) `AGENTS.md`, where they are kept. Change them there and in every repo's copy together.

- **Linear history.** Push straight to `master`, no PRs: `git pull --rebase`, then push. If the push is rejected, pull --rebase again and push again. Never force-push `master`, and never merge `master` into a branch. PRs that still come in (Crowdin, Dependabot) are squash-merged.
- **Agents work as `telbin-bot`.** Author each commit as `telbin-bot <361091189+telbin-bot@users.noreply.github.com>` (`git -c user.name=telbin-bot -c user.email=361091189+telbin-bot@users.noreply.github.com commit ...`), never by changing the git config. Push and comment on GitHub with the `telbin-bot` login where the session has it.
- No new third-party dependencies, CDNs, remote fonts or trackers without the owner's approval.
- Keep changes scoped to the task. No drive-by refactoring.
- Never commit secrets or personal data (SSH keys, hostnames from secrets, API keys, Apple ID, private emails, phone numbers).
- Never mention the owner's Apple Developer account, membership or its status, in any file, commit, PR or comment.
- Never create or push tags.
