# 00 Start: account, film type, budget

Runs once per film. 0.1 runs once per learner, ever.

## Inputs
- The learner's words: what they want to make (a reel link, an idea, a contest).
- `_shared/spend.md` (budget part).

## Process

### 0.1 Account + connect · free · once ever
First try a free Higgsfield tool (the balance check). If it answers, tick 0.1 and move on without asking. Also skip if any film in `my-films/` already has 0.1 ticked.

**Q: Do you have a Higgsfield account?**
1. Yes, and it's connected to this AI app
2. Yes, but not connected yet
3. No, not yet

- **No** → they sign up at Higgsfield. Danney's referral link: https://higgsfield.ai/?fpr=nguyen61 . Say plainly that it's a referral link and that higgsfield.ai works just as well. Then go to "connect".
- **Connect** → open `SETUP.md` (root of the kitchen) and walk them through the part for their app, one step at a time. The connector needs a paid Higgsfield plan; say so before they start.
  - Only the Claude app route has been checked on a real connect. For the others, tell them it's not yet checked.
  - If a screen doesn't match, ask them what they see. Don't guess menu names.
- The learner signs in themselves. Never ask for a password or code in chat.

**Done when:** a Higgsfield tool answers (the balance shows). Or, if this app can't connect, the learner is signed in on higgsfield.ai and you switch to by-hand mode (see the skill). Write the mode in `STATE.md`.

### 0.2 Film type · free

**Q: What are you making?**
1. A remake of a reel I like (Recommended if they shared a link)
2. My own film (an idea, no reel to copy)
3. A prompt battle (a contest entry the platform renders)

Then make the film folder: copy `_templates/project/` to `my-films/<short-name>/`, set **Kind**, and paste the checklist from `_shared/kinds/<kind>.md`.

**Done when:** the film folder exists with its checklist.

### 0.3 Budget · free
Ask the budget question from `_shared/spend.md`, with its four choices. Then show a first plan that fits: length, clip count, model, spare. It's a rough guess; it gets redone at 2.3 (real shot count) and 3.2 (real prices).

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
