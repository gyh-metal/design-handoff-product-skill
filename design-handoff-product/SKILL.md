---
name: design-handoff-product
description: Use when building, redesigning, polishing, validating, or deploying websites and web apps where visual quality, Figma fidelity, frontend implementation, responsive QA, and publishable delivery matter; especially when the user mentions Taste Skill, Figma MCP, Build Web Apps, DESIGN, HANDOFF, PRODUCT, AI-plastic UI, ugly pages, design restoration, or making a site others can open.
---

# Design Handoff Product

## Core Rule

Run website work as a product delivery loop, not a code-only task:

1. **DESIGN**: Use a taste/design review skill such as `design-taste-frontend` to judge visual quality, hierarchy, spacing, imagery, and whether the page feels like a real product.
2. **HANDOFF**: If the user provides a Figma link, design file, screenshot, or explicit design spec, use the relevant Figma/MCP skill before implementation. If no Figma source exists, state that Figma is not applicable and continue from source materials.
3. **PRODUCT**: Use a frontend builder/debugging workflow such as `build-web-apps:frontend-app-builder` and `build-web-apps:frontend-testing-debugging` for implementation, responsive QA, interaction checks, and deployment packaging.

## Operating Checklist

1. Confirm the real business goal, audience, and page outcome before designing.
2. Read project docs, existing files, assets, and user-provided materials before inventing structure.
3. Design with real content and real images whenever available; avoid decorative filler and AI-plastic layouts.
4. Build the usable screen first, not a generic landing-page shell, unless the user explicitly wants a pure marketing page.
5. Keep regulated domains conservative and avoid unsupported claims.
6. Validate locally before saying the page is done.
7. Package for deployment in the simplest reliable form for the platform.
8. After publishing or packaging, verify the public or preview URL and asset rendering.

## Website QA

Before final delivery, check:

1. Page loads without blank screen or framework error overlay.
2. Key images render, are upright, and are not awkwardly cropped.
3. Mobile and desktop layouts do not overlap or clip text.
4. Primary actions, forms, navigation, and language toggles work if present.
5. Asset references exist, or the deployment package embeds assets when the host may lose relative paths.
6. Public-facing wording avoids overclaims, sensitive data leaks, and unapproved contact details.

## Deployment Preference

For static sites deployed through drag-and-drop hosts:

1. Prefer a clean folder or zip containing only used files.
2. If images disappear on Netlify Drop or similar hosts, create a single-file `index.html` with CSS, JS, and images embedded as data URLs.
3. Do not publish publicly without explicit user confirmation.
4. Treat backend dashboards, billing, account settings, domains, and production deploys as approval-sensitive.

## Final Response Shape

When finishing, report:

1. What was completed.
2. Which files or URL changed.
3. How it was validated.
4. What workflow, paths, or pitfalls should be reused next time.
