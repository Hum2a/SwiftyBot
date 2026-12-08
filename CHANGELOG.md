# Changelog

All notable changes to SwiftyBot are recorded here. The project does not publish versioned releases; entries follow the repository history on `master`. Dates are the commit dates.

## 2026-12-08

### Added

- MIT licence, contributor guide, code of conduct, security policy, support notes, issue and pull request templates, code owners, and EditorConfig.
- README rewritten to match the scripts that actually ship (posting interval, files on disk, and environment variables).

## 2025-03-21

### Added

- `.env.example` for Twitter and OpenAI credentials.
- Manual mode (`manual_bot.py`) with personality selection and an optional immediate post.
- Stronger duplicate checks before a tweet is queued or posted.
- Broader `.gitignore` coverage for secrets, virtualenvs, and generated tweet logs.

### Changed

- Tweet generation prompts and personality types.
- README usage notes for the new commands.

## 2025-02-28

### Added

- Working automatic poster (`bot.py`) and a JSON tweet queue with `queue_manager.py`.
- Mode switcher for Taylor Swift, socio-political, or all personalities.
- Scoring and selection of generated tweets before they are posted.

## 2025-02-27

### Added

- Initial tweet generation against the OpenAI API, with Twitter credentials loaded from the environment.
