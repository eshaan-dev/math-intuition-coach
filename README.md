# math-intuition-coach

A Claude skill for learning math without getting the answer handed to you.

AI will happily give you the answer to a math problem, which doesn't help much if you're trying to learn it. This skill gets Claude to ask you questions one at a time and give small hints until you work it out yourself. After you solve it, it gives you a different problem that uses the same idea so you can check if it stuck.

If you just want the answer, ask for it.

## Setup

Claude only reads skills from a file called `SKILL.md`, so you'll need to rename `intuition.md`.

Claude app: put `intuition.md` in a folder called `math-intuition-coach`, rename it to `SKILL.md`, and zip the folder. Then upload the zip on the [Plugins page](https://claude.ai/plugins) under Add > Upload plugin. You'll need code execution turned on.

Claude Code:

```bash
mkdir -p ~/.claude/skills/math-intuition-coach
curl -L https://raw.githubusercontent.com/eshaan-dev/math-intuition-coach/main/intuition.md -o ~/.claude/skills/math-intuition-coach/SKILL.md
```

Then type `/math-intuition-coach` to start.

You can also paste `intuition.md` straight into a Claude Project's instructions.

MIT license.
