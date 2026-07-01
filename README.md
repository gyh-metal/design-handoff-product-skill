# Design Handoff Product Skill

A wrapper skill for turning web design work into a complete delivery loop:

1. **DESIGN**: reduce AI-plastic UI with taste review.
2. **HANDOFF**: use Figma or design specs when available.
3. **PRODUCT**: build, test, package, and publish a working website or web app.

This skill does not copy the implementation of any third-party skill. It acts as an orchestration layer that tells an AI coding agent when and how to combine design review, Figma handoff, frontend implementation, QA, and deployment checks.

## Install

```bash
npx skills add https://github.com/YOUR_GITHUB_USERNAME/design-handoff-product-skill --skill design-handoff-product --agent codex -g --copy -y
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub username after publishing the repository.

## Local Install

```bash
npx skills add . --skill design-handoff-product --agent codex --copy -y
```

Run this from the repository root.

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
