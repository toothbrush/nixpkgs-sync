# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`270093f8ad84`](https://github.com/NixOS/nixpkgs/commit/270093f8ad8463f884779091a58522d632edfee6) | 2026-12-12 09:44 UTC | ✅ |
| `nixos-unstable` | [`a349d4b3ce42`](https://github.com/NixOS/nixpkgs/commit/a349d4b3ce421fa2a68b233bf13609665ebf0884) | 2026-12-12 09:44 UTC | ✅ |
| `nixos-26.05` | [`1a679097240b`](https://github.com/NixOS/nixpkgs/commit/1a679097240bd2402722c2ee3340320ee9b770c5) | 2026-12-12 09:44 UTC | ✅ |
| `nixos-26.11` | [`66c57d832198`](https://github.com/NixOS/nixpkgs/commit/66c57d8321982360dbdfea29dc7815778ae28b97) | 2026-12-12 09:44 UTC | ✅ |
| `nixpkgs-unstable` | [`aa994752b268`](https://github.com/NixOS/nixpkgs/commit/aa994752b26810444f71141fd14eb427c0748824) | 2026-12-12 09:44 UTC | ✅ |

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
