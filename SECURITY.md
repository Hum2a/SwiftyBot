# Security policy

## Supported versions

SwiftyBot is a personal automation script. Security fixes are applied on the default branch. There are no versioned releases yet.

| Version | Supported |
| --- | --- |
| `master` | Yes |

## Reporting a vulnerability

Please do not open a public issue for a security problem, and do not include API keys, bearer tokens, or `.env` contents in any report.

Use [GitHub private vulnerability reporting](https://github.com/Hum2a/SwiftyBot/security) for this repository, or contact [Humza Butt](https://github.com/Hum2a) on GitHub.

Include what you found, how to reproduce it without live credentials, and the impact you expect. You should hear back within a few days. If the report is accepted, a fix will land on `master` before any public write-up.

## Handling credentials

Twitter and OpenAI keys belong only in a local `.env` file (see `.env.example`). They are not read from the repository. `queue_manager.py clean --api-credentials` accepts keys on the command line; prefer the environment file so secrets do not land in shell history.
