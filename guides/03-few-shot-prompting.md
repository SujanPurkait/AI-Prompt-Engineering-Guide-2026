# 03 · Few-Shot Prompting — Teach by Example

When describing the output is hard, *show* it. Give 2–4 examples of input → output, then your real input. The AI copies the pattern.

## Example: product descriptions in your style

```text
Write product descriptions in this style:

Product: Steel water bottle 1L
Description: Stay hydrated anywhere. This 1-litre steel bottle keeps
water cold for 12 hours and fits any bag side pocket.

Product: Cotton t-shirt
Description: Soft, breathable cotton for all-day comfort. Pre-shrunk,
so the fit you buy is the fit you keep.

Product: Wireless earbuds
Description:
```

## Example: classify customer messages

```text
Classify each message as ORDER, COMPLAINT or QUESTION.

Message: "Where is my parcel?" -> QUESTION
Message: "The shoes arrived torn." -> COMPLAINT
Message: "I want 2 kg rice delivered tomorrow." -> ORDER
Message: "Can I pay by UPI?" ->
```

## Example: extract data

```text
Extract name and phone as JSON.

Text: "Call Rahul at 9876543210 about the order."
JSON: {"name": "Rahul", "phone": "9876543210"}

Text: "Priya (9123456780) asked for a refund."
JSON:
```

## Rules that make few-shot work

1. Keep every example in exactly the same format.
2. Use examples that cover different cases (a complaint *and* a question).
3. 2–5 examples is usually enough; more rarely helps.
4. If output drifts, add one example of the case it got wrong.
