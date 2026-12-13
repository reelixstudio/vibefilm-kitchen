# 02 Build: picks, script, the world

The cheap decisions that cost the most to change later. 2.1–2.3 are free; 2.4–2.6 are small paid steps.

## Inputs
- `STATE.md` (kind, budget, plan, take/leave or message).
- `01_gather/output/` (shot table or facts).
- `_shared/spend.md` and the picture rows of your platform file (`_shared/platforms/<platform>.md`, or **Prices seen** in `STATE.md`).

## Process

### 2.1 Design picks · free · sit-down 1
Up to 4 questions, one at a time. Show looks as pictures when you can (earlier films, sample images).

**Q1: Which look direction?** 1. the one closest to their reel or message (Recommended) · 2–3. two real alternatives · 4. Show me examples. (Pictures if you have them; the final look is picked from real samples at 2.4.)
**Q2: Format and length?** 1. 9:16, the length the plan allows (Recommended) · 2. 9:16, shorter · 3. 16:9 · 4. Something else
**Q3: Sound?** 1. Original AI music + natural sound (Recommended with no dialogue) · 2. Music + a spoken line or voice-over · 3. Natural sound only, song added in the app later
**Q4 by kind:**
- remake → "Are you the main character?" (you · someone made up · an animal) and "What's the twist?" (3 options)
- original → "Closing line?" (3 options written for the message) and "What's on screen in the first second?"
- prompt battle → "Which 3 references do we need?" (character · place · prop)

**Done when:** all picks are in `STATE.md`.

### 2.2 Script · free
Write a beat table: one row per beat with picture, sound and on-screen words. Every event has a cause you can see, planted earlier. The ending pays off. In a comedy, a 4–5 s gag must be big and early.
Show the table, then ask in one round:
**Q1: Lock the script?** 1. Lock it (Recommended) · 2. Change a beat (say which) · 3. Try another angle
**Q2–3:** any open choices in the script (a line, an ending), each as multiple choice.
Prompt battle: the script **is** the prompt, written shot by shot, with each judging point ticked.
**Done when:** the learner says the script is locked. Save `02_build/output/script-v1.md`.

### 2.3 Shot list · free
Per shot: size, angle, camera move, length (4–6 s), what it hands to the next shot. A list item in 2+ shots (a person, place or prop) is flagged: it needs a sheet.
Redo the plan with the real shot count: "N shots × about N credits = N, plus pictures N, spare N. You have N." Use the right video row in your platform file (children on screen, dialogue and 1080p all cost more). With no platform file, use the kinds in `_shared/models.md` and say the numbers are fixed at the first real price.
**Q: Shot list OK?** 1. Yes, and the plan fits (Recommended) · 2. Cut shots to fit · 3. Change a shot
**Done when:** `02_build/output/shot-list.md` is approved and the plan in `STATE.md` is updated.

### 2.4 Look test · paid, small · sit-down 2
The same simple scene in 3 versions of the direction from 2.1 (for example three kinds of 2D), one image with numbered panels, made with your image model. Quote first (`spend.md`).
**Q: Which look?** 1 · 2 · 3 · none, try again (new quote)
**Done when:** one look is picked and saved.

### 2.5 Sheets · paid · STOP 1
First an options round: 3 choices per main character and main place, numbered on one sheet. They answer with a letter string, like `B, A, C`. Then one sheet each for the picks: a 16:9 image with 3 panels (full body ¾ · full body back · close-up). Places are wide plates. Props that recur get a sheet. A costume change gets its own sheet.
Quote before each batch.
**Done when:** the learner OKs every sheet. Nothing moves to frames before this.

### 2.6 Storyboard · paid, small
One image with a rough panel per beat. Then a blind read: a fresh helper who hasn't seen the script tells the story from the pictures alone. Wherever the story is lost, fix that picture.
By hand: open a new chat (or ask a friend), share only the storyboard image, and ask "what happens in this story?"
**Done when:** the blind read gets the main beat and the learner OKs it.

## Outputs
`02_build/output/`: `script-vN.md`, `shot-list.md`, look test, sheets, storyboard. Picks in `STATE.md`.

## Human check
STOP 1: every sheet approved.

## Lessons
- Each of the three remakes spent about 490 credits. Most of it went on decisions made after spending. These picks are where that's fixed.
- Props drifted between shots until they got their own sheets.
- "2D / felt / 3D" as words meant nothing to the learner. Pictures did.
