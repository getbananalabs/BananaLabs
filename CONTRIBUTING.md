# Contributing

Thank you for helping with the Banana Labs marketplace. Bug reports, ideas and pull requests are all welcome.

## Report a problem

Write to the [helpdesk](https://helpdesk.twogether.one/submit) or open an [issue](https://github.com/getbananalabs/BananaLabs/issues) and include:

- the plugin and its version, as `claude plugin list` shows it,
- for BananaMigrator., the tool version from `package.json`, the site name, the command you ran and the console output,
- `out/<site>/verify/report.json` or `flows.json`, when it exists,
- what you expected and what happened.

Never attach your `.env` file or an API key. A security problem goes to the helpdesk instead of a public issue.

## Change a plugin

| Path | What it holds |
|---|---|
| `.claude-plugin/marketplace.json` | The marketplace and the list of its plugins |
| `plugins/<name>/.claude-plugin/plugin.json` | The plugin manifest: name, version, description and links |
| `plugins/<name>/skills/` | The skills, one folder with a `SKILL.md` each |
| `plugins/<name>/README.md` | The plugin's own page |
| `docs/` | The user guide, the privacy policy and the terms |

Check the manifests and skills before you open a pull request:

```bash
claude plugin validate .
claude plugin validate plugins/bananamigrator
```

To try a change in Claude Code, add your clone as a marketplace. If you added the marketplace from GitHub before, remove it first with `claude plugin marketplace remove bananalabs`.

```bash
claude plugin marketplace add ./BananaLabs
claude plugin install bananamigrator@bananalabs
```

A change that users notice raises `version` in the plugin's `plugin.json`, so Claude Code offers it as an update.

Texts are in American English. Use an en dash or rewrite the sentence instead of an em dash, and keep the trailing dot of product names in prose, as in BananaMigrator.

## Work with an AI agent

If you use Claude Code, Codex, Copilot or another coding agent, point it at this file and at the plugin's `README.md` and `SKILL.md` before it changes anything, and have it run `claude plugin validate` on what it touched. You are responsible for the change you submit, whoever wrote it.

To have Claude Code move a site for you, you don't need this repository: install BananaMigrator. as described in the [README](README.md#install), ask for the tool through the [helpdesk](https://helpdesk.twogether.one/submit) and run `/bananamigrator:migrate`.
