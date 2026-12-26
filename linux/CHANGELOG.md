# Changelog

Versions of `linux/bootstrap.sh` and the manifest it reads.

The version lives in one place, `BOOTSTRAP_VERSION` in `bootstrap.sh`,
and its notes live here. The release workflow reads both, and refuses to
publish a release in which this version has no section below — so an entry
here is not optional.

All three platforms ship in one GitHub release, tagged `vX`. That tag names the
bundle, not a version: the platforms version independently, because a fix on
one is not a reason to renumber the other two, and the release states which
version of each is inside.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning is [SemVer](https://semver.org/spec/v2.0.0.html).

## [2.10.0]

### Added

- **Terraform 1.5.7**, from `mise/tools.conf` on all three platforms: the last
  release under the MPL, before 1.6 moved to the Business Source License. A
  project's `mise.toml` can pin another one.

### Changed

- **kubectl comes from the v1.38 repository** instead of v1.37. pkgs.k8s.io
  has one repository per minor, so apt never offered the next one by itself.
- **.NET SDK 11** (`DOTNET_CHANNEL="11.0"`) instead of 10. Both are supported
  until 2028-11-14. SDK 10 in `~/.dotnet` stays, and a project whose
  `global.json` pins it still builds.

### Removed

- **Antigravity CLI and Ollama**, with their phases, the doctor's
  `ollama.service` check, and `zstd` from the `dev` group, which only Ollama's
  archive needed. Nothing installed is removed. For Antigravity: `rm
  ~/.local/bin/agy`. For Ollama: `sudo systemctl disable --now ollama`, then
  `sudo rm -r /etc/systemd/system/ollama.service /usr/local/bin/ollama
  /usr/local/lib/ollama`; models are in `/usr/share/ollama`.
- **lazygit, lazydocker and fx**, with the configs, the steps and doctor checks for
  them, and the `lg` and `lzd` aliases. To clean up: `rm
  ~/.local/bin/{lazygit,lazydocker,fx}` and `rm -r ~/.config/{lazygit,lazydocker}`.
- **tflint, terraform-docs and yamllint**, unused. Nothing installed is removed.
  To clean up: `mise unuse -g tflint`, `uv tool uninstall yamllint` and
  `rm ~/.local/bin/terraform-docs`. ansible-lint brings its own yamllint.

### Fixed

- **A machine set up with Java 21 now moves to 25.** The mise step looked only at
  whether a tool was there, so the change in 2.9.0 never reached it and it was
  reported `current`. A version you chose yourself is left alone and reported.

## [2.9.1]

### Fixed

- **A release archive unpacked inside another git repository now offers
  updates.** The update check asked git first and read `RELEASE` only when git
  said no, so a archive unpacked anywhere under a git work tree (a dotfiles repo
  in the home folder, a projects folder) took that repository's origin and tags for
  its own and stayed silent. `RELEASE` is now read first; a checkout never has
  one.

## [2.9.0]

### Added

- **Double Commander (`doublecmd-qt`) in the `apps` group**, a two-pane file
  manager, from apt: Flathub has none. It is Linux's counterpart of OneCommander
  on Windows and Nimble Commander on macOS, neither of which has a Linux build.
  Ubuntu 24.04 ships 1.1.11 and Debian trixie 1.1.22; upstream is at 1.2.12.

### Changed

- **VLC comes from Flathub** (`org.videolan.VLC`, 3.0.24, x86_64 and arm64),
  not apt: Ubuntu 24.04 ships 3.0.20 and none of the security fixes since. The
  apt copy is not removed: `sudo apt remove vlc`. mpv stays on apt.
- **mise reads `.java-version` and `.sdkmanrc`**: `java` joins
  `idiomatic_version_file_enable_tools` in `mise/settings.conf`, so a Java
  project that pins its JDK the SDKMAN way gets that JDK on `cd`. The settings
  phase leaves a value you already have alone (it reports `present`), so on a
  machine bootstrapped before: `mise settings add
  idiomatic_version_file_enable_tools java`.
- **OBS, qBittorrent and the PDF viewer come from Flathub**, not apt:
  `com.obsproject.Studio` (33.x; Ubuntu 24.04 has 30.0) and
  `org.qbittorrent.qBittorrent` (5.x; Ubuntu 24.04 has 4.6.3), both from their
  own projects, and **Papers** (`org.gnome.Papers`), GNOME's successor to
  Evince, which it replaces. OBS's flatpak is x86_64-only; on arm64 it reports
  missing. The apt copies are not removed, so each app shows twice in the menu
  until `sudo apt remove obs-studio qbittorrent evince`. The flatpak OBS does
  not see the apt one's scenes: copy `~/.config/obs-studio` to
  `~/.var/app/com.obsproject.Studio/config/obs-studio` before its first start.
- **zsh autosuggestions fall back to completion.** atuin set the strategy to
  its own history alone, so a line nothing in history matched got no
  suggestion; it is now `(atuin completion)`. Not for kubectl, helm, stern
  and the cloud CLIs (`ZSH_AUTOSUGGEST_COMPLETION_IGNORE`): their completion
  asks the cluster or the cloud API, and this would run it on every key.
- **More fzf-tab previews**: the diff of a file for `git add`, `diff` and
  `restore`, the recent log of a branch for `git checkout` and `switch`, the
  full command line of a process for `kill`, and the file in bat for `cat`,
  `less` and the editors.
- **`INC_APPEND_HISTORY` dropped from the zsh fragment**: `SHARE_HISTORY`
  already writes each line as it is entered, and the two together are
  redundant. Nothing changes in how history behaves.
- **starship shows how long AWS credentials have left.** `[aws]` adds
  `[$duration]`, the time left on SSO or assumed-role credentials, so an
  expiring session shows before EKS starts answering 401; long-lived keys show
  nothing.
- **Java 25 from mise** (`java@temurin-25` in `mise/tools.conf`), the current
  LTS, on all three platforms. Only a new machine gets it unasked: the mise
  phase leaves a runtime that is already set alone. To move: `mise use -g
  java@temurin-25`. 21 stays installed until `mise uninstall java@temurin-21`.

### Removed

- **popeye**: no release since v0.22.1 in January 2025. The binary already in
  `~/.local/bin` is not removed: `rm ~/.local/bin/popeye`.
- **k8sgpt**, no longer wanted. The copy already installed stays:
  `rm ~/.local/bin/k8sgpt`.
- **The `network` group**, with everything in it: trippy, nmap and ffuf. The
  trippy config (`trippy/trippy.toml`), the phase that deployed it, its doctor
  check and the `trip` alias (sudo with your config) go with it.
  `--groups network` is now an unknown group.
- **mitmproxy** from the `dev` group, and **OrcaSlicer** from `creative`.
  Nothing installed is removed: `rm ~/.local/bin/trip`, `sudo apt remove nmap
  ffuf`, `uv tool uninstall mitmproxy`, `flatpak uninstall
  com.orcaslicer.OrcaSlicer`, and `rm -r ~/.config/trippy`.

## [2.8.0]

### Added

- **UniGetUI in the `apps` group** on all three platforms. It is in neither
  the archive nor Flathub, so Linux installs Devolutions' own
  `UniGetUI.linux-{x64,arm64}.deb` from the GitHub release on desktop
  machines, and reinstalls it when a newer tag appears. macOS installs the
  release's notarized `.app`, and Windows already had
  `Devolutions.UniGetUI` on winget. Turn it off with `UNIGETUI_ENABLED=no`.
  It is picked like any other package: `--select` lists it, a saved pick
  asks about it as new on the next manual run (the daily run never installs
  it unasked), and unticking it removes it.
- **Suspended and background jobs in the prompt**: `$jobs` joins the
  starship format, before the exit code. A Ctrl+Z'd editor or a `&` job shows
  `✦`, or `✦2` for two or more; before, nothing showed one was still there.

### Changed

- The `python` prompt format drops `${pyenv_prefix}`, empty since mise
  replaced pyenv.

## [2.7.0]

### Added

- **Waterfox in the `apps` group** on all three platforms: the `waterfox`
  cask, the `net.waterfox.waterfox` flatpak and the `Waterfox.Waterfox` winget
  package.

### Changed

- **`git pull` keeps merge commits**: `pull.rebase` is `merges`, not `true`. A
  plain rebase drops a merge commit and replays the commits it brought in, so
  pulling a branch that had just merged main (VS Code's Sync does exactly that)
  re-applied main's commits one by one and stopped on the conflicts the merge
  had already resolved. With `merges` the merge is kept, and a branch that is
  only ahead of its upstream is left as it is; a diverged branch without merges
  still rebases as before. Unlike the other git defaults, a `true` already in
  `~/.gitconfig` is replaced, because it is the value earlier versions of this
  script set; any other value is still left alone.
- **tflint comes from mise** (`mise/tools.conf`), not a GitHub release
  download, so all three platforms get it the same way. The old binary is not
  removed: `rm ~/.local/bin/tflint`.
- **lazygit shows diffs through delta**, the same rendering as `git diff`:
  `git.diffRenderers` in `lazygit/config.yml`. `|` cycles to delta side by side
  and back to git's raw diff.

### Removed

- **`HELD`** in `packages.conf`. It was empty on Linux and only printed a line
  per entry.

## [2.6.1]

### Fixed

- **The daily timer ran as root and kept a second copy of every per-user tool in
  `/root`.** Its unit had no `User=`, so the scheduled run worked in `/root`:
  release binaries, AWS CLI, .NET, mise, uv and their caches, all upgraded daily
  beside the real ones in your home - 13-14 GB on each Raspberry Pi's SD card.
  The unit now runs as the checkout's owner when that user may `sudo` without a
  password (checked with `sudo -n -k`, so cached credentials do not count);
  otherwise it stays root, as before. A failure notice from such a run still
  reaches your desktop session's bus. What the old runs left in `/root` is not
  removed: `sudo rm -rf /root/.local/aws-cli /root/.local/bin /root/.local/share /root/.dotnet /root/.cache`
  once the timer reads `as <you>` in the Schedule phase.
- **AWS CLI kept every version it ever upgraded to.** `aws/install --update` puts each
  release beside the last and only moves `v2/current`; about 270 MB a release,
  4-7 GB after two months of daily runs. Every version but `current` is now
  removed after an install or upgrade, the result says how many.
- **.NET kept every SDK and runtime patch.** `dotnet-install.sh` removes nothing.
  After it runs, the older SDKs of the newest SDK's feature band (`10.0.4xx`) and
  the older runtime patches of its `major.minor` are removed - what rolls forward
  to the newest anyway. Another band or major and any preview are kept.

## [2.6.0]

### Changed

- **Readest (`com.bilingify.readest`) replaces Koodo Reader in the `apps` group.** Readest
  syncs progress, highlights and notes across Windows, Android and e-ink
  (Boox), and speaks KOReader's KOSync. The bootstrap never uninstalls, so
  Koodo Reader stays on a machine that has it; `flatpak uninstall io.github.troyeguo.koodo-reader` cleans it up.

## [2.5.1]

### Fixed

- **Bitwarden CLI** failed to install from cli-v2026.11.0 on (404): Bitwarden renamed its
  release zips, and the commercial-license build these names always meant is now
  `bw-bit-linux[-arm64]-{version}.zip`. The open-source build is `bw-oss-*`.

## [2.5.0]

### Added

- **Koodo Reader** in the `apps` group (Flatpak `io.github.troyeguo.koodo-reader`). An ebook reader for EPUB,
  MOBI, AZW3, PDF and comics, with highlights, notes and sync.

## [2.4.0]

### Removed

- **ripgrep.** `grep` is plain GNU grep again, aliased to
  `grep --color=auto`. The release binary and the `ripgrep/` config went with
  it, along with its deploy phase, the `RIPGREP_CONFIG_PATH` export and doctor
  check, and their tests. Both are left alone on a machine - the bootstrap
  never uninstalls - and `rm ~/.local/bin/rg && rm -r ~/.config/ripgrep`
  cleans one up.
- **sd.** `sed` does the same job and is already on every machine. The
  release binary is left in place; deleting `~/.local/bin/sd` cleans up a
  machine.

## [2.3.0]

### Removed

- **The libraries for building Python.** `libssl-dev`, `zlib1g-dev`,
  `libbz2-dev`, `libreadline-dev`, `libsqlite3-dev`, `llvm`, `libncurses-dev`,
  `tk-dev`, `libffi-dev` and `liblzma-dev` were there for pyenv to compile
  CPython. mise, which replaced pyenv, installs prebuilt CPython, so nothing
  builds one. `build-essential`, `xz-utils` and `zstd` stay. Installed
  packages are left alone - the bootstrap never uninstalls - and
  `sudo apt-mark auto <those packages> && sudo apt autoremove` cleans up a
  machine.

### Changed

- **Ghostty's scrollback key is `scrollback-limit-bytes` on 1.4 and later.**
  Ghostty 1.4 renamed `scrollback-limit`; the old name still works but is
  deprecated. The community .deb is still on 1.3, which does not know the new
  name, so the bootstrap reads `ghostty +version` and writes whichever key the
  installed Ghostty understands. The value is unchanged.
- **`copy-on-select` is `both`.** Ghostty 1.4 narrowed `clipboard` to the
  system clipboard only, so selecting text would stop filling the primary
  selection that middle-click pastes. `both` keeps both. Ghostty before 1.4
  has no `both`, so there the bootstrap writes `clipboard`, which meant the
  same thing.

## [2.2.0]

### Removed

- **lnav, btop, glow, tealdeer and yazi.** Unused. Their release binaries and
  configs went with them - `lnav/`, `btop/`, `glow/`, `tealdeer/` and `yazi/` -
  along with the phases that deployed and activated them, their doctor checks
  (the tldr page cache among them), the `y` yazi wrapper and their tests.
  `cheat` now previews a tool's `--help` instead of its tldr page. Everything
  already installed is left alone - the bootstrap never uninstalls - and so are
  the configs it deployed earlier. Deleting `lnav`, `btop`, `glow`, `tldr`,
  `yazi` and `ya` from `~/.local/bin` cleans up a machine.

## [2.1.0]

### Added

- **Neovim with LazyVim in place of vim.** Neovim and the tree-sitter CLI are
  release binaries - Ubuntu 24.04's neovim is 0.9.5, and LazyVim needs 0.11.2 -
  and the vim apt package is gone. Neovim's tarball is a whole install, so
  `RELEASE_<name>_TREE=yes` is new: the archive's top directory is kept in
  `RELEASE_TREE_DIR` (`~/.local/opt`) and its binaries are linked into
  `~/.local/bin`. A new `Neovim config` phase deploys LazyVim's starter with
  Catppuccin Mocha to `~/.config/nvim`: `init.lua`, `lua/config/lazy.lua` and
  `lua/plugins/colorscheme.lua` are the repo's, the rest is yours. An
  `init.vim` of yours is left alone. The first launch of `nvim` installs
  LazyVim and its plugins; tree-sitter and build-essential's compiler build the
  parsers. The zsh fragment aliases `vim` and `vi` to `nvim` and exports
  `EDITOR` and `VISUAL`.

### Changed

- **prek in place of pre-commit.** prek is a Rust rewrite that reads the same
  `.pre-commit-config.yaml` and runs the same hooks, from one binary and faster.
  It is upstream's release binary in `~/.local/bin`, not a `uv tool` as
  pre-commit was. A repo whose hooks came from `pre-commit install` keeps
  calling pre-commit until `prek install` rewrites them - pre-commit itself is
  not uninstalled.

- **`tree` is eza.** A `tree` alias runs `eza --tree` with the same icons and
  directories-first order as `ls`, in place of the tree package.

### Removed

- **The vim config and theme.** `vim/vimrc` and the Catppuccin colour scheme
  are gone, with the `vim config` phase and its doctor checks. Copies already
  in `~/.vim` are left alone; delete `~/.vim` to clean up.

- **xh.** curl does the job in practice. The release binary, the `http` and
  `https` aliases, the `xh config` phase, its doctor check and
  `xh/config.json` went with it.

- **difftastic, procs, jnv, gping and tree.** Unused: delta already renders
  every diff, btop covers processes, fx covers interactive JSON, trippy
  graphs latency, and `eza --tree` draws trees. The release binaries and the
  tree apt package are gone from `packages.conf`, the `procs config` and `jnv
  config` phases and doctor checks went with them, and so did the difftastic
  git settings (`diff.tool`, `difftool.*`, `pager.difftool`).
  Everything already installed is left alone - the bootstrap never
  uninstalls - and so are configs it deployed earlier and the git aliases
  `dft`, `ddiff`, `dshow` and `dlog`, which now point at a missing `difft`.
  Deleting `difft`, `procs`, `jnv`, `gping` and `xh` from `~/.local/bin` and
  `sudo apt remove tree` clean up a machine.

## [2.0.1]

### Fixed

- **`cat` prints the file and nothing else.** The `cat` alias ran `bat --paging=never`,
  which keeps bat's default style: a line-number gutter and a grid. Selecting
  the output in the terminal copied the numbers and `│` along with the text.
  It now passes `--style=plain` too, so syntax highlighting stays and the
  decorations go. `bat` itself is unchanged.

## [2.0.0]

### Removed

- **VS Code extensions.** `VSCODE_EXTENSIONS` is gone from `packages.conf`,
  along with the phase that installed them and the `--skip-vscode-extensions`
  flag, which is now an unknown option. Extensions already installed are left
  alone; VS Code itself still comes from the manifest. A hand-edited
  `packages.conf` that still defines `VSCODE_EXTENSIONS` loads fine - the
  array is just ignored.

## [1.49.0]

### Added

- **mise global settings**, `mise/settings.conf` at the repo root, one
  `key=value` per line and shared by all three platforms like `tools.conf`.
  A new `mise - global settings` phase applies it with `mise settings set`; a
  key your global `config.toml` already sets to something else is reported as
  `present` and left alone. The first setting is
  `idiomatic_version_file_enable_tools=node,python,ruby,go`: mise now reads
  `.nvmrc`, `.node-version`, `.python-version`, `.ruby-version` and
  `.go-version`, so another repo's runtime is picked up without a `mise.toml`.
  mise ships this list empty.
- **lazygit file icons**: `nerdFontsVersion: '3'` in `lazygit/config.yml`. The
  Meslo Nerd Font the bootstrap already installs covers it.
- **Exit code in the prompt**: starship's `status` module, off by default, is
  on. A failed command shows `✘ 127` before the red `❯`, plus the signal name
  for one that died of a signal (`✘ 130 INT`).
- **`git pull` rebases a diverged branch**: `pull.rebase=true` joins the git
  defaults, set only where unset. git otherwise stops with "Need to specify how
  to reconcile divergent branches"; `rebase.autoStash` already covers a dirty
  tree.
- **Clickable delta diffs**: `delta.hyperlinks=true`. File names and line
  numbers link to `vscode://file{path}:{line}`, so Cmd/Ctrl-click opens VS Code
  at that line; commit hashes link to the commit on GitHub.
- **lazygit**: the branches panel shows how far each branch is behind and
  ahead of main (`showDivergenceFromBaseBranch: arrowAndNumber`), the files
  panel shows `+N -M` per file (`showNumstatInFilesView`), and an editor or
  custom command returns straight to lazygit without the "press enter" pause
  (`promptToReturnFromSubprocess: false`).
- **lazydocker logs from quiet containers**: `logs.since: ''` and
  `logs.tail: '300'` in `lazydocker/config.yml`. The default shows only the
  last hour, so a container quiet for longer opened on an empty pane.
- **mise activates uv project venvs**: `python.uv_venv_auto=source` in
  `mise/settings.conf`. cd'ing into a project with a `uv.lock` activates its
  `.venv`; `uv sync` still creates it.

### Changed

- **atuin preview keeps one height**: `[preview] strategy = "fixed"` in
  `atuin/config.toml`. atuin's default, `auto`, resizes the preview to the
  selected command, so moving the selection between a short command and a long
  one made the Ctrl-R list jump. It now stays at `max_preview_height` (4
  lines).

### Fixed

- **lazygit no longer rewrites its config on every start.** `authorColors`
  sat under `gui:`; lazygit 0.66 moved it to `gui.theme:` itself and rewrote
  `config.yml`, which the next run then reported as drift and put back. It now
  lives under `gui.theme` in `lazygit/config.yml`.
- **A broken apt no longer ends the run.** The unused-packages report piped
  `apt-get autoremove --dry-run` with no `|| true`; with an interrupted dpkg
  or unmet dependencies apt exits 100, and under `set -e` and pipefail the run
  stopped there, before the config phases and the Summary.
- **`--doctor` and `--dry-run` no longer create config directories.** Asking
  k9s (`k9s info`), glow (`--help`) or lnav (`-h`) where their config lives
  creates it on first run. They are now asked only once `tool_has_config`
  finds the directory, as macOS already does; until then the doctor reports
  the theme as not deployed.

## [1.48.0]

### Added

- **Anki**, spaced-repetition flashcards, in the `apps` group, from Flathub
  (`net.ankiweb.Anki`, a verified publisher), beside Obsidian. macOS gets the
  `anki` cask and Windows `Anki.Anki`.

## [1.47.0]

### Added

- **Ollama**, local LLMs, with the dev group. `ollama run <model>` works, and
  k8sgpt can use it as an offline backend (`k8sgpt auth add --backend ollama`).
  It isn't in the Debian archive, and its release isn't a single binary: the
  tarball holds about 1.4 GB of GPU runtimes beside it. So it comes from
  ollama.com's script, which installs into `/usr/local` and adds an
  `ollama.service` that starts at boot, the counterpart of the app macOS and
  Windows start at login. The script is rerun only when GitHub has a newer
  release, pinned to that release with `OLLAMA_VERSION`. An `ollama` that is
  not in `/usr/local/bin` (a snap, say) is reported and left alone. `zstd`
  joins the dev group, because the release is a `.tar.zst`. `--doctor` checks
  that the service is running.
- **procs config**, `procs/config.toml` at the repo root: the busiest process
  first, state, resident memory and elapsed time as columns, and a dark theme
  that takes Catppuccin Mocha from the terminal's palette. Its column kinds
  are ones procs has on all three platforms. Deployed to
  `~/.config/procs/config.toml`, the path procs reads everywhere. A
  `~/.procs.toml` of yours is read first, so it is left alone and reported.
- **trippy config**, `trippy/trippy.toml` at the repo root: the AS name of
  each hop, hostname and IP side by side, the last frame kept on screen after
  quitting, and Catppuccin Mocha. AS lookups need trippy's own resolver, so
  hop names come from Cloudflare's DNS. `trip -c /dev/null` skips the file.
  `trip` runs under sudo here, and sudo sets `HOME` to root's, so the `trip`
  alias now passes your config with `-c`.
- **`ports [filter] [signal]`**, a zsh helper: listening TCP ports and the
  process behind each, from `lsof` when it is installed, else `ss`. A number
  filters by port, a word by process name. With fzf, Enter signals the picked
  owners, TERM by default, after printing the `kill` line. Without sudo only
  your own processes are named.
- **xh config**, `xh/config.json` at the repo root: every request follows
  redirects and exits non-zero on a 4xx or 5xx. `--no-follow` or
  `--no-check-status` undoes one for a run. There is no `--timeout`: xh's
  bounds the whole wait for a response, not only the connection, so a slow
  endpoint would fail. Colours stay `auto`, the terminal's palette. JSON has
  no comments, so the file carries a `"//"` key, which xh ignores. Deployed to
  `${XDG_CONFIG_HOME:-~/.config}/xh/config.json`, or `$XH_CONFIG_DIR` when
  set. `--doctor` checks it.
- **jnv config**, `jnv/config.toml` at the repo root: jnv's own defaults with
  Catppuccin Mocha in place of its ANSI colours - blue keys, green strings,
  peach numbers and booleans. jnv does not merge a partial file with its
  defaults and silently falls back to them on a key it cannot read, so the
  file holds every key, and `tools/test.sh` starts jnv on a pseudo-terminal to
  see the theme drawn. Deployed to
  `${XDG_CONFIG_HOME:-~/.config}/jnv/config.toml`; the defaults jnv wrote
  there on its first run are kept as `.bak`. `--doctor` checks it.
- **Git defaults**, set only where unset like the rest:
  `branch.sort=-committerdate`, `diff.colorMoved=default` with
  `colorMovedWS=allow-indentation-change`, `commit.verbose=true`,
  `help.autocorrect=prompt` and `init.defaultBranch=main`.

## [1.46.0]

### Added

- **jnv**, interactive jq: type a filter and watch the JSON it selects. A
  release binary (the gnu build: upstream's musl one is x86_64 only), in the
  `releases` section of the menu. It has no winget package, so Windows goes
  without, as with fx.
- **ripgrep config**, `ripgrep/config` at the repo root: `--smart-case`,
  `--hidden` with `.git/` left out (the same reach as the fzf file widgets),
  and long lines cut at 200 columns with a preview. Deployed to `~/.config/ripgrep/config`. rg
  reads it only through `RIPGREP_CONFIG_PATH`, which the zsh fragment exports when the
  file exists. `grep` is aliased to `rg`, so `grep` at the prompt picks up the
  same flags. `rg --no-config` or `--case-sensitive` overrides it for one
  search. `--doctor` checks the file and the variable.
- **yazi config**, `yazi/yazi.toml` at the repo root: dotfiles shown,
  natural sort (`file2` before `file10`) and each file's size beside its name.
  It sets only the keys that differ from yazi's preset. yazi never writes to
  the file, so the whole file is the repo's, like lazygit's `config.yml`, and
  the first replacement of yours is kept as `yazi.toml.bak`. `theme.toml`
  stays yours. `--doctor` checks it.
- **k9s behaviour settings.** Four keys in k9s's `config.yaml`, set the way
  `ui.skin` already is: only while still at k9s's default (`false`, which k9s
  writes out the first time it runs). A key you changed is left alone.
  `ui.logoless` gives the table back the rows the logo took, `ui.reactive`
  applies skin and config edits without a restart, `liveViewAutoRefresh` keeps
  describe and YAML views following the resource, and `skipLatestRevCheck`
  drops the start-up check for a newer k9s, since the bootstrap upgrades it.
  They are written as YAML booleans. k9s rejects the string `"true"`.
- **k9s plugins and aliases**, `k9s/plugins.yaml` and `k9s/aliases.yaml`,
  deployed where `k9s info` says they live. Both are the repo's whole: k9s
  never writes them after creating them. The first replacement of yours is
  kept as `.bak`.
  - `Ctrl-L` on a pod tails, with stern, every pod matching the view's filter
    (`/api` follows every replica). `Ctrl-L` on a deployment, statefulset or
    daemonset tails every pod it owns.
  - `Shift-D` on a container adds an ephemeral `nicolaka/netshoot` debug
    container that shares its processes. k9s asks first, because the change
    to the pod cannot be undone.
  - The aliases are k9s's own eight defaults plus `vwc` and `mwc` (admission
    webhooks) and `le` (leases).
  - Every plugin runs a program rather than a shell line, so the one file
    works on all three platforms. Helm values need no plugin: `v` on a
    release in k9s's helm view shows them.
  - `--doctor` checks both files.
- **kubecolor theme**, `kubecolor/color.yaml`: Catppuccin Mocha, so
  `kubectl` output matches the k9s skin. It sets only the base colours and a
  few data types, and kubecolor derives the rest. Deployed to
  `~/.kube/color.yaml`, or wherever `KUBECOLOR_CONFIG` points. The first
  replacement of yours is kept as `color.yaml.bak`. `--doctor` checks it.
- **yt-dlp config**, `yt-dlp/config`, deployed to `~/.config/yt-dlp/config`.
  - Downloads go to `~/Downloads` wherever you run yt-dlp from (`-P .` for
    the current directory).
  - Metadata and chapters, the thumbnail as cover art, and English or
    Ukrainian subtitles are embedded in the file rather than left beside it.
  - Merges go into `.mkv`, because yt-dlp cannot embed a thumbnail in `.webm`,
    YouTube's default merge, and would end the download in a post-processing
    error.
  - The file name stays yt-dlp's default. `--ignore-config` skips the config
    for one download, and `--doctor` checks it.
- **btop settings**, set the way `color_theme` already is: only while each
  key is still at btop's default. The process list is shown as a tree
  (`proc_tree`), the refresh is every second rather than two (`update_ms`),
  and `vim_keys` turns on h/j/k/l, which moves help and kill to Shift-H and
  Shift-K.
- **glow settings**: long documents open in a pager (`$PAGER`, or `less -r`),
  and text wraps at 100 columns rather than 80. Each is set only while still at
  the value glow writes into a new `glow.yml`. With the pager on,
  `glow -t` needs `-p=false`, because glow refuses both at once.

### Fixed

- **32-bit ARM and other machines got x86_64 release builds.** Every
  architecture that was not aarch64 mapped to x86_64, so on armv7l, i686 or
  riscv64 the GoReleaser-named tools (lazygit, glow, duf, lnav and more) were
  installed as binaries that cannot run there. Release builds are fetched for
  x86_64 and aarch64 only now. Elsewhere each one is reported `missing` (or
  `skipped`, when one is already there), and so is AWS CLI v2, before anything
  is downloaded.
- **The timer unit broke on a checkout path with a space or a `%`.**
  `ExecStart` split the path on spaces, and systemd read `%` as a specifier in
  every line. The path is now escaped (`%%`, `$$`, `\\`) and `ExecStart` quotes
  it. Checked with `systemd-analyze verify`. The unit is rewritten once, on the
  next run.
- **vim stopped on an E145 prompt in rvim and `vim -Z`.** Restricted mode
  refuses `mkdir()`, and the vimrc called it for `~/.vim/undo` whenever that
  directory was missing, so vim stopped on "Press ENTER" before opening
  anything. The call is now `silent!`. The undo file is turned on only once the
  directory exists, and until then undo lasts the session, vim's own default.

## [1.45.0]

### Added

- **Catppuccin Mocha for lazydocker**, from `lazydocker/config.yml` at the repo
  root - the colours lazygit already uses. As with lazygit, the theme lives in
  the one config file, so the whole file is the repo's and the first
  replacement of yours is kept as `config.yml.bak`. lazydocker has no
  `--print-config-dir`; the path follows its own lookup (`$CONFIG_DIR`, then
  `~/.config/jesseduffield/lazydocker` if it exists, then
  `~/.config/lazydocker`). `--doctor` checks it.

### Removed

- **tmux**, which was installed but never used or configured. An installed
  tmux is left alone; remove it by hand if you like.

### Fixed

- **The timer died on its first line every night**, with `HOME: unbound
  variable` in the journal and nothing recorded. A system unit without `User=`
  gets no `HOME`, and the script read it under `set -u` before the `EXIT` trap
  existed, so `--status` kept showing the last manual run. `HOME` now falls
  back to the account's passwd entry. `--doctor` also reports a failed last
  run of the service, not only whether the timer is active.
- **Flathub is added when it is missing.** Debian and Ubuntu ship flatpak with
  no remotes, so every flatpak failed with "No remote refs found for
  'flathub'" until someone added it by hand.
- **A changed conffile no longer stops apt.** dpkg's question went to
  `/dev/null`: an interactive run hung on it, and the timer failed with the
  package left half-configured. apt now keeps the local copy
  (`--force-confdef --force-confold`) and runs with
  `DEBIAN_FRONTEND=noninteractive`.
- **Ubuntu and Debian derivatives** (Mint, Pop!_OS, LMDE) use their base's
  `UBUNTU_CODENAME` or `ID_LIKE` for the vendor repos; Docker's and Azure CLI's
  URLs were 404s under the derivative's own ID.
- **`--doctor` changes nothing and follows the `--select` pick**: it no longer
  refreshes the apt index through sudo, and a package you unticked is noted as
  deselected rather than reported broken.
- **`--select` no longer offers packages that are already removed**: dpkg's
  `rc` rows (removed, config files left) read as installed.
- **A Meslo Nerd Font installed system-wide is found**: `fc-list | grep -q`
  failed under `pipefail` when grep stopped early.
- **A release whose binary reports an older number** (sd v1.1.0 says 1.0.0) is
  no longer downloaded again on every run.
- **A broken mise config no longer ends the run silently**, `--groups` without
  a value says so, a dry run no longer asks about packages new to the
  manifest, an untracked file no longer blocks the update, and a dry run
  reports a config that is already identical as current.
- README: `flatpak uninstall --unused` is not previewed, and the repository
  packages are not in the `--select` menu - it said otherwise for both.

## [1.44.0]

### Added

- **Catppuccin Mocha for eza, glow, lnav, vim and zsh-syntax-highlighting**,
  from the folders of the same names at the repo root. eza's `theme.yml` and
  vim's `vimrc` and colour scheme are the repo's (a file of yours already in
  their place is kept as `.bak`); glow and lnav get the theme file, and their
  style key is set only while it is unset; the syntax-highlighting styles are
  sourced just before the plugin. A `~/.vimrc` of yours still wins. `--doctor`
  checks each one, the highlighting by the style in effect in a login shell.
- **OrcaSlicer in `creative`, Chrome and Steam in `apps`**, from Flathub, which
  macOS and Windows already install. Steam is x86_64-only there and reports
  missing on arm64.

### Changed

- **A unit from before `--scheduled` is recognised anyway**: a run systemd
  started inside the bootstrap service's own cgroup counts as the timer. 1.43.0
  let the first run after an update read as automation, and that run installed
  packages new to the manifest that nobody had confirmed.

### Removed

- **GIMP and Inkscape** from `creative`, and the **`shellcheck`** release
  binary. Already installed copies are left alone.

## [1.43.0]

### Added

- **`--scheduled`**, passed by the systemd timer, so an unattended run can be
  told from the timer. Until now every run without a terminal was treated as
  the timer and left out any package new to the manifest since the last pick -
  right for the timer, wrong for Ansible or a CI job, whose whole purpose is to
  make the machine match the manifest. It implies `--yes`.

### Changed

- **A run with no terminal and no `--scheduled` installs the packages nobody
  has decided on**, without asking and without saving anything (the next
  manual run still asks). A package unticked in the menu stays out for every
  kind of run - that is a decision, not a gap. The timer behaves as before.
- The service unit's `ExecStart` now carries `--scheduled`. The next run
  rewrites the unit and reports it `upgraded`; until then the old timer runs
  without the flag and reads as automation.

## [1.42.0]

### Added

- **Antigravity CLI**, Google's agentic terminal tool - installed the same way
  as Claude Code just above it: a self-updating vendor script into
  `~/.local/bin`, since Debian has no package for it. Gated by
  `ANTIGRAVITY_CLI_ENABLED`. macOS gets it from a Homebrew cask and Windows
  from winget instead, since both have a real package.
- **ffuf**, the fast web fuzzer, in the network group next to nmap. Straight
  from apt: Debian 12/13 and Ubuntu 24.04 all carry it. macOS gets it from a
  Homebrew formula and Windows from winget (`ffuf.ffuf`).
- **Deno** as a release binary. macOS and Windows already had it; not in
  either archive, and the gnu build is the only Linux one Deno publishes.

### Changed

- **The first manual run opens the `--select` menu.** With no saved pick, an
  interactive run no longer installs the whole manifest: it opens the menu
  first, as if `--select` had been passed. Esc, or declining the removal prompt,
  saves nothing and stops the run before anything is installed - carrying on
  would install everything, which is what the menu was opened to avoid.
  The systemd timer and a dry run skip it, as nobody is there to answer.
  A machine that already has a pick is unaffected.

## [1.41.0]

### Added

- **`--select`: choose which packages this machine has**, the same design as
  macOS 1.43.0 and Windows 1.47.0: a menu of every apt package, flatpak and uv
  tool by group, plus a releases section for the release binaries, which
  belong to no group. Unticked and installed is uninstalled after one
  confirmation - apt-get remove through sudo, flatpak uninstall, uv tool
  uninstall, or the binary deleted from ~/.local/bin.
- **apt removals are simulated first.** apt-get remove takes everything that
  depends on a package with it - python3 would take half the system - so a
  removal that would take anything but the package itself is not run, and the
  result names what would have gone.
- **The pick lives in /var/lib/bootstrap-linux/selection**, not under $HOME:
  the systemd timer runs as root and has to read the pick a person made. An
  interactive run writes it through sudo, which it already has for apt.
  REQUIRED in packages.conf - zsh, git and uv - is always installed and locked
  in the menu. New packages are asked about once on a manual run; the timer
  installs none of them and reports each as deselected, and a section with
  nothing ticked counts as switched off.
- **The run history records a removal** as -pkg, and the summary counts
  removed, would-remove and deselected.

## [1.40.0]

### Added

- **A release archive is a whole install now.** It used to hold the platform
  directory alone, without the configs the script deploys from the repo root -
  starship.toml, the tool themes, mise/, tools/cli-parity.conf - so an install
  from it could not finish its shell and theme phases. Each archive now
  unpacks to one bootstrap/ directory laid out as the repo: the platform's own
  directory and every top-level entry but the other two platforms. It also
  carries a RELEASE file naming the tag and the repo.
- **An archive install updates itself** like a checkout: when a newer release
  is out, a run you are sitting at offers it, downloads that release's
  tarball, checks it against the published .sha256, unpacks it into a temp
  directory and copies it over the install - the same directory, so the
  systemd timer still finds the script. A download that fails or does not
  match leaves the install as it was. An archive from before this release has
  no RELEASE file; unpack this one once by hand and it updates from then on.
- **Update from a run**: when preflight finds a newer release, a run you are
  sitting at asks `Update to vX and rerun? [y/N]`. Yes fetches, moves the
  checkout to the tag - a branch fast-forwards, a detached checkout of a tag
  moves to the new one - and reruns the new script with the same arguments and
  `--skip-update-check`. Local changes, or a branch with commits the release
  lacks, and it refuses and says why rather than guessing. The systemd timer,
  `--dry-run`, `--doctor` and a run as root only print the line: git writing
  into your checkout as root would leave files you could not change. The rerun
  is an `exec`: bash reads a script as it runs, so the old process must not go
  on over a file that just changed under it.

## [1.39.0]

### Added

- **popeye**, in the cloud group next to k9s - same author, other half of the
  job: k9s is for looking at a cluster, popeye scans one and grades it -
  orphaned ConfigMaps and Secrets, pods without limits, services with no
  endpoints. A release binary; it answers only `popeye version`,
  which `binary_version` already tries last, so it needs no `VERSION_ARGS`.
- **k8sgpt**, beside it - the other question: popeye grades what is sloppy,
  k8sgpt lists what is broken right now (CrashLoopBackOff, Pending pods,
  unbound PVCs, an Ingress pointing at nothing). The scan is local; only
  `--explain` sends findings to an LLM backend, and `--anonymize` masks
  resource names before they leave the machine. A release binary,
  with the same `version`-only answer as popeye.
- Windows gets neither: no winget package exists for either tool.
- **mitmproxy** in the dev group - an HTTP(S) proxy that shows every request
  and response an app makes: Bruno sends requests, mitmproxy watches what your
  app, game or CLI sends. `mitmproxy` (TUI), `mitmweb` (browser UI) and
  `mitmdump`. HTTPS needs its CA certificate trusted, which stays a manual
  step - visit mitm.it through the proxy - since a bootstrap that silently
  trusts an interception CA is the wrong default. Through `uv tool`, in a
  new `GROUP_dev_UV`: the archive's package trails upstream by majors.

### Not added

- **ILSpy**, which macOS 1.42.0 and Windows 1.46.0 gained: upstream's Linux
  build is an amd64-only .deb, and there is no general installer for a .deb
  from a release yet - only ghostty's own block.

## [1.38.0]

### Added

- **Catppuccin Mocha for yazi**, the last tool in the set still on its own
  colours. The flavor is a directory rather than a file - `flavor.toml` and
  the `tmtheme.xml` the preview pane highlights code with - and it is
  deployed whole to `~/.config/yazi/flavors/`. What catppuccin publishes for yazi instead is a
  `theme.toml` naming a `.tmTheme` by absolute path, which one copy shared by
  three platforms cannot carry; the flavor package from `yazi-rs/flavors`
  (MIT) is self-contained, so it is the one vendored here.
- **`theme.toml` keeps the same rule as k9s and btop**: the file is yours, and
  `dark` is set only when it is unset - a flavor you chose is a choice, not
  drift. Both spellings count as set, the `[flavor]` table and a dotted
  `flavor.dark`, so a run cannot append a table that is already there.
- **`--doctor` checks the flavor**, the two files and the key that names them
  separately, the same three lines as macOS.

## [1.37.1]

### Fixed

- **difftastic stopped installing and upgrading.** 0.71.0 put the version into
  its asset name - `difft-0.71.0-x86_64-unknown-linux-gnu.tar.gz` where every
  release up to 0.70.0 was `difft-x86_64-unknown-linux-gnu.tar.gz` - so the
  URL the manifest builds has 404ed since. A machine that already has difft
  kept the copy it had; a fresh one got nothing. `verify-manifests.yml` caught
  it on both architectures, which is what that workflow is for.

## [1.37.0]

### Added

- **yazi, a file manager in the terminal**, as a release binary - two panes,
  previews through the tools already here (bat, fd, rg, ffmpeg), and its
  package manager `ya` beside it, both out of the one musl zip. With it a `y`
  wrapper in zsh: yazi writes the directory you quit in to `--cwd-file`, and
  `y` cds there, so browsing to somewhere and pressing q leaves you in it.
  `y` sits outside the fzf guard the other pickers are behind - yazi has a
  finder of its own.
- **Catppuccin Mocha for k9s, lazygit and btop.** The last three tools still on
  their own defaults while starship, bat, delta, atuin and ghostty share one
  palette. Each theme file is the repo's and is copied like any other config;
  what is not the repo's is the key that names it, because k9s rewrites
  `config.yaml` on every quit and btop rewrites `btop.conf` on every exit. So
  `k9s.ui.skin` and `color_theme` are set only when unset - a theme you picked
  is a choice, the same rule the git config already follows - and a run says
  `skipped` rather than replacing it. lazygit has no separate theme file at
  all, so there the whole `config.yml` is the repo's, and the first config that
  was not ours is kept as `config.yml.bak`.
- **`--doctor` checks that each theme is in effect, not merely deployed.** A
  skin file sitting in `skins/` with nothing naming it is the failure worth
  catching: every install step says ok and the colours never change. It reports
  the file and the key separately, and calls a theme of your own a note rather
  than a fault.
- **`--doctor` checks the `y` wrapper**, the way it already checks `gb`, `gs`,
  `fkill` and `cheat`.

### Changed

- **`k9s info` is what the script asks for k9s's paths**, rather than guessing
  at XDG: the directory moved in 0.30 and is different on every platform. The
  skins directory comes from the same answer.
- **`tools/test.sh` covers theme activation** - both writers driven against
  scratch files in every state a real config turns up in: absent, written
  before a theme was picked, holding the built-in default, already ours, and
  holding somebody else's. It drives whichever of the two scripts would really
  run on the machine, since `sed -i` takes a suffix on BSD and none on GNU.

## [1.36.1]

### Fixed

- **A finished bootstrap left the account on bash.** It installed zsh and wrote
  `~/.zshrc` and `~/.zshrc.bootstrap`, but never changed the login shell, so sshd
  and the terminal kept starting bash, which never reads either file. The
  `--doctor` probe missed it because it launches `zsh -lic` itself. There is now a
  `login shell` step that runs `chsh -s` through `run_priv` (no password prompt,
  fine unattended); it takes effect at the next login. `--doctor` reports the shell
  in `/etc/passwd` and flags anything that is not zsh.

## [1.36.0]

### Added

- **Four fzf pickers in zsh.** `gb` switches branch - local and remote, newest
  commit first, the log as the preview; picking a remote branch checks it out
  with `--track`. `gs` browses stashes with the diff (through delta) as the
  preview: Enter applies, ctrl-p pops, ctrl-x drops - apply is the default
  because it leaves the stash behind. `fkill [signal]` lists your own
  processes, Tab marks several, and prints the `kill` line it runs. `cheat`
  searches the `tools` list, previews the command's tldr page, and puts the
  chosen command on the prompt with `print -z`. Each only picks; what runs
  afterwards is an ordinary git or kill command. `gs` is not defined where
  Ghostscript already owns the name.
- **`--doctor` checks that `tools` and the pickers loaded**, in a login shell:
  a fragment that is deployed but never sourced, or a list that generated
  empty, now says so instead of surfacing as a missing command.
- **`--doctor` checks that every release binary launches.** On PATH at the
  right path is not the same as runnable: a wrong-architecture binary or a
  missing library passed every earlier check. It asks each for `--version` and
  treats any answer, even "unknown option", as launched; only 126, 127 and a
  crash (132, 134, 139) are broken.
- **`--doctor` reports the tldr page cache.** Absent is a note, since the
  first `tldr` fills it (`auto_update`); nothing under 30 days old is a note
  too. It reads the directory rather than running `tldr`, whose
  `--show-paths` would download the pages.

### Changed

- **`tools` is generated by one function, `emit_tools_function`**, and leaves
  its rows in `_TOOLS_ROWS` for `cheat`. It is tested with a description made
  of an apostrophe, `&`, a backslash and `$(...)`.
- **`tools/test.sh` covers the `tools` function, the pickers, and the new
  doctor checks** - including a scratch git repo driving `gb` and `gs`.

## [1.35.2]

### Changed

- **`tools` colours its columns.** The package name is dim, the command to
  type is green, the description is plain. The colours switch off when the
  output is not a terminal, so `tools | rg fd` still returns clean text. The
  generated function is one `printf` over an array of rows, every value
  single-quoted - an apostrophe in a description can no longer break the
  fragment.

## [1.35.1]

### Fixed

- **Tab on a directory path stopped listing anything.** `cat scripts/aws/<Tab>`
  drew an fzf pane reading `0/14` with fourteen matches and an empty list.
  carapace completes paths by giving zsh the bare file name to display and the
  full path as the value, with no `compadd` prefix; fzf-tab finds no prefix to
  strip and seeds the fzf query with the whole typed word, so fzf searched for
  `scripts/aws/` among names like `import.py` and matched none of them. The
  fragment now sets `zstyle ':fzf-tab:*' query-string prefix`, which seeds the
  query from the candidates' common prefix - the right answer with or without
  carapace, and the reason this only ever bit paths deep enough to have a
  slash in them.

## [1.35.0]

### Added

- **tealdeer (`tldr`)** in the `cli` group, as a release binary - Debian's
  lags upstream. A handful of worked examples per command instead of the man
  page. Its config (`tealdeer/config.toml`, deployed to
  `${XDG_CONFIG_HOME:-~/.config}/tealdeer`) turns on `auto_update`: the pages
  download on the first `tldr` call and refresh themselves every 30 days. The
  bootstrap never runs `tldr` itself - with that key set, even
  `tldr --show-paths` reaches the network, which a dry run must not.
  `--doctor` compares the deployed config with the repo copy.
- **lazydocker** in the `cli` group, as a release binary, aliased `lzd`.
  lazygit's sibling for containers: logs, restarts, stats and prune in one
  screen.
- **`lg` for lazygit.**

### Changed

- **fzf lists files with fd, and previews them.** Ctrl-T and Alt-C walked the
  tree with fzf's own walker, `node_modules` and build output included, and
  showed nothing but names. They now take `fd --hidden --exclude .git` -
  `.gitignore` respected, dotfiles such as `.env` still findable - and Ctrl-T
  previews the file in bat, Alt-C the directory as an `eza --tree`. fd and bat
  are resolved when the shell starts, through `$commands`, so an apt
  `fdfind`/`batcat` works too and the fragment's own `fd` alias cannot answer
  for the binary on a re-source.

## [1.34.2]

### Fixed

- **Housekeeping still stopped mid-phase, past the journal fix in 1.34.1.**
  The actual point of failure was the very next line: `flatpak uninstall
  --unused --dry-run`. `uninstall` has never had a `--dry-run` - that flag
  exists only on `flatpak prune`, for an unrelated purpose (pruning the
  OSTree object store, not listing installed-but-unused runtime refs) - so
  the command errored with `Unknown option --dry-run` every time, and the
  same `pipefail`/`set -e`/`2>/dev/null` combination silenced it. There is
  no safe read-only substitute: `--noninteractive` implies `--assumeyes` on
  `--unused`, so scripting around the missing flag risked doing the removal
  this phase promises never to do. The check is gone; `flatpak uninstall
  --unused` by hand is still there to run and review before answering yes.

- **`--doctor` misjudged three things that were actually fine.** `7zip`'s
  expected command was hardcoded to `7zz` - that name is macOS's; apt's own
  `7zip` package puts `7z` on PATH here. `~/.dotnet/tools` was checked
  against PATH unconditionally, when the shell fragment itself only adds it
  once `dotnet tool install -g` has created the directory - its absence is
  the fragment working as intended, not broken. And carapace's completer
  was checked for a function named `_carapace`; carapace 1.7 defines
  `_carapace_completer` instead, so a working completer was reported as
  never initialised.

- **`@releases` tools disappeared under WSL and other NAT'd or shared
  addresses.** Each one calls GitHub's API once, unauthenticated, to read
  its latest tag - 60 requests/hour per source IP, easy to spend across the
  20-plus tools this platform installs that way, and every one queued
  behind the first failure came back `failed` and was never installed, not
  just delayed. `GITHUB_TOKEN`/`GH_TOKEN` (read the same as `gh` itself
  reads them) or a `gh auth login` raise that to 5000/hour; either is now
  picked up automatically, computed once per run rather than per tool.

## [1.34.1]

### Fixed

- **Housekeeping stopped mid-phase, without a word, on WSL and anywhere else
  the journal is not persistent.** The disk-usage check piped
  `journalctl --disk-usage` straight into `sed`, and `journalctl` exits
  non-zero when there is no `/var/log/journal` to report on - which
  `pipefail` turned into the whole pipeline failing, and `set -e` then
  ended the run right there. `2>/dev/null` on the same line hid the only
  clue. Guarded with `|| true`, the same fix already applied to the stale
  `.deb` count just above it: no journal to report on is not a failure.

## [1.34.0]

### Added

- **`--doctor`: is it actually in effect?** Every phase in this script asserts
  that a package is *installed*. Nothing asserted that it works, and the
  difference is where this changelog's bugs live: `~/go/bin` missing from
  `PATH`, `~/.dotnet/tools` missing from `PATH`, the mise shims missing from
  `PATH`, a leftover apt `fd-find` shadowing the real `fd`, `format` and
  `right_format` in `starship.toml` never in effect, Tab never opening fzf.
  Every one of those was found by somebody noticing, months later, because a
  phase that installs a package has no idea whether the shell you type into can
  see it.

  So `--doctor` asks the only environment that can answer: a real login shell.
  One `zsh -lic` probe emits every fact at once - what each `cli` tool resolves
  to, which widget Tab and the up arrow are bound to, whether starship, atuin,
  carapace, zoxide and compinit initialised, what `node`, `go` and `java`
  resolve to, what is on `PATH`, whether the deployed config still matches the
  repo, whether the systemd timer is loaded. About a second for all of it; a shell
  per check would take a minute to say the same thing.

  Three verdicts, not two. `broken` is wrong, `ok` is right, and `present` is a
  judgement call left to the reader: a mise shim in front of a binary runs the
  same program through one more exec, and a config file that differs from the
  repo is only going to be replaced by the next run. Making those `broken`
  would have meant a doctor that cries wolf, which is a doctor nobody runs.

  It changes nothing and exits 1 if anything is broken, so it works as a check.
  Running it on the machine it was written on found a stale mise shim for `yq`
  sitting in front of Homebrew's, and a launchd agent that had never been
  installed.

- **`--history`: and what did it move?** `--status` answers "did last night's
  run work". This answers the other half. A snapshot of every dpkg package and every flatpak is taken
  before the packages phase and another after the upgrades, and the difference -
  `node 24.20.0>24.21.0`, `+ripgrep 14.1.1` - goes into the run record and into
  one line per run in `history`, next to it.

  The snapshot is allowed to fail, in pieces. `flatpak` is not on every
  machine, and a command that is missing entirely exits 127 - which, under
  `set -e` and a pipeline, would end a run over a snapshot taken for the
  *history*. Each listing now runs separately and each may fail; what still
  answers is recorded, and the run carries on either way.

  That is what *actually* moved, rather than what scrolled past in the output:
  and it is every dpkg package, not only the ones this manifest names, because `apt-get upgrade` moves plenty this script never mentions. A dist-upgrade that moves a hundred packages is summarised rather than printed in full. One line per run, oldest first, capped at 200 lines, which is
  eight months of nightly runs. `--history=n` for a narrower window; unattended
  runs are marked, because those are the ones nobody watched.

## [1.33.0]

### Added

- **`--status`: what did the last run do?** The timer has been starting this
  script at 04:20 for releases, and the only way to find out whether it worked
  was `journalctl -u bootstrap-linux` and a scroll - which is to say nobody
  found out until something had been broken for a week. macOS got this in its
  1.36.0; this is the same thing on the timer that had the problem first.

  Every real run leaves a key=value record: when, how long, the exit code,
  whether it was interactive, the counts, the id of every step that failed, and
  the message it died with. `--status` reads it back and exits 1 if that run
  failed, so it works as a check rather than only as something to read.

  Two paths, because two users run this script. The timer is root - apt needs
  that - so a single `$HOME`-relative path would file every unattended run
  under `/root` and hide it from the person asking. Root writes
  `/var/lib/bootstrap-linux/last-run` (0644, because the reader is not root),
  everyone else writes `${XDG_STATE_HOME:-~/.local/state}/bootstrap-linux/`,
  and `--status` reads whichever is newer and names it.

  Written from the `EXIT` trap: a run that dies in preflight is exactly the run
  worth knowing about, and recording only at the summary would have left
  yesterday's success sitting there looking current. `die` keeps its message
  for the record. Dry runs never write it.

- **One notification when an unattended run fails.**
  `SCHEDULE_NOTIFY_ON_FAILURE=yes` sends `notify-send` to every logged-in
  desktop session. The timer runs as root and root has no session bus, so the
  message is handed to each `/run/user/<uid>/bus` in turn rather than sent from
  the daemon's own environment, where it would go nowhere. Best effort by
  design: a headless machine has no bus and nobody to tell.

- **A housekeeping phase.** apt keeps every `.deb` it has ever downloaded in
  `/var/cache/apt/archives` and removes none of them; on a machine the timer
  upgrades nightly that is the entire install history sitting on disk.
  `APT_CLEANUP_PRUNE_DAYS` sets the age past which a cached download goes -
  the apt counterpart of `brew cleanup --prune=N` on macOS, and safe for the
  same reason: a cached download can be fetched again.

  Nothing is uninstalled. `apt-get autoremove` and `flatpak uninstall --unused`
  run with `--dry-run` and their findings are printed, the same line this
  script takes with `HELD`: both are usually right about orphaned packages, old
  kernels and unused runtimes, and "usually" is not good enough to do
  unattended at 04:20. The journal's size is reported with the
  `journalctl --vacuum-time` command rather than vacuumed, because the journal
  belongs to the whole system and not to this script.

## [1.32.0]

### Fixed

- **Temp files no longer survive an interrupted run.** Every `mktemp` went
  through a bare command substitution and was cleaned up only on the happy
  path, so a Ctrl-C between the `mktemp` and the `mv` left the half-written
  file behind - two `~/.zshrc.bootstrap.XXXXXX` files from interrupted runs
  were sitting in `$HOME` on this machine when this was found. Every temp path
  now goes through `mktemp_tracked`, and `trap` on EXIT, INT and TERM removes
  whatever is still there; INT and TERM re-exit with 130 and 143 rather than
  resuming where they were interrupted.

  `mktemp_tracked` assigns to a variable named by its first argument instead of
  printing the path: a command substitution would run the array append in a
  subshell, and the parent would forget the path - which is the whole point.

### Added

- **`~/go/bin` on `PATH`.** `go install` and the VS Code Go extension put
  `gopls`, `dlv` and `staticcheck` there, and nothing was adding it - the
  tools installed fine and then were not on `PATH`. Unrelated to where `go`
  itself comes from; it was missing before this release too.

- **`~/.dotnet/tools` on `PATH`**, next to the existing `DOTNET_ROOT` line.
  `dotnet tool install -g` installs there. macOS gets this from the SDK
  installer's `/etc/paths.d` entry and Windows from the installer's user PATH;
  only Linux was missing it.


- **node, go and java come from mise on all three platforms**, declared once in
  `mise/tools.conf` at the repo root. They used to come from three different
  places - brew on macOS, winget on Windows, and *nothing at all* on Linux,
  where `grep -cE "nodejs|golang-go|openjdk" packages.conf` returned 0 and a
  fresh machine simply had no Node until somebody ran `mise use -g` by hand.
  mise was installed everywhere and managing nothing: `mise ls -g` was empty.

  `mise use -g` merges into the user's global config rather than replacing it,
  so a tool added by hand survives a bootstrap run. Removing the packages from
  the manifests does not uninstall them - `brew uninstall node go`,
  `brew uninstall --cask microsoft-openjdk@21` and the winget equivalents are
  yours to run when you want the disk back.

  Python is deliberately not in the list: OS packages link against the system
  python3, and a mise shim in front of it breaks them.

- **The mise shims directory on `PATH`** in the zsh fragment. `mise activate`
  covers interactive shells, `JAVA_HOME` included, but never sees a
  non-interactive `ssh host command`, a cron job, or a Makefile an IDE runs.
  Activation still takes precedence where both apply.


- **Seven git defaults**, set the same way the delta and difftastic keys
  already are - only where the key is unset, so an existing value stays:
  `push.autoSetupRemote` (push a new branch without the `--set-upstream`
  dance), `fetch.prune` (stop completing months of deleted `origin/*`),
  `diff.algorithm=histogram` (better on moved and reindented code, and it is
  what delta and difftastic then render), `rebase.autoStash`,
  `column.ui=auto`, `merge.conflictStyle=zdiff3` (the common ancestor in a
  conflict, not just the two endings) and `tag.sort=-version:refname`
  (`v1.10.0` above `v1.9.0`).

  The tag field is `version:refname`; a plain `-version` is rejected at use
  with `fatal: unknown field name: version`.


- **`lazygit` in `RELEASES`.** A git TUI: stage hunks, rebase, stash and
  branch without leaving the terminal. A release binary, not an apt package -
  Debian's trails upstream. Its assets are `linux_x86_64`/`linux_arm64`, so the
  entry uses `{GORELEASER_ARCH}` rather than the `{ARCH}` that expands to
  `amd64`.


- **Catppuccin Mocha for bat, delta and fzf.** The palette was already deployed
  for starship, ghostty and atuin, and stopped at the three tools you read
  output in: `bat` rendered in its own default theme, `delta` in bat's, and
  `fzf` in its own colours.

  - `bat/config` and `bat/themes/Catppuccin Mocha.tmTheme` at the repo root,
    deployed to bat's config directory by a new **bat config** phase - the
    same shared-file shape `starship.toml` and `atuin/` already use. bat since
    0.24 reads the themes directory at startup, so the `bat cache --build`
    fallback is a no-op on anything current.
  - `delta.syntax-theme=Catppuccin Mocha` in the git config phase, set only
    when bat is installed: delta highlights through bat's theme store, so a
    diff and a `bat` of the same file now match.
  - `FZF_DEFAULT_OPTS` with the Catppuccin colours. fzf-tab shells out to fzf
    and inherits them.

- **`MANPAGER` through bat**, so man pages get the same theme. `col -bx`
  strips the overstrike backspaces groff emits for bold and underline, which
  bat would otherwise render literally. Set for `batcat` as well as
  `bat`, the same way the `cat` alias above it already is - Debian's apt
  package installs the binary under that name.

## [1.31.0]

### Removed

- **oh-my-zsh**, matching `macos/bootstrap.sh` 1.33.0. It was a framework
  loaded to do four things, and `ZSH_THEME` has been empty since starship
  took the prompt, so its theme half was dead weight. On macOS this saved
  ~210ms of a ~500ms startup; the shape here is the same.

  It mattered more on this platform, because oh-my-zsh was also the *loader*:
  `plugins=()` was what sourced fzf-tab, zsh-autosuggestions,
  zsh-syntax-highlighting and zsh-completions out of `custom/plugins`. They
  are now cloned to `~/.local/share/zsh/plugins` and sourced by absolute path,
  in the order the plugin list implied - fzf-tab after `compinit`,
  syntax-highlighting before the history search that wraps its widgets.

  An existing `~/.oh-my-zsh` is left alone; nothing sources it any more, so
  removing it is a manual `rm -rf`.

### Changed

- **`ZSH_CUSTOM_PLUGINS` is now `ZSH_PLUGIN_REPOS`**, same `name|url` format,
  no longer named after a directory that no longer exists. `ZSH_THEME` and
  `ZSH_PLUGINS` are gone, along with their manifest validation;
  `ZSH_ENABLED` still gates the phase. The `completion perms` check now walks
  the new plugin directory instead of `~/.oh-my-zsh`.

- **`zsh-history-substring-search` is a `ZSH_PLUGIN_REPOS` entry.** It used
  to arrive inside oh-my-zsh as the bundled `history-substring-search`
  plugin, and the Up/Down bindings in the fragment would otherwise have had
  nothing to bind to.

### Added

- **The four things oh-my-zsh was still doing**, written into the fragment:
  `compinit` (security-checked once a day, cached otherwise, caching in
  `~/.cache/zsh`); `source <(fzf --zsh)` for Ctrl-R, Ctrl-T and Alt-C;
  the completion styles worth keeping from `lib/completion.zsh`
  (case-insensitive matching, `special-dirs`, group names, `WORDCHARS=''`);
  and the keys from `lib/key-bindings.zsh` - Home, End, Delete,
  PageUp/PageDown, Ctrl-arrow word motion, `magic-space`, `^X^E`, and
  `bindkey -e` so the keymap no longer depends on `$EDITOR`. Plus
  `zmodload zsh/complist` for the `menuselect` bindkey, the
  `..`/`...`/`-` directory aliases with `AUTO_CD` and `AUTO_PUSHD`, the tab
  title from `termsupport.zsh`, and `/etc/zsh_command_not_found` in place of
  the `command-not-found` plugin.

## [1.30.0]

### Changed

- **The `Manual - reported only` phase is skipped when `MANUAL` is empty**,
  instead of printing a header with nothing under it in every run. `MANUAL`
  has been empty here since before this entry, so the phase never had anything
  to say.

### Added

- **`sd`, `xh` and `doggo` in `RELEASES`.** A `sed` replacement that takes
  literal strings, an HTTP client that speaks JSON without a row of curl
  flags, and a `dig` that prints a readable table - on a fresh Debian or
  Ubuntu box `doggo` is the only DNS client here, since `dnsutils` is not in
  the apt list. All three are release binaries: none is in the archive. The
  zsh fragment aliases `dig` to `doggo` and adds `http`/`https` for `xh`
  (upstream ships `xhs` as a symlink inside the tarball, which
  `install_release_bins` does not copy); `sd` deliberately gets no `sed`
  alias, since its pattern syntax is not sed's and anything pasted from a
  script would quietly do something else.

## [1.29.1]

### Changed

- **Release-binary upgrade lines now name the package (`uv`, `bat`, `helm`,
  ...) instead of a hand-written description ("Python package and venv
  manager").** Matches how `windows/bootstrap.ps1` labels its winget rows.
  The now-unused `RELEASE_*_DESC` entries are gone from `packages.conf`.

## [1.29.0]

### Added

- **A self-update check in Preflight.** If the checkout is a git clone with a
  GitHub `origin` and at least one tag, `bootstrap.sh` compares it against
  that repository's latest release and prints one line when it's behind -
  `BOOTSTRAP_VERSION` is this script's own number and never lines up with the
  bundle's `vYYYY.MM.DD` tag, so the two are compared separately. Never
  installs anything itself, never fails the run: no git, no GitHub origin
  (a fork hosted elsewhere), no tags, or no network all skip silently.
  `--skip-update-check` opts out.

## [1.28.0]

### Added

- **`VSCODE_EXTENSIONS` in `packages.conf`, and a new phase in
  `bootstrap.sh` that installs them.** Curated from `code --list-extensions`
  on the Windows machine, same list on all three platforms. Install-only:
  never uninstalls an extension that isn't listed. Skips with `no-gui` on a
  headless box (VS Code itself needs a desktop) and with `missing` if the
  `code` CLI isn't on PATH yet; `--skip-vscode-extensions` opts out.

## [1.27.1]

### Added

- **`REPO_<name>_CODENAME_MAP`** - `release:published` entries that point
  `{CODENAME}` at a release the vendor does publish.
- **fx as a release binary**, for x86_64 and aarch64. In neither archive, and
  until now Homebrew only; `cli-parity.conf` had it absent on Linux.

### Changed

- **Java leaves apt for mise** (`mise use -g java@temurin-21`), as Node and Go
  did in 1.27.0. bookworm has no `openjdk-21-jdk`, only 17, so the worker
  reported it missing on every run.
- **`verify-manifests.yml` checks what the machines run, not only trixie on
  x86_64.** apt names are resolved on bookworm, trixie and Ubuntu 24.04;
  release assets on amd64 and arm64; and the new `tools/verify-repos.sh` checks
  that every `REPOS` suite exists and carries its packages on each release and
  architecture - the check that would have caught the Azure CLI 404 below.

### Fixed

- **A Flatpak with no build for the machine's architecture reported
  `failed`.** Blender, Zoom and Bruno are x86_64-only on Flathub; on arm64 they
  now report `missing`, as an apt package a release lacks does.

- **`apt index` could not refresh on trixie, on every run.** The Azure CLI
  source asked packages.microsoft.com for a `trixie` suite, which does not
  exist (404 on its Release file), so every `apt-get update` failed. On
  trixie it now uses `bookworm`. Bookworm hosts are unchanged.

## [1.27.0]

### Added

- **`GROUP_<name>_UV`** - Python CLIs installed with `uv tool install`, each in
  its own environment, and kept current with `uv tool upgrade`. Entries are
  `name` or `name|extra arguments`. The phase runs after the release binaries,
  which bring uv, and honours `--groups`, `--dry-run` and `--skip-upgrade`.
- **`GHOSTTY_DEB_REPO`** - where Ghostty's `.deb` comes from; see Changed.
- **The Bitwarden CLI (`bw`) as a release binary**, for x86_64 and aarch64.
  In neither archive. Requested directly; 1.26.0 had left it out.
- **`RELEASE_<name>_TAG_PREFIX`** - for a repository that releases several
  products under one "latest". bitwarden/clients tags web, desktop, browser
  and cli releases side by side, and its latest is whichever shipped last; with
  `cli-v` the newest CLI tag is taken instead. `verify-manifests.yml` does the
  same.
- **`RELEASE_<name>_ASSET_<arch>`** - an asset name for one architecture, by
  `dpkg --print-architecture`, over `RELEASE_<name>_ASSET`. Bitwarden names its
  x86_64 zip without an architecture and its arm64 zip with one, which no
  placeholder spells for both.

### Changed

- **atuin and trippy are release binaries, not apt packages.** Ubuntu 24.04
  carries neither, so on a noble host (WSL included) both were reported
  missing and never installed. On Debian the archive lagged: trixie's atuin is
  18.6.1 against the self-hosted sync server's 18.22.0, and its trippy 0.12.2.
  Both now come from upstream's musl builds, for x86_64 and aarch64, into
  `~/.local/bin` like starship and uv.

  A copy apt installed earlier is not removed, and `~/.local/bin` is ahead of
  it on PATH in the zsh fragment; `sudo apt remove atuin trippy` tidies it.

- **The modern CLI bundle is release binaries too**: bat, delta, eza, fd,
  ripgrep, zoxide, fzf, jq, yt-dlp, btop, procs, dust, duf, glow and lnav, plus
  gping and shellcheck. Ubuntu 24.04 has no procs, dust or glow, and trails
  upstream on the rest by one to three years - yt-dlp from April 2024, which
  YouTube has long since broken, and fzf 0.44, from before `fzf --zsh`. trixie
  is closer, never current. musl builds where upstream makes them for both
  architectures; eza and delta are gnu, needing glibc 2.18 and 2.34 on x86_64.
  yt-dlp is upstream's zipapp, one file for every architecture, run by
  `python3`. `tools/cli-parity.conf` marks them `@releases`.

  Tags such as `jq-1.8.2` and `gping-v1.21.0` resolve to their version, here
  and in `verify-manifests.yml`; `${tag#v}` alone would have reinstalled both
  on every run.

- **gh comes from GitHub's own apt repository** (`REPO_githubcli`): 2.100.0,
  where Ubuntu 24.04 has 2.45 and trixie 2.46. Its key is a binary keyring,
  which `gpg --dearmor` rejects, so `setup_repo` now converts only
  ASCII-armoured keys and installs binary ones as they are.

- **Node and Go leave the apt list for mise**, as OpenTofu did on Windows:
  Ubuntu 24.04 ships Node 18, past end of life, and Go 1.22. Run once:
  `mise use -g node@lts go@latest`.

- **ansible, ansible-lint, pre-commit and yamllint are `uv tool` installs** in
  the `infra` group, which keeps its name: Ubuntu 24.04 has ansible-lint 6.17
  against 26.8 upstream. `ansible` brings ansible-core's commands through
  `--with-executables-from ansible-core`.

- **Ghostty comes from the community .deb** that ghostty.org's Debian and
  Ubuntu instructions point to, `mkasberg/ghostty-ubuntu`. It sat in the
  `apps` apt list, which neither archive carries before Ubuntu 26.04, so it
  never installed. The `.deb` is chosen as that project's install.sh chooses -
  Ubuntu by version, Debian by codename - and handed to apt, instead of piping
  the script into bash. Releases it does not build for, bookworm among them,
  are reported missing.

- **Nothing apt installed earlier is removed.** `~/.local/bin` is ahead of
  `/usr/bin` on a login's PATH, so the new copies win. To tidy up:

  ```
  sudo apt remove bat eza git-delta fd-find ripgrep zoxide fzf jq yt-dlp btop \
    procs du-dust duf glow lnav gping shellcheck nodejs npm golang-go \
    ansible ansible-lint pre-commit yamllint
  ```

### Fixed

- **`trip` would have failed as a release binary.** The alias was
  `sudo trip`, and sudo's `secure_path` leaves out `~/.local/bin`. It now
  resolves the full path when the alias is defined.
- **The script puts `~/.local/bin` on its own PATH.** It never had, so a step
  that looked for a release binary by name - delta for the git config, atuin
  and carapace for theirs - missed one installed earlier in the same run, or
  under the timer, and skipped. The one-off `RELEASE_BIN_DIR` checks that
  worked around it are gone.
- **A leftover apt `fd-find` shadowed the real `fd`.** The fragment aliased
  `fd` to `fdfind` whenever `fdfind` existed; it now does so only when there is
  no `fd`.

## [1.26.0]

### Changed

- **`atuin/config.toml` points sync at the self-hosted server**
  (`sync_address = "http://192.168.50.6:8087"`) instead of atuin's own
  `api.atuin.sh` default. That is `roles/atuin` on raspberrypi_master in
  `mpostument/raspberry-setup`, on the house LAN only - 8087 because the
  OpenTelemetry collector holds 8888 there.

  Sync is still off until you run `atuin register` (or `atuin login` with the
  key `atuin key` prints): this says where, not whether. Off that network a
  machine records locally and syncs when it is back.

### Added

- **`com.bitwarden.desktop` from Flathub in the `apps` group.** Not in the
  Debian archive, so Flathub it is, beside Obsidian, Bruno and DBeaver. The
  desktop app is the vault outside the browser; autofill itself comes from the
  browser extension. Like the rest of `apps`, it is skipped on a headless
  machine.

  The CLI is deliberately not added: it only pays off once secrets are being
  copied into a terminal by hand.

- **A `network` group: `trippy`, `gping` and `nmap`.** Per-hop loss and
  latency in one live view, a ping graph for one host or several, and what a
  host exposes. trippy and gping arrive with trixie; on bookworm they are
  reported missing, as eza already is. The zsh fragment aliases `trip` to
  `sudo trip`: trippy needs raw sockets and has no unprivileged mode on Linux.

- **`org.flameshot.Flameshot` from Flathub in the `creative` group**, beside
  OBS. Screenshots annotated before they are copied: arrows, boxes, numbered
  markers, blur. Flathub rather than apt because Debian's is 12.1.0 and
  Flathub's 14.0.0, and the Wayland fixes are in between. It does not take the
  Print key by itself: on GNOME, bind a custom shortcut to
  `flatpak run org.flameshot.Flameshot gui`.

- **`kubecolor`, `uv` and `carapace` as release binaries.** Debian's kubecolor
  is 0.0.20, from before the kubecolor/kubecolor fork; uv and carapace are not
  in the archive at all.
  - `kubectl` is now an alias for `kubecolor`, which passes every argument
    through and only adds colour, and `k` one for `kubectl`.
  - carapace completes the CLIs zsh has nothing for. git is excluded
    (`CARAPACE_EXCLUDES=git`): zsh's own completion for it is better.
  - uv handles Python packages and venvs; mise still picks the Python version.

- **`difftastic` as a release binary, and git settings for it.** A structural
  diff: it compares syntax, so a reformat is not a change. Not in the Debian
  archive; the gnu build, because upstream's musl build is x86_64 only. delta
  stays the pager for `git diff`, `show`, `log` and `add -p`; difftastic is
  asked for per command:
  - `git difftool` or `git dft` (`diff.tool=difftastic`, no prompt, paged)
  - `git ddiff`, `git dshow <rev>`, `git dlog` - difftastic in place of the
    patch

  Never `diff.external` globally: its output is not a patch, so
  `git diff > x.patch` and `git apply` would stop working. delta passes
  difftastic's output through byte for byte, so the pager needs no exception.
  Like delta's, each key is set only when unset.

- **`git sdiff`** - the delta view side by side
  (`-c core.pager='delta --side-by-side' diff`), set with delta's keys.

- **`org.onlyoffice.desktopeditors` from Flathub in `apps`.** An office suite
  built around .docx, .xlsx and .pptx, so files from Microsoft Office keep
  their layout more often than in LibreOffice. Not in the Debian archive.
  AGPL-3.0: free for personal and company use.

- **Completion for the CLIs carapace has no completer for.**
  - **stern and yq:** carapace specs in `carapace/specs/`, deployed to
    `~/.config/carapace/specs` (or an absolute `$XDG_CONFIG_HOME`). Both are
    Cobra apps, so each spec is one line handing Tab to the tool's own
    `__complete`. Set by content, like the atuin config.
  - **mise:** `mise completion zsh` in the fragment - small, and it asks mise.
  - **uv:** its zsh script is ~570 KB, so the fragment registers a stub that
    loads it on the first Tab after `uv` and replaces itself with the real
    `_uv`; a new shell pays nothing for it.

- **`RELEASE_<name>_VERSION_ARGS`** - the arguments that make a release binary
  print its own version, where the usual guesses do not. kubecolor hands
  unknown arguments to kubectl, so without it `kubecolor version` would report
  kubectl's version and kubecolor would be reinstalled on every run.

- **`--skip-repos`** - add no third-party apt sources and install none of
  their packages. For a host where something else already owns them: two
  definitions of one repo with different `Signed-By` keyrings makes apt
  refuse to read *any* source, and every package then reads as unavailable.
  Hit on a Pi whose Docker repo is Ansible's (`docker.asc`) while this script
  writes `docker.gpg`.

### Fixed

- **`bootstrap.sh` was committed non-executable** (100644, where
  `macos/bootstrap.sh` is 100755), so a fresh clone could not run it and the
  systemd timer's `ExecStart` failed the same way. Now 100755.
- **starship's asset name 404'd on arm64.** Upstream ships a gnu build for
  x86_64 only; the manifest now asks for the musl build, which exists for
  both.
- **`tools` never listed the cli tools taken as release binaries.** Rows marked
  `@releases` in `tools/cli-parity.conf` were skipped, so yq was missing from
  the list; they are now listed after the apt packages, with difftastic.

## [1.25.0]

### Added

- **`atuin` in the `shell` group, and a zsh init line that gives it Ctrl+R.**
  It replaces the history *search*, not the history file: every command is
  also recorded in SQLite with its exit code, duration, working directory
  and session, so the search can filter on all of it. The `setopt` block
  above it is untouched and `~/.zsh_history` keeps being written, which is
  what makes this reversible - drop the init line and nothing is lost.

  Init runs *after* the fzf and fzf-tab bindings because the last `bindkey`
  wins, and it is passed `--disable-up-arrow` so Up stays on
  `history-substring-search-up`. Those two keys answer different questions:
  Up continues a prefix you have started typing, Ctrl+R searches everything
  you have ever run. Sync is opt-in and off until you run `atuin login`.

- **`atuin/config.toml` and a Catppuccin Mocha theme, deployed the way
  `starship.toml` is - one copy at the repository root, identical on all
  three platforms.** atuin generates its own `config.toml` on first run, so
  the first deploy replaces a generated file rather than a hand-written one.

  The search now opens 20 lines tall rather than taking the whole window,
  shows the selected command in full above the list, shows the filter tabs
  so the current mode is visible, and runs on Enter instead of only putting
  the command on the line. Esc restores what you had typed before opening
  the search rather than the query, and scrolling past the last result
  closes it rather than wrapping. `history_filter` drops bare `ls`/`cd`/
  `clear`-class commands - with an argument they are still recorded, because
  `cd ~/some/deep/path` is worth recalling and `cd` is not.

  The theme is upstream catppuccin/atuin's mocha-blue, whose hexes are the
  ones `starship.toml`, Ghostty and the Windows Terminal scheme already use.

- **`mise`, from the vendor script at `https://mise.run`.** Not in the
  Debian archive, so it arrives the same way Claude Code does -
  `MISE_ENABLED` / `MISE_INSTALLER` in the manifest, a `mise self-update -y`
  on an existing install, and `present` rather than a fight if another
  installer owns the binary.

### Removed

- **pyenv, pyenv-virtualenv, nvm and tenv - `mise` replaces all four.**
  `TOOLS` is now empty, `tenv` is out of `RELEASES`, the `pyenv` and `nvm`
  oh-my-zsh plugins are out of `ZSH_PLUGINS`, and the fragment's `pyenv
  init` / `NVM_DIR` lines are replaced by one `mise activate zsh`.

  **This is the breaking half.** tenv was carrying seven binaries, and
  `tofu`, `terraform` and `terragrunt` were three of them - they are gone
  from `~/.local/bin` until mise is told to provide them:

  ```
  mise use -g opentofu@latest terraform@latest terragrunt@latest
  ```

  Existing `.python-version` and `.nvmrc` files keep working, since mise
  reads both, but the interpreters themselves are not inherited: what pyenv
  and nvm installed stays in `~/.pyenv` and `~/.nvm`, unmanaged and no
  longer on PATH. Re-install what you still use with `mise use -g
  python@3.14 node@lts`, then delete those two directories by hand.

## [1.24.0]

### Added

- **A `claude-code` Starship profile, so Claude Code's statusline reuses the
  same catppuccin theme as the shell prompt instead of the plain default.**
  `starship.toml` (deployed identically to all three platforms) now defines
  `[profiles] claude-code = "$directory$git_branch$claude_model$claude_context$claude_cost"`
  plus the `claude_model`, `claude_context` and `claude_cost` module configs
  it references. Since Claude Code's statusline is a standalone line rather
  than an addition to the shell prompt, the profile repeats
  `$directory`/`$git_branch` rather than depending on the main `$format`.
  `claude_context` (a 10-cell gauge) and `claude_cost` colour themselves via
  threshold, not a flat `style` — green under 60% context / \$1 cost, yellow
  up to 80%/\$5, red beyond. Wire it up per-machine with `/statusline` in
  Claude Code, or by hand in `~/.claude/settings.json`:
  `{"statusLine": {"type": "command", "command": "starship statusline claude-code"}}`.

## [1.23.0]

### Added

- **`git-delta` in the `cli` group, and a `Git config` phase that points git
  at it.** `core.pager = delta` covers `git diff`, `git show` and `git log
  -p`; `interactive.diffFilter = delta --color-only` covers `git add -p`,
  which is where word-level highlighting earns its place. The binary is
  `delta`; only the package is called `git-delta`.

  Delta shares its syntax-highlighting engine with `bat`, already in this
  group, so the two agree about what a file looks like.

  The two keys are set **only when unset**. An existing `core.pager` is
  somebody's decision, not drift, so it is reported `present` and left alone
  rather than replaced - the same rule already applied to software another
  installer owns.

  This is a new phase on this platform - git config was not managed here
  before.

- **The context-sensitive right prompt, which this manifest's zsh fragment
  did not have.** 1.22.0 named the drift rather than fixing it: the shared
  `starship.toml` had the profiles, macOS's fragment had the widget that
  calls them, and this one had neither. It does now, generated from the same
  block macos/bootstrap.sh writes - the two fragments are byte-identical, so
  typing `kubectl`, `aws`, `az`, `gcloud`, `terraform`/`tofu` or `dotnet`
  puts the same thing on the right of the same prompt on either platform.

### Changed

- **`tenv` replaces `tofuenv`.** Upstream's own call, not a taste: tofuenv's
  README announces tenv as "a successor for **tfenv** and **tofuenv**", both
  are the same `tofuutils` org, and tofuenv's maintenance badge still reads
  2024 (last commit 2026-02, against 2026-09 for tenv).

  The reason it matters here rather than being housekeeping: tenv manages
  **Terragrunt** versions as well as OpenTofu and Terraform. A Terragrunt
  tree pins the terragrunt version it expects the same way it pins the
  terraform one, and nothing in this manifest could do anything about that
  before - tofuenv does not know terragrunt exists.

  Not a `TOOLS` git clone like tofuenv was: tenv is a Go binary, so it moves
  to `RELEASES` alongside tflint and starship, and the `$HOME/.tofuenv/bin`
  line drops out of the zsh fragment - `~/.local/bin` is already on PATH
  there.

  Two things in the release mechanism had to grow for it, both small and
  both reusable:

  - **`RELEASE_*_BINS`**, an optional list, because one tenv archive carries
    seven binaries - `tenv` plus the `tofu`/`terraform`/`terragrunt`/
    `terramate`/`atmos`/`tf` proxies that exec it. Installing only the one
    named in `RELEASE_*_BIN` would have put `tenv` on PATH and none of the
    commands anybody actually types. All seven are installed, which is also
    the set Homebrew's formula lays down, so the two platforms carry one
    list rather than two.
  - **`{GORELEASER_ARCH}`**, a third arch spelling. goreleaser's default
    Linux archives are `x86_64`/`arm64`, and neither existing placeholder
    covers both halves: `{ARCH}` is dpkg's `amd64`/`arm64` and
    `{UNAME_ARCH}` is uname's `x86_64`/`aarch64`. `verify-manifests.yml`
    substitutes the new one too - a placeholder it does not know stays
    literal in the URL and the asset check 404s on it.

- **Comments cut back to what a reader cannot work out from the code.** The
  scripts, manifests, the shared `starship.toml`, the workflows and the
  READMEs carried around 3,900 lines of commentary between them - restated
  code, history of choices already made, and the same reasoning written out
  again in each of the three platforms. What stays: section headings, the
  `shellcheck` and `#Requires` directives, `bootstrap.ps1`'s comment-based
  help (that one is the script's `-?`, not commentary), and the traps a
  future edit would otherwise walk into - bash 3.2 arrays, TOML key order,
  `fzf-tab.zsh`'s filename, `Get-Item function:prompt`. CHANGELOG.md is
  untouched; the release workflow reads it.

- **The prompt shows the whole path again, not just the repository
  folder.** `truncate_to_repo` is Starship's own default and it cuts away
  everything above the repo root, so standing in a checkout showed
  `chronosphere-infra` and nothing else - no help at all when the question
  being asked is which of three checkouts this is. The path now reads from
  `~` down, with everything above the repo root dimmed so the extra width
  does not compete with the part that says where you are, and anything past
  eight components dropped behind a `…/` that admits it - Starship's default
  truncation symbol is an empty string, which truncates just as hard and
  says nothing.

- **`openjdk-21-jdk` replaces `default-jdk`.** What installs today does not
  change: trixie's `default-jdk` depends on `openjdk-21-jdk`, and trixie is
  what `verify-manifests.yml` checks names against. What changes is the next
  stable. `default-jdk` follows whatever the archive calls default - trixie
  already carries `openjdk-25-jdk` alongside it - so this manifest would have
  changed major the day a machine was upgraded, silently, while macOS
  (`microsoft-openjdk@21`) and Windows
  (`Microsoft.OpenJDK.21`) stayed where they were pinned. Both of those
  manifests carried a comment resting on Linux being "frozen at 21 for
  trixie's whole release life": true, and true only until trixie. All three
  now state the same pin in their own package manager's spelling.

- **The `ctx_*` profiles carry the whole right prompt, not one module.**
  1.25.0 added them as bare placeholders - `ctx_kube = "$kubernetes"` - to
  stop `starship prompt --profile ctx_kube` erroring. Each is now the
  context module *followed by the contents of `right_format`*, so typing
  `kubectl` adds the cluster beside the clock and the active virtualenv
  rather than replacing them with it. `ctx_dotnet` is the one that still
  swaps rather than prepends: `$dotnet` reports the project's target
  framework, and the moment you type a dotnet command the useful answer
  becomes which SDK is about to run, `global.json` and all, so it renders
  `dotnet --version` in that slot instead.

- **Git status says what it means.** `main !?` reads as `main !2 ?1` now,
  and each state carries its own colour instead of all of them sharing one
  yellow:

  ```
  +N staged   !N modified   ?N untracked   ✘N deleted
  »N renamed  *N stashed    ~N conflicted  ⇡N/⇣N ahead/behind
  ```

  The symbols are the conventional ones and were already there. What was
  missing is the count - a bare `!` does not say whether one file is dirty
  or thirty - and the colour, which is what lets the symbol be confirmation
  of something you already read rather than the only thing carrying it.

### Fixed

- **Every prompt after the first was a bare `❯`.** The transient-prompt
  widget assigned to `PROMPT` and `RPROMPT` to collapse a submitted line to
  a single arrow - and those are globals, so the assignment stuck. Nothing
  ever put the originals back, and from the second prompt onwards the *live*
  prompt was the transient one too: no path, no branch, no status, forever,
  until the shell was restarted. It looked like a theme that had failed to
  load rather than a prompt that had been overwritten, which is why it
  survived. The full pair is now saved as `STARSHIP_FULL_PROMPT`/
  `STARSHIP_FULL_RPROMPT` the moment `starship init zsh` produces it, and a
  `precmd` hook restores both before each new prompt is drawn.

- **`format` and `right_format` in `starship.toml` were never in effect.**
  Both are top-level keys and both sat *below* `[palettes.catppuccin_mocha]`,
  so TOML filed them as two more keys of the palette table. Starship reads a
  palette table for colour names, ignores anything else in it without a
  warning, finds no `format` at the top level and falls back to its own
  default - `format = "$all"`, every module it knows, in its order, on two
  lines. That is the deeper reason the prompt showed a gcloud account and an
  Azure subscription permanently, and why 1.25.0's `[profiles]` repair could
  only ever be half of it: the profiles it added were read, and the format
  around them was not. Both keys now sit above the first table header, where
  top-level keys have to be. `starship print-config | head` prints the format
  actually in force.

- **Nothing appeared when a terraform command was typed in a Terragrunt
  tree.** Starship looks at the current directory only, and the module's
  default detection is `.tf`/`.tfplan`/`.tfstate` files or a `.terraform`
  folder. A Terragrunt repository has neither at its root nor in its
  intermediate directories - just a `terragrunt.hcl`, which is precisely
  where `terragrunt run-all` gets typed. A repository pinned with tfenv has
  the same shape: `.terraform-version` at the root, the .tf files a
  directory or two down. Detection now also counts `terragrunt.hcl`,
  `.terraform.lock.hcl`, `.terraform-version` and `.tfvars`, which covers
  both without costing anything - it is the same directory listing either
  way.
## [1.22.0]

### Fixed

- **`starship.toml`'s `[profiles]` table had no `ctx_kube`/`ctx_aws`/
  `ctx_azure`/`ctx_gcloud`/`ctx_terraform`/`ctx_dotnet` entries**, the
  names macOS's zsh fragment calls via `starship prompt --profile
  ctx_$group` for its context-sensitive right prompt (macos/CHANGELOG.md
  1.24.0). Fixed at the shared file - see macos/CHANGELOG.md and
  windows/CHANGELOG.md for the same entry.
  **This manifest's own zsh fragment never grew the widget that calls
  it, unlike macOS's** - `zsh-parity`-worth of drift worth naming rather
  than leaving implicit: typing `kubectl`/`aws`/`terraform`/etc. here
  does not swap the right prompt on Linux today, fixed profile table or
  not. `$format` itself is untouched either way: aws/azure/gcloud/
  terraform/kubernetes still render inline on the left exactly as
  before, on all three platforms.

## [1.21.0]

### Added

- **`evince` (apt) in the `apps` group.** A PDF reader was missing from the
  manifest entirely. Okular was the first pick and was reverted - not the
  right fit; GNOME's own reader instead, which also keeps apt from pulling
  in KDE/Qt dependencies this manifest otherwise has no use for. Open
  source either way, unlike Adobe Acrobat Reader, for the same reason this
  manifest already picked Bruno over Postman and OpenTofu over Terraform:
  no vendor telemetry riding along with it. apt rather than Flathub,
  unlike Blender and GIMP in the `creative` group: a document reader has
  no version-lag feature race worth Flathub's overhead. Windows takes
  SumatraPDF instead and macOS uses the Preview that already ships on
  every Mac - see windows/CHANGELOG.md and macos/CHANGELOG.md for why each
  is the right fit there.

## [1.20.0]

### Added

- **`starship.toml` (repo root, shared with macOS and Windows) now shows
  AWS profile, Azure subscription, gcloud project, and the active
  Terraform/OpenTofu workspace** - requested directly, after the initial
  Starship migration turned out not to carry these over from the old
  Oh My Posh/p10k prompts. The `terraform` module recognises `tofu
  version` as well as `terraform version` out of the box, so the OpenTofu
  switch elsewhere in this manifest needed no extra config here. AWS in
  particular only shows when real credentials resolve (`~/.aws/...` or the
  AWS env vars), not merely because `AWS_PROFILE` is set to a name that
  might not exist - Starship's own default, left as-is on purpose rather
  than forced on.
- **`$username`/`$hostname` in the same file**, shown only when it is not
  the obvious case: username when root or over SSH, hostname only over
  SSH - both Starship defaults, so a normal local prompt is unaffected and
  an SSH session gets `user@host` for free.

## [1.19.0]

powerlevel10k replaced with Starship, matching the same move on the macOS
and Windows sides. The reason: powerlevel10k is "basically unmaintained" as
of 2026, in its own maintainer's words - and Starship reads the exact same
`starship.toml` on all three platforms instead of a separate theme per
shell.

### Changed

- **`starship` replaces `powerlevel10k` in `RELEASES`**, not as a git
  clone the way the theme used to be - Starship is not in the Debian
  archive (its own install docs point at `curl | sh`, which this manifest
  avoids for the same reason it avoids a vendor apt repository) and has no
  oh-my-zsh theme form at all; it is a static binary, `{UNAME_ARCH}`-named
  per Starship's own Rust-target asset convention rather than Debian's.
  `starship.toml` at the repo root - not a per-platform file - is copied
  to `~/.config/starship.toml` unchanged.
- **The release-binaries PATH export moved to the TOP of the zsh
  fragment**, ahead of oh-my-zsh, because `starship init zsh` now runs
  before oh-my-zsh finishes and needs the `starship` binary already on
  PATH - previously this line only had to precede the aliases further
  down, not the theme.
- **The instant-prompt cache read is gone from the top of the zsh
  fragment**, and with it the `zshrc hook order` check that existed
  specifically to warn when that feature was not getting the early
  sourcing it needed. Starship has no instant-prompt equivalent, so
  neither the feature nor the warning about it applies any more.
- **Transient prompt is now a real Starship feature** (`[profiles]` in
  `starship.toml`, wired through a `zle-line-finish` hook - the
  community-standard implementation Starship's own docs point to for zsh,
  which has no first-class transient-prompt hook the way PowerShell and
  Fish do) **rather than `setopt TRANSIENT_RPROMPT` plus
  `POWERLEVEL9K_TRANSIENT_PROMPT` living in your own untracked
  `~/.p10k.zsh`.**

### Removed

- **The `~/.p10k.zsh` sourcing line.** That file is not read by the
  managed fragment any more; anything you want to keep from it belongs in
  `starship.toml` now, in Starship's own config shape. The file itself is
  not deleted - it is yours, was never managed here, and this script has
  never deleted anything it did not put there itself.

## [1.18.0]

### Changed

- **`tools` now prints only the `cli` group**, not every group in the
  manifest - including TOOLS, RELEASES and REPOS packages, which it used
  to cover too. Requested directly: those have no cmd/desc data and were
  just noise next to the enriched cli listing - `--list-packages` is
  still the full, every-group reference. Same change in
  windows/CHANGELOG.md and macos/CHANGELOG.md.

## [1.17.0]

### Added

- **`tools` now shows what to actually type and what it does, for the `cli`
  group.** Requested directly. Sourced from `tools/cli-parity.conf`'s new
  `cmd`/`desc` columns, matched by the exact apt package name. Everything
  outside `cli` is unaffected - an apt/RELEASES/REPOS package name already
  is the run command for the rest of the manifest.

### Changed

- **`tools/cli-parity.conf` gained `cmd` and `desc` columns**, trailing
  after `note`. `parity.sh` reads and ignores them - it only checks the
  first four fields - but its `read` line now names them explicitly so
  they do not run on into the note field it does check. Same change in
  windows/CHANGELOG.md and macos/CHANGELOG.md.

## [1.16.0]

### Added

- **`tools`, a shell function always available at a prompt, no repo needed.**
  Same muscle-memory idea as `cat`/`ls`/`find`/`grep` above: baked directly
  into the managed `.zshrc` fragment on every run, from `packages.conf` as
  of that run - groups, TOOLS, RELEASES and REPOS packages. Stale exactly
  the way the other aliases are if the manifest changes and this script
  does not run again - `--list-packages` is the live version for when that
  matters. Same command in windows/CHANGELOG.md and macos/CHANGELOG.md.

## [1.15.0]

### Added

- **`--list-packages`, printing every package/tool name this script
  manages and exiting without touching anything.** Requested directly:
  the manifest has grown past the point of remembering what is in it.
  Covers groups, TOOLS, RELEASES and REPOS packages - the four things
  this script actually installs. `--list-groups` still gives the short,
  count-only version. Same flag added in windows/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.14.0]

### Added

- **`du`/`df` aliases in the zsh fragment, to `dust`/`duf`.** Same
  muscle-memory idea as cat/ls/find/grep above, requested explicitly rather
  than assumed - dust prints a tree with bars and duf a table with
  different columns, so neither is a drop-in for a script parsing
  traditional du/df output; that script should keep calling the real
  binary. Same pair added in windows/CHANGELOG.md and macos/CHANGELOG.md.

### Fixed

- **The DBeaver Community comment overstated what it covers.** It has no
  driver at all for MongoDB, Cassandra, Redis or InfluxDB - those need the
  paid Lite/Enterprise/Ultimate editions - rather than a limited one.
  Comment corrected; same fix in windows/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.13.0]

### Added

- **`lnav` in the `cli` group.** Log file navigator - auto-detects format
  and timestamps, highlights ERROR/WARN levels; in the official Debian
  archive. Same addition in windows/CHANGELOG.md and macos/CHANGELOG.md;
  `tools/cli-parity.conf` updated to match.

## [1.12.0]

### Removed

- **`sd`, `hyperfine`, `fastfetch` and `direnv`, all reverting 1.11.0.**
  Added without asking first; taken back out at the user's request rather
  than kept because they happened to already be there. The direnv hook in
  the zsh fragment is removed with it, and the four rows in
  `tools/cli-parity.conf` too. Same reversion in windows/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.11.0]

### Added

- **`sd`, `hyperfine` and `fastfetch` in the `cli` group.** A sed
  alternative, a benchmarking tool, and a fast neofetch replacement -
  neofetch itself has been unmaintained since 2024. All three are in the
  official Debian archive.
- **`direnv` in the `cli` group, hooked in the zsh fragment** next to
  zoxide (`eval "$(direnv hook zsh)"`), not just installed - per-directory
  environment variables need the shell hook to do anything.

Same additions land in windows/CHANGELOG.md and macos/CHANGELOG.md;
`tools/cli-parity.conf` updated to match.

## [1.10.0]

### Added

- **`procs`, `du-dust`, `duf` and `glow` in the `cli` group.** Modern
  replacements for `ps`, `du`, `df`, and a markdown reader for the
  terminal - same "modern CLI bundle" as bat/eza/fd. All four are in the
  official Debian archive, no third-party repository needed. Same four land
  in windows/CHANGELOG.md and macos/CHANGELOG.md; `tools/cli-parity.conf`
  updated to match.

## [1.9.0]

### Added

- **`io.dbeaver.DBeaverCommunity` in the `apps` group's Flathub list.** A DB
  client, fully open source rather than a free tier of a paid app like
  TablePlus. Its Flathub listing is community-maintained, not published by
  DBeaver Corp. Added to all three manifests - see windows/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.8.0]

### Added

- **`com.usebruno.Bruno` in the `apps` group's Flathub list.** An API client,
  chosen over Postman: collections are plain-text files that diff in git,
  not a vendor account. Added to all three manifests - see
  windows/CHANGELOG.md and macos/CHANGELOG.md.

### Changed

- **`7zip` in the `cli` group, replacing `p7zip-full`.** p7zip is unmaintained
  upstream and was dropped from Debian unstable in 2025; `7zip` is trixie's
  own successor, same `/usr/bin/7z`. `tools/cli-parity.conf` updated to
  match.
- **`tofuenv` in `TOOLS`, replacing `tfenv`.** Manages OpenTofu instead of
  Terraform - HashiCorp's 2023 BSL relicensing and its 2025 acquisition by
  IBM pushed this manifest to the open fork. `tofu` on PATH instead of
  `terraform`. Same swap in windows/CHANGELOG.md and macos/CHANGELOG.md.

## [1.7.0]

One zsh option, so the right prompt stops following commands into the
scrollback.

### Added

- **`setopt TRANSIENT_RPROMPT` in the zsh fragment.** The right prompt carries
  what is worth a glance while you type - nvm's `system`, the kube context,
  the clock - and then stays on that line forever. Those columns are real
  characters, so copying a command out of the scrollback drags
  `system ⎈ prod-blue 17:17:25` along with it. With this option zsh erases
  the right prompt the moment the line is accepted, leaving it only on the
  prompt being typed at. The left half of the same idea,
  `POWERLEVEL9K_TRANSIENT_PROMPT`, is powerlevel10k's own and lives in
  `~/.p10k.zsh` - that file is the user's, not managed here.

## [1.6.0]

The Linux side of the Windows manifest's Schedule phase: a daily unattended
run, so a machine takes updates without anyone remembering to ask for them.

### Added

- **Schedule phase**, registering a `systemd` system timer + service
  (`bootstrap-linux.timer`/`.service` by default). Driven by three new
  manifest keys: `SCHEDULE_ENABLED`, `SCHEDULE_UNIT_NAME`, `SCHEDULE_TIME`.
  New `--skip-schedule` flag mirrors `-SkipSchedule` on Windows.

  A timer rather than cron, for the one thing cron cannot do: `Persistent=true`
  catches up a run the machine was asleep for, the same job Task Scheduler's
  `StartWhenAvailable` does on Windows. Skipped (not failed) when `systemd` is
  not PID 1 — stock WSL is the real case this guards, since the rest of this
  script runs fine there.

  Logging is not reinvented the way the Windows phase has to reinvent it:
  Task Scheduler captures nothing on its own, so that phase pipes output into
  hand-rolled dated files and prunes them itself. A systemd service's
  stdout/stderr goes to the journal by default — `journalctl -u
  bootstrap-linux` is the log, and there is no file for this script to manage.

## [1.5.0]

Same expansion of the ghostty config the macOS side got, minus three knobs
that ghostty documents as macOS-only (`macos-option-as-alt`, `window-save-state`,
`quit-after-last-window-closed`). Also fixes one macOS-ism that got copied
across from the macOS script.

### Added

- **The ghostty config is more than one line now.** `scrollback-limit` was all
  it had, which meant every other decision - font, palette - was ghostty's
  default rather than this manifest's. Five new knobs, each in the manifest
  with a paragraph of why, rendered into `~/.config/ghostty/config` the same
  way scrollback already was.

  - `theme = Catppuccin Mocha`. A name that matches a row from
    `ghostty +list-themes`; ghostty ships 463 of them, so changing palette is
    a one-line edit to the manifest and nothing else. Catppuccin Mocha is the
    widely used dark across dev tooling in 2026.
  - `font-family = MesloLGM Nerd Font Mono`. The Meslo Nerd Font this manifest
    has installed since the first release, matched by its face-table name
    (spaces) rather than the ttf filename. Ghostty's default is empty which
    falls back to the bundled font, so p10k's glyphs were rendering from a
    different font than the one the manifest ships.
  - `font-size = 16`. Ghostty's default is 13; 16 matches the macOS manifest
    so a fleet running both feels the same on either side.
  - `copy-on-select = clipboard`. Selecting text puts it on the clipboard
    Ctrl-V and the GUI paste both reach. **Not `true`**, which Ghostty
    documents as valid and is not the same thing - `true` copies to the X11
    primary selection, a separate buffer only reachable via middle-click or
    Ctrl-Shift-V. `clipboard` is the intuitive one on both X11 and Wayland.
  - `shell-integration-features = cursor,sudo,title,ssh-env,ssh-terminfo`.
    Ghostty auto-installs the shell hooks; this opts INTO the extras.
    `cursor` follows zsh vi-mode with a bar/block change, `sudo` preserves
    the prompt state through sudo, `title` keeps the terminal title tracking
    cwd. `ssh-env` carries `TERM=xterm-ghostty` and `COLORTERM=truecolor`
    through ssh, and `ssh-terminfo` pipes `infocmp -x xterm-ghostty` through
    `tic -x -` on the remote on first connect - installing the entry under
    the remote user's `~/.terminfo`, cached locally afterwards. The two
    features go together - adding `ssh-env` alone actually makes the
    problem worse on hosts without the entry, because the remote now
    thinks it can drive an xterm-ghostty it does not understand.
  - `keybind = global:ctrl+\`=toggle_quick_terminal`. Quake-style drop-down
    terminal summoned from any app with one hotkey. `global:` scopes the
    binding to the desktop; on Wayland this needs the GlobalShortcuts XDG
    portal (KDE and GNOME ship it, most tiling WMs do not). Blank disables.
  - `window-padding-x = 10`, `window-padding-y = 10`. Ghostty's default 2/2
    is visually cramped at 16pt - the prompt sits right against the frame.

### Fixed

- **The script silently exited before the Terminal config phase on some
  `.zshrc` shapes.** The zshrc-hook-order check has two pipelines inside
  `$(...)` command substitutions: one finds the source-line's line number,
  the other counts non-comment lines above it. Both can legitimately end in
  a grep with zero matches - a `.zshrc` that names the file only in a
  comment, or one whose header above the hook is entirely comments and
  blanks. `grep` exits 1 in both cases, `set -euo pipefail` propagates that
  to the assignment, and the whole script exits from *inside* `$(...)`
  without a diagnostic. Both pipelines now end in `|| true`, and the count
  is defaulted to 0.

  The bug was there since the hook-order check landed and only fired for
  specific `.zshrc` shapes, so the run reported `current zshrc hook` and
  stopped without an error line. Terminal config, Manual, and Summary never
  ran.

- **The "ghostty not installed" guard checked `/Applications/Ghostty.app`.** A
  macOS path in the Linux script, copied across when the phase was ported.
  Harmless in practice - the directory is absent on a Linux box, so the AND
  never changed the answer - but the intent was nonsense and it survived
  because it never fired. Now just `command -v ghostty`, which is what the
  check was always trying to be.

## [1.4.0]

The macOS side found these first; this is the same audit run against the Linux
fragment. Not everything carried over - see the note on
`history-substring-search` below - so the two scripts are deliberately not
identical here.

### Fixed

- **`fzf-tab` was sourced and inert.** Without `zstyle ':completion:*' menu
  no`, zsh's own menu selection owns the completion UI and fzf-tab is never
  invoked. It is cloned, named first in `plugins=()`, sourced, working, and
  never reached — naming it in the plugin list was never enough.

  The fragment now writes that, the `fzf-tab:*` settings, `list-colors`, and
  binds Tab to `fzf-tab-complete` — guarded on the widget existing, so a failed
  clone leaves Tab doing the normal thing rather than nothing.

- **`history-substring-search` was bound only for terminfo sequences.** Unlike
  macOS, this one is *not* broken: Linux uses the plugin oh-my-zsh bundles,
  which does bind keys. But it binds `$terminfo[kcuu1]`/`kcud1` only, so a
  terminal outside application cursor mode sends the raw escape and reaches
  nothing — the "works locally, not over SSH" report. Both spellings are now
  bound, plus vi `k`/`j`, guarded on the widget.

- **`alias find="fd"` tested an alias, not a binary.** Added in the same pass
  as the macOS one, and initially placed after `alias fd="fdfind"` — which
  makes `command -v fd` succeed on a box with no `fd` binary at all. It would
  have worked, since zsh expands an alias to an alias, but by accident. The
  `find` pair is now emitted before the `fd` alias.

- **Insecure completion directories.** zsh treats a group- or world-writable
  `fpath` entry as untrusted and oh-my-zsh responds by loading **no**
  completions at all. The trigger differs from macOS, where it is Homebrew
  creating `<prefix>/share` group-writable: here the directories are clones in
  `$HOME`, so the cause is the umask that made them — a 002 umask with
  `USERGROUPS_ENAB` makes every directory git creates group-writable.

  A new `completion perms` step chmods `g-w,o-w` on the oh-my-zsh directories
  and cloned plugins, including `zsh-completions/src`, which is the path
  actually added to `fpath`. Only what is on `fpath` is touched.

### Added

- **The powerlevel10k instant prompt**, at the top of the fragment. It was
  never emitted, so the headline feature of the theme this script clones was
  off unless you had written the block yourself.

  It only works if it runs before everything else, so the script now reports
  `zshrc hook order` when the `source` line has executable code above it. It
  does not rewrite `~/.zshrc` to fix that — that file is the user's. The check
  matches a line that actually sources the fragment, not any mention of it.

- **`~/.p10k.zsh` is sourced** after oh-my-zsh. Without it powerlevel10k runs
  its configuration wizard on every new shell until you answer it, and then the
  answers it writes are never read back.

- **`alias find="fd"`/`fdfind`**, which was the one member of the cli bundle
  with no `find`-shaped alias.

### Changed

- **`cat` and `ls` aliases now behave like the commands they replace.** `bat`
  pages by default and `cat` does not, hence `--paging=never`; `eza --icons`
  emits icons into a pipe where they become mojibake in whatever reads them,
  hence `--icons=auto`, which ties them to stdout being a terminal.

## [1.3.0]

### Changed

- **GIMP comes from Flathub instead of apt**, so it tracks upstream rather than
  whatever the release froze on. Same call the `creative` group already makes
  for Blender, and the numbers make the case rather than the principle: trixie
  ships **3.0.4**, Flathub is on **3.2.4** — a whole minor series ahead.

  The gap widens rather than closes. Debian stable freezes on release: trixie
  will still be on the 3.0 line in two years, taking security fixes and nothing
  else. Bookworm is a major version behind at 2.10.34.

  **You will have two GIMPs until you remove one.** Nothing here uninstalls, so
  a machine that ran an earlier manifest keeps Debian's at `/usr/bin/gimp` —
  two entries in the desktop menu, and `gimp` at a prompt still running the apt
  one because the Flatpak is only on `PATH` via its own exports directory. This
  is the one package in the manifest where leaving the old copy is untidy
  rather than harmless: `sudo apt remove gimp` finishes the move.

## [1.2.0]

### Added

- **A Nerd Font, which powerlevel10k has needed since day one.** The Windows
  manifest has installed Meslo since its first release; this side installed the
  theme that requires it and no font at all, so the prompt rendered as boxes.

  Desktop machines only, and that is not a size argument: the glyphs are drawn
  by the terminal you are typing at. SSH into a headless box from a terminal
  that already has Meslo and the prompt is correct with no font on the server;
  install one there and nothing anywhere looks different.

- **`RELEASES`, a third category of software** alongside apt packages and git
  clones: a single static binary from a GitHub release, into `~/.local/bin`.
  For things that are in neither the Debian archive nor a repository you can
  clone and run.

  Unlike the `TOOLS` clones these are version-checked properly — the binary is
  asked what it is, the newest release tag is fetched, and a run where they
  already agree downloads nothing and says `current`.

- **tflint and terraform-docs**, as the first two `RELEASES` entries. Neither
  is packaged by Debian in any release. They are the Terraform counterpart to
  the `ansible-lint` and `yamllint` pair that was already here.

- **Claude Code**, installed once by Anthropic's script into `~/.local/bin` and
  then left alone, because it updates itself. Reinstalling it every run would
  be the second installer in a fight it cannot win.

- **`~/.local/bin` on PATH in the managed zsh fragment.** The stock `~/.profile`
  on Debian adds it, but zsh never reads `.profile` — so without this the three
  things above install correctly and none of their commands exist.

### Changed

- **btop replaces htop** and **tmux replaces screen** in the `cli` group.

- **`{UNAME_ARCH}` is substituted into release URLs**, alongside the `{ARCH}`
  that was already there. The same machine has two names — dpkg says `amd64`
  and `arm64`, `uname -m` says `x86_64` and `aarch64` — and upstream projects
  are split about evenly over which they name their assets for. Both words are
  now available to a `RELEASES` entry, off one definition that the AWS CLI
  phase shares, so the two phases cannot drift on what the word means.

  Not named `GOARCH`, which was the obvious suggestion and is wrong: Go's own
  `GOARCH` values are `amd64` and `arm64` — the dpkg spelling — so the name
  would have pointed at the wrong one of the two while sounding decisive.

### Fixed

- **The `cli` group installed the wrong `yq`.** Debian's `yq` package is
  kislyuk/yq — the distribution's own description calls it a "jq wrapper for
  YAML documents", a Python script that transcodes YAML and shells out to jq.
  The Windows manifest installs `MikeFarah.yq` and Homebrew's `yq` formula is
  mikefarah's too: the Go program, a different project that answers to the same
  command name.

  That is the whole point of the `cli` group inverted. It exists so muscle
  memory transfers between the three shells, and a simple read is spelled
  identically on both — `yq '.a.b' file` works either way — which is exactly
  what let this survive unnoticed. Everything past a simple read diverges:
  `yq eval`, `-i` in place, `-o=json`. A snippet written on the other two
  platforms failed here in a way that reads like a typo rather than a different
  program.

  `yq` is now a `RELEASES` entry taking mikefarah's static binary, which needed
  no new code — its asset has no extension, and `unpack_asset` already treats
  that shape as a plain binary rather than guessing at an archive.

  **Nothing uninstalls the old one.** A machine that ran an earlier manifest
  keeps Debian's `yq` at `/usr/bin/yq`; it is shadowed rather than removed,
  because the managed zsh fragment prepends `~/.local/bin` to `PATH`. Run
  `sudo apt remove yq` by hand if you would rather not have both on disk.

- **`set -e` inside a subshell used as an `if` condition does nothing**, and
  the first draft of the release-binary downloader relied on it. Bash
  suppresses the abort for the whole condition context, so a failed download
  went on to unpack nothing, find nothing, and report whatever the last command
  thought of being handed an empty path. Both new download paths chain their
  steps with `&&` instead, so the exit status means what it looks like it means.
- A release whose tag moved without its asset changing reported
  `upgraded 0.60.0 -> 0.60.0` — an arrow saying nothing happened in the colour
  that says something did. It reports `current` now.

## [1.1.1]

### Fixed

- **Three lines that claimed a change on every run.** `zsh config`, `apt
  packages` and `flatpak apps` reported `installed` or `upgraded` whether or
  not anything had moved, which is the one thing this output exists to tell
  you apart. A daily unattended run printed the same green lines on the day it
  updated forty packages and on the day it updated none.

  Each now decides the same way the git-clone path already did — look at the
  state, act, look again:

  - `zsh config` renders the fragment to a temp file and compares it with
    `~/.zshrc.bootstrap`. Identical is `current`; different is `upgraded`;
    absent is `installed`.
  - `apt packages` counts what `apt-get --just-print upgrade` would move before
    running anything. Zero is `current`, and the upgrade is not run at all; the
    count is also what the `--dry-run` line reports, from the same function.
  - `flatpak apps` compares the `active` commit of every installed ref before
    and after the update, rather than matching a string in flatpak's output —
    which is localised, and not a stable interface.

## [1.1.0]

### Added

- **Zoom**, as the Flathub reference `us.zoom.Zoom` in the desktop-gated `apps`
  group. Not in the Debian archive, and its own `.deb` is a direct download
  with no repository behind it — so Flathub is the only one of the three
  options that a normal update run would ever keep current.

## [1.0.0]

First release. A Debian-family counterpart to the Windows bootstrap, built on
the same idea: one command that both builds a fresh machine and updates an
existing one, a manifest that says what rather than how, and one printed line
per decision so a run that changes nothing says so.

### Added

- **A desktop check, which is the reason a server and a workstation can share
  one manifest.** Groups marked `GROUP_<name>_GUI=yes` are skipped and reported
  as `no-gui` when the machine has no desktop environment, so Blender and GIMP
  do not drag a large dependency tree onto a box where nobody can open them.

  The two obvious signals are both wrong and neither is used. `$DISPLAY` and
  `$WAYLAND_DISPLAY` describe the *session*, not the machine: they are unset
  when you SSH into your own desktop, set when you SSH into a headless server
  with X forwarding, and WSLg sets both on a WSL install with no desktop at
  all. `systemctl get-default` reports `graphical.target` on that same install.
  Both measured on WSL Ubuntu 24.04.

  So the script asks what is installed instead — a display manager, or session
  `.desktop` files under `/usr/share/xsessions` or
  `/usr/share/wayland-sessions`. Neither appears by accident, and the answer is
  the same over SSH as at the keyboard. `--gui` and `--no-gui` override it.
- **Package groups** from the distribution archive and Flathub: `shell`, `cli`,
  `dev`, `infra`, and the desktop-gated `creative` and `apps`. The CLI bundle
  deliberately matches the Windows manifest so muscle memory transfers between
  the two shells.
- **Third-party repositories**, added properly: each gets its own key
  dearmoured into `/etc/apt/keyrings` and a deb822 `.sources` file with a
  `Signed-By` line scoping that key to that repository. `apt-key`, which trusts
  a key for *every* repository on the system, is not used anywhere. `{ID}` and
  `{CODENAME}` are substituted from `/etc/os-release`, because Docker publishes
  a separate tree per distribution and per release and pointing Ubuntu at the
  Debian one installs packages built against a different libc. Ships VS Code,
  Docker Engine and Unity Hub.
- **Version managers under `$HOME`** — `pyenv`, `pyenv-virtualenv` and `tfenv`
  — as git clones. No root, no third-party apt key, and nothing system-wide to
  conflict with the distribution's own packages. `tfenv` is how Terraform
  arrives without trusting a HashiCorp signing key machine-wide. Upgrades are
  `git pull --ff-only`: a checkout that cannot fast-forward is reported, never
  forced, because it is the user's.
- **.NET SDK** from Microsoft's install script into `$HOME/.dotnet`, tracking
  the same major the Windows manifest installs. Every SDK on disk is reported,
  because `dotnet-install.sh` installs side by side and a channel rollover
  leaves the previous major there forever.
- **zsh** — oh-my-zsh, powerlevel10k and the plugin set, matching the fleet's
  Ansible role so a shell is the same wherever you land. Plugin order is
  load-bearing and the manifest explains why for each of the three constraints.
  Your `.zshrc` is not rewritten: the managed block lives in
  `~/.zshrc.bootstrap` and a single `source` line is appended if absent.
- `--dry-run`, `--groups`, `--list-groups`, `--skip-upgrade`, `--gui`,
  `--no-gui`, `--yes`, `--version`.
- The manifest's required sections are checked at load and in CI, so a section
  that goes missing fails immediately with the file named rather than much
  later with an unbound-variable error naming the consuming line.

### Notes

- **`PKG_GROUPS`, not `GROUPS`.** `GROUPS` is a bash builtin holding the
  current user's group IDs, so assigning to it silently does nothing. The first
  version of this manifest did exactly that and the run reported groups called
  `1000` and `27`.
- **`fd-find` installs as `fdfind` and `bat` as `batcat`** on Debian, which
  renames both to dodge a clash with older archive packages. The managed zsh
  fragment aliases them and guards each on `command -v`, because a blind alias
  to a missing binary breaks the normal command entirely.
- A package the release does not carry — `eza` on bookworm, for instance — is
  reported as `missing` rather than failing the run.
