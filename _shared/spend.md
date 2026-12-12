# Spend: budget, quotes, credits left

The learner sets their own budget. There's no fixed cap. Your job is to make the film fit it.

## Setting the budget (checkpoint 0.3)
Ask: **"How many credits do you want to spend on this film?"**

| Choice | Credits | What it buys (about) |
|---|---|---|
| Medium (Recommended) | 300 | a 30–45 s film, 10–12 clips at 720p, a few re-rolls |
| Small | 150 | a 15–20 s film, 6–8 cheap draft clips, free grade and sound |
| Large | 500 | 45–60 s, test two models on the hardest shot, one finish re-film |
| My own number | they type it | show what it buys using the table in `models.md` |

A prompt battle usually needs under 20 credits. Say so and offer Small.

Then plan to fit: `clips ≈ (budget − pictures) ÷ (price per clip × 1.15)`. The 1.15 is the spare: 15% on top of the clip cost, for fixes. Write the plan in `STATE.md`: length, clip count, model, spare.

## The quote (before every paid checkpoint)
Show this, then wait for "yes":

```
About to make: 3 start frames (shots 1–3)
From: <which sheets / frames go in>
Model: <model> · <settings>
Prompt: <the full prompt>
Price: about 3 credits (prices as of <date in models.md>; I'll check the live price)
Budget 300 · spent 42 · left 258 → after this 255
```

- Check the live price and balance with the Higgsfield tools when you can. If the live price differs from `models.md`, use the live one and say so.
- By-hand mode: quote from `models.md` and ask the learner to check the price on screen before pressing Generate, then tell you what it took.
- A "yes" covers that one quote only. A miss means a new quote.
- Keep credits to one decimal (10.5, not 11).
- If the real cost comes in above the quote, stop: log it, tell the learner, and redo the plan before the next paid step.
- Never move money, buy credits or upgrade a plan. If they run short, say so and stop; buying more is their call.

## Credits-left check (checkpoint 3.2, before any video)
Free. Do the sum out loud:

```
Clips left: 11 × about 10 = 110 · spare 15% = 17 · total 127
Credits left: 140 → OK
```

If it doesn't fit, offer: fewer clips · a cheaper model · a still image for the last shot · hold one shot as a placeholder. Decide before the first clip, not on the last one.

## Tracking
After each paid step, update `Spent` and `Left` in `STATE.md` and add a line to its spend log.
