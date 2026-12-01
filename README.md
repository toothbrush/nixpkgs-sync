# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`b541703f5c2e`](https://github.com/NixOS/nixpkgs/commit/b541703f5c2e14af1ad649961eb145c90c08d74d) | 2026-11-30 08:39 UTC | ❌ [failed](https://github.com/toothbrush/nixpkgs-sync/actions/runs/46561491272) |
| `nixos-unstable` | [`e713fda5ec9f`](https://github.com/NixOS/nixpkgs/commit/e713fda5ec9fad59317d86214b1ee646a11896ea) | 2026-11-30 08:39 UTC | ❌ [failed](https://github.com/toothbrush/nixpkgs-sync/actions/runs/46561491272) |
| `nixos-26.05` | [`9aa1957a9779`](https://github.com/NixOS/nixpkgs/commit/9aa1957a97793db1ac0df0b9f6a9d1da286a24f9) | 2026-11-30 08:39 UTC | ❌ [failed](https://github.com/toothbrush/nixpkgs-sync/actions/runs/46561491272) |
| `nixpkgs-unstable` | [`d9479961b0aa`](https://github.com/NixOS/nixpkgs/commit/d9479961b0aad699cf4ab2f6b5b4d8751dabeaea) | 2026-11-30 08:39 UTC | ❌ [failed](https://github.com/toothbrush/nixpkgs-sync/actions/runs/46561491272) |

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
