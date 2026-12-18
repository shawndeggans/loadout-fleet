# loadout-fleet

Guidance for Claude Code in this repository. Current state and next steps are in `TASKS.md`: read it first, and update it after meaningful steps.

## Stack

- Rust, as a Cargo workspace. Crates live in `crates/`. The toolchain is pinned in `rust-toolchain.toml`.
- AWS, through the AWS CLI v2.

## This repository is public

- Everything committed here can be read by anyone, including commit messages, issues, PRs and CI logs.
- Never commit secrets, AWS account IDs, ARNs with real account IDs, private hostnames, or personal details. Use placeholders such as `123456789012`.
- Read credentials from the AWS credential chain or the environment at run time. For CI access to AWS, use GitHub OIDC roles, not stored access keys.
- Put private local notes in `CLAUDE.local.md`, which is ignored by git.
- Commit with a GitHub noreply address.
- Enable the secret-scan hook in each clone: `git config core.hooksPath .githooks`. Do not bypass it with `--no-verify`.

## Checks

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

New crates inherit the shared settings with `edition.workspace = true`, `license.workspace = true` and `[lints] workspace = true`. Commit `Cargo.lock`.

Pin GitHub Actions to a full commit SHA.
