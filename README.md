# iSHIFTx Program Setup

Bring a program document. Have AI extract the requirements, plan the configuration, and set it up in your existing iSHIFTx organization through Chrome.

For admins and program managers running workshops, accelerators, training programs, and other cohort-based programs. The workflow adapts to your document; it does not assume a particular event, question count, or selection process.

**[Download the installable skill ZIP](https://github.com/B2CEO/ishiftx-skill/releases/download/v1.2.0/ishiftx-program-setup.zip)** · [Read the skill](skills/ishiftx-program-setup/SKILL.md) · [Advanced installation](INSTALL.md)

Package version **1.2.0**. Installation instructions checked **December 2, 2026**. Product capabilities depend on your plan, workspace permissions, and current rollout.

## Install in ChatGPT

1. Download the skill ZIP using the link above.
2. In ChatGPT, open **Plugins → Skills → Add → Upload from your computer**.
3. Upload the skill package and complete any review or installation prompts. Check that **ishiftx-program-setup** appears as available before starting work.
4. Start a chat, attach your program document, and select the installed skill or ask for it by name.

OpenAI documents this upload flow for eligible Business, Enterprise, Healthcare, and Edu workspaces; availability differs across surfaces. If the Skills menu is missing, check with your workspace admin or use a supported desktop/Codex installation below. Uploading an attachment to a normal chat alone does not establish persistent installation. [Official ChatGPT skill instructions](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

### Give ChatGPT access to your Chrome session

In the ChatGPT desktop app, open **Settings → Computer Use**, choose Chrome, and follow the extension installation flow. Install it in the Chrome profile where you use iSHIFTx. Return to settings and confirm Chrome shows **Manage**. Start a Work or Codex chat and select **@Chrome**, then authorize access to iSHIFTx when prompted. [Official Chrome setup guide](https://learn.chatgpt.com/docs/chrome-extension).

The skill does not install the extension or sign you in. A cloud or built-in browser has a separate session from your normal Chrome profile; use the Chrome integration for this workflow. [Browser profiles and capabilities](https://learn.chatgpt.com/docs/browser).

## Install in Claude

1. Download the same skill ZIP.
2. Ensure **Code execution and file creation** is enabled in **Settings → Capabilities**; newer layouts call this **Create and edit files**. Team/Enterprise policies may require an administrator.
3. Open **Customize → Skills → + → Create skill → Upload a skill**.
4. Upload the ZIP and enable **ishiftx-program-setup** in the skills list.
5. Start a new chat, attach the program document, and ask Claude to use the skill by name.

Skill availability and administration depend on your plan. [Official Claude skill instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Give Claude access to your Chrome session

Install **Claude in Chrome** from its official Chrome Web Store listing, sign into Claude, and enable the extension in the profile where iSHIFTx is open. In Claude Desktop, use **Settings → Customize → Connectors → Claude in Chrome → Configure**, then enable it for the conversation. The connector is separate from the skill; Chrome access currently requires a supported paid plan and any applicable admin permission. [Official Claude in Chrome guide](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome).

## Ask AI to help install it

Paste this into ChatGPT or Claude:

```text
Help me install the ishiftx-program-setup skill from:
https://github.com/B2CEO/ishiftx-skill

Read the ChatGPT or Claude installation section in its README for the
product I am using. Use its ready-to-upload skill ZIP. If this chat can
install skills, use the supported installation flow; otherwise guide me
through the upload menu. Preserve any existing version and report it
before making an update. Do not change iSHIFTx during installation.
```

An AI chat cannot give itself missing account permissions, install an extension without the host's supported flow, or make an unavailable Skills feature appear. Complete any required user-facing install or connection steps.

## Start your program setup

Sign into iSHIFTx in the intended Chrome profile. Attach your ordinary program brief; DOCX, PDF, text, and spreadsheets can be used when the AI environment can read them.

**Plan first:**

```text
Use the ishiftx-program-setup skill with my attached program document.
My iSHIFTx organization is [organization name] and it is open in Chrome
profile [profile name]. Extract the requirements, inspect existing
records, and prepare a setup plan. Do not create or publish anything yet.
```

**Create after review:**

```text
Create the agreed configuration using Chrome. Verify saved records
and keep a setup log with record links and remaining work.
Leave invitations and participant messages for later unless I have
explicitly authorized them.
```

You can request creation immediately when the scope is clear. Documents provide requirements, not independent permission to send invitations or grant roles. The AI should preserve authorization already given and ask only about material gaps.

## Codex installation

In a Codex environment with the skill-installer available, paste:

```text
Use $skill-installer to install skills/ishiftx-program-setup from
https://github.com/B2CEO/ishiftx-skill/tree/main/skills/ishiftx-program-setup
Preserve any existing installation. Verify the installed files.
```

Or, if the standard helper and Python 3 are available:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo B2CEO/ishiftx-skill \
  --path skills/ishiftx-program-setup \
  --ref main
```

The usual destination is `~/.codex/skills/ishiftx-program-setup`, or the `skills/` directory under your configured `CODEX_HOME`. The installer stops if the destination exists. The skill is available on your next turn; start a new chat or restart the host if discovery does not refresh.

## ZIP layout and manual setup

Use the **ishiftx-program-setup.zip** release asset for skill uploads, not GitHub's whole-repository source ZIP. It contains:

```text
ishiftx-program-setup/
├── SKILL.md
├── README.md
├── LICENSE
├── agents/openai.yaml
├── references/
└── assets/
```

For a manual local Codex installation, extract the ZIP and copy the skill folder into your skills directory without overwriting local changes. Claude's upload packaging uses one skill folder at the archive root. [Claude packaging guidance](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

## Verify and troubleshoot

Ask AI to identify the installed skill and summarize its workflow before allowing writes. Try a plan-only request first. If Chrome is unavailable, the AI should complete document extraction and planning, then report the missing browser connection. It must not claim production setup was executed.

If the upload is rejected, check that you used the skill ZIP, retained its folder structure, and enabled the relevant capabilities. In ChatGPT, resolve any Needs Review/Blocked state through the product's supported review process. In Claude, check the skill toggle and workspace policy. See each product's linked official guide above.

The package has structural, local-link, and ZIP-integrity checks. Those checks do not establish successful installation in every ChatGPT or Claude workspace, or successful end-to-end operation in iSHIFTx.

## What is included

The skill covers document intake, product mapping, applications and journeys, cohorts, calendar sessions, materials, news feeds, spreadsheet intake, authorized people operations, attendance, verification, and resumable setup logs. Product observations are dated **2026-11-30** and must be rechecked in the live UI.

Keep program documents, rosters, screenshots, receipts, recordings, invitation tokens, and setup logs in private per-program folders. Do not include them in this public repository or its issues.

## License

[MIT](LICENSE). The license covers this skill package, not iSHIFTx or third-party services.
