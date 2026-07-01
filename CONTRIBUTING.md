# Contributing

Thanks for considering a contribution.

## Good Contributions

1. Clearer wording in `SKILL.md`.
2. Better cross-platform install instructions.
3. More realistic QA checks for design-to-deploy workflows.
4. Compatibility notes for additional agents or skill managers.

## Before Opening A Pull Request

1. Do not include private client data, local paths, emails, phone numbers, credentials, screenshots, or unpublished project materials.
2. Do not copy third-party skill source text into this repository.
3. Keep this skill as an orchestration wrapper.
4. Run a local install test:

```bash
npx skills add . --skill design-handoff-product --agent codex --copy -y
npx skills use . --skill design-handoff-product
```

On Windows PowerShell, use `cmd /c npx ...` if script execution is blocked.
