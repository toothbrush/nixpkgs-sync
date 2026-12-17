# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`c3774ac22b94`](https://github.com/NixOS/nixpkgs/commit/c3774ac22b94e8676b01eeb754ce9073bbb440e3) | 2026-12-17 13:24 UTC | ✅ |
| `nixos-unstable` | [`0e38b80e8995`](https://github.com/NixOS/nixpkgs/commit/0e38b80e89954d74990f056730ca713b6d95cdd6) | 2026-12-17 13:24 UTC | ✅ |
| `nixos-26.05` | [`5d67bbb77f88`](https://github.com/NixOS/nixpkgs/commit/5d67bbb77f884d1241d78cc7037efa20762c5294) | 2026-12-17 13:24 UTC | ✅ |
| `nixos-26.11` | [`1a164748c5d5`](https://github.com/NixOS/nixpkgs/commit/1a164748c5d5451df848db85587cb879247d700a) | 2026-12-17 13:24 UTC | ✅ |
| `nixpkgs-unstable` | [`dab4bb3309c7`](https://github.com/NixOS/nixpkgs/commit/dab4bb3309c761dbe4c8fec6626053983fe8159c) | 2026-12-17 13:24 UTC | ✅ |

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
