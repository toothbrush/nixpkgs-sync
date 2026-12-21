# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`21f822e3c6db`](https://github.com/NixOS/nixpkgs/commit/21f822e3c6db309a89b01556bec685fa4f78f14c) | 2026-12-21 15:43 UTC | ✅ |
| `nixos-unstable` | [`23bf3288d87f`](https://github.com/NixOS/nixpkgs/commit/23bf3288d87fd6d46b0f2ef6e7050b770839f5d6) | 2026-12-21 15:43 UTC | ✅ |
| `nixos-26.05` | [`9412c2842aee`](https://github.com/NixOS/nixpkgs/commit/9412c2842aee838d1bcee360844529da829c1c21) | 2026-12-21 15:43 UTC | ✅ |
| `nixos-26.11` | [`1fbe61b5b277`](https://github.com/NixOS/nixpkgs/commit/1fbe61b5b2777efca71359c92e61e1a638760997) | 2026-12-21 15:43 UTC | ✅ |
| `nixpkgs-unstable` | [`1e69be93f906`](https://github.com/NixOS/nixpkgs/commit/1e69be93f90631933f1b6cb823bc985c152d2575) | 2026-12-21 15:43 UTC | ✅ |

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
