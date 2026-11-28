# Mach 12

Mach 12 is a software-development methodology written as composable commands: issue, plan, review, implement, pull request, review again, pre-merge, merge. Read-only specialist agents (architecture, exploration, code review, silent failures, tests, types and others) support planning, implementation and review, while the main agent keeps the orchestration and every side effect.

The commands are built for Scramjet 2 (the `scramjet` command, formerly `scramjet-rs`), which wires them together through their declared next steps (`next:` in each command's frontmatter, `autonomy-defaults.yaml`), hand-offs, one command getting and following another's instructions, and approved GitHub publications.

## Install

Scramjet 2 (`scramjet` 0.139.0 or newer; `scramjet-rs` from 0.130.0 takes the same commands):

```sh
scramjet install ~/repos/mach12     # a local clone, by reference
scramjet list                        # mach12  installed  …  20 commands, 12 agents
```

Or from GitHub: `scramjet install git:github.com/LeanAndMean/mach12`, which follows `main`; `…/mach12@v0.1.0` pins a release ([CHANGELOG.md](CHANGELOG.md)) until you install another.

The commands run as `/mach12:<name>` (`/mach12:issue-plan 42`) and the agents as `mach12:<name>`.

Claude Code can load it as a plugin (`claude --plugin-dir ~/repos/mach12`, manifest in `.claude-plugin/plugin.json`). There its commands and agents load, but nothing chains them: Claude Code has no next steps, hand-offs, way to get another command's instructions, `get_scramjet_user_input` or publication tools, so the commands' references to them do nothing there.

## Layout

- `set.yaml`: the set's name (`mach12`) and description.
- `commands/<name>.md`: one command each, with its next steps and the tools it uses in the frontmatter. Those marked `user-invocable: false` are helpers whose instructions other commands get and follow: Scramjet 2 and Claude Code leave them out of the `/` list (Claude Code also refuses one typed in full). They keep `delegate-only: true`, the form Scramjet 1 reads, beside it.
- `agents/<name>.md`: one agent each. Tools are named as Claude Code names them (`Read, Grep, Glob, LS, Bash`); Scramjet 2 reads those as its `read`, `grep`, `find`, `ls` and `bash`, and runs agents read-only.
- `autonomy-defaults.yaml`: the edges that continue on their own and the publications approved without asking, as recommendations a user's settings override.

File names hold no `:`, so the repository checks out on Windows.

## License

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)).
