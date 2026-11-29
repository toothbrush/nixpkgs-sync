# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`b9a6d98f9b20`](https://github.com/NixOS/nixpkgs/commit/b9a6d98f9b2079a7a68341950de05c51bc7d0751) | 2026-11-29 07:40 UTC | ✅ |
| `nixos-unstable` | [`78cc855faf43`](https://github.com/NixOS/nixpkgs/commit/78cc855faf4382e44b781c23bf9f456b924ef0e2) | 2026-11-29 07:40 UTC | ✅ |
| `nixos-26.05` | [`2ced669bc364`](https://github.com/NixOS/nixpkgs/commit/2ced669bc364aaadc953d5891c0d3edb6f521a00) | 2026-11-29 07:40 UTC | ✅ |
| `nixpkgs-unstable` | [`89db5ee865db`](https://github.com/NixOS/nixpkgs/commit/89db5ee865dba0736efc680a51a726e7fb4152d7) | 2026-11-29 07:40 UTC | ✅ |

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
