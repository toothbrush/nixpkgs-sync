# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`9bab134d6782`](https://github.com/NixOS/nixpkgs/commit/9bab134d67827b5815167912be80685400329d08) | 2026-12-10 03:18 UTC | ✅ |
| `nixos-unstable` | [`f13cc2263db2`](https://github.com/NixOS/nixpkgs/commit/f13cc2263db2091fb4650f8029eb334455cbde33) | 2026-12-10 03:18 UTC | ✅ |
| `nixos-26.05` | [`3c1b4aef12b6`](https://github.com/NixOS/nixpkgs/commit/3c1b4aef12b6d7161428c0a4caf721a9ebc69277) | 2026-12-10 03:18 UTC | ✅ |
| `nixpkgs-unstable` | [`9215894a320d`](https://github.com/NixOS/nixpkgs/commit/9215894a320ddc5c43b6bae70a5aee66b7fe061a) | 2026-12-10 03:18 UTC | ✅ |

Every 6 hours, this repo mirrors the branches in `branches.txt` from [NixOS/nixpkgs](https://github.com/NixOS/nixpkgs) to [`/et/toothbrush/nixpkgs`](https://entire.io/et/toothbrush/nixpkgs) on Entire, as `upstream/<branch>`.

Clone with `git clone entire://aws-ap-southeast-2.entire.io/et/toothbrush/nixpkgs`.

## Run your own

The workflow stores no secret. [`entireio/setup-entire`](https://github.com/entireio/setup-entire) trades the job's GitHub OIDC token for a short-lived Entire token. [git-sync](https://github.com/entireio/git-sync) then pushes the branches over `entire://`.

1. Install [`entire`](https://github.com/entireio/cli) v0.13.1 or later.
2. Create a service account that can write to the target repo. Bind it to the GitHub repo that runs the workflow:

   ```bash
   entire sa create toothbrush nixpkgs-sync
   entire sa grant toothbrush/nixpkgs-sync --repo nixpkgs --role writer
   entire sa bind toothbrush/nixpkgs-sync --provider github-actions \
     --pin repository=toothbrush/nixpkgs-sync --pin ref=refs/heads/main
   ```

   The `ref` pin gives a token only to runs on `main`.
3. Put the `svc_` ID that `create` prints in `service-account:` in [`.github/workflows/sync.yml`](.github/workflows/sync.yml).
4. Set `SOURCE` and `TARGET` in the workflow, and list your branches in `branches.txt`.

The job needs `permissions: id-token: write` to get an OIDC token. It needs `contents: write` only to commit this README.

<sub>This file is generated from `README.md.template`; edit that instead.</sub>
