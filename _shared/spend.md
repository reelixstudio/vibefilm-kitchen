# Spend: budget, quotes, credits left

The learner sets their own budget. There's no fixed cap. Your job is to make the film fit it.

Prices come from the learner's platform file (`_shared/platforms/<platform>.md`, named in `STATE.md`). With no platform file, they come from what the learner reads off their screen, saved under **Prices seen** in `STATE.md`. "Credits" below means the platform's unit: credits, tokens, dollars or generations.

## Setting the budget (checkpoint 0.3)
Ask: **"How many credits do you want to spend on this film?"** (in their platform's unit)

| Choice | Higgsfield credits | What it buys (about) |
|---|---|---|
| Medium (Recommended) | 300 | a 30–45 s film, 10–12 clips at 720p, a few re-rolls |
| Small | 150 | a 15–20 s film, 6–8 cheap draft clips, free grade and sound |
| Large | 500 | 45–60 s, test two models on the hardest shot, one finish re-film |
| My own number | they type it | show what it buys using the prices in their platform file |

A prompt battle usually needs under 20 credits. Say so and offer Small.

Know the balance first (the free check at 0.1, or the learner reads it off their screen). Never recommend more than they have: if Medium is over the balance, mark the biggest size that fits as Recommended and say why.

**Another platform:** the three sizes are in Higgsfield credits. With a platform file, turn them into that platform's unit from its prices (same clip counts) and say they're estimates. With no file, ask the budget in their unit, plan by clip count (Small 6–8 · Medium 10–12 · Large 12–15 clips), and fix the numbers at the first price they read you.

Then plan to fit: `clips ≈ (budget − pictures) ÷ (price per clip × 1.15)`. The 1.15 is the spare: 15% on top of the clip cost, for fixes. Write the plan in `STATE.md`: length, clip count, model, spare.

## The quote (before every paid checkpoint)
Show this, then wait for "yes":

```
About to make: 3 start frames (shots 1–3)
From: <which sheets / frames go in>
Model: <your image or video model, from the platform file> · <settings>
Prompt: <the full prompt>
Price: about 3 credits (platform file, prices as of <its date>; I'll check the live price)
Budget 300 · spent 42 · left 258 → after this 255
```

- **With tools:** check the live price and balance with the platform's tools when you can. If the live price differs from the platform file, use the live one and say so.
- **By hand · platform file:** quote from the platform file and ask the learner to check the price on screen before pressing Generate, then tell you what it took.
- **By hand · no file:** you can't know the price. Give the prompt and the kind of model (`models.md`), and write `Price: you read it`. The learner tells you the model name and price on screen **before** pressing Generate. Save it under **Prices seen**, do the budget line, then wait for their yes. Later quotes of the same job use that price.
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
