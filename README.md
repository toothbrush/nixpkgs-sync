# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`b8bf4bd37e64`](https://github.com/NixOS/nixpkgs/commit/b8bf4bd37e6454c2d8f0b7b6d1260a482843ab6a) | 2026-12-17 22:14 UTC | ✅ |
| `nixos-unstable` | [`23bf3288d87f`](https://github.com/NixOS/nixpkgs/commit/23bf3288d87fd6d46b0f2ef6e7050b770839f5d6) | 2026-12-17 22:14 UTC | ✅ |
| `nixos-26.05` | [`5d67bbb77f88`](https://github.com/NixOS/nixpkgs/commit/5d67bbb77f884d1241d78cc7037efa20762c5294) | 2026-12-17 22:14 UTC | ✅ |
| `nixos-26.11` | [`c11a2397baf8`](https://github.com/NixOS/nixpkgs/commit/c11a2397baf84ceae79f44c86f57452c4320fde8) | 2026-12-17 22:14 UTC | ✅ |
| `nixpkgs-unstable` | [`1e69be93f906`](https://github.com/NixOS/nixpkgs/commit/1e69be93f90631933f1b6cb823bc985c152d2575) | 2026-12-17 22:14 UTC | ✅ |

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
