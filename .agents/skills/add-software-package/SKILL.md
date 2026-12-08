---
name: add-software-package
description: >-
  Use when adding, removing, or changing how a software package / CLI tool /
  GUI app / runtime is installed in this chezmoi dotfiles repo. Covers the two
  data files to edit, the install-method priority order (native packages first;
  mise for release binaries and npm CLIs; uv for Python; node via mise), the spec
  schema, and how to verify the change.
---

# Adding a software package

Installation in this repo is **data-driven**. You almost never write a shell
script — you declare *what* to install in one file and *how* to install it in
another, and the existing templates generate the install scripts.

## The two files you edit

1. **`home/.chezmoidata/packages.yml`** — the *list* of what to install.
   - Add the package name under `packages:`.
   - Use `install_tools:` instead only for tools that must exist *before* the
     main package install runs (currently `mise`, `uv`). These run at step 030;
     packages run at 035.
   - Gate by platform/role with `only_when`, e.g.
     `- name: ghostty` / `  only_when: [gui]`. Valid tags: `macos`, `linux`,
     `gui`, `work`, `personal`.

2. **`home/.chezmoidata/package_specs.yml`** — *how* to install it. Add an entry
   keyed by the same name under `softwarePackages:` with one or more install
   methods (see below).

That's it. `run_onchange_after_035-install-packages.sh.tmpl` (and `030` for
install_tools) render from these via `install_packages.sh.tmpl`. Packages that
resolve to mise are not installed there: they are rendered into
`~/.config/mise/conf.d/dotfiles.toml` and installed by
`run_onchange_after_036-mise-install.sh.tmpl` (see "The mise tier" below). A
name listed in `packages.yml` with no matching spec fails validation at step
005. `package_method.tmpl` is the one place that decides a package's method.

Only touch **`home/.chezmoidata/.package_specs.schema.yml`** if you introduce a
new install method or extend an existing method's supported options.

## Install-method priority (the important part)

Pick methods in this order. The template resolves each package to the **first**
method that matches the current OS, so listing several is how you get
cross-platform coverage.

1. **Native OS package — preferred.** `brew` (macOS), `apt`/`dnf` (Linux). On
   Fedora prefer rpm/dnf. If a tool ships its **own RPM repo**, use the object
   form: `dnf: { package: foo, repo: https://example.com/foo.repo }` (added via
   `dnf config-manager addrepo`). COPR uses `dnf: { package: foo, copr: user/proj }`.
2. **Exception — stale native package.** If the packaged version tends to be old
   (most common on Debian/`apt`), skip it and use a cross-platform method below
   so you get a current version.
3. **GitHub release binary → `mise`.** Use `mise: aqua:owner/repo` when the tool
   is in the aqua registry (preferred — gives checksums + attestation), or
   `mise: github:owner/repo` for repos not in aqua (e.g. personal repos).
   - Do **not** use eget (removed) or the `ubi:` backend (deprecated by mise).
   - Verify it resolves: `mise ls-remote aqua:owner/repo`.
4. **npm-distributed CLI → `mise`.** Use `mise: npm:package-name`, e.g.
   `mise: npm:@openai/codex`. This keeps global npm CLIs under mise instead of
   ad hoc `npm install -g` scripts. Prefer an explicit `npm:` backend when a
   registry shorthand has multiple backends.
5. **Python CLI tool or interpreter → `uv`.** `uv: toolname`, or
   `uv: { name: tool, with: [extra] }`. uv owns Python; do not use mise for it.
6. **Runtime you develop against (e.g. node) → `mise`, no native package.** Omit
   brew/apt/dnf entirely and use only `mise: node@lts` so it lives in `$HOME` and
   global installs (`npm i -g`) don't need sudo.
7. **macOS GUI app → `cask`.** Mac App Store app → `mas: <numeric-id>` (preferred
   over brew/cask when available).
8. **Last resort → `script`.** An inline shell one-liner. Pair with `check`.

Add **`check: { command: <bin> }`** to a `script` spec so the install is skipped
when the command is already present. The mise tier ignores `check`: it is
declarative, so a mise package is always declared in conf.d.

### Homebrew formula options

Use a formula name for normal Homebrew behavior, or a table with `package` and
an optional boolean `link`:

```yaml
example-tool:
  brew:
    package: example-tool
    link: false
```

This renders `brew "example-tool", link: false` in the existing Bundle input.
Bundle installs with `--skip-link` and enforces the unlinked state on later
runs, even when no upgrade is needed. Ordinary Homebrew upgrades preserve an
unlinked keg. Dependencies still install and link normally.

Omit `link` for Homebrew's default behavior; `link: true` explicitly requests
linking, including force-linking a keg-only formula. Use `link: false` when a
formula should be installed without replacing the commands selected on PATH.
Its binaries remain available under the prefix returned by
`brew --prefix <formula>`. This option is supported only for Homebrew formulas,
not casks; platform gating still belongs in `packages.yml` via `only_when`.

### Administrator access on macOS

For a cask whose installation needs administrator authentication, use a table:

```yaml
wireshark-app:
  cask:
    package: wireshark-app
    requires_admin: true
```

Ordinary casks can remain strings; a table without `requires_admin`, or with
`requires_admin: false`, uses the ordinary install group. Check the current cask
definition: `pkg` artifacts and installer scripts with `sudo: true` need admin
access. This flag describes installation, not permissions requested when an app
first runs. Keep it up to date when changing the installation method.

The installer runs ordinary Homebrew packages first, then the marked casks in a
separate Bundle invocation, followed by App Store apps. Homebrew runs as the
current user and handles elevation internally. All `mas` installs require admin
access, so they need no per-app flag; missing apps are installed in one call.
Grouping reduces scattered prompts but does not override sudo timeouts or App
Store authentication. `chezmoi-list-packages` labels these entries with `(admin)`
(also inferred for APT and DNF on Linux).

### The mise tier

A spec's `mise:` is either a string or a table:

```yaml
node:
  mise: node@lts            # tool "node", version "lts"
codex:
  mise: npm:@openai/codex   # version defaults to "latest"
qmd:
  mise:
    tool: npm:@tobilu/qmd   # required
    version: latest         # optional, default "latest"
    allow_low_downloads: true          # any other key is a mise per-tool
    allow_builds: [better-sqlite3]     # option, passed through as-is
    post_install:           # optional shell commands, run after mise install
      - qmd --version
```

Every listed package that resolves to mise on this machine is rendered into
the `[tools]` table of `~/.config/mise/conf.d/dotfiles.toml`, with full option
tables. `run_onchange_after_036-mise-install` reruns whenever that file
changes: it runs `mise install`, then each `post_install` command with mise's
tools on PATH (so post_install commands must be idempotent). Nothing writes
`~/.config/mise/config.toml`.

### Tier resolution order (what wins)

- macOS: `mas` → `brew` → `cask`
- Linux: `apt` → `dnf` (+`copr`/`repo`)
- Cross-platform fallback (either OS): `uv` → `mise` → `script`

First match wins. So a spec with both `dnf` and `mise` installs via dnf on
Fedora. To force mise everywhere, omit the OS-package methods (the node pattern).

## Examples

```yaml
# In a distro repo everywhere — native is enough:
bat:
  brew: bat
  apt: bat
  dnf: bat

# GitHub-release CLI not in distro repos — native on mac, mise elsewhere:
sops:
  brew: sops
  mise: aqua:getsops/sops

# Personal repo not in the aqua registry — github backend:
shdoc-ng:
  brew: jdevera/tap/shdoc-ng
  dnf: { package: shdoc-ng, copr: jdevera/shdoc-ng }
  mise: github:jdevera/shdoc-ng

# npm-distributed CLI via mise:
codex:
  cask: codex
  mise: npm:@openai/codex

# npm CLI that needs mise per-tool options:
ccline:
  mise:
    tool: npm:@cometix/ccline
    allow_low_downloads: true

# Tool with its own RPM repo:
mise:
  brew: mise
  dnf: { package: mise, repo: https://mise.jdx.dev/rpm/mise.repo }

# Python CLI — uv:
tox:
  uv: { name: tox, with: tox-uv }

# Runtime in $HOME, no system package:
node:
  mise: node@lts

# macOS GUI app, gated:
#   packages.yml:  - name: raycast
#                    only_when: [macos]
raycast:
  cask: raycast
```

## Verify before committing

```bash
# See the generated install step for your package:
chezmoi execute-template < home/.chezmoiscripts/run_onchange_after_035-install-packages.sh.tmpl | grep -A3 <name>

# For a mise package, see the rendered conf.d [tools] table instead:
chezmoi cat ~/.config/mise/conf.d/dotfiles.toml

# Validate the package data (empty output = OK):
chezmoi execute-template < home/.chezmoiscripts/run_before_005_validate_data_packages.sh.tmpl

# For mise backends, confirm the spec resolves:
mise ls-remote <aqua:owner/repo | github:owner/repo>

# For npm-backed mise tools, confirm the backend is known:
mise registry <tool>

# Lint:
PREK_HOME="${TMPDIR:-/tmp}/codex-prek-home" prek run --all-files
```

## Gotchas

- **`~/.config/mise/config.toml` is not tracked.** It is mise's scratchpad for
  ad-hoc `mise use --global` installs. The declared mise config (settings and
  the generated `[tools]`) is `home/dot_config/mise/conf.d/dotfiles.toml.tmpl`.
- **Which tools mise installs is declared here**, in `package_specs.yml` via the
  `mise:` tier — not in mise's config. A tool worth keeping that only lives in
  config.toml belongs in `package_specs.yml`.
- **One-shot cleanup on existing machines?** If your change needs to undo old
  state (e.g. remove a stale binary), add a `run_once_after_NNN-*.sh.tmpl` with a
  `# EXPIRES: YYYY-MM-DD` marker. The prek `no-expired-scripts` hook fails once
  that date passes, so the dead script gets pruned. See
  `home/.chezmoiscripts/run_once_after_090-prune-mise-global-config.sh.tmpl`.
- Follow the commit convention and authorship-trailer requirements in `AGENTS.md`.
