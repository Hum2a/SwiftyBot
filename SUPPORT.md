# Support

SwiftyBot is maintained by [Humza Butt](https://github.com/Hum2a) ([Hum2a/SwiftyBot](https://github.com/Hum2a/SwiftyBot)).

## Getting help

- Setup, commands, and personality list: [README](README.md)
- How to change the code: [CONTRIBUTING.md](CONTRIBUTING.md)
- Bugs and feature ideas: [GitHub issues](https://github.com/Hum2a/SwiftyBot/issues)
- Vulnerabilities and leaked credentials: [SECURITY.md](SECURITY.md)

There is no hosted demo and no support inbox. GitHub issues are the place for questions about running the bot.

## Before you open an issue

1. Confirm `.env` exists and the variable names match `.env.example`. Empty values fail at API call time.
2. Try a dry run: `python manual_bot.py --personality CONSPIRACY_THEORIST` (omit `--post`).
3. If posting fails with HTTP 429, the bot already backs off for 15 minutes. Wait before retrying.
4. Redact keys from any output you paste.

X (Twitter) write access and an OpenAI key with access to `gpt-3.5-turbo` are required. Those accounts are yours to create; this project cannot provision them.
