# AI Release Kit

**Build fast with AI, without breaking your live site. Build like an agency, without the overhead.**

Paste one prompt into any AI coding editor to add four clear release gates (`Review -> Dev -> Stage -> Production`), password-locked previews, a `/release/` Control Hub, 4 host adapters, a `$0` live payment blocker, and a 15-second rollback to your repository. Everything is **100% free and open source under the standard MIT licence**.

[![AI Release Kit: Build Fast With AI, Without Breaking Live](https://raw.githubusercontent.com/ai-release-kit/.github/main/profile/assets/hero-four-gates.png)](https://pmohacks.com/ai-release-kit/)

## Official Repositories

This GitHub organisation reserves the official **AI Release Kit** namespace for **[PMO Hacks](https://pmohacks.com)**. Active open-source repositories live under **[github.com/pmohacks](https://github.com/pmohacks)**:

| Resource | What it gives you | Licence |
|---|---|---|
| **[AI Release Kit (Full Repo)](https://github.com/pmohacks/ai-release-kit)** | Complete 4-stage kit: Step 0 Review Worker, Dev & Stage password locks with rate limiting, `/release/` Control Hub, Cloudflare / Vercel / Netlify / GitHub Actions adapters, `$0` test billing guard, 6-Stage Board, local `.github/hooks/pre-push` hook, and 19 automated security checks. | MIT ($0 forever) |
| **[Interactive Walkthrough & Direct ZIP](https://pmohacks.com/ai-release-kit/)** | Watch the 53-second explainer video, inspect the full 4-stage workflow, copy the 1-command installer, or grab the direct ZIP download. | $0 Free |
| **[PMO Hacks on GitHub](https://github.com/pmohacks)** | Open-source AI workflow kits, PMO governance structures, and practical project delivery tools. | Open Source |

## How the 4 Stages Keep AI Builds Safe

[![How the 4-Stage Release Workflow Keeps AI Builds Safe](https://raw.githubusercontent.com/ai-release-kit/.github/main/profile/assets/four-stages-grid.png)](https://pmohacks.com/ai-release-kit/)

## Quick Start (100% $0 MIT)

1. Clone **[pmohacks/ai-release-kit](https://github.com/pmohacks/ai-release-kit)** and run the non-destructive installer with your host:
   ```bash
   bash scripts/install-into-repo.sh /path/to/your-repo --host cloudflare --with-review --with-board
   ```
2. Verify all 19 security checks and 6 local push guardrails with `node tests/verify-kit.mjs` and `node scripts/test-hooks.mjs`.
3. Ask your AI coding editor to read `SKILL.md` and `AGENTS.md` so every session follows the same `Review -> Dev -> Stage -> Production` workflow.

## Contact & Channels

Questions, bug reports, or security disclosures: `hello@pmohacks.com`.

[PMO Hacks](https://pmohacks.com) · [GitHub](https://github.com/pmohacks) · [YouTube](https://www.youtube.com/@pmohacks) · [LinkedIn](https://www.linkedin.com/company/pmohacks/) · [X](https://x.com/pmohacks) · [Instagram](https://www.instagram.com/pmohacks/) · [Threads](https://www.threads.net/@pmohacks) · [Bluesky](https://bsky.app/profile/pmohacks.com)
