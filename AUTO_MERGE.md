# Auto-merge rules: DevTrack

An automated merge check reads this file from the base branch of a pull request and says whether the
PR could merge without a maintainer. It runs in shadow mode: it reports a verdict and merges nothing.
A maintainer merges every PR.

Every merge to main, documentation included, builds the web image and deploys it to production. The
release workflow also runs: a `feat`, `fix`, `perf` or `revert` commit publishes a new plugin version and CLI
binaries. Nobody approves the deploy after a merge, so these rules allow documentation only.

## What a passing verdict requires

- Every required check concluded `success` on the PR head. `neutral` and `skipped` do not count. The
  image and deploy jobs are always skipped on PRs, so they are not listed.
- At most 200 changed lines and 8 files.
- Every file is in `allow_paths` and none is in `deny_paths`. `.github/**`, `CLAUDE*.md`,
  `AGENTS*.md` and `.claude/**` are always denied.
- None of the `deny_kinds` applies, and the PR body has a `Refs #n` to an issue labelled `agent`.

The Markdown files in `commands/` are plugin slash commands that agents run, so they count as code.

```yaml
max_changed_lines: 200  # small enough to read in one sitting
max_changed_files: 8  # keeps a PR to one focused change
required_checks:
  - "Validate"  # version script test, typecheck, lint and web tests; no Go tests
  - "Validate Commit Messages"  # commit types decide whether a merge releases
allow_paths:
  - "docs/**"  # API, architecture and integration docs
  - "README.md"  # root readme
deny_paths:
  - "docs/DEPLOYMENT.md"  # production deploy and database steps that people follow
  - "web/**"  # production app, auth, schema, migrations and Dockerfile
  - "cli/**"  # released CLI; CI does not run its Go tests
  - "{bin,hooks,scripts}/**"  # plugin launcher, hooks and version script
  - "commands/**"  # slash commands: prompts that agents run
  - ".claude-plugin/**"  # published plugin manifest
  - "{package.json,.releaserc.json,.commitlintrc.yml,renovate.json}"  # release and dependency config
  - "CHANGELOG.md"  # release history
  - "**/.env*"  # secrets
  - "**/CLAUDE*.md"  # agent instructions, root or nested
  - "**/AGENTS*.md"  # agent instructions, root or nested
  - "**/.claude/**"  # agent settings, root or nested
  - "**/{SKILL,GEMINI}.md"  # other agent instruction files
  - "AUTO_MERGE.md"  # a PR must not loosen the rules it is judged by
deny_kinds:
  - new_or_bumped_dependency  # any package.json, go.mod or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip/only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  # new or changed write handler in an API route:
  - route_action_added_or_changed  # diff matches export (async function|const) (POST|PUT|PATCH|DELETE)\b
  - missing_issue_reference  # PR body must say Refs #n to an issue labelled agent
```
