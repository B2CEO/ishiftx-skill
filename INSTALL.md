# Additional installation details

For **ChatGPT and Claude**, use the product-specific steps in the [README](README.md). This page describes the local Codex installer and manual fallback. Download the [installable skill ZIP](https://github.com/B2CEO/ishiftx-skill/releases/download/v1.2.0/ishiftx-program-setup.zip) from GitHub Releases.

Target repository: `B2CEO/ishiftx-skill`
Skill directory: `skills/ishiftx-program-setup`
Source branch: `main` · Package version: `1.2.0`

## Paste into Codex

```text
Install the ishiftx-program-setup skill from:
https://github.com/B2CEO/ishiftx-skill/tree/main/skills/ishiftx-program-setup

Use your skill-installer workflow. Keep any existing installation intact
and report if it is already installed. Verify the installed SKILL.md and
its linked resources. This is installation only; do not change iSHIFTx.
```

## Instructions for the installing AI

1. Use the skill-installer provided by your environment, reading its instructions first. Download only the stated public repository/release and select the stated skill directory. No user GitHub token is needed for public download.
2. Install into the user's configured skills directory, normally `$CODEX_HOME/skills` or `~/.codex/skills`. Resolve the actual environment; do not copy a different user's absolute paths or change `HOME`/`CODEX_HOME`.
3. If `ishiftx-program-setup` already exists, inspect and report its version. If it is already this release, no work is needed. Preserve existing content; do not delete or overwrite an installation under an install-only request. For a requested update, compare versions, preserve local edits, and apply the scoped update.
4. Verify `SKILL.md`, `agents/openai.yaml`, `references/`, and `assets/` were installed, and that local links resolve. Report the installed path and version. Use an available skill validator if useful.
5. Tell the user the skill is available on their next turn. If discovery fails, start a new chat or restart the host. Installation does not authorize opening participant records, modifying iSHIFTx, granting roles, or sending invitations.

The standard Codex helper, when available at its usual location, can perform the installation:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo B2CEO/ishiftx-skill \
  --path skills/ishiftx-program-setup \
  --ref main
```

Locate the bundled helper through the skill catalog if the environment uses a different path or Python runtime. Do not assume this command works in every chat application. The helper intentionally stops if the destination already exists.

## Fallback when no skill-installer exists

If the AI has authorized local file and network access, fetch the `main` source archive or clone that branch into a new temporary directory. Inspect its contents and copy only `skills/ishiftx-program-setup` into the host's supported skills directory. Do not overwrite existing content. This repository contains no install script or package-install hook to execute.

If the host has no local skill support, explain that limitation. Reading `SKILL.md` can provide planning guidance but does not install persistent discovery or grant Chrome control. For manual installation, download the tagged repository from GitHub and copy the same folder. The final layout is:

```text
skills/
└── ishiftx-program-setup/
    ├── SKILL.md
    ├── README.md
    ├── LICENSE
    ├── agents/openai.yaml
    ├── references/
    └── assets/
```

## Connect Chrome and start a program

Enable Chrome control using the host application's supported integration. Sign into iSHIFTx yourself and select the correct organization. Attach your program document, name the Chrome profile and organization, then invoke `$ishiftx-program-setup` with a plan or creation request. Do not provide passwords, cookies, or session tokens in the chat.

The repository [README](README.md) has ready-to-paste planning and creation prompts. Document upload can begin the planning workflow; Chrome access is necessary for inspecting and configuring the product.
