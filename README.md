# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`d352f9a0050f`](https://github.com/NixOS/nixpkgs/commit/d352f9a0050fecfc689f5620e17340d1738e4e14) | 2026-12-06 20:41 UTC | ✅ |
| `nixos-unstable` | [`c555305170f8`](https://github.com/NixOS/nixpkgs/commit/c555305170f8bdcc9d420912c04cdf3d6d61d08c) | 2026-12-06 20:41 UTC | ✅ |
| `nixos-26.05` | [`64ac961a07ff`](https://github.com/NixOS/nixpkgs/commit/64ac961a07ffd23b52f06ae9f6e6fc84dad7906e) | 2026-12-06 20:41 UTC | ✅ |
| `nixpkgs-unstable` | [`0239e8531fa8`](https://github.com/NixOS/nixpkgs/commit/0239e8531fa85b5e6c75eb4bac462c20a9aae230) | 2026-12-06 20:41 UTC | ✅ |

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
