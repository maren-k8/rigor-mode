# Rigor Mode

**An AI skill that makes your AI check its own work before you rely on it. Say "rigor mode" or "steelman this".**

It's for strategy, planning and anything with numbers in it. It isn't a coding workflow.

## What it does

| Rule | |
|---|---|
| Assumptions | States every one it's making |
| Numbers | Vets each one two to three times, and flags any it isn't certain about |
| Biggest numbers | Sends two fresh AI agents to check the ones that could change the answer. One opens the source. The other never sees the number and works it out from scratch |
| Reasoning | Shows how it got there, not just the conclusion |
| Pressure test | Argues the best case against the idea, including against your own position |

On a new question, you get one clear answer first, then the four checks behind it, and the one or two numbers worth opening yourself.

The two-agent check needs an AI that can start its own agents. If yours can't, it checks those numbers itself and tells you so.

## Why mine exists

I wanted my AI to check its own thinking before it gave me an answer, instead of handing me something soft that hedges everything. So I wrote down four rules I could turn on with two words: "rigor mode".

There are other skills like this on GitHub, but the ones I found are built for code, or take a lot of steps, or only do one part of this. Mine is four rules, and it's for strategy, planning and numbers - it checks every number two to three times, has two fresh agents check the ones that matter most, and tells you which ones it isn't sure about.

- Maren Kate

## When I use it

Mostly after my AI has already given me something, and before I act on it or share it. These are real examples:

| When | What I say | What it has caught |
|---|---|---|
| Before I share a deck or pitch | "rigor mode the document as is - do not change anything" | Growth math that didn't work, guessed numbers, and a "nobody has this" claim that was overstated |
| When I want every claim scored | "rigor mode every # claim, data point and source", with a confidence score as a % on each | The main argument scored only 55% |
| Before I publish a draft | "rigor mode your sources, and then confirm" | One company's results written up as a general fact, and a quarterly number written up as a yearly one |
| Before I take its advice | Just "RIGOR MODE", or "rigor mode your suggestions" | A competitor comparison that was wrong, and studies that were overstated |
| When I have a simpler idea | I pitch mine, then "rigor mode your suggestion" | Its advice rested on a wrong assumption. A five-step sign-up became two |
| On a design | "rigor mode: how does this dashboard line up with", then name real apps | A wrong warning color, and a limit that was its own mistake |
| On a whole website | "rigor mode the entire site" | A wrong number, and claims it couldn't confirm |

I also use it from the start when I need stats, so it finds the original source for each one.

**It isn't always right.** Once it switched its pick, then switched back when I told it something it didn't know. If it asks you a question, answer it.

## Use it

### Claude Code, the Claude apps, or any agent that supports Agent Skills
- **Claude Code:** copy the `rigor-mode/` folder, which contains `SKILL.md`, into `~/.claude/skills/`.
- **Claude apps:** zip the `rigor-mode/` folder and upload it as a skill in your settings.
- **Other agents:** follow that agent's own steps for adding a skill.

Then use it either way:

**After your AI gives you a long answer or document** (how I use it most). Just say:

> Rigor mode

It goes back through what it just told you, and tells you what holds up, what was wrong and what it couldn't confirm.

**With a new question:**

> Rigor mode: should we raise prices 20% in January?

### ChatGPT, Gemini or any other assistant
Paste the full contents of [`rigor-mode/SKILL.md`](rigor-mode/SKILL.md) into the chat. Then say "rigor mode" after any answer, or ask a new question with it.

## Similar skills

- [rigor-protocol](https://github.com/utpalmv/ai-skills/blob/HEAD/claude/rigor-protocol/SKILL.md): a longer version of the same idea, with eight disciplines and a self-test.
- [claude-skill-steelman](https://github.com/techiejd/claude-skill-steelman): argues for the two or three strongest alternatives to a decision.

## Disclaimer

This is a set of instructions for an AI agent, shared as-is. AI agents make mistakes, including about whether they checked something. Verify anything that matters yourself.

This project is independent. It is not affiliated with or endorsed by Anthropic, OpenAI, Google or any other company named here.

## License

[MIT](LICENSE)
