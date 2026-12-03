<p align="center">
  <img src="https://raw.githubusercontent.com/laynef/gh-lk/main/lk-icon.png" width="96" alt="Local Keep AI" />
</p>

# gh-lk

> Local Keep AI for GitHub CLI — generate PRs, review code, write commit messages, and run agentic tasks, all from the terminal.

## Install

```bash
gh extension install laynef/gh-lk
```

Requires: [Local Keep AI CLI](https://localkeep.ai) — `pip install local-keep-ai-cli && lk login`

## Commands

| Command | Description |
|---|---|
| `gh lk pr [base]` | Generate a PR description (default base: `main`) |
| `gh lk review [pr-num]` | AI code review of a pull request |
| `gh lk commit` | Generate a commit message from staged diff |
| `gh lk explain <file\|pr>` | Explain a file or PR diff |
| `gh lk issue <description>` | Draft a GitHub issue |
| `gh lk run <task>` | Run full agentic task in current repo |
| `gh lk workflow <action> [arguments]` | Plan, approve, run, review, resume, undo, or list saved work using the installed CLI |
| `gh lk models` | List available AI models |

## Examples

```bash
# Generate PR description for current branch vs main
gh lk pr

# Review PR #42
gh lk review 42

# Auto-generate commit message (runs sage on staged diff)
git add .
gh lk commit

# Explain what a file does
gh lk explain src/auth.py

# Explain what a PR changed
gh lk explain 123

# Run a coding task in the repo
gh lk run "add error handling to all API endpoints"

# Override model for this command
SAGE_MODEL=cloud:mistral-small gh lk commit
```

For a reviewed workflow, update the installed CLI, then create and inspect a
proposal before approving its exact digest:

```bash
gh lk workflow plan "Add error handling and verify it" --json
gh lk workflow approve PLAN_ID --digest DIGEST
gh lk workflow run PLAN_ID
gh lk workflow review PLAN_ID
```

Replace `PLAN_ID` and `DIGEST` with the values shown in the proposal. Use
`gh lk workflow list` to reopen saved plans, `resume PLAN_ID` to retry the first
incomplete command while preserving successful steps, and `undo PLAN_ID` to
restore checkpointed files. Commands run with your permissions; review any
external effects before retrying. Undo refuses later file edits and cannot
reverse deployments, messages, or other external effects. All CLI options,
including `--workspace` and `--json`, pass through unchanged.

## Configuration

Set a default model via the `SAGE_MODEL` environment variable or by configuring your sage default:

```bash
sage config set default_model cloud:qwen3-coder
```

## License

MIT — [localkeep.ai](https://localkeep.ai)
