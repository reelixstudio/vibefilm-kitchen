# Set up: install and connect

You need two things: the kitchen on your computer, and your image and video tool. This page covers **Higgsfield**, the tested path. On another tool you don't need a connector: be signed in on its site, and at step 0.1 the kitchen switches to by-hand mode ([platforms](_shared/platforms/)). Never paste an API key, token or password into the chat.

For Higgsfield, connect it to your AI app. The connect steps below follow Higgsfield's own help pages (read 2026-12-12). If a screen looks different, Higgsfield's page wins:
- Help center: https://higgsfield.ai/creator-hub/help-center/integrations/how-do-i-connect-higgsfield-to-ai-agent
- Connector page: https://higgsfield.ai/mcp

**Before you start:** Higgsfield's page says the connector needs an active **paid** Higgsfield plan. No API key is needed. You sign in through your browser, never in the chat.

## 1. Get the kitchen
```bash
git clone https://github.com/reelixstudio/vibefilm-kitchen.git
```
For Claude Code, also add the command:
```bash
mkdir -p ~/.claude/skills && cp -R vibefilm-kitchen/skill/vibefilm ~/.claude/skills/
```

## 2. Connect Higgsfield

### Claude (app or claude.ai)
*Status: checked on a real connect, 2026-12-12. An account that was already connected answered Higgsfield tools from the Claude desktop app. The "add" steps weren't re-run on a fresh account.*
1. Settings → **Connectors** → **Add custom connector**.
2. Name: `Higgsfield`. URL: `https://mcp.higgsfield.ai/mcp`
3. Click **Connect**, then sign in and allow access in the window that opens.
4. Check that Higgsfield shows in your connectors list.

Shortcut: the "Add Higgsfield to Claude" button on https://higgsfield.ai/mcp opens this with the URL filled in.

### Claude Code (terminal)
*Status: not yet checked.*
Higgsfield's page gives two routes:
- **Plugin** (inside Claude Code):
  ```
  /plugin marketplace add higgsfield-ai/skills
  /plugin install higgsfield@higgsfield
  ```
- **Their command-line tool:**
  ```bash
  npm i -g @higgsfield/cli
  higgsfield auth login
  ```
  The login finishes in your browser.

If you also use the Claude app with the connector above, Claude Code may already see it.

### ChatGPT
*Status: not yet checked.*
1. Open the **Plugins** directory in ChatGPT, or go to https://higgsfield.ai/mcp and choose **Add Higgsfield plugin**.
2. Find Higgsfield → **Add** → sign in and allow access.

Higgsfield notes that audio generation isn't available in ChatGPT. To reset: Settings → Plugins → Higgsfield.

### Codex
*Status: not yet checked. Higgsfield's help page says it doesn't cover Codex yet.*
Codex can use MCP servers. Add a server with the URL `https://mcp.higgsfield.ai/mcp` in Codex's MCP settings, then sign in when it asks. If you get it working, please share the exact steps in a "lesson from my film" issue.

### Any other app
Use **by-hand mode**: sign in at higgsfield.ai, and the kitchen gives you each prompt to paste there yourself. Or paste `starter-prompt.md` into the app.

## 3. Check it works
Type `/vibefilm`. At step 0.1 it tries a free Higgsfield check. If that answers, you're connected and it moves on.

If it says "Authorization with the MCP server failed": disconnect Higgsfield, then connect again.

## Help us check these
Only the Claude app route has been checked so far. If you set up on a fresh account in any app, open a "a step confused me" issue, even if it worked, and say which app and what you saw.
