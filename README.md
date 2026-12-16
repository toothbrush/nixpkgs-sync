# nixpkgs-sync

| Branch | Upstream commit | Last sync | Status |
|---|---|---|---|
| `master` | [`7c1b4fee2792`](https://github.com/NixOS/nixpkgs/commit/7c1b4fee2792a11cb6eef032c84fc7e96ff8410d) | 2026-12-16 08:42 UTC | ✅ |
| `nixos-unstable` | [`39b5f66b5e5b`](https://github.com/NixOS/nixpkgs/commit/39b5f66b5e5b20ccd09f8bb68dfb44126068fe94) | 2026-12-16 08:42 UTC | ✅ |
| `nixos-26.05` | [`30b364446a7a`](https://github.com/NixOS/nixpkgs/commit/30b364446a7aa3aeffd1995c318a599063e6d541) | 2026-12-16 08:42 UTC | ✅ |
| `nixos-26.11` | [`58ac2f0e900f`](https://github.com/NixOS/nixpkgs/commit/58ac2f0e900fb9d4929b18f4e4c5864aeabeb978) | 2026-12-16 08:42 UTC | ✅ |
| `nixpkgs-unstable` | [`898d20eb2558`](https://github.com/NixOS/nixpkgs/commit/898d20eb25585b8c1943adfe41b3da52a14f4575) | 2026-12-16 08:42 UTC | ✅ |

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
