# Contributing to Storm Money

Thanks for helping. Storm Money spans three repositories: [contract](https://github.com/Storm-Money/storm-economy-contract), [backend](https://github.com/Storm-Money/storm-money-backend) and [web](https://github.com/Storm-Money/storm-money-web). The [README](README.md) explains how they fit together. Read it first.

## Picking an issue

- Comment on the issue before you start, so two people don't work on the same thing. A maintainer will assign it to you.
- Issues labelled `good first issue` need no knowledge of the other repositories.
- Every issue should say what's wrong, give evidence, set out scope, list "done when" checks, and say what's out of scope. If one doesn't, ask in the issue before you write code.
- Want something that has no issue yet? Open one first and wait for a maintainer to agree to it.

## Making a change

1. Fork the repository, and branch from `main`.
2. Keep each pull request to one issue, and put `Closes #<number>` in its description.
3. Run the checks below before you push.
4. In the PR description, say how you verified the change, and paste output or screenshots. "It compiles" is not verification.

## Checks

```bash
cd contracts/storm-economy
cargo test
make build
```

Changing a rule, an event or a function signature means a new contract ID, which is a one-way door. Explain why it is worth it in the PR, and update the game rules and deployments tables in the README.

## Changes that touch more than one repository

The contract ID connects all three repositories. If your change needs a new contract deployment, a new event, or a new API field, say so in the issue. Link the matching issues in the other repositories, and follow the cut-over order in [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14).

## Security

Don't open public issues for vulnerabilities. Use GitHub's private vulnerability reporting: the repository's **Security** tab, then **Report a vulnerability**. Never commit secret keys, including testnet keys or `.env` files.

## Licence

By contributing, you agree that your contributions are licensed under the repository's [Apache-2.0 licence](LICENSE).
