# infra-windows-config

At session start, read the [repository instructions](.github/copilot-instructions.md).
`.github/` is authoritative for setup conventions and documentation updates.

## Find applicable guidance

- For each target path, apply **all** matching `applyTo` scopes in `.github/instructions/*.instructions.md`, including overlaps.
- Match task intent to `.github/prompts/*.prompt.md`, roles to `.github/agents/*.agent.md`, and [skill descriptions](.github/skills/) to `.github/skills/*/SKILL.md`. Discovery is not permission to execute. Respect approval gates and require explicit user invocation for `disable-model-invocation: true`.
- Use available equivalents for Copilot tools. Without native subagents, follow the relevant Markdown directly within the same limits.
- Resolve references relative to the containing file. Check supporting docs and tooling, including `.github/scripts/` if present. Skip absent optional resources; report missing or unreadable required guidance before dependent work.

## Work in this repository

- Trace [bootstrap.ps1](bootstrap.ps1) into [setup/](setup/). Check the [README](README.md), [app catalog](docs/APP-LIST.md) and [profile matrix](docs/PROFILES.md) for affected documentation.
- Use [example settings](settings.example.json), not local machine data. Prefer static PowerShell checks. Bootstrap can elevate; get approval before running setup, even with `-DryRun`.
