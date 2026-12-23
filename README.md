# Weppa skills

Deploy and operate your Weppa apps, websites and automations from Claude: status, logs, domains,
backups and account-scoped actions. This repository is the Weppa plugin for Claude Code (also for
Codex, Cursor and any agent compatible with [Agent Skills](https://agentskills.io)): the `use-weppa`
skill plus the [Weppa](https://weppa.co) MCP server (`https://mcp.weppa.co/mcp`).

With the `use-weppa` skill, your agent can:

- tell you how your apps are doing, read their logs and find out why one is down;
- restart, pause, resume and scale down an app;
- take a protected backup and give you a link to download your data;
- connect your domain and publish your Weppa Site;
- prepare what you confirm in Weppa: create, delete, restore, duplicate or scale up.

## What the plugin connects to and sends

- **One connection only:** the Weppa MCP server at `https://mcp.weppa.co/mcp`, over HTTPS, signed in with OAuth.
  You sign in in your browser, choose the account and the permission («Operar», which allows making
  changes, is preselected; you can choose «Solo mirar», read-only) and authorize. No API key is needed.
- **Links for you to confirm:** the skill gives you links to `visor.weppa.co`, where you confirm in
  your browser what deletes data or costs money.
- **No local credentials, no third parties:** the plugin does not read keys, tokens or environment
  variables from your machine, and it sends no data to third parties.
- **Only your authorized account:** the tools act only inside the Weppa account you authorized, with
  the permission you granted. Your agent never sees the value of your secrets and never touches
  another account.

Do not paste passwords, keys or codes into the agent chat: they are not needed. You can see and
revoke every access at https://visor.weppa.co/agent/tokens.

## The easiest way: let your agent install it

Copy this into your agent:

> Connect me to Weppa following the instructions at https://visor.weppa.co/agent-setup/prompt.md.
> Do all the setup you can and only guide me through the steps that need me.

Your agent installs the skill and the MCP server with the commands below and only asks you to sign
in to Weppa and authorize.

## The Weppa MCP server

- Name: `weppa`
- Transport: Streamable HTTP
- URL: `https://mcp.weppa.co/mcp`
- Authentication: OAuth, no API key.

## Install

### Claude Code

The plugin installs the skill and the MCP server in one step:

```sh
claude plugin marketplace add weppa-cloud/skills
claude plugin install weppa@weppa
```

Then, in Claude Code, type `/reload-plugins` (or open a new session), then `/mcp`, pick
`plugin:weppa:weppa` and sign in. Do not use `npx skills` or `claude mcp add` for Weppa: the plugin
already brings both.

### Codex, Cursor, OpenCode, VS Code and others

First the skill:

```sh
(cd "$(mktemp -d)" && npx -y skills@1.7.4 add weppa-cloud/skills --skill '*' --yes --global)
```

With a pinned version and an empty folder, `npx` does not pick up a `skills` package from your project.

Then the MCP server, in your agent's configuration. Sign-in starts on its own the first time the
agent uses Weppa, or with your tool's login command.

**Codex:**

```sh
codex mcp add weppa --url https://mcp.weppa.co/mcp
codex mcp login weppa
```

**Cursor** (`~/.cursor/mcp.json`, inside `mcpServers`):

```json
"weppa": { "url": "https://mcp.weppa.co/mcp" }
```

**VS Code** (GitHub Copilot):

```sh
code --add-mcp '{"name":"weppa","type":"http","url":"https://mcp.weppa.co/mcp"}'
```

**OpenCode** (`~/.config/opencode/opencode.json`, inside `mcp`), then `opencode mcp auth weppa`:

```json
"weppa": { "type": "remote", "url": "https://mcp.weppa.co/mcp", "enabled": true, "oauth": {} }
```

### Without installing anything

If your agent cannot install skills (for example, Claude on the web or ChatGPT), connect only the
MCP server: it serves the same skill at `skill://use-weppa/SKILL.md`, byte for byte as in this
repository.

## Update

- **Claude Code:** `claude plugin marketplace update weppa` and `claude plugin update weppa@weppa`, or
  turn on marketplace auto-update in `/plugin` → Marketplaces.
- **`npx skills`:** run the command above again, as is.

Each plugin version says which skill it ships: `.claude-plugin/plugin.json` carries the version
(`0.3.25`) and the digest of `skills/use-weppa/SKILL.md` (`sha256:7f0e4dd977e1338c12008d5763d59948f6f3d3d953f40297d58946751812c03c`). It is the same digest
the MCP server announces for `skill://use-weppa/SKILL.md`: if they match, you have the same skill.

## Quick test

With the MCP server connected, ask your agent:

- «How are my apps doing?»
- «My app is down: check what is going on.»
- «Back up my app.»

If it answers that it has no permission (401), sign in to the `weppa` MCP server again. If an
action is denied (403) with «Solo mirar», authorize again with «Operar».

## Contents

| Path | What it is |
|---|---|
| `skills/use-weppa/SKILL.md` | The skill (in Spanish) |
| `.mcp.json` | The Weppa MCP server for the plugin (OAuth, no keys) |
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin and marketplace |
| `.cursor-plugin/` | Cursor plugin |
| `evals/scenarios.md` | The flows we certify |

## Español

Skill y plugin para que tu agente opere las apps de tu cuenta de Weppa por el MCP de Weppa
(`https://mcp.weppa.co/mcp`), con OAuth y sin claves. La skill `use-weppa` está en español. Para instalar, usa los
mismos comandos de arriba.

- El plugin solo se conecta a `https://mcp.weppa.co/mcp`; no lee claves de tu equipo ni envía datos a terceros, y
  actúa solo en la cuenta que autorizaste.
- No pegues contraseñas, claves ni códigos en el chat del agente: no hacen falta. Ves y revocas cada
  acceso en https://visor.weppa.co/agent/tokens.
- Para actualizar con `npx skills`, vuelve a correr el comando de arriba, tal cual.

## License

[Apache-2.0](LICENSE). Version 0.3.25.
