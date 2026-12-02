# manage-ai

**Your AI has been taking notes on you. Ever checked what it kept?**

You've been living in Claude Code, Codex, Copilot, Cursor. Juggling agents, spinning up worktrees, jumping between tickets. Every session left something behind: chats you'll never reopen, memories about projects you shipped months ago, rules written for a codebase that no longer exists, MCP servers you forgot you connected.

Some of it loads into every session, and stale rules still steer your AI. The rest just sits on your disk, holding old code and convos. And it's been piling up since day one.

**manage-ai is the one-stop shop for everything your AI tools saved on your machine.** See it, read it, edit it, and clear out the stale stuff — chats, memory, rules, settings, MCP connections, skills, plugins and caches.

Runs locally. Nothing leaves your machine.

![manage-ai demo](docs/demo.gif)

▶️ [Watch in full quality](docs/demo.mp4)

![Home: every AI tool on your Mac](docs/home.png)

## Run

```sh
npx manage-ai
```

Opens http://localhost:4747 in your browser. Options: `--port 5000`, `--no-open`.

macOS only for now.

### From source

```sh
npm install
npm start
```

### Demo mode

```sh
npm run demo
```

Fills a fake home folder (`/tmp/manage-ai-demo`) with made-up chats, memory and junk from every tool, then runs manage-ai on it. Your real files aren't touched, so it's safe for screenshots, videos and trying deletes.

## Supports

Claude Code · Codex · Gemini CLI · Copilot CLI · Copilot in VS Code · Cursor · Windsurf/Codeium

Also looks **inside every project and worktree** your AI tools have opened, for the rules, skills, commands, agents and settings that live there (`CLAUDE.md`, `AGENTS.md`, `.claude/skills`, `.cursor/rules`, `.github/prompts`…). It only touches those AI files, never your code.

**Duplicate add-ons.** Same skill or command copied into a bunch of repos and worktrees, drifting apart? See every copy, diff the versions, make one global, and remove the rest — with warnings before you lose the only copy of something. It flags local copies that aren't in git, so you know what's safe to toss and what your team shares. Making one global is one-click undo.

**Pick fast.** Click one radio, then shift-click another to pick everything in between. Each date section has a "Pick all" button too.

**In plain English.** Open any settings, rules or MCP file and get a short explanation under it: what it's for, what your AI can do without asking, what it connects to.

Tool definitions live in `server/tools.js` — add a tool by adding an entry.

## Safety

- Listens on `127.0.0.1` only. Nothing leaves your machine.
- Only touches files inside known AI tool folders.
- Deletes go to the macOS Trash (`~/.Trash/manage-ai`) with one-click undo.
- Edits back up the old file to `~/.manage-ai/backups` first.
- Login tokens are hidden until you click Reveal.

## Stack

Node + Hono (server) · Preact + htm (UI, no build step) · 3 dependencies.
