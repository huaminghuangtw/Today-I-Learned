---
title: A Steer Replaces the Plan, It Does Not Queue Behind It
created: 2026-12-02
modified: 2026-12-02
draft: true
sources: []
---

Today I learned that a new message does not wait its turn. Send one while a coding agent is still working, and the agent drops what it was doing to start the new thing.

Think of a kid washing dishes. You say, "wash the dishes." Halfway through, you call out, "put your coat on." The kid puts the wet, half-washed plate back in the sink and goes to find the coat. Nobody was naughty. You gave a new instruction, and a new instruction replaced the old one. The plate is still dirty, and now nobody is holding it.

# Why it happens

An AI agent does not keep a to-do list that runs to the end. Each time it is about to take a step, it reads the conversation again and picks the most recent thing to do. A new message is the most recent thing. The steps it had not reached yet are not saved anywhere — they lived in the plan of the previous turn, and that turn is over.

So what lands is whatever was already finished. Anything not yet touched simply never happens, and nothing says so.

# What it looked like here

I was iterating on a small panel on my site and sent a list of fixes: move the reset button to the corner, tighten the gaps in each row. Partway through, I sent a different message asking a question about the agent's behaviour. The question got answered. The fixes in the first list never came back.

The tell was that I had to re-send them: "Finish this task: place the reset icon on the top right corner of the menu…" That repeat request is the symptom. If I have ever had to say the same thing twice to an agent, this is usually why.

# What a rule can and cannot fix

An instructions file is re-read on every turn, so it can pin the order of operations: finish the edit you are inside, re-read the files you touched, run the check, then start the new request, and say in one line what was dropped. I wrote exactly that into `engineering.instructions.md` under "Before acting".

What the rule cannot do is make the agent wait. The new message arrives immediately and becomes the plan. So the rule buys two smaller things: a consistent tree instead of a half-applied edit, and one sentence telling me something was dropped. It does not keep a long task alive across an interrupt.

The habit that actually works is cheaper: let the current task finish, or put the old task inside the new message — "finish this first, then…". One prompt per task.

**Key takeaway:** a steer replaces the plan; it does not queue behind it. If the unfinished work matters, say so in the new message, because the agent will not come back for it on its own.
