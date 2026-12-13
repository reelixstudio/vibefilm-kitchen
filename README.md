# VibeFilm Kitchen

Make a short AI film, step by step, inside the budget you pick.

The kitchen is a set of folders an AI reads to guide you. It asks you one question at a time, shows you the price before anything costs credits, and saves where you are so you can stop and pick up later.

It comes from five films made live at **VibeFilm**, a weekly Saturday session run by Danney Trieu: three remakes of reels, one prompt battle, and one original animated film. Every rule in here cost credits to learn.

**Built and tested on Higgsfield.** Other tools work by hand until someone adds and tests a platform file for them ([how to add one](CONTRIBUTING.md#add-a-platform)).

[![Watch the 49-second walkthrough](media/walkthrough-poster.jpg)](media/walkthrough.mp4)

*How it works in 49 seconds: one film, from the reel you love to the lesson you leave for the next person. Click to watch.*

## Your first 10 minutes
1. **Get the kitchen** (2 min):
   ```bash
   git clone https://github.com/reelixstudio/vibefilm-kitchen.git
   ```
   No git? Use **Code → Download ZIP** on this page and unzip it.
2. **Add the command** (1 min). For Claude Code:
   ```bash
   mkdir -p ~/.claude/skills && cp -R vibefilm-kitchen/skill/vibefilm ~/.claude/skills/
   ```
3. **Connect your tool** (5 min): for Higgsfield, follow [SETUP.md](SETUP.md) for your app. Another tool: just be signed in on its site; the kitchen guides you by hand.
4. **Start** (2 min): open the `vibefilm-kitchen` folder in Claude Code and type `/vibefilm`. It asks which tool you use and checks the connection, then asks what you're making:
   - a remake of a reel you like
   - your own film
   - a prompt battle

   Pick one. Next comes your budget. Nothing costs credits until you say yes to a price.

Using ChatGPT or another AI app? Skip step 2. Open `starter-prompt.md`, copy it and paste it into a new chat.

## What you can make
- **A remake:** your own version of a reel you love.
- **An original film:** your own idea.
- **A prompt battle:** a contest entry the platform renders from your prompt.

## The steps
```
00 Start ─► 01 Gather ─► 02 Build ─► 03 Shoot ─► 04 Edit ─► 05 Publish
```
You'll sit down three times: **Design** (free), **Picks** (a few credits), **Review** (most of your budget).

## Start
**Claude Code or the Claude app (with files):** see "Your first 10 minutes" above, and [SETUP.md](SETUP.md) for connecting Higgsfield.

**ChatGPT, Gemini or any other AI:** open `starter-prompt.md`, copy it, and paste it into a new chat. Keep your progress file and paste it back in when you return.

## What you need
- An image and video tool. **Higgsfield** on a paid plan is the tested path, connected to your AI app ([SETUP.md](SETUP.md); step 00 walks you through it). On another tool the kitchen gives you prompts to run yourself, and you read it the price on your screen.
- Credits. You set the budget in step 00. As a guide on Higgsfield: about 150 for a short film, 300 for a 30–45 s film, under 20 for a prompt battle.
- An editor for the cut (CapCut, Premiere, DaVinci or similar).

## Referral link
Step 00 suggests signing up for Higgsfield through **Danney's referral link** (`https://higgsfield.ai/?fpr=nguyen61`). If you use it, Danney may get a reward from Higgsfield. It costs you nothing extra. You can sign up at higgsfield.ai directly instead; the kitchen works the same either way.

## Folders
| Folder | What's in it |
|---|---|
| `CLAUDE.md`, `CONTEXT.md` | the AI's front door: which step, which file |
| `SETUP.md` | install the kitchen and connect Higgsfield, per app |
| `00_start/` … `05_publish/` | one card per step: questions, inputs, price, "done when" |
| `_shared/` | the rules, spending, what each job needs, the three film types |
| `_shared/platforms/` | one file per tool: connect, models, prices with a date. `higgsfield.md` is tested; `_TEMPLATE.md` to add yours |
| `_templates/project/` | your film's progress file and look-back |
| `skill/vibefilm/` | the `/vibefilm` command |
| `examples/` | the five films as worked examples: one folder each, with the recipe, the look-back, the prompts and a few final images |
| `media/` | the walkthrough video and its poster |
| `my-films/` | your films (made for you; not shared) |

## Good to know
- Nothing is posted without your yes.
- Prices change. The kitchen checks the live price before it asks for your yes.
- Your films stay in `my-films/`, which is ignored by git.

## Help improve it
Found a better way? See `CONTRIBUTING.md`. Got stuck on a step, or learned something making your film? Open an issue; there's a short form for each.

## Licence
MIT. See `LICENSE`.
