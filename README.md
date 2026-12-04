# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`ffb17d36380e`](https://github.com/NixOS/nixpkgs/commit/ffb17d36380e98654d3502cf4ee3a7b640117ea2) | 2026-12-04 08:02 UTC | ✅ |
| `nixos-unstable` | [`c555305170f8`](https://github.com/NixOS/nixpkgs/commit/c555305170f8bdcc9d420912c04cdf3d6d61d08c) | 2026-12-04 08:02 UTC | ✅ |
| `nixos-26.05` | [`02c2b5b48355`](https://github.com/NixOS/nixpkgs/commit/02c2b5b48355961ddce5bb2b7d5dd1a56449ed65) | 2026-12-04 08:02 UTC | ✅ |
| `nixpkgs-unstable` | [`478c8314389e`](https://github.com/NixOS/nixpkgs/commit/478c8314389ef60a6286b825d8ab363ab62f73bd) | 2026-12-04 08:02 UTC | ✅ |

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
