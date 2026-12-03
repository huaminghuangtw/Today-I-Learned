---
title: Turn Thinking Off on a Reasoning Model, or It Answers Nothing
created: 2026-11-29
modified: 2026-12-02
draft: true
sources: []
---

Today I learned that a “reasoning” model can spend its whole answer allowance just thinking, and then say nothing at all.

Think of a child doing sums on one small piece of paper. You ask for the answer. If the child writes out all their working first, the paper is full before they reach the answer, and you get a blank line where the number should be. The fix is not a bigger piece of paper for every question. The fix is to say: skip the working, just write the answer.

# The Symptom Looks Like a Broken Prompt

I asked `@cf/zai-org/glm-4.7-flash` on Cloudflare Workers AI for five questions and answers as JSON. The request went quiet. About 23 seconds later it came back with nothing usable, sometimes as a 502.

The prompt was fine. The model was busy thinking, and the thinking was being counted against the same budget the answer needed.

# The Budget Is Shared

`max_tokens` does not mean “how long the answer may be”. It means “how much the model may write in total”. Thinking tokens are written text too.

So a model that thinks first spends the answer’s budget on its own notes. The JSON never gets started.

Turning thinking off took the same call from 23 seconds and a failure to 3.5 seconds and clean JSON that matched the schema.

# How to Say It

Workers AI passes the model’s own chat-template switches straight through:

```ts
await env.AI.run('@cf/zai-org/glm-4.7-flash', {
  messages,
  response_format: { type: 'json_schema', json_schema: schema },
  chat_template_kwargs: { enable_thinking: false },
  max_tokens: 2000,
  temperature: 0.5,
})
```

`enable_thinking` belongs to the model family, not to Workers AI. It is the switch the chat template itself reads.

# Keep the Flag on the Retry

My fallback attempt dropped the schema and the flag together. It was meant to be a second chance, but it switched the thinking back on and walked into the same wall — after the first attempt had already spent its time.

A fallback should change one thing, the schema, and keep the setting that made the model answer at all.

**Key takeaway:** On a reasoning model, turn thinking off before asking for structured output, because the thinking shares the answer’s token budget and can eat every token of it.
