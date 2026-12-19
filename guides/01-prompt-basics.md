# 01 · Prompt Basics — The 5-Part Formula

Most disappointing AI answers come from prompts that are missing information, not from a weak model. Use this formula:

```text
[Role] + [Task] + [Context] + [Format] + [Constraints]
```

## 1. Role — who should the AI be?

```text
You are an experienced physics teacher who explains simply.
You are a senior Android developer reviewing production code.
You are a friendly customer-support agent for a clothing store.
```

## 2. Task — one clear job, with a verb

Use strong verbs: *write, summarise, compare, debug, rewrite, plan, translate, critique*.

Weak: `Marketing ideas`
Strong: `Generate 10 low-budget marketing ideas and rank them by expected impact.`

## 3. Context — what the AI cannot guess

Give the audience, your level, your goal and any facts that matter.

```text
I run a pharmacy in West Bengal. Most customers are elderly and order by
phone. I want a simple WhatsApp message announcing home delivery.
```

## 4. Format — the shape of the answer

```text
Answer as a table with 3 columns.
Give exactly 5 bullet points, each under 20 words.
Return only valid JSON with keys: title, summary, tags.
Write in short paragraphs a 10-year-old can read.
```

## 5. Constraints — what to avoid

```text
Do not use jargon. Do not mention price. No more than 150 words.
If you are unsure, say so instead of guessing.
```

## Full example

```text
You are a career coach for fresh graduates. (role)
Write a 30-day plan to learn web development. (task)
I know basic HTML and can study 2 hours a day after college. (context)
Give a week-by-week table: Week | Topics | Project to build. (format)
Keep it free resources only, no paid courses. (constraints)
```

## Quick fixes for common problems

| Problem | Fix |
| --- | --- |
| Answer too long | Add a word limit and "be concise" |
| Too generic | Add your specific context and audience |
| Wrong tone | Name the tone: friendly, formal, funny, simple |
| Made-up facts | Ask it to say "I don't know" when unsure, and verify important facts yourself |
| Ignores instructions | Put the most important instruction last, or repeat it |

## Iterate, don't restart

Treat the first answer as a draft. Follow up with small corrections:

```text
Good, now make it half the length.
Keep the structure but use simpler English.
Give 3 more examples like the second one.
```
