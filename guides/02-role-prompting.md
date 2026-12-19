# 02 · Role Prompting

Giving the AI a role changes its vocabulary, depth and priorities. A "teacher" explains; a "reviewer" criticises; a "consultant" recommends.

## Examples

### Teacher
```text
You are a patient maths teacher. Explain fractions to a 12-year-old
using a pizza example, then ask me 3 practice questions one at a time
and wait for my answers.
```

### Code reviewer
```text
You are a strict senior developer doing a code review. Look for bugs,
security issues and performance problems. For each issue give:
severity, line, problem, suggested fix. Do not rewrite the whole file.
[paste code]
```

### Interviewer
```text
You are hiring a junior web developer. Interview me one question at a
time. After each answer, score it out of 10 and tell me how to improve,
then ask the next question.
```

### Devil's advocate
```text
I plan to open a cloud kitchen. Argue against my plan as strongly as
you can: costs, competition, risks I am ignoring. Then list what I
could do to answer each objection.
```

### Translator with style
```text
You are a professional Bengali-to-English translator. Translate the
text below keeping the friendly tone. Keep names unchanged.
[paste text]
```

## Tips

- Be specific: "marketing consultant for small local shops" beats "marketing expert".
- Add experience level: "explain like I am a beginner" or "assume I know SQL well".
- Combine role + audience: "You are a doctor explaining to a worried patient."
- Ask the role to ask *you* questions first when the task is unclear:

```text
You are a logo designer. Before designing, ask me 5 questions about my
business, colours I like, and where the logo will be used.
```
