# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`a4100826dd2f`](https://github.com/NixOS/nixpkgs/commit/a4100826dd2f4ebc2653ffd64ef9522d915305a8) | 2026-12-16 21:13 UTC | ✅ |
| `nixos-unstable` | [`0e38b80e8995`](https://github.com/NixOS/nixpkgs/commit/0e38b80e89954d74990f056730ca713b6d95cdd6) | 2026-12-16 21:13 UTC | ✅ |
| `nixos-26.05` | [`30b364446a7a`](https://github.com/NixOS/nixpkgs/commit/30b364446a7aa3aeffd1995c318a599063e6d541) | 2026-12-16 21:13 UTC | ✅ |
| `nixos-26.11` | [`1a164748c5d5`](https://github.com/NixOS/nixpkgs/commit/1a164748c5d5451df848db85587cb879247d700a) | 2026-12-16 21:13 UTC | ✅ |
| `nixpkgs-unstable` | [`082643466abd`](https://github.com/NixOS/nixpkgs/commit/082643466abda56ec087bdb1279e1e1777d9c5ca) | 2026-12-16 21:13 UTC | ✅ |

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
