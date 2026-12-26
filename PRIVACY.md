# Privacy policy: CodeBunny skills

This policy covers the skills in this repository, including **ScrapeLock**. They are text instructions that Claude reads. They contain no scripts, analytics or tracking.

## The skill

- CodeBunny receives **no data** from the skill: not your site's address, not your settings, not your conversations.
- Claude runs WP-CLI commands on the WordPress site you name. Their output becomes part of your conversation with Claude, so Anthropic processes it under [its own privacy policy](https://www.anthropic.com/legal/privacy).
- Some commands show ScrapeLock's logs, which can hold visitors' **IP addresses**, User-Agents, requested addresses and, for failed sign-ins, the **usernames tried**. The skill tells Claude to show only what answers your question and not to copy it into files, messages or other tools.
- The skill never asks for passwords, API keys or tokens.

## The ScrapeLock plugin on your site

The WordPress plugin is separate software that you install yourself. It keeps its logs in your site's own database.

While protection is on, it downloads public lists of IP addresses, such as those of Google, Bing, Apple, DuckDuckGo and data centers. These requests come from your server, so the provider sees your server's IP address. They carry no data about your visitors.

Settings this skill can change, after your yes, that make the plugin download more lists:

- `trust_cloudflare`: Cloudflare's list
- `trust_bunny`: Bunny CDN's list
- `allow_ai_search` together with `verify_ai_bots`: the lists of OpenAI, Perplexity and Anthropic

The plugin also has optional features that send data to other services, such as CDN blocking, alerts and emailed reports. The skill does not use them or turn them on. All services are listed under "External services" in the plugin's [readme](https://wordpress.org/plugins/scrapelock/).

## Questions

Open an issue at https://github.com/Code-BunnyHUB/codebunny-skills/issues or use the plugin's [support forum](https://wordpress.org/support/plugin/scrapelock/).
