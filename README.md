# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`754edee2385e`](https://github.com/NixOS/nixpkgs/commit/754edee2385ebe057c5397ea2369370745290cee) | 2026-11-28 20:17 UTC | ✅ |
| `nixos-unstable` | [`78cc855faf43`](https://github.com/NixOS/nixpkgs/commit/78cc855faf4382e44b781c23bf9f456b924ef0e2) | 2026-11-28 20:17 UTC | ✅ |
| `nixos-26.05` | [`2ced669bc364`](https://github.com/NixOS/nixpkgs/commit/2ced669bc364aaadc953d5891c0d3edb6f521a00) | 2026-11-28 20:17 UTC | ✅ |
| `nixpkgs-unstable` | [`332be32d7d0c`](https://github.com/NixOS/nixpkgs/commit/332be32d7d0c4a8958a51915e145e99171b16107) | 2026-11-28 20:17 UTC | ✅ |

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
