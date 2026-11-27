# Contributing to SocialCrawl repositories

Thanks for helping. This guide covers every public repository under [github.com/socialcrawl](https://github.com/socialcrawl) unless the repository has its own `CONTRIBUTING.md`.

## Report a bug

Open an issue in the repository it concerns, with:

- what you ran (command, endpoint or skill, and its parameters);
- what you expected and what happened;
- the `request_id` from the response, if there was one.

Never paste an API key into an issue. A `request_id` is enough for us to find the call.

## Suggest a change

For anything larger than a typo, open an issue first so we can agree on the approach before you write code.

## Send a pull request

1. Fork the repository and branch from `main`.
2. Write a failing test first, then the change that makes it pass.
3. Run the repository's tests and type check (its README says how) and keep them green.
4. Keep the pull request to one change, with a message that says what it does and why.

By contributing you agree that your contribution is licensed under the repository's licence.
