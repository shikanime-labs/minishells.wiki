<!-- owner: Automata | zone: technical | purpose: Summary of the minishells devenv shell catalog; canonical doc lives in-repo -->
# Shells

All shells are defined in `flake.nix` under `devenv.shells`. The
canonical, complete catalog — every shell with its imports, languages,
packages, services, and env vars — is the in-repo document:
[`docs/shells.md`](https://github.com/shikanime-labs/minishells/blob/main/docs/shells.md).

## Shape

- `default` imports the devlib devenvModules profiles (`git`, `nix`,
  `shell`, `shikanime`). It is the direnv target.
- `base` is the common floor: containers forced off, plus `gh` and
  `sapling`.
- Org shells layer on `base`: `cloud-pi-native` (k8s/ops CLIs) with the
  `console`, `helm-charts`, `socle`, and `sonarqube-cli` variants; `facebook/sapling`,
  `torvalds/linux`, `longhorn`, `nixos`, `zed`, `shikanime-studio`,
  `jj-vcs`. `codegouvfr` stands alone with containers forced off.
- `templates/default` is a flake template. Its shipped `.envrc` runs
  `use flake github:shikanime-labs/minishells --accept-flake-config
  --no-pure-eval` when nix is present — see the canonical doc.

Full table with per-shell packages:
[`docs/shells.md`](https://github.com/shikanime-labs/minishells/blob/main/docs/shells.md).
