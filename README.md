<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.svg">
    <img src="docs/images/hero-light.svg" alt="Banana Labs, plugins for Claude Code. Add the marketplace once, then install the plugins you need, starting with BananaMigrator." width="100%">
  </picture>
</p>

<p align="center">
  <img alt="Claude Code plugin marketplace" src="https://img.shields.io/badge/Claude%20Code-plugin%20marketplace-FFE600?labelColor=2b2b31">
  <a href="plugins/bananamigrator"><img alt="BananaMigrator. version" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fgetbananalabs%2FBananaLabs%2Fmain%2Fplugins%2Fbananamigrator%2F.claude-plugin%2Fplugin.json&query=%24.version&label=BananaMigrator.&color=FFE600&labelColor=2b2b31"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-FFE600?labelColor=2b2b31"></a>
</p>

<p align="center">
  <a href="#plugins">Plugins</a> |
  <a href="#install">Install</a> |
  <a href="#bananamigrator">BananaMigrator.</a> |
  <a href="#privacy">Privacy</a> |
  <a href="#documentation-and-support">Documentation</a> |
  <a href="#contribute">Contribute</a>
</p>

**Banana Labs** publishes plugins for [Claude Code](https://code.claude.com). This repository is the marketplace they come from: add it once, then install the plugins you want. It is public, so anyone can add it.

## Plugins

| Plugin | What it does | Install |
|---|---|---|
| [**BananaMigrator.**](plugins/bananamigrator) | Moves a site off Framer onto your own hosting: an exact copy, the project source, 13 checks that the copy matches the original, form flows, snapshots and change reports. | `bananamigrator@bananalabs` |

Each plugin lives in `plugins/<name>/` with its own README. Skills are namespaced under the plugin's name, so the BananaMigrator. skill runs as `/bananamigrator:migrate`.

## Install

Add the marketplace:

```bash
claude plugin marketplace add getbananalabs/BananaLabs
```

Install a plugin:

```bash
claude plugin install bananamigrator@bananalabs
```

Then open a Claude Code session and run `/bananamigrator:migrate`. The skill works with the BananaMigrator. command line tool, which Banana Labs provides to customers on request, see [The tool](#the-tool).

### Updates

Auto-update is off by default for a marketplace you added yourself. Turn it on under **Marketplaces** in `/plugin`, or update when you want the latest version:

```bash
claude plugin update bananamigrator@bananalabs
```

## BananaMigrator.

BananaMigrator. moves a site off Framer onto your own hosting. It pulls the published site as an exact copy, extracts the project source through the Framer Server API and verifies by machine that the copy matches the original. The site keeps being edited in Framer and can be pulled again at any time.

| | |
|---|---|
| **Mirror** | An exact copy of the published site: pages, runtime modules, images with all variants, fonts, CMS data, icons, robots, sitemap and the 404 page |
| **Dump** | The project source: code files, CMS, styles, the node tree of every page and component with its texts, redirects |
| **Verify** | 13 checks at 3 widths that the copy matches the original, plus form flows run by the site's own client code |
| **Export** | Hands the copy to the repository of the target site |
| **Snapshots** | The site as of a date, locally or in S3-compatible storage, and a report of what changed since the last pull |

The skill `/bananamigrator:migrate` walks a Claude Code session through the whole procedure, from the site configuration to the verification before and after the DNS cutover, and reads the tool's reports and findings for you.

### How a site travels

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/how-a-site-travels-dark.svg">
  <img src="docs/images/how-a-site-travels-light.svg" alt="Mirror pulls the published Framer site into an exact copy, export hands it to your hosting, and dump pulls the project source through the Server API. Verify compares the original with the local copy and later with the deployed copy, using 13 checks at 3 widths and form flows. After a PASS, you make the DNS cutover." width="100%">
</picture>

`verify` compares the copy with the original twice: on your machine, and again on your hosting before the DNS cutover. A single failed check fails the run. The tool deploys nothing, publishes nothing and never writes to Framer.

### The tool

The skill drives the BananaMigrator. command line tool. The tool is not public: Banana Labs provides it to customers on request, so [ask through the helpdesk](https://helpdesk.twogether.one/submit) to get access. It needs Node 22 or newer, pnpm and Playwright's Chromium, plus a Framer Server API key (paid Framer plans) when you want the project source as well as the copy. The [documentation](docs/bananamigrator.md) covers the setup, every command and the 13 checks.

## Privacy

Everything runs on your machine. The tool reads your published site, your Framer project with your own key and the hosting you point it at. Snapshots leave your machine only when you push them to your own storage. Nothing is sent to Banana Labs: there is no telemetry, no analytics, no account and no update check. The details are in the [privacy policy](docs/privacy.md).

## Documentation and support

- [BananaMigrator. documentation](docs/bananamigrator.md)
- [Support](https://helpdesk.twogether.one/submit) for a problem or a question
- [Privacy policy](docs/privacy.md)
- [Terms of service](docs/terms.md)

## Contribute

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to report a problem, check a change and work with an AI agent.

## License

Released under the [MIT License](LICENSE).

**Trademarks:** Claude, Claude Code and Framer are trademarks of their owners. They are used here only to say which products the plugins work with. Banana Labs is not affiliated with Anthropic or Framer.

---

© 2026 🍌 [Banana Labs](https://bananalabs.twogether.one), a [Twogether.One](https://www.twogether.one) company.
