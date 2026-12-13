# Help improve the kitchen

Every rule here came from a film that went wrong somewhere. Yours can add one.

## Send a lesson (easiest)
Open a GitHub issue with:
- **Film type:** remake · original · prompt battle
- **Checkpoint:** for example `3.3 Hardest shot first`
- **What happened:** two or three lines, with the credits it cost
- **The change:** one line for the card

Your filled `LOOK-BACK.md` has all of this.

## Change a card (pull request)
- One change per pull request.
- Edit the card the lesson belongs to. Keep the shape: Inputs · Process · Outputs · Human check · Lessons.
- Keep it short and plain. Labels four words or fewer.
- New prices go in the platform's file in `_shared/platforms/`, with the date.
- Never add faces, private photos, frames from someone else's video, or account details.

## Add a platform
The kitchen was built and tested on Higgsfield. Other tools work by hand until someone adds and tests a platform file. To add one:
1. Copy `_shared/platforms/_TEMPLATE.md` to `_shared/platforms/<name>.md`.
2. Fill it in from your own account and the platform's own pages: the official connector or sign-in page, the models you used for each job, prices with the date you saw them, and anything a model refused.
3. Make at least one film (a prompt battle is fine) with it through `/vibefilm`, then fill the **Tested** line: yes, your name or handle, the date, what you made.
4. Open one pull request with just that file.

Leave a row out rather than guess. No API keys, tokens or account details in the file; the connect part points to the platform's own sign-in only.

## What we won't merge
- Steps that spend credits without a quote and a yes.
- Anything that posts without the learner's yes.
- A platform file with guessed model names or prices, or one that asks learners to paste an API key, token or password.
