# Magpie handbook

Magpie is a local service and desktop control centre for compatible AI providers. It connects API accounts, local servers, and official provider CLIs, routes requests, and explains the resulting activity. Your tools supply the prompts; Magpie has no chat screen.

This handbook covers four jobs: **understand how it works, learn how to use it, fix issues, and troubleshoot your installation**. The pages are also checked into `docs/wiki` so you can read them offline and review documentation changes alongside code.

## Choose a starting point

| Your goal                       | Read this                             |
| ------------------------------- | ------------------------------------- |
| Understand the architecture     | [How it works](https://github.com/ChristianRelf/Magpie/wiki/How-it-works)       |
| Find a practical workflow       | [How to use Magpie](https://github.com/ChristianRelf/Magpie/wiki/How-to-use)    |
| Install and run a first request | [Getting started](https://github.com/ChristianRelf/Magpie/wiki/Getting-started) |
| Something is broken             | [Troubleshooting](https://github.com/ChristianRelf/Magpie/wiki/Troubleshooting) |
| Report or implement a fix       | [Fixing issues](https://github.com/ChristianRelf/Magpie/wiki/Fixing-issues)     |

## Install and operate

- [Installation and updates](https://github.com/ChristianRelf/Magpie/wiki/Installation-and-updates): packages, checksums, upgrades, startup problems, removal.
- [Desktop guide](https://github.com/ChristianRelf/Magpie/wiki/Desktop-guide): every screen and everyday maintenance.
- [Provider setup](https://github.com/ChristianRelf/Magpie/wiki/Provider-setup): connection types, identifiers, endpoints, verification.
- [Claude Code](https://github.com/ChristianRelf/Magpie/wiki/Claude-Code): authentication, tool-disabled generation, allowance reporting.
- [Codex CLI](https://github.com/ChristianRelf/Magpie/wiki/Codex-CLI): explicit agent requests and reported account history.
- [Gemini CLI](https://github.com/ChristianRelf/Magpie/wiki/Gemini-CLI): login, agent execution, and quota limitations.
- [Saved sign-ins](https://github.com/ChristianRelf/Magpie/wiki/Saved-sign-ins): separate credentials and profile workflows introduced in 0.1.3.
- [Routing and fallback](https://github.com/ChristianRelf/Magpie/wiki/Routing-and-fallback): selection, policy precedence, and safe retries.
- [Usage and limits](https://github.com/ChristianRelf/Magpie/wiki/Usage-and-limits): charts, provenance, resets, costs, and exports.
- [Settings and storage](https://github.com/ChristianRelf/Magpie/wiki/Settings-and-storage): defaults, directories, environment, backups.
- [Security and permissions](https://github.com/ChristianRelf/Magpie/wiki/Security-and-permissions): trust boundaries, scopes, retention.

## Integrate and develop

- [API reference](https://github.com/ChristianRelf/Magpie/wiki/API-reference): endpoints, request fields, errors, and query parameters.
- [Streaming and tools](https://github.com/ChristianRelf/Magpie/wiki/Streaming-and-tools): SSE, terminal events, tools, cancellation.
- [CLI reference](https://github.com/ChristianRelf/Magpie/wiki/CLI-reference): installation, commands, flags, stdin, and scope behaviour.
- [SDK and MCP](https://github.com/ChristianRelf/Magpie/wiki/SDK-and-MCP): TypeScript examples and a stdio client template.
- [Development and testing](https://github.com/ChristianRelf/Magpie/wiki/Development-and-testing): build dependencies and focused checks.
- [Release maintenance](https://github.com/ChristianRelf/Magpie/wiki/Release-maintenance): packaging, signing, verification, and release gates.
- [Wiki maintenance](https://github.com/ChristianRelf/Magpie/wiki/Wiki-maintenance): edit, check, stage, and publish these pages.
- [FAQ and glossary](https://github.com/ChristianRelf/Magpie/wiki/FAQ): short answers and terminology.

## Versions and evidence

Documentation baseline: **published v0.1.3**, checked on **2026-10-08**. This release includes saved authentication profiles and the refined desktop. Older v0.1.2 installations do not offer the separate Codex/saved Claude profile workflows. Source builds and local working copies can differ from published releases. Check the actual app and harness versions before treating a missing control as a bug.

The [release list](https://github.com/ChristianRelf/Magpie/releases) identifies available installers. The [implementation record](https://github.com/ChristianRelf/Magpie/blob/main/docs/STATUS.md) distinguishes implemented behaviour, automated fixtures, and live/manual verification. An adapter existing in code does not certify every account or CLI version.

Examples use the default `http://127.0.0.1:7878` endpoint. Substitute your actual port. Shell blocks marked `bash` assume Bash; use the PowerShell example in [Getting started](https://github.com/ChristianRelf/Magpie/wiki/Getting-started) on Windows. `MODEL_ID`, `ACCOUNT_ID`, and similar uppercase names are placeholders, not usable credentials or discovered models.

## Need help?

Use [Troubleshooting](https://github.com/ChristianRelf/Magpie/wiki/Troubleshooting) before deleting data or repeatedly executing paid requests. A route preview does not run inference. A real generation request can consume allowance or money, even when used to diagnose a problem.

For a bug, follow the [report template](https://github.com/ChristianRelf/Magpie/wiki/Fixing-issues#write-a-useful-issue) and open [GitHub Issues](https://github.com/ChristianRelf/Magpie/issues). For sensitive security problems, follow the [security policy](https://github.com/ChristianRelf/Magpie/blob/main/SECURITY.md). Never include active credentials or an unreviewed copy of the application data directory.
