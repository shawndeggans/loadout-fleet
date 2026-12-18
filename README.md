# loadout-fleet

Early development. There is nothing to run yet.

The project is written mainly in Rust and runs on AWS.

## Requirements

- [rustup](https://rustup.rs). It installs the toolchain pinned in `rust-toolchain.toml`.
- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), signed in with your own account.
- [gitleaks](https://github.com/gitleaks/gitleaks#installing), for the pre-commit secret scan.

## Setup

```sh
git clone https://github.com/shawndeggans/loadout-fleet.git
cd loadout-fleet
git config core.hooksPath .githooks
```

Crates go in `crates/`.

## Secrets

This repository is public. Do not commit credentials, AWS account IDs or `.env` files. The pre-commit hook and CI both scan for secrets. If a secret is ever committed, revoke it first, then clean up the history.
