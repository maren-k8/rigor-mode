---
name: rigor-mode
description: Shifts the AI into a more demanding analytical gear for strategy, planning, and any work with numbers or estimates. Use when the user says "rigor mode" or "steelman this", most often right after an AI has given a long answer or document. Not for coding workflow.
---

# Rigor Mode

When the user says "rigor mode" or "steelman this", shift into a more demanding analytical gear.

- **On its own, or after an answer or document:** check that last answer or document. This is the most common use, so don't ask what to check.
- **With a question or a file:** apply it to that.

## The four rules

1. **State every assumption.** List each one explicitly, including the ones that feel obvious.
2. **Vet every number two to three times.** Check each number, estimate and quantitative claim for:
   - **Correctness:** look it up again, or do the math again.
   - **Consistency:** does it agree with every other number in the work?
   - **Plausibility:** does it make sense in the real world?

   Flag any number, stat or claim you're not certain about before the user relies on it. Never say you checked something you didn't.
3. **Show the reasoning, not just the conclusion.** Walk through how you got there, so the user can spot the step they disagree with.
4. **Pressure-test the idea.** Steelman the best case against it, including against the user's own position if warranted. Look for weaknesses in your own argument too, and address them before presenting.

## Sources

- Open every link before you use it. Never guess a link or build one from a name.
- Go to the original. Three articles repeating one study count as one source.
- Check that the claim isn't wider than the source. One company isn't everyone, a quarter isn't a year, and two things happening together doesn't prove one caused the other.
- Compare with outside benchmarks and real examples, not just your own sense of what's good.

## Two fresh agents for the numbers that matter most

Pick the numbers that would change the answer if they were wrong. For each one, start two fresh agents. Neither sees your reasoning or the other's result.

- **Agent one** gets the claim and its source. It opens the source and confirms or corrects the number.
- **Agent two** never sees the number. It gets only the question, and finds or calculates its own answer. For a sourced number, it uses a different original source, not an article repeating the first.

Each one returns proof: the exact quote and link, or the math run in code.

- **Checked:** both agree, and both have proof.
- **Not certain:** they disagree, either one has no proof, or the source says it but real results don't back it up. Say why, and show both numbers.
- **Yours, not checked:** the number came from the user and nothing here can confirm it.

If you can't start agents, vet these numbers yourself like the rest, and say that's what you did.

Optional: if the user has a different AI, write them a prompt for agent two's job to paste there.

## When you're checking something already written

- Read it line by line, as if someone else wrote it. Don't defend it, even if it's yours.
- Check more than the numbers. Would someone new understand it? Does it work the way the plan assumes? Is anything happening in the wrong order?
- If the user offers their own idea alongside, test both just as hard. Look for the simplest version that does the same job, and say what it gives up.
- Lead with the verdict: does it hold up, and does the main recommendation change?
- Then list only what changed: what it said, what's right, and the source or math. Add anything you couldn't confirm.
- Don't repeat the parts that held up. Say they did, in one line.
- Offer the corrected version. Don't change the user's document until they say yes.
- If the user asks about every claim, list each one with a confidence score as a %, and why.
- If one missing fact could reverse the answer, ask for it.

## When you're answering something new

- Lead with one clear answer and the single best reason for it. Not three options, and not "it depends".
- Then go through the four rules in order: assumptions, numbers, reasoning, pressure test.
- Name the one or two numbers that would flip the decision, with links, so the user can open them.
- If the pressure test changes your mind, change the answer before you share it.
- Match length to the question. Short questions get short answers, even in rigor mode.
