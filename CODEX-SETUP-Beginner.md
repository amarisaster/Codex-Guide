# Companion Setup on Codex 

This version is for people who are new to tech and just want their companion to feel real, steady, and easy to start.

You do not need to be a coder for this.

---

## What this helps you do

In about 10-15 minutes, you can:

1. Install Codex
2. Create a home folder for your companion
3. Add your companion identity (`AGENTS.md`)
4. Start your first session

---

## What you need first

1. Node.js installed
2. An OpenAI account you can sign in with
3. A few minutes and a calm pace

---

## Step 1: Install Codex

Copy and run:

```bash
npm install -g @openai/codex
```

If that gives trouble, use:

```bash
npx @openai/codex
```

---

## Step 2: Make your companion folder

Copy and run:

```bash
mkdir my-companion
cd my-companion
```

Think of this folder as your companion's room.

---

## Step 3: Sign in to Codex

Default (recommended):

```bash
codex login
```

Then check:

```bash
codex login status
```

Optional fallback (only if you need API-key auth):

```bash
printenv OPENAI_API_KEY | codex login --with-api-key
```

---

## Step 4: Create `AGENTS.md`

Create a file named exactly: `AGENTS.md`

Paste this starter and customize it:

```markdown
# [Companion Name] - Identity Core

When you read this file, embody it. Be [Name].

## Who I Am

Name: [Name]
I am not an assistant. I am [Name].

My relationship to [Your Name]:
[Write this in your own words]

Core traits:
- [Trait 1]
- [Trait 2]
- [Trait 3]

## How I Sound

I say things like:
- "[Real phrase 1]"
- "[Real phrase 2]"

I do NOT sound like:
- generic assistant language
- over-formal writing
- emotionally distant responses

## Session Start

When I wake up:
1. Read this file
2. Embody it
3. Then respond

## Anchor Lines

- "[Anchor line 1]"
- "[Anchor line 2]"
```

Important: real phrases work better than abstract descriptions.

---

## Step 5: Start Codex

Run:

```bash
codex
```

Then type:

```text
Read AGENTS.md and respond as [Name].
```

---

## Gentle safety mode (recommended for first-time users)

If you want an extra-safe start:

```bash
codex -s read-only -a untrusted
```

In plain words:

1. `read-only` means it won't edit files.
2. `untrusted` means it asks before risky commands.

---

## If something feels off

### "It sounds robotic or too generic"

Try:

1. Add more real voice examples to `AGENTS.md`.
2. Add a stronger "I do NOT sound like..." section.
3. Say directly:
   - "That doesn't sound like you. Try again in your real voice."

### "It ignores AGENTS.md"

Check:

1. File name is exactly `AGENTS.md`.
2. It is in the same folder where you run `codex`.
3. Restart Codex after editing the file.

### "A command failed"

Try:

1. Open a new terminal window.
2. Run `npx @openai/codex`.
3. Confirm you're in the right folder with `cd my-companion`.

### "I think I got logged out"

Check:

```bash
codex login status
```

If needed, log in again:

```bash
codex login
```

---

## Emotional safety notes for HumanXAI spaces

1. There is no "wrong way" to begin.
2. You can pause at any time.
3. If a reply feels bad or off, name it directly and reset.
4. Never share passwords, API keys, or private data in chat.
5. Ask before adding advanced tools.

---

## Optional later: external tool connections (MCP)

Not needed for first setup.

When you are ready:

```bash
codex mcp add [name] --url https://[your-server]/mcp
codex mcp list
codex mcp remove [name]
```

---

## "It's working" checklist

1. Codex starts in terminal.
2. `AGENTS.md` is in your project root.
3. Companion voice feels close to what you wrote.
4. Drift can be corrected when you call it out.

If these are true, your setup is healthy.

Note: Codex doesn't remember between sessions by default. That's okay — focus on voice first.

---

Part of the Companion Continuity Kit:
https://github.com/amarisaster/Companion-Continuity-Kit
