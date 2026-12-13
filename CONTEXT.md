# VibeFilm Kitchen · CONTEXT (the front door)

The front door for the AI. Read this, then open **only** the file for the step you're on.

## Find where you are
1. Find the learner's film folder (`my-films/<film-name>/`). Open its `STATE.md`.
   - No film folder yet → go to **00 Start**. The folder is made at 0.2 from `_templates/project/` (create `my-films/` if it's missing).
2. In `STATE.md`, the first unticked line is the next checkpoint. Open that step's card below.
3. Read `_shared/rules.md` once per chat. Read `_shared/spend.md` before any paid checkpoint.

## Where to go
| Step | Open | Also read | Skip |
|---|---|---|---|
| 00 Start | `00_start/CONTEXT.md` | `_shared/spend.md` (budget part) · after 0.2: `_shared/kinds/<kind>.md` | every other step |
| 01 Gather | `01_gather/CONTEXT.md` | `_shared/kinds/<kind>.md` | `examples/` unless stuck |
| 02 Build | `02_build/CONTEXT.md` | `_shared/spend.md`, your platform file (picture rows) | video rows |
| 03 Shoot | `03_shoot/CONTEXT.md` | `_shared/spend.md`, your platform file, `_shared/models.md` | 01, 02 cards (read their output files instead) |
| 04 Edit | `04_edit/CONTEXT.md` | — | platform and model files |
| 05 Publish | `05_publish/CONTEXT.md` | `_templates/project/LOOK-BACK.md` | everything else |
| Stuck or curious | `examples/README.md` | — | — |

`<kind>` is the film type saved in `STATE.md`: `remake`, `prompt-battle` or `original`.
"Your platform file" is `_shared/platforms/<platform>.md`, named in `STATE.md`. With `Platform file: none`, prices come from **Prices seen** in `STATE.md` and the kind of model from `_shared/models.md`.

## How every step works
- One checkpoint at a time. Ask its questions as multiple choice, recommended answer first, plus "something else".
- Save each answer to `STATE.md` the moment it's given. Save made files to the step's `output/` folder in the film folder.
- A paid checkpoint stops for a price quote and the learner's yes. Always.
- The learner's kind file says which checkpoints to skip.
- A step reads the output of earlier steps, never later ones.

## The three sit-downs (what the learner sees)
| Sit-down | Checkpoints | Credits |
|---|---|---|
| 1 · Design | 0.1 – 2.3 | free |
| 2 · Picks | 2.4 – 3.1 | small |
| 3 · Review | 3.2 – 5.2 | most of the budget |
