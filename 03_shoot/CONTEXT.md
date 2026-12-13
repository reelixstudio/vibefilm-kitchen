# 03 Shoot: frames first, then motion

Where most of the budget goes. Every paid step gets a quote and a yes.

## Inputs
- `STATE.md` (plan, budget left, picks).
- `02_build/output/`: shot list, sheets, storyboard.
- `_shared/spend.md`, your platform file (`_shared/platforms/<platform>.md`, or **Prices seen** in `STATE.md`), `_shared/models.md` for what each job needs.

## Process

### 3.1 Start frames · paid · STOP 2 · sit-down 2
One sharp start frame per shot, made with your image model from the sheets and the place plate. Before each batch, show the inputs (which sheets), the model, the prompt and the price.
- Carry the shot's framing rules into every prompt (what must never show).
- Only the main cast shows faces. Extras face away or are cropped.
- A repeated place gets one master frame, then edits, so seats and props stay put.
Show the frames on one numbered sheet. **Q: Which frames are keepers?** 1. All of them (Recommended if they all read) · 2. Some: answer like `keep 1 2 3 · fix 4 (face) · redo 5` · 3. None yet. A fix or redo is a new quote.
**Done when:** the learner OKs every frame. No video before this.

### 3.2 Credits check · free · sit-down 3
Do the sum in `spend.md` out loud: clips left × price + spare vs credits left.
**Q (only if it doesn't fit):** 1. Fewer clips (Recommended) · 2. Cheaper model · 3. A still image for the last shot · 4. I'll add credits myself
**Done when:** the plan fits, or the learner chose how to handle the gap.

### 3.3 Hardest shot first · paid
Pick the riskiest shot (split screen, a catch, hands, a crowd). Make it alone. If the plan isn't sure of the model, test it on 2–3 models once and keep the cheapest one that passes.
**Q: Does it work?** 1. Yes, go on with this model (Recommended) · 2. Try another model (new quote) · 3. Change the shot
**Done when:** one clip of the hardest shot works. Two misses with the same method → change the method, not the prompt.

### 3.4 Clips · paid · STOP 3
Small 4–6 s clips with your video model, one beat each, in batches of 3, in story order. Start from the approved start frame (plus an end frame if the move must land somewhere). Keep the natural sound. Send each clip to the learner as it lands.
**Q per batch: Which to keep?** (pick any) plus **What to fix?** (pick any: face · motion · camera · timing · other)
A fix is a new quote. No automatic re-rolls.
**Done when:** every shot has an approved clip, or a planned still.
Prompt battle: this is "submit + pick a take". Use the platform's free generations; if both miss, change the prompt, not your luck.

## Outputs
`03_shoot/output/`: frames (`shotNN-v1.jpg` …), clips (`shotNN-v1.mp4` …), and a list of keepers in `STATE.md`.

## Human check
STOP 2 (frames) and STOP 3 (each batch of clips).

## Lessons
- One film ran out of credits on its last shot. The credits check comes before the first clip, not after.
- Chaining clips off each other's last frame drifted faces. Start every clip from an approved frame.
- Three re-films in a row all came out plastic. Test one before buying three.
- Video models can't fold paper. Cut on the action instead.
