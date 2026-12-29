# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`b9349fad4a6d`](https://github.com/NixOS/nixpkgs/commit/b9349fad4a6d538caac763a932ce658c2dbc7e08) | 2026-12-29 20:07 UTC | ✅ |
| `nixos-unstable` | [`c4761e97a7a1`](https://github.com/NixOS/nixpkgs/commit/c4761e97a7a1219b83355ea42658cecc5f6d9b40) | 2026-12-29 20:07 UTC | ✅ |
| `nixos-26.05` | [`505a3d0ea1cf`](https://github.com/NixOS/nixpkgs/commit/505a3d0ea1cff0c36bfe65abd7497257969d9071) | 2026-12-29 20:07 UTC | ✅ |
| `nixos-26.11` | [`c0e0185d28c3`](https://github.com/NixOS/nixpkgs/commit/c0e0185d28c3e3e945c9a937dc59cc1f7ea5c684) | 2026-12-29 20:07 UTC | ✅ |
| `nixpkgs-unstable` | [`dc6ea0273c33`](https://github.com/NixOS/nixpkgs/commit/dc6ea0273c338051f4e9a3cbfc6f6525e1a04aa0) | 2026-12-29 20:07 UTC | ✅ |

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
