# diff2prompt

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/watanabe-1/diff2prompt)

Turn your local Git changes into a clean, copy-pastable prompt for **any AI assistant** (including a **commit message**, **PR title**, **branch name** suggestion, and optionally your **pull_request_template.md**). When a PR template is included, the output is designed to be pasted directly into your assistant’s canvas for convenient editing.

> ✅ Works with staged & unstaged diffs, optionally includes new/untracked files (with binary/huge-file safeguards), prints a console preview, and writes the full prompt to a file.
> 🎨 Supports **custom prompt templates** (inline, file-based, or preset).
> 🛡 Supports **exclude rules** to skip untracked files by glob-like patterns or list files.
> 📝 Can embed your repository’s **pull_request_template.md** directly into the generated prompt.

---

## Quick start

```bash
# 1) Install (local dev)
pnpm add -D diff2prompt
# or: npm i -D diff2prompt / bun add -d diff2prompt

# 2) Run in a Git repository
npx diff2prompt
# or if you added an npm script, e.g. "diff2prompt": "diff2prompt"
pnpm diff2prompt
```

By default, the tool:

- Reads your current repo’s diffs (`git diff` & `git diff --cached`)
- Optionally appends the contents of **untracked** files
- Generates a structured prompt that asks the AI to output:
  - **Commit message** (Conventional Commits)
  - **PR title** (mirrors the commit)
  - **Branch name** (scoped kebab-case)
  - **Pull request template content** (if a template is found)

- Prints a **preview** (first N lines) to the console
- Writes the **full prompt** to `generated-prompt.txt` at the repo root

---

## CLI usage

```bash
diff2prompt [--lines=N] [--no-untracked] [--out=PATH] [--max-new-size=BYTES] [--max-buffer=BYTES] \
            [--template=STRING] [--template-file=PATH] [--template-preset=NAME] \
            [--exclude=GLOB] [--exclude-file=PATH] [--gitignore-file=PATH] \
            [--pr-template-file=PATH] [--no-pr-template]
```

### Flags

- `--lines=N`
  Preview line count in the console. Must be a positive integer. Defaults to `MAX_CONSOLE_LINES` env or `10`.

- `--no-untracked`
  Do **not** include new/untracked files in the prompt.

- `--out=PATH`
  Output file path. If omitted, defaults to `<repoRoot>/generated-prompt.txt`
  (falls back to `process.cwd()` if repo root is unknown).

- `--max-new-size=BYTES`
  Skip new/untracked files larger than this size. Must be a positive integer. Default: `1_000_000` (1MB).

- `--max-buffer=BYTES`
  Pass-through to `child_process.exec` for large diffs. Must be a positive integer. Default: `50 * 1024 * 1024`.

- `--template=STRING`
  Inline template string. Placeholders: `{{diff}}`, `{{now}}`, `{{repoRoot}}`.

- `--template-file=PATH`
  Load template from a file (absolute or relative to repo root).

- `--template-preset=NAME`
  Use a built-in preset (currently `default`, `minimal`, `ja`). Falls back to `default` if unknown.

- `--exclude=GLOB`
  Exclude paths matching the given Git pathspec-style pattern. Supports multiple uses.
  Example: `--exclude=dist --exclude="build dir"`

- `--exclude-file=PATH`
  Load Git pathspec-style exclude patterns (one per line, `#` for comments). This is not
  a Git ignore-format file; use `--gitignore-file` for `.gitignore` semantics. Relative
  paths are resolved against the repo root.

- `--gitignore-file=PATH`
  Use an additional Git ignore-format file for tracked and untracked files. Git interprets
  root anchoring, negation, ordering, escaping, and directory-only rules. Relative paths are
  resolved against the repo root.

- `--no-pr-template`
  Do **not** search for or embed the repository's `pull_request_template.md`.

- `--pr-template-file=PATH`
  Explicit path to a PR template file. Can be absolute or relative to the repo root.
  PR templates are searched for and embedded by default unless `--no-pr-template`
  or `"includePrTemplate": false` is set.

### Environment variables

- `MAX_CONSOLE_LINES` — default preview lines (overridden by `--lines`)
- `DIFF2PROMPT_CONFIG` — absolute path to a JSON config file (see below)

---

## Configuration (optional)

You can set persistent defaults via any of the following (first match wins):

1. `DIFF2PROMPT_CONFIG=/abs/path/to/config.json`
2. `<repoRoot>/diff2prompt.config.json`
3. `<repoRoot>/.diff2promptrc`
4. `<repoRoot>/package.json` field `diff2prompt`

### Supported config fields

```json
{
  "$schema": "node_modules/diff2prompt/dist/schema.json",
  "outputPath": "generated-prompt.txt",
  "outputFile": "generated-prompt.txt",
  "maxConsoleLines": 15,
  "includeUntracked": true,
  "maxNewFileSizeBytes": 1000000,
  "maxBuffer": 52428800,
  "promptTemplate": "Commit: {{diff}}",
  "promptTemplateFile": ".github/prompt.tpl.md",
  "templatePreset": "minimal",
  "exclude": ["dist", "node_modules"],
  "excludeFile": ".diff2promptignore",
  "gitignoreFile": ".gitignore",
  "includePrTemplate": true,
  "prTemplateFile": ".github/pull_request_template.md"
}
```

- Add `$schema` to enable editor completion and validation for JSON config files.
- `outputPath` takes precedence over `outputFile` if both are present.
- `promptTemplate` (inline string) has the highest priority, then `promptTemplateFile`, then `templatePreset`, then built-in default.
- `includePrTemplate` controls whether diff2prompt searches for and embeds PR template contents.
  It defaults to `true`; set it to `false` to disable PR template embedding.
- `prTemplateFile` specifies a custom path to the PR template.
- Relative paths are resolved against the repo root.
- `exclude` and `excludeFile` use Git pathspec-style exclude patterns.
- `gitignoreFile` uses Git ignore-format rules. Negation and ordering inside `gitignoreFile`
  retain Git's ignore semantics.
- `exclude`, `excludeFile`, and `gitignoreFile` are combined as exclusions for tracked changes
  and untracked files.
- Numeric config fields (`maxConsoleLines`, `maxNewFileSizeBytes`, and `maxBuffer`) must be positive integers.

---

## Examples

```bash
# Use a custom output file
diff2prompt --out=.tmp/prompt.txt

# Ignore untracked files
diff2prompt --no-untracked

# Exclude common build artifacts
diff2prompt --exclude=dist --exclude=node_modules

# Exclude with spaces
diff2prompt --exclude="build dir"

# Exclude from a pathspec-style pattern file
diff2prompt --exclude-file=.diff2promptignore

# Let Git interpret a Git ignore-format file
diff2prompt --gitignore-file=.gitignore

# Disable automatic pull request template embedding
diff2prompt --no-pr-template

# Use a custom PR template file
diff2prompt --pr-template-file=.github/custom_pr_template.md
```

---

## FAQ

**Q: It says "No changes found: neither diffs nor new files."**
A: Stage or modify files first. The tool aggregates `git diff`, `git diff --cached`, and (optionally) untracked files.

**Q: Why are some files "binary content skipped"?**
A: Binary detection avoids pasting unreadable data into the prompt (and blowing up your token count).

**Q: Why does the prompt sometimes end with a PR template?**
A: PR template embedding is enabled by default. If a `pull_request_template.md`
is found, diff2prompt appends it so you can paste everything into your AI
assistant's canvas at once. Use `--no-pr-template` or `"includePrTemplate": false`
to disable it.

---

## Contributing

Action dependencies are managed by `.github/workflows/actions.lock`, generated by
the official [`gh actions-lock`](https://github.com/github/gh-actions-lock) extension.
The lockfile pins direct and transitive action dependencies. External reusable
workflow calls remain pinned to full commit SHAs because lockfiles do not cover them.

After changing workflow dependencies, run:

```bash
# gh is versioned in aqua/aqua.yaml; authenticate with gh auth login first.
gh extension install github/gh-actions-lock --pin v0.4.1
gh actions-lock
gh actions-lock --verify
```

Commit the generated lockfile together with the workflow changes; do not edit it
by hand. Generate it locally when adding workflows so the runner can start them.
CI verifies the lockfile, and the shared autofix workflow regenerates it through
`update-actions-lock: true`. Dependabot updates the matching lockfile entries when
it updates action versions. Local security checks require lockfile-aware versions
of zizmor and ghalint, managed in `aqua/aqua.yaml`.

Renovate tracks release-tag pins in `gh extension install ... --pin ...` commands
in workflows and this README through a custom regex manager. It updates these
occurrences together using GitHub Releases. The inherited seven-day release-age
requirement and patch/minor auto-merge policy apply; major updates require review.
The extension version used by the shared autofix workflow is managed in
`watanabe-1/github-actions-common`.

### Bot PR approval event policy

GitHub's default Actions event policy blocks `pull_request_target` in affected
public repositories. The Dependabot approval workflow needs this event to approve
Dependabot PRs with repository permissions, because Dependabot-triggered
`pull_request` runs receive a read-only token. Renovate creates PR branches in this
repository, so its approval workflow uses `pull_request` with `pull-requests: write`
instead. Both approval workflows only read PR metadata and call the GitHub API;
they must not check out or execute PR code. Their shared workflows check the bot
identity, repository, default branch, and draft state before approving.

#### Manual GitHub setting

This policy is managed in GitHub, not loaded from repository files. Editing or
merging this document does not change the setting.

A repository administrator can inspect the
[bot PR approval policy](https://github.com/watanabe-1/diff2prompt/settings/actions/rules/20728)
under **Settings > Actions > Policies**. If that policy has been deleted, find or
create a policy named **Allow bot PR approval events** there. Inspect existing
policies first to avoid duplicates.

Set enforcement to **active** and allow `pull_request_target` for exactly this
workflow path, with no excluded paths. If updating an existing policy, remove
the Renovate approval workflow from its included paths:

- `.github/workflows/dependabot-auto-merge.yml`

Other workflows are outside this exception. Keep the exception scoped when adding
or renaming workflows, and review shared workflow changes before updating their
SHA. Save the policy in GitHub, then read it back to verify the setting.

#### API reference

To inspect the policies through the API:

```bash
gh api repos/watanabe-1/diff2prompt/actions/policies
```

Read the named policy by its ID (currently `20728`):

```bash
gh api repos/watanabe-1/diff2prompt/actions/policies/20728
```

The following is a reference request body for the Actions policies API, not an
automatically applied repository configuration. To apply it through the API, use
`POST /repos/watanabe-1/diff2prompt/actions/policies` if the named policy does not
exist, or `PUT /repos/watanabe-1/diff2prompt/actions/policies/POLICY_ID` to update
the existing policy after inspecting its current rules.

```json
{
  "name": "Allow bot PR approval events",
  "enforcement": "active",
  "conditions": {
    "workflow_path": {
      "include": [".github/workflows/dependabot-auto-merge.yml"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "restrict_action_events",
      "parameters": {
        "allowed_events": ["pull_request_target"]
      }
    }
  ]
}
```

After saving, read the policy back and verify active enforcement, the exact
Dependabot workflow path, and the event allowlist. Other applicable policies must
also permit the run; preserve existing Actions protections and branch requirements.

#### Verify or revoke the exception

For a blocked run, inspect **Summary > Annotations** and **Settings > Actions >
Policy insights**. A policy denial can cause `startup_failure` before any job or
log is created. After applying the policy, re-run the blocked bot approval workflow
and check its result and the PR reviews. If re-running is unavailable, use a normal
supported PR event rather than closing and reopening the PR. Restoring approval
may allow a PR with auto-merge enabled to merge once all branch requirements pass.

To revoke this exception, inspect the named policy's ID and contents, then delete
that exact policy in Settings or with `gh api --method DELETE
repos/watanabe-1/diff2prompt/actions/policies/POLICY_ID`. List the remaining
applicable policies and confirm that none permits `pull_request_target` for this
path, so GitHub's default restriction applies again. Revoking the exception does
not remove existing reviews or cancel auto-merge already enabled on a PR.

See GitHub's documentation on
[`pull_request_target` protections](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
and [workflow execution policies](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution).

### Development workflow

1. Fork and create a feature branch.

2. Add tests for new behaviors.

3. Run the checks:

   ```bash
   bun run lint && bun run typecheck && bun run test && bun run test:package
   ```

4. Open a PR with a clear description and logs/screenshots if helpful.

---

## License

MIT © Contributors of diff2prompt
