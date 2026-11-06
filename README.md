# iroha3-rd-dfabi-build

PRIVATE build repo. Compiles the `rd-dfabi` Iroha 3 APS helper (`--features aps`: iroha_core + zk-stark)
on GitHub-hosted runners, because the host has no cargo and a full Iroha build does not fit there.

Contents are a mirror of the helper from the iroha3 repo (`apps/rd-dfabi`, `Cargo.toml`, `Cargo.lock`,
`scripts/fetch-iroha.sh`). The helper holds no keys and no cluster data. Do not copy configs, keys or state here.

Upstream Iroha is pinned at `071e281e778c5928cab4d6e007b7ddc9b050df27` and fetched into `.iroha-src`
as path dependencies (cargo `git =` dependencies fail on upstream's URL-less submodule).

## Build

CI: push to `main` or run the `build` workflow (workflow_dispatch). It adds a 10 GB swapfile, uses
`CARGO_BUILD_JOBS=2`, `lto=false`, `debug=0`, `codegen-units=16`, and logs `free -m`, swap, peak RSS.
The only artifact is `rd-dfabi` (7 days):

    gh run download <run-id> -R radityaaa43/iroha3-rd-dfabi-build -n rd-dfabi -D <dir>

Local (needs cargo 1.93.1): `scripts/fetch-iroha.sh && cargo build --release --locked -p rd-dfabi --features aps`.

To update the helper, replace `apps/rd-dfabi`, `Cargo.toml`, `Cargo.lock` from the iroha3 repo commit
and note that commit in the git message. Never force push.
