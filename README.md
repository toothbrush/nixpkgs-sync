# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`dc6ea0273c33`](https://github.com/NixOS/nixpkgs/commit/dc6ea0273c338051f4e9a3cbfc6f6525e1a04aa0) | 2026-12-26 06:10 UTC | ✅ |
| `nixos-unstable` | [`cdaea047fcab`](https://github.com/NixOS/nixpkgs/commit/cdaea047fcab9e534ffff5011e32872ec500665d) | 2026-12-26 06:10 UTC | ✅ |
| `nixos-26.05` | [`90465a9eff07`](https://github.com/NixOS/nixpkgs/commit/90465a9eff07498f9617c2a97f2a048a421ea0e7) | 2026-12-26 06:10 UTC | ✅ |
| `nixos-26.11` | [`a70507a5bf7d`](https://github.com/NixOS/nixpkgs/commit/a70507a5bf7d2cf17e49402ec3da4471a4d2867d) | 2026-12-26 06:10 UTC | ✅ |
| `nixpkgs-unstable` | [`c6886d43ba48`](https://github.com/NixOS/nixpkgs/commit/c6886d43ba48ee635b6fdd0959ce725b4d72efd2) | 2026-12-26 06:10 UTC | ✅ |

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
