# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`3d542dae761c`](https://github.com/NixOS/nixpkgs/commit/3d542dae761c21b1a5e02dd39fb013d3d5e1db99) | 2026-12-14 14:26 UTC | ✅ |
| `nixos-unstable` | [`a349d4b3ce42`](https://github.com/NixOS/nixpkgs/commit/a349d4b3ce421fa2a68b233bf13609665ebf0884) | 2026-12-14 14:26 UTC | ✅ |
| `nixos-26.05` | [`d80303f81960`](https://github.com/NixOS/nixpkgs/commit/d80303f81960ce9fb2a936d5346dc2d84b847b6f) | 2026-12-14 14:26 UTC | ✅ |
| `nixos-26.11` | [`ff8c1669a92f`](https://github.com/NixOS/nixpkgs/commit/ff8c1669a92f2e940794464130164ea73ed8c9a6) | 2026-12-14 14:26 UTC | ✅ |
| `nixpkgs-unstable` | [`5845f98838c9`](https://github.com/NixOS/nixpkgs/commit/5845f98838c97f955775009bea141c8e442b692c) | 2026-12-14 14:26 UTC | ✅ |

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
