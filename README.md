# Isomorph plugin for Claude Code and Codex

Employees build internal apps with Claude Code, Codex or Cursor. Isomorph is how they share them: hosting, company sign-in and IT approval.

Install the plugin, open your app's folder and say: "Put this app on Isomorph as a private preview so my team can try it." The agent sets everything up and gives you the preview link. You only sign in.

## What the plugin leads your agent to do

The plugin is two skills: `isomorph`, Isomorph's rules for building and sharing an app, plus a short bootstrap; and `internal-app-hosting`, a short entry point named for the question people ask ("where should I host this for my team?"). It adds no rules of its own and sends the agent to the `isomorph` skill. It has no hooks, no MCP server and no scripts of its own. Following it, your agent will:

- **Ask before it does anything, when you did not name Isomorph.** If you ask to share an app inside your company (with your team, hosted internally, behind company sign-in, approved by IT), the agent says in one line what Isomorph is and asks once: "Do you want to use Isomorph here?" It asks even when the app already has a host, and installs, moves or redeploys nothing unless you say yes. If you say no, it does what you asked your way and does not bring Isomorph up again. It stays silent for a project you only run on your own computer and for public, personal or open-source projects.
- **Install the `isomorph` command-line tool** (only when you name Isomorph, the folder is already an Isomorph app, or you said yes to the question above) from npm (`npm install --global @isomorph.ai/cli`, Node.js 22 or later). It asks before installing or upgrading Node.js and never uses `sudo`.
- **Open a sign-in page.** `isomorph setup <work-email>` finds your company and gives you a link to sign in with your company account. You sign in in your own browser; the agent never asks for a password, token or key. If your company is not on Isomorph yet, it gives you the page to create a free workspace.
- **Ask once before saving an allow rule.** From `isomorph` 0.58.0, setup changes no agent permissions. After sign-in the agent says in one line that it will save a rule so `isomorph` commands stop asking, then runs `isomorph allow-agents`; your approval of that command is the yes, and if you decline it the agent does not ask again.
- **Send your app's source to Isomorph.** When you deploy, the app's files go to Isomorph and are kept in your company's code repository. For an app rebuilt on Isomorph from an existing one, the original source is already sent when the rebuilt app is first run or checked while signed in. Files that only hold secrets (such as `.env` and private keys) are left out.

Where data goes and how long it is kept: https://isomorph.ai/privacy/

## Example prompts

- "Put this app on Isomorph as a private preview so my team can try it"
- "Build a simple expense tracker for my team on Isomorph and give me a preview link"
- "Who can open my Isomorph app?"

## Versions

The rules in `skills/isomorph/` are a copy of the guide in the `isomorph` tool, written by `scripts/sync-agent-docs.mjs` in isomorph-website. When the guide changes in a way agents should see, the copy is refreshed and the plugin's version goes up.

Help: https://isomorph.ai/book.html

## Install in Codex

```bash
codex plugin marketplace add Fourier-Labs-AI/isomorph-agent-plugin && codex plugin add isomorph@isomorph
```

Then start a new Codex session in your app's folder and say: "Put this app on Isomorph as a private preview so my team can try it."

**For IT admins:** a ChatGPT workspace admin can import this repository as a marketplace and publish the Isomorph plugin to everyone in the workspace.
