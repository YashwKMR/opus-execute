# opus-execute

A Claude Code skill that splits an engineering task between two models. Opus 5.6 designs and verifies, and Sonnet 5.6 writes the code.

## How it works

1. **Design (Opus 5.6):** reads your codebase and writes a blueprint with the exact files, function signatures, edge cases, and test commands.
2. **Execute (Sonnet 5.6):** hands each task in the blueprint to a `sonnet-executor` subagent, in parallel where tasks are independent. Each one makes its change, runs its tests, and reports back.
3. **Verify (Opus 5.6):** reviews the git diff, runs the full test suite or build, and fixes problems or sends them back to an executor.

## Install

You need [Claude Code](https://code.claude.com/docs/en/overview) and access to Opus 5.6 and Sonnet 5.6. On macOS, Linux, or WSL:

```bash
git clone https://github.com/YashwKMR/opus-execute.git
mkdir -p ~/.claude
cp -R opus-execute/agents opus-execute/skills ~/.claude/
```

This adds two files and leaves your other agents and skills alone. On Windows, copy the `agents` and `skills` folders into `%USERPROFILE%\.claude`. To install it for a single project, copy them into that project's `.claude` folder instead.

## Use

Start Claude Code on Opus 5.6 at high effort:

```bash
claude --model claude-opus-5-6 --effort high
```

Then give it a task:

```
/opus-execute Add rate limiting to the login endpoint
```

In the Claude desktop app, open the Code tab, pick Opus 5.6 and high effort, and type the same command.

Don't skip the model and effort settings. The effort levels in the skill's headings are only text, and both models default to medium. The skill's `model` line covers only the turn in which you type the command, so a later turn, such as verification, can fall back to your session's model.

## Before you run it

- **The executor can use every tool in your session,** including any MCP servers you have connected. To restrict it, add a line like `tools: Read, Glob, Grep, Edit, Write, Bash` to the frontmatter in `agents/sonnet-executor.md`.
- **Executors edit your current working tree.** They are told not to commit, so that the verify phase can review an uncommitted diff. Commit or stash your own changes first.

## Files

- `skills/opus-execute/SKILL.md`: the three-phase pipeline
- `agents/sonnet-executor.md`: the subagent that writes the code

## License

[MIT](LICENSE)
