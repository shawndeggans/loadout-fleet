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

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
