# Design Handoff Product Skill

A wrapper skill for turning web design work into a complete delivery loop:

1. **DESIGN**: reduce AI-plastic UI with taste review.
2. **HANDOFF**: use Figma or design specs when available.
3. **PRODUCT**: build, test, package, and publish a working website or web app.

This skill does not copy the implementation of any third-party skill. It acts as an orchestration layer that tells an AI coding agent when and how to combine design review, Figma handoff, frontend implementation, QA, and deployment checks.

## Requirements

1. Node.js 18+ with `npx` available.
2. A skills-compatible agent such as Codex.
3. Optional companion capabilities for best results: taste/design review, Figma MCP, frontend app building, and rendered frontend testing.

This skill is Markdown-only and has no OS-specific scripts, shell assumptions, binary dependencies, or local path requirements. It is intended to work on Windows, macOS, and Linux.

## Install From GitHub

```bash
npx skills add https://github.com/YOUR_GITHUB_USERNAME/design-handoff-product-skill --skill design-handoff-product --agent codex -g --copy -y
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub username after publishing the repository.

### Windows PowerShell note

If PowerShell blocks `npx.ps1`, run the same command through `cmd`:

```bat
cmd /c npx skills add https://github.com/YOUR_GITHUB_USERNAME/design-handoff-product-skill --skill design-handoff-product --agent codex -g --copy -y
```

### Install for multiple agents

```bash
npx skills add https://github.com/YOUR_GITHUB_USERNAME/design-handoff-product-skill --skill design-handoff-product --agent '*' -g --copy -y
```

## Local Install And Test

```bash
npx skills add . --skill design-handoff-product --agent codex --copy -y
npx skills list -a codex --json
npx skills use . --skill design-handoff-product
```

Run this from the repository root.

On Windows PowerShell, use:

```bat
cmd /c npx skills add . --skill design-handoff-product --agent codex --copy -y
cmd /c npx skills list -a codex --json
cmd /c npx skills use . --skill design-handoff-product
```

## When To Use

Use this skill when you want an AI agent to:

1. Redesign an ugly or generic page.
2. Turn a Figma design into a working frontend.
3. Build a site that can actually be opened by other people.
4. QA images, layout, mobile behavior, assets, and deployment packaging.
5. Avoid stopping at "code runs locally" when the real goal is a polished public product.

## Recommended Companion Skills

This wrapper is most useful when your agent also has tools or skills for:

1. Taste/design review.
2. Figma MCP or Figma inspection.
3. Frontend app building.
4. Rendered frontend testing and deployment debugging.

## Compatibility Notes

1. The skill itself is platform-neutral because it is only `SKILL.md` plus metadata.
2. Installation depends on the `skills` CLI and the target agent's skill directory permissions.
3. `skills use --agent codex` may try to launch an interactive agent process; if the host blocks process spawning, use `skills use . --skill design-handoff-product` to verify the skill prompt instead.
4. If global install fails because of permissions, install project-locally first and then fix the user-level skill directory permissions separately.

## Publishing Checklist

Before publishing this repository:

1. Run a sensitive-info scan for personal paths, emails, phone numbers, client names, and credentials.
2. Run local install from the repository root.
3. Run `skills list` and confirm `design-handoff-product` appears.
4. Run `skills use` and confirm the generated prompt includes the full `SKILL.md`.
5. Confirm `.agents/`, `skills-lock.json`, `.env`, and local test artifacts are not committed.
6. Add a real GitHub username to the install command after creating the repository.

## Suggested Repository Settings

1. Repository name: `design-handoff-product-skill`
2. Visibility: public if you want distribution, private if you are still testing.
3. Default branch: `main`
4. Topics: `codex`, `skills`, `figma`, `frontend`, `web-design`, `deployment`, `ai-workflow`
5. Description: `A Codex skill wrapper for design review, Figma handoff, frontend implementation, QA, and deployment.`

## Monetization Ideas

This repository does not generate income by GitHub traffic alone. GitHub does not pay for views or stars. Practical monetization paths are:

1. Use the repository as a portfolio artifact for website and AI-workflow delivery services.
2. Offer custom landing-page or web-app build packages.
3. Sell private templates, prompts, or workflow bundles.
4. Offer consulting for teams that want AI-assisted design-to-deploy workflows.
5. Add a sponsor link or contact channel once there is real usage.

## Public Version Notes

This public version intentionally avoids:

1. Personal file paths.
2. Client names or private project details.
3. Emails, phone numbers, QR codes, or credentials.
4. Copies of third-party skill source text.

## License

Choose a license before publishing publicly. MIT is a simple default for this kind of workflow wrapper.
