# iSHIFTx Program Setup

Version 1.2.0 · Packaged 2026-12-02

A generic workflow for turning a program document into a reviewed, verified setup in an existing iSHIFTx organization through Chrome.

## Install in ChatGPT, Claude, or Codex

Follow the product-specific steps in the [repository README](https://github.com/B2CEO/ishiftx-skill#install-in-chatgpt). It covers skill upload, browser connection, and local Codex installation.

Use the [packaged skill ZIP](https://github.com/B2CEO/ishiftx-skill/raw/refs/heads/main/dist/ishiftx-program-setup.zip) for upload interfaces. It contains one ishiftx-program-setup folder with SKILL.md and supporting resources. Installing the skill does not install a Chrome extension, sign into iSHIFTx, or grant organization permissions.

## Start with a program document

Attach the brief and ask:

> Use the ishiftx-program-setup skill. My organization is [organization] and iSHIFTx is open in Chrome profile [profile]. Extract requirements, inspect existing records, and prepare a setup plan. Do not create anything yet.

After reviewing the plan:

> Create the agreed setup using Chrome. Verify saved records and keep a setup log. Leave invitations and participant messages for later unless explicitly authorized.

To resume:

> Read this setup log, inspect its existing records, and finish the outstanding authorized work without creating duplicates.

## Files and private outputs

The instructions are in [SKILL.md](SKILL.md). Read supporting references only as the task requires. Templates in assets are for program briefs, setup plans, and logs; the user can bring an ordinary document without completing a template first.

Keep each program's documents, rosters, screenshots, receipts, and logs outside this installed skill. Share the clean package only. Product guidance is based on observations reviewed 2026-11-30; verify the current UI. Use [validation scenarios](references/validation-scenarios.md) when maintaining the workflow.
