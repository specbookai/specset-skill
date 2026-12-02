# Specset plugin

Specset is a construction document platform. This plugin lets Claude and Codex work with your Specset organization: search specifications, drawings, submittals, RFIs, and project documents, set up projects, manage submittals, RFIs, and closeout data, and chat with project agents.

Full documentation: [Use Specset from Claude](https://docs.specset.com/docs/claude-plugin) and [Use Specset from Codex](https://docs.specset.com/docs/chatgpt-codex).

## Install

```
# Claude Code
/plugin install specset --marketplace specsetai/specset-plugins

# Codex
codex plugin marketplace add specsetai/specset-plugins
codex plugin add specset@specset-plugins
```

## What it includes

- **MCP connector.** Connects to Specset's hosted MCP server at `https://app.specset.com/mcp`. Its retrieval tools are read-only, except `uploadFile`, which adds a file you attach to your Specset organization. Its tools are available after a one-time sign-in: in Claude Code, run `/mcp`, choose `specset`, and authenticate; Codex and the Claude app ask you to connect it. Sign in to Specset in your browser and choose the organization the connection may use; the grant covers only that organization.
- **Skills.** `/specset` skills for search, projects, submittals, RFIs, closeout, design-review issues, organization administration, and the in-project agent.

## The Specset CLI

The skills drive the `@specset/cli` command-line tool for workflows the MCP tools don't cover, such as uploading and downloading files on your computer and making changes to records. If the `specset` command isn't installed, the core skill installs it with `npm install -g @specset/cli` (Node.js 22 or later) and signs you in with `specset login` in your browser, or `specset login --device` in a remote session. The CLI stores its own credentials locally; the agent never sees them. The skills ask before any command that changes Specset data.

## Data and privacy

The connector sends requests only to Specset's hosted server at `app.specset.com`. The CLI is installed from the npm registry. It sends requests to Specset's API (`app.specbook.ai`, Specset's original domain, unless you sign in to another Specset host) and moves file contents directly to and from Specset's Google Cloud Storage (`storage.googleapis.com`) through short-lived signed URLs. See the [privacy policy](https://specset.com/privacy) and [terms of service](https://specset.com/terms). For help, contact [support@specset.com](mailto:support@specset.com).

## Maintainers

This folder is the source template for the bundle published with `@specset/cli` and mirrored to `specsetai/specset-plugins`. `yarn nx run cli:package` stages it under `apps/cli/publish/plugin/specset` and copies the canonical `apps/cli/skills` tree into it. Keep skill changes in `apps/cli/skills`; don't hand-edit a staged copy or the mirror.
