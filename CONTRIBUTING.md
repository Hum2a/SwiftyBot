# Contributing to SwiftyBot

Thanks for taking a look. SwiftyBot is a small Python project maintained by [Humza Butt](https://github.com/Hum2a). Issues and pull requests are welcome.

Please read the [Code of Conduct](CODE_OF_CONDUCT.md) before participating.

## What to change

Useful contributions include clearer personality prompts, scoring tweaks that stay easy to explain, and fixes for duplicate detection or rate-limit handling. Please do not add posting schedules, extra social networks, or new dependencies unless the change is small and discussed in an issue first.

## Setup

1. Fork [Hum2a/SwiftyBot](https://github.com/Hum2a/SwiftyBot) and clone your fork.
2. Use Python 3.8 or newer.
3. `python -m venv .venv` and activate it.
4. `pip install -r requirements.txt`
5. `cp .env.example .env` and fill in your own keys. Never commit `.env`.

You can generate a tweet without posting:

```bash
python manual_bot.py --personality TRENDING
```

`python bot.py` posts to the account whose tokens are in `.env`. Use a test account.

## How the pieces fit

| File | Role |
| --- | --- |
| `bot.py` | Automatic loop: fill the queue, post one tweet, wait 13–38 minutes |
| `manual_bot.py` | Interactive or one-shot generation, optional `--post` |
| `tweet_generator.py` | OpenAI Chat Completions (`gpt-3.5-turbo`, SDK 0.28) |
| `tweet_selector.py` | Scoring, duplicate checks, `tweet_queue.json` |
| `mode_switcher.py` | Rewrites the active personality list inside `tweet_selector.py` |
| `queue_manager.py` | Inspect, reorder, or clear the queue |
| `config.py` | Credentials and the 14 system prompts |
| `utils.py` | Timestamped stdout logging |

`mode_switcher.py switch` edits `tweet_selector.py` in place. If you change that file by hand, keep the `personality_types = ...` lines the switcher looks for, or update both together.

`config.py` defines `MIN_TWEET_INTERVAL` and `MAX_TWEET_INTERVAL` (1–3 hours). The automatic loop does not use them. It calls `SwiftieBot.get_random_interval`, which sleeps a random time between 13 and 38 minutes. The commented interval variables in `.env.example` are not read by the code.

Activity is printed to the terminal. Posted tweets are appended to `Tweeted_tweets.txt`. Each generation batch is appended to `All_generated_tweets.txt`. The queue lives in `tweet_queue.json`. Those files are gitignored. There is no `log.txt` writer.

## Pull requests

- Open a pull request against `master` using the template.
- Describe the behaviour you changed. A short before/after of a command is enough.
- Leave application code style as it is (4-space Python, no formatter configured).
- Do not commit secrets, `Tweeted_tweets.txt`, `All_generated_tweets.txt`, or `tweet_queue.json`.

## Reporting issues

Use the bug or feature templates. Security reports go through [SECURITY.md](SECURITY.md), not a public issue.
