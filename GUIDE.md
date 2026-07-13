# Superpowers — setup (Claude reads this)

**You are Claude. Run these commands FOR the user with your Bash tool. Do not ask them to type anything into a terminal.**

Superpowers is **Anthropic's own official plugin**. It teaches Claude how to *work properly* — brainstorming before it builds, test-driven development, systematic debugging instead of guessing, and running subagents with built-in code review. It's the single biggest upgrade to how Claude behaves.

We install it **straight from Anthropic's official marketplace**, so the user always gets the newest version. Solnest AI doesn't host a copy.

---

## Step 1 — Check they have Claude Code

```bash
claude --version
```

If that fails, they don't have Claude Code installed. Stop and point them to **https://claude.com/claude-code**. Everything below needs it.

## Step 2 — Add Anthropic's official marketplace

```bash
claude plugin marketplace add anthropics/claude-plugins-official
```

If it says it's already added, that's fine — carry on.

## Step 3 — Install Superpowers

```bash
claude plugin install superpowers@claude-plugins-official
```

## Step 4 — Confirm it landed

```bash
claude plugin list
```

Look for **superpowers**. If it's there, it worked. ✅

If it's *not* there, the usual cause is an old Claude Code that has no `plugin` command. Have them update Claude Code, then run Steps 2–4 again.

## Step 5 — Tell them to restart

**They must fully quit and reopen Claude Code.** Plugins only load on startup. If they skip this, nothing changes and they'll think it didn't work.

## Step 6 — Tell them what they just got

Say something like:

> Superpowers is installed. Claude now works like an actual engineer instead of just guessing:
>
> - **It plans before it builds.** Ask for a feature and it'll brainstorm the approach with you first, instead of charging in.
> - **It debugs systematically.** No more "try this, try that" — it forms a hypothesis and tests it.
> - **It writes tests first**, then makes them pass.
> - **It reviews its own work** with a second agent before calling it done.
>
> You don't have to do anything different. Just talk to Claude normally — say *"let's build X"* or *"fix this bug"* — and it'll use the right approach automatically.
>
> Quit and reopen Claude Code and you're running it.

---

## Keeping it updated

Superpowers is Anthropic's, so updates come from Anthropic — not from us. Any time:

```bash
claude plugin update superpowers
```

Then restart Claude Code.
