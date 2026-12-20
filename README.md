# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`a7184fe99275`](https://github.com/NixOS/nixpkgs/commit/a7184fe992754623569e1ed770642884de06253d) | 2026-12-20 05:16 UTC | ✅ |
| `nixos-unstable` | [`23bf3288d87f`](https://github.com/NixOS/nixpkgs/commit/23bf3288d87fd6d46b0f2ef6e7050b770839f5d6) | 2026-12-20 05:16 UTC | ✅ |
| `nixos-26.05` | [`048a61b1bf7f`](https://github.com/NixOS/nixpkgs/commit/048a61b1bf7f1d58f3103da0f7f4b2da8e5c261c) | 2026-12-20 05:16 UTC | ✅ |
| `nixos-26.11` | [`458eea23fac6`](https://github.com/NixOS/nixpkgs/commit/458eea23fac6699754aa45b16e705cbb3ce75ef3) | 2026-12-20 05:16 UTC | ✅ |
| `nixpkgs-unstable` | [`1e69be93f906`](https://github.com/NixOS/nixpkgs/commit/1e69be93f90631933f1b6cb823bc985c152d2575) | 2026-12-20 05:16 UTC | ✅ |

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
