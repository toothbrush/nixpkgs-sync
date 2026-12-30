# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`68feadb87877`](https://github.com/NixOS/nixpkgs/commit/68feadb87877b05feee9498b694d20602535971f) | 2026-12-30 06:46 UTC | ✅ |
| `nixos-unstable` | [`c4761e97a7a1`](https://github.com/NixOS/nixpkgs/commit/c4761e97a7a1219b83355ea42658cecc5f6d9b40) | 2026-12-30 06:46 UTC | ✅ |
| `nixos-26.05` | [`404a3a3e461a`](https://github.com/NixOS/nixpkgs/commit/404a3a3e461a61a380b1aea9655c4bf1012e4b01) | 2026-12-30 06:46 UTC | ✅ |
| `nixos-26.11` | [`2b3e32f383b8`](https://github.com/NixOS/nixpkgs/commit/2b3e32f383b898dd2d63f0133062d3f176925674) | 2026-12-30 06:46 UTC | ✅ |
| `nixpkgs-unstable` | [`060cb18a61fd`](https://github.com/NixOS/nixpkgs/commit/060cb18a61fdd3569a330ce3caff61c8dc76af71) | 2026-12-30 06:46 UTC | ✅ |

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
