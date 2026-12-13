# 00 Start: your tool, film type, budget

Runs once per film. 0.1 runs once per learner, ever.

## Inputs
- The learner's words: what they want to make (a reel link, an idea, a contest).
- `_shared/spend.md` (budget part).
- `_shared/platforms/` (which platform files exist).

## Process

### 0.1 Your tool + connect · free · once ever
Skip if any film in `my-films/` already has 0.1 ticked (copy its Platform and Mode lines).

**First, look (free, no question).** List the generation tools this AI app can reach right now (image or video tools from a connector). If a Higgsfield tool is there, try its free balance check. If it answers, don't ask the full question; confirm in one line: **"Higgsfield is connected here. Use it for this film?"** 1. Yes (Recommended) · 2. No, I use another tool. Yes → Higgsfield, `with tools`, move on. No → ask the question below.

**Q: Which tool are you using to make the pictures and video?**
1. Higgsfield (Recommended: the kitchen was built and tested on it)
2. Something else (tell me which)
3. I don't have one yet

**Higgsfield** (or no tool yet → suggest Higgsfield):
- **No account** → they sign up at higgsfield.ai, or through Danney's referral link: https://higgsfield.ai/?fpr=nguyen61 . Say plainly that it's a referral link (Danney may get a reward, it costs them nothing) and that higgsfield.ai works just as well.
- **Connect** → open `SETUP.md` and walk them through the part for their app, one step at a time. The connector needs a paid Higgsfield plan; say so before they start. Only the Claude app route has been checked on a real connect; say so for the others. If a screen doesn't match, ask what they see. Don't guess menu names.

**Something else:** look for `_shared/platforms/<their tool>.md`.
- Say once, plainly: "The kitchen was built and tested on Higgsfield. On <tool> it works, but by hand unless someone has added and tested a platform file."
- If this app already has a live tool for their platform (an official connector they added), use it. Otherwise don't set one up from guesses.

**Then pick the mode and write it in `STATE.md`:**
| Mode | When | How paid steps work |
|---|---|---|
| `with tools` | a generation tool for their platform answers in this app | you check the price, quote, wait for yes, then make it |
| `by hand · platform file` | no live tool, but `_shared/platforms/<tool>.md` exists | you give prompt, model and settings from the file; they check the price on screen, say yes, press Generate, tell you the result and the cost |
| `by hand · no file` | no live tool and no platform file (they sign in on their tool's own site; you don't need its address) | you give the prompt and the **kind** of model (`_shared/models.md`); they read the model name and price off their screen and tell you; you record it under **Prices seen** and do the budget sum; then they say yes and press Generate |

**Safety:** only ever point to a platform's official connector or sign-in page. Never ask for a password, code, API key or token in chat or in a file, and tell the learner not to paste one. They sign in themselves.

Hold these answers until 0.2 makes the film folder, then write them first. (A later film copies them from an earlier film's `STATE.md`.)

**Done when:** `Platform`, `Platform file`, `Mode` and `Unit` are known and written in `STATE.md` at 0.2, and the free check answered (with tools) or the learner is signed in on their platform (by hand).

### 0.2 Film type · free

**Q: What are you making?**
1. A remake of a reel I like (Recommended if they shared a link)
2. My own film (an idea, no reel to copy)
3. A prompt battle (a contest entry the platform renders)

Then make the film folder: copy `_templates/project/` to `my-films/<short-name>/`, set **Kind**, and paste the checklist from `_shared/kinds/<kind>.md`.

**Done when:** the film folder exists with its checklist.

### 0.3 Budget · free
Ask the budget question from `_shared/spend.md`, with its four choices, in the unit of their platform. Then show a first plan that fits: length, clip count, model, spare. It's a rough guess; it gets redone at 2.3 (real shot count) and 3.2 (real prices).

**Q (after the plan): Does this plan work?**
1. Yes, go (Recommended)
2. Make it shorter and cheaper
3. Change the budget

**Done when:** Budget, Spent, Left and Plan are filled in `STATE.md`.

## Outputs
- `my-films/<name>/STATE.md` with kind, budget, plan and checklist.

## Human check
The learner said yes to the plan. Nothing is made yet, and nothing is paid yet.

## Lessons
- Budget first. In three of the five films, the costly calls came after the spending started.
- Learners who join without an account start here. Don't assume one.
- Don't assume Higgsfield either. Ask which tool, and be honest about what's tested.
