# CodeBunny skills

Agent skills by [CodeBunny](https://profiles.wordpress.org/codebunnyhube/) for Claude and other AI agents that read `SKILL.md`.

## ScrapeLock

Helps you configure, check and troubleshoot the free [ScrapeLock](https://wordpress.org/plugins/scrapelock/) WordPress plugin on a site where it is already active. ScrapeLock refuses AI training crawlers (GPTBot, ClaudeBot, CCBot, Bytespider), content scrapers and fake Googlebots on the server.

CodeBunny makes both this skill and the ScrapeLock plugin. Both are free, with no paid version.

### What you need

- A WordPress site where ScrapeLock is active. The skill does not add or update plugins; you manage them in wp-admin.
- [WP-CLI](https://wp-cli.org/) access to the site, for example in its folder or in a container.

### Examples

- "Block AI training bots on my WordPress site but keep AI search."
- "Is ScrapeLock working? Check a fake Googlebot, the real one and a normal visitor."
- "What has ScrapeLock blocked this week?"
- "A customer says they are blocked. Their IP is 203.0.113.5. Why?"
- "We are being scraped right now. What can we do?"

### What it runs

The skill is two text files of instructions: [SKILL.md](scrapelock/skills/scrapelock/SKILL.md) and [reference.md](scrapelock/skills/scrapelock/reference.md). It has no scripts, hooks, MCP servers or background tasks. Claude runs these WP-CLI commands on the site you name:

- **To read:** `wp plugin is-active scrapelock`, and `wp scrapelock` with `status`, `check`, `log`, `blocked`, `reputation`, `attacks`, `ai-referrals`, `emergency status`, `settings get`, `settings set --dry-run`, `wizard` and `rules`.
- **To change something, each time only after your yes:** `wp scrapelock` with `settings set`, `settings undo`, `wizard --apply --only=...`, `block`, `unblock` and `emergency on` or `off`.

It is told not to add or update plugins, edit server or WordPress configuration files, reload the web server, use CDN or CrowdSec features, send reports, or ask for passwords or API keys.

### What it sends and downloads

The skill itself sends and downloads nothing. The output of the commands, which can include visitors' IP addresses, becomes part of your conversation with Claude.

The ScrapeLock plugin on your site downloads public lists of IP addresses, for example Google's and Bing's, to tell real crawlers from fakes. Some settings this skill can change make it download more lists. Details are in the [privacy policy](PRIVACY.md).

### Get the skill

This repository is a Claude Code plugin marketplace named `codebunny`, and the plugin is `scrapelock`. Claude Code's [documentation](https://code.claude.com/docs/en/discover-plugins) explains how to add a marketplace and a plugin from it.

### Troubleshooting

- **"scrapelock is not a registered wp command":** the plugin is not active on that site, or WP-CLI is looking at another WordPress folder. Check with `wp plugin list`.
- **Claude blocked or changed something by mistake:** `wp scrapelock settings undo` puts back the previous settings, and `wp scrapelock unblock <ip>` lifts a block.
- **Anything else:** open an [issue](https://github.com/Code-BunnyHUB/codebunny-skills/issues) or ask in the plugin's [support forum](https://wordpress.org/support/plugin/scrapelock/).

The plugin's source code: [Code-BunnyHUB/ScrapeLock-WP](https://github.com/Code-BunnyHUB/ScrapeLock-WP).

## License

GPL-2.0-or-later, as ScrapeLock.
