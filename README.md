# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`5b761becde69`](https://github.com/NixOS/nixpkgs/commit/5b761becde69e151dd09e12ef969e929d912afc2) | 2026-12-31 19:58 UTC | ✅ |
| `nixos-unstable` | [`0a961f2ba865`](https://github.com/NixOS/nixpkgs/commit/0a961f2ba865a8881a7689536f72d7a37a9b0c9b) | 2026-12-31 19:58 UTC | ✅ |
| `nixos-26.05` | [`2709090f5307`](https://github.com/NixOS/nixpkgs/commit/2709090f5307336e6701fbf51eec560a40a57d48) | 2026-12-31 19:58 UTC | ✅ |
| `nixos-26.11` | [`02a9f7a576ed`](https://github.com/NixOS/nixpkgs/commit/02a9f7a576edafdffba565cbfd9fabf5996e88f6) | 2026-12-31 19:58 UTC | ✅ |
| `nixpkgs-unstable` | [`2996381a2e5e`](https://github.com/NixOS/nixpkgs/commit/2996381a2e5e795cb45c4fa0d24255d4684a71f1) | 2026-12-31 19:58 UTC | ✅ |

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
