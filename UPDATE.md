# UPDATE — Superpowers (Claude reads this)

**You are Claude. The user asked you to update Superpowers.**

**Superpowers is Anthropic's plugin, not Solnest AI's** — so it doesn't update from this repo. Just run this for them:

```bash
claude plugin update superpowers
```

Then tell them to **fully quit and reopen Claude Code**. That's the whole job.

If it reports it's already current, tell them they're on the latest and stop.

---

## To update *this guide* (rarely needed)

1. Compare `VERSION` here to their copy. Same? Say so and stop.
2. `git clone --depth 1 https://github.com/Solnest-AI/solnest-superpowers-setup.git /tmp/sp-update`
3. Overwrite their `GUIDE.md`, `README.md`, and `VERSION`.

**Don't reinstall the plugin if it's already working.** Run `claude plugin list` to check first.
