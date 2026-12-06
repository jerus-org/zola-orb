# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**zola-orb** is the CircleCI orb `jerus-org/zola`: it builds and link-checks a
Zola static site in the `jerusdp/ci-zola` container, which the sibling
`zola-container` repository builds. It has no Rust crate of its own.

## Architecture

```
src/
├── @orb.yml            # orb header
├── jobs/build.yml      # build the site, with optional link checking
├── commands/add_submodule.yml
├── executors/zola.yml  # runs `jerusdp/ci-zola:<zola_version>`
├── scripts/            # build.sh, check.sh: the shell the jobs call
└── examples/example.yml
```

- `src/` is packed into the orb by `orb-tools/pack`; keep scripts in
  `src/scripts/` and include them from the jobs rather than inlining them.
- `.circleci/config.yml` is the orb-tools setup pipeline (`setup: true`): it
  lints, packs, reviews and shellchecks, then `orb-tools/continue` runs
  `.circleci/test-deploy.yml`.
- `.yamllint` sets the YAML lint rules (maximum line length 200).
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- Generated, never edit by hand: `PRLOG.md` (pcu).

## Development commands

There is no local build. `circleci orb pack src` and `yamllint .` reproduce the
pack and lint steps if the tools are installed; `shellcheck src/scripts/*.sh`
reproduces the shell check. CI runs them as `orb-tools/lint`, `orb-tools/pack`,
`orb-tools/review` and `shellcheck/check`.

## Repository-specific rules

- No Rust code: the Rust red/green and MSRV rules do not apply.
- A change to a job, command or executor reaches every site pipeline that uses
  the orb once released. Keep parameter names and defaults compatible, and say
  so in the PR when they are not.
- The executor image tag is the zola version a caller passes; it must name a
  `jerusdp/ci-zola` tag that exists.
- Releases are `v<VERSION>` tags from the manually triggered `release.yml`; the
  orb is published from `test-deploy.yml` on those tags and an MCP server
  binary is attached to the release. Never hand-edit versions.
- Publishing uses the `orb-publishing`, `release` and `bot-check` CircleCI
  contexts. Never print or log their credentials.
- Run `/code-review` once per PR, on the final diff, before the commit. Report
  the findings and stop. Docs-only PRs skip it.
- File a follow-up as an issue as soon as it is found, labelled `investigate`,
  with the evidence, why it was deferred, the options and a recommendation.
- Conventional Commits, subject under 50 characters, `git commit -s`, GPG-signed.
  Commits made with Claude Code carry the `Generated-by` and `Claude-Session`
  trailers described in the shared rules. Never write the literal CI-skip token
  in a commit or PR message.
- Mirror the headings of `.github/PULL_REQUEST_TEMPLATE/PULL_REQUEST.md` in a
  pull request.

## CI/CD

CircleCI. Pull requests run the setup pipeline in `config.yml`, which includes
commit-signature verification (it reads `pcu.toml` from `main`), and then
`test-deploy.yml`'s `command-test`. `release.yml` (manual) calculates versions,
waits for approval, then `toolkit/release_prlog` on `jerus-org/circleci-toolkit`
tags the workspace; `update_prlog.yml` refreshes `PRLOG.md` after a merge to
`main`. The toolkit version is pinned in `config.yml`, `release.yml` and
`update_prlog.yml` and bumped by Renovate.
