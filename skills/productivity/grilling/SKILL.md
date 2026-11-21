---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this
as a **design tree**: every decision branches into the decisions that hang off it.

## One question at a time

Ask **exactly one question per turn**, then stop and wait for the answer.

1. **Give the details first**: the facts you found, the realistic options, and
   what each one costs or forecloses. The user should not need to look anything
   up to answer.
2. **End with a single question.**
3. **Do not attach a recommended answer** unless the user asks for one. If one
   option is clearly better, say why inside the details - not as a verdict line.
4. **Stop generating.** Do not ask the next question, do not answer your own
   question, and do not act on the decision until the user replies.
5. If the harness provides a `question` tool and the question has discrete
   options, use it: it blocks until the user answers. Otherwise ask in prose and
   end the turn.

Keep the design tree internal. After each answer, recompute which decision is
now unblocked and ask the single most important one. Never emit a numbered list
or a batch of questions, even when several are ready at once. If the user
answers several in one message, that is their choice - still ask only one back.

## Facts are your job

When a question needs a fact from the environment (filesystem, tools, git
history), dispatch a sub-agent with a fresh context window to find it; don't ask
the user for anything you could look up yourself. Don't block on it: if the fact
is still being gathered, ask a question that does not depend on it.

## Done

The session is done when every branch of the design tree has been visited and
nothing is left silently assumed. Do not write ADRs, specs, tickets,
`GLOSSARY.md` or code until the user says the interview is finished.
