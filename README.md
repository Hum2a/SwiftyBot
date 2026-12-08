# SwiftyBot

**Satirical tweets, written by a model and posted on your schedule.**

[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenAI](https://img.shields.io/badge/OpenAI-gpt--3.5--turbo-412991)](https://platform.openai.com/)

SwiftyBot generates short, over-the-top posts with [OpenAI](https://openai.com/) and can publish them with [Tweepy](https://www.tweepy.org/). You pick a voice — a Taylor Swift stan, a doomsday prepper, a tech futurist, and eleven others — or let the automatic loop score a batch, keep the better lines, and post one every so often.

The jokes are meant to sound ridiculous on purpose. Run it on an account you control.

## Contents

- [Features](#features)
- [Personalities](#personalities)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Scoring](#scoring)
- [Project structure](#project-structure)
- [Configuration](#configuration)
- [Rate limits](#rate-limits)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- **Fifteen voices.** Fourteen written personalities, plus a trending hot-take generator.
- **Scored drafts.** Length, hashtags, emoji, capitals, and a couple of irony cues decide what is worth keeping.
- **A local queue.** Good tweets wait in `tweet_queue.json` so a slow API hour does not mean an empty timeline.
- **Duplicate checks.** Text already stored in `Tweeted_tweets.txt` is skipped. Queue cleanup can stay offline.
- **Two ways to run.** `bot.py` posts on its own. `manual_bot.py` lets you read a draft before it goes out.
- **Mode switch.** Limit generation to Swift fans, socio-political voices, or both.

There is no hosted demo. Everything runs on your machine.

## Personalities

Defined in `config.py` as system prompts. Numbers match `manual_bot.py` and `mode_switcher.py list`.

### Taylor Swift fans

| # | Name | Voice |
| --- | --- | --- |
| 1 | `OBSESSED_TEEN` | All-caps devotion, too many emoji, every lyric memorised |
| 2 | `FEMINIST_SWIFTIE` | Everything is the patriarchy, terminology slightly wrong |
| 3 | `CONSPIRACY_SWIFTIE` | Hidden messages in lyrics, aimed at you |
| 4 | `CHRONICALLY_ONLINE_FAN` | Stan dialect, chart arguments, invented streaming numbers |
| 5 | `TOXIC_STAN` | Attacks anyone who criticises her, especially men |
| 6 | `MIDDLE_AGED_SWIFTIE` | Gen Z slang worn a size too small |
| 7 | `DELUSIONAL_SUPERFAN` | Sure that Taylor reads their tweets |

### Socio-political

| # | Name | Voice |
| --- | --- | --- |
| 8 | `CONSPIRACY_THEORIST` | Lizard people, chemtrails, random capitals |
| 9 | `TECH_BRO_FUTURIST` | Mars by last year, blockchain in every sentence |
| 10 | `PSEUDO_INTELLECTUAL` | Long words, unread philosophers, “studies show” |
| 11 | `DOOMSDAY_PREPPER` | The milk aisle is how it begins |
| 12 | `CORPORATE_SHILL` | Multinationals have feelings |
| 13 | `ARMCHAIR_EXPERT` | An authority after five minutes of search |
| 14 | `NOSTALGIC_BOOMER` | Everything was better, and louder, back then |

### Special

| # | Name | Voice |
| --- | --- | --- |
| 15 | `TRENDING` | A ridiculous take on whatever is current. Uses its own prompt in `generate_trending_tweet`, not `SYSTEM_PROMPTS`. |

`mode_switcher.py switch` only changes which of the fourteen prompts `tweet_selector.py` samples. Trending tweets are still added alongside that sample (see [Configuration](#configuration)).

## Tech stack

- Python 3.8 or newer
- [openai](https://github.com/openai/openai-python) `0.28` (Chat Completions, model `gpt-3.5-turbo`)
- [Tweepy](https://www.tweepy.org/) `4.14` against the X API v2 `create_tweet` endpoint
- `python-dotenv` for `.env`
- `python-dateutil` (installed with the rest; the bot itself uses the standard-library clock)

## Getting started

### Prerequisites

- Python 3.8+
- An [OpenAI API key](https://platform.openai.com/api-keys) that can call `gpt-3.5-turbo`
- An [X developer app](https://developer.x.com/) with user tokens that are allowed to post. The code still uses the variable names `TWITTER_*`.

### Install

```bash
git clone https://github.com/Hum2a/SwiftyBot.git
cd SwiftyBot
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env`. Leave the names as they are and put your own values after the `=`. Do not commit this file.

```bash
TWITTER_API_KEY=
TWITTER_API_SECRET=
TWITTER_ACCESS_TOKEN=
TWITTER_ACCESS_TOKEN_SECRET=
TWITTER_BEARER_TOKEN=

OPENAI_API_KEY=
```

`TWITTER_BEARER_TOKEN` is loaded in `config.py`. Posting uses the consumer key, consumer secret, access token, and access-token secret. A bearer token alone cannot post as a user.

Where the keys come from:

1. Create a project and app in the X developer portal and generate the user access token and secret (read and write).
2. Create a secret key under OpenAI API keys. It is shown once.

### Run

Preview a tweet and do not post it:

```bash
python manual_bot.py --personality TECH_BRO_FUTURIST
```

Post on a loop (this writes to the account in `.env`):

```bash
python bot.py
```

Stop the loop with Ctrl+C. The process sleeps between posts, so it has to stay running.

## Usage

### Automatic mode

```bash
python bot.py
```

On each cycle the bot:

1. Drops queued lines that already appear in `Tweeted_tweets.txt`.
2. If the queue is empty, asks OpenAI for a batch of five tweets from the active personalities (and one trending tweet in that batch).
3. Keeps lines that score at least 9.0 and are not duplicates.
4. Posts the next queued tweet, or the best of a fresh batch if the queue is still empty.
5. Waits a random **13 to 38 minutes**, then repeats.

A failed post retries after 5 minutes. A rate limit waits 15 minutes. See [Rate limits](#rate-limits).

### Manual mode

```bash
python manual_bot.py
python manual_bot.py --personality 8
python manual_bot.py --personality CONSPIRACY_THEORIST
python manual_bot.py --personality TECH_BRO_FUTURIST --post
python manual_bot.py --personality random
python manual_bot.py --personality trending
```

With no arguments, `manual_bot.py` opens a small menu: generate, list personalities, or quit. `--post` sends the draft immediately. Without it, nothing is published.

### Switching which voices are sampled

`switch` rewrites a few lines in `tweet_selector.py`. Commit that edit if you want the mode to stick for everyone else.

```bash
python mode_switcher.py list
python mode_switcher.py switch --mode taylor
python mode_switcher.py switch --mode socio
python mode_switcher.py switch --mode all
python mode_switcher.py sample --mode socio --count 5
```

`sample` calls OpenAI and prints drafts. It does not post. The default count is 3.

### Queue

```bash
python queue_manager.py show
python queue_manager.py remove --index 3
python queue_manager.py clear
python queue_manager.py reorder
python queue_manager.py clean
```

`remove --index` is 1-based, matching the numbers printed by `show`. `reorder` sorts by score, highest first. `clean` compares the queue with `Tweeted_tweets.txt`. Pass `--api-credentials` only if you intentionally want a live lookup; the flag takes secrets on the command line, so the local file check is the one to use day to day.

## Scoring

`score_tweet` in `tweet_selector.py` starts at 0:

| Signal | Effect |
| --- | --- |
| Length 100–240 characters | +10 |
| Shorter than 100 | `length / 10` |
| Longer than 240 | `(280 - length) / 4` |
| Each hashtag | −10 |
| 1–4 emoji | +5 |
| Each emoji past 4 | −2 |
| 1–3 fully capitalised words | +5 |
| An ellipsis (`...`) | +3 |
| Both `!` and `?` | +3 |

`score_and_queue_tweets` keeps a tweet when the total is at least **9.0** (the default, also `SwiftieBot.min_score`) and the text is not already queued or previously posted. Ties are fine; the highest score is what gets picked when a fresh batch has to be posted at once.

## Project structure

```text
SwiftyBot/
├── bot.py                 # automatic poster
├── manual_bot.py          # menu and one-shot generation
├── tweet_generator.py     # OpenAI calls
├── tweet_selector.py      # score, dedupe, queue
├── mode_switcher.py       # list / switch / sample
├── queue_manager.py       # queue CLI
├── config.py              # env vars and system prompts
├── utils.py               # stdout log lines
├── requirements.txt
├── .env.example
└── tweet_queue.json       # local queue (gitignored once it has data)
```

Files the bot creates and git ignores:

| File | Contents |
| --- | --- |
| `Tweeted_tweets.txt` | Timestamp, personality, and text of each successful post |
| `All_generated_tweets.txt` | Each generation batch, with score breakdowns |
| `tweet_queue.json` | Drafts waiting to be posted |

`utils.log_activity` prints to the terminal. It does not write `log.txt`.

## Configuration

Personality text, the default prompt (`OBSESSED_TEEN`), and `MIN_TWEET_INTERVAL` / `MAX_TWEET_INTERVAL` live in `config.py`.

Those two interval constants (1 hour and 3 hours) are not what `bot.py` sleeps on. The loop uses `SwiftieBot.get_random_interval` (13–38 minutes). The commented `MIN_TWEET_INTERVAL` lines in `.env.example` are not loaded. To change the wait, edit `get_random_interval` in `bot.py`.

Generation settings in `tweet_generator.py`: model `gpt-3.5-turbo`, `max_tokens=100`, `temperature=0.9`, and a hard request to stay under 280 characters with no hashtags and no wrapping quotes.

`tweet_selector.generate_multiple_tweets` builds `count` personality tweets (default 5) and then appends one `TRENDING` tweet. `mode_switcher` changes only the personality list those five are drawn from:

- `taylor` — the first seven prompts
- `socio` — prompts from index 7 onward
- `all` — every prompt in `SYSTEM_PROMPTS`

The shipping file is set to `all`.

## Rate limits

`safe_api_call` in `bot.py` spaces X API calls at least 60 seconds apart. `TooManyRequests` (and errors whose text contains `429`) sets a 15-minute backoff (`RATE_LIMIT_BACKOFF`). Duplicate detection prefers `Tweeted_tweets.txt` so the bot does not spend a read on every draft. The queue is there so a backoff does not throw away text you already paid to generate.

OpenAI errors are printed and that draft is skipped (`generate_tweet` returns `None`).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md). Questions about running the bot go in [GitHub issues](https://github.com/Hum2a/SwiftyBot/issues); see [SUPPORT.md](SUPPORT.md).

History of user-visible changes is in [CHANGELOG.md](CHANGELOG.md).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — GitHub [@Hum2a](https://github.com/Hum2a) — repository [Hum2a/SwiftyBot](https://github.com/Hum2a/SwiftyBot).

## Acknowledgements

- [OpenAI](https://openai.com/) for the API behind draft generation
- [Tweepy](https://www.tweepy.org/) for the X client
