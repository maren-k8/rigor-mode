# Rigor Mode

**An AI skill that makes your AI check its own work before you rely on it. Say "rigor mode" or "steelman this".**

It's for strategy, planning and anything with numbers in it. It isn't a coding workflow.

## What it does

| Rule | |
|---|---|
| Assumptions | States every one it's making |
| Numbers | Vets each one two to three times, and flags any it isn't certain about |
| Reasoning | Shows how it got there, not just the conclusion |
| Pressure test | Argues the best case against the idea, including against your own position |

You get back one clear answer, the reasoning, the assumptions, the checked numbers and the strongest case against it.

## Use it

### Claude Code, the Claude apps, or any agent that supports Agent Skills
- **Claude Code:** copy the `rigor-mode/` folder, which contains `SKILL.md`, into `~/.claude/skills/`.
- **Claude apps:** zip the `rigor-mode/` folder and upload it as a skill in your settings.
- **Other agents:** follow that agent's own steps for adding a skill.

Then say:

> Rigor mode: should we raise prices 20% in January?

### ChatGPT, Gemini or any other assistant
Paste the full contents of [`rigor-mode/SKILL.md`](rigor-mode/SKILL.md) into the chat, then ask your question.

## Similar skills

- [rigor-protocol](https://github.com/utpalmv/ai-skills/blob/HEAD/claude/rigor-protocol/SKILL.md): a longer version of the same idea, with eight disciplines and a self-test.
- [claude-skill-steelman](https://github.com/techiejd/claude-skill-steelman): argues for the two or three strongest alternatives to a decision.

## Disclaimer

This is a set of instructions for an AI agent, shared as-is. AI agents make mistakes, including about whether they checked something. Verify anything that matters yourself.

This project is independent. It is not affiliated with or endorsed by Anthropic, OpenAI, Google or any other company named here.

## License

[MIT](LICENSE)
