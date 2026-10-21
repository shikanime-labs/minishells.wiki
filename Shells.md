<!-- owner: Automata | zone: technical | purpose: Catalog of minishells devenv shells and their toolchains -->
# Shells

All shells are defined in `flake.nix` under `devenv.shells`. Most import
`base` and layer languages, packages, env vars, and hooks on top. The flake
imports `devlib`, so `default` reuses the `git`, `nix`, `shell`, and
`shikanime` profiles from `devlib.devenvModules`.

## Foundation

- `default` — imports the devlib devenvModules profiles. It is the direnv
  target.
- `base` — common floor: `containers = mkForce { }`, plus `gh` and `sapling`.

## Shells

| Shell | Languages | Notable packages |
| --- | --- | --- |
| `cloud-pi-native` | — | kubectl, helm, teleport, vault, velero, cnpg plugin, JRE |
| `cloud-pi-native/console` | JS + pnpm | nodejs, docker, chromium/firefox, Prisma 6 engines, plus prometheus service |
| `cloud-pi-native/helm-charts` | helm | inherits cloud-pi-native |
| `cloud-pi-native/socle` | python + uv, ruby | inherits cloud-pi-native |
| `codegouvfr` | JS + yarn | containers forced off |
| `jj-vcs` | rust | libiconv |
| `facebook` / `facebook/sapling` | JS + yarn, rust, python | gnumake, mercurial, libiconv |
| `torvalds` / `torvalds/linux` | C | kernel build stack: gcc, bison, flex, bc, ncurses, openssl, zlib, elfutils/pahole when available |
| `longhorn` | go | docker, kubectl, kustomize, golangci-lint + gotest git hooks |
| `nixos` | nix | nixpkgs-review |
| `zed` | — | full native build stack: cmake, clang/llvm, lld, libgit2, X11 libs, sqlite |
| `shikanime-studio` | nix | ghstack |

Hierarchy: `facebook/sapling` imports `facebook`. `cloud-pi-native/*` and
`facebook` inherit `base`. `codegouvfr` stands alone.

## Template

`templates/default` is a flake template. Run `nix flake init -t
github:shikanime-studio/minishells#default` to start from it. The shipped
`.envrc` runs `use flake github:shikanime-studio/minishells
--accept-flake-config --no-pure-eval` when nix is present.
