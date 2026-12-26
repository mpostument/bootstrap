# Changelog

Versions of `macos/bootstrap.sh` and the manifest it reads.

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

### Removed

- **Clip Studio Paint** from the `creative` group. The copy already installed
  stays: `brew uninstall --cask clip-studio-paint`.
- **Antigravity CLI, ILSpy and Ollama** from the `dev` group. Homebrew had
  disabled the `ilspy` cask as unmaintained. Nothing installed is removed:
  `brew uninstall --cask antigravity-cli ilspy ollama-app`.
- **lazygit, lazydocker and fx** from the `cli` group, with the configs, the steps
  and doctor checks for them, and the `lg` and `lzd` aliases. To clean up: `brew
  uninstall lazygit lazydocker fx`, then delete `lazygit` and `lazydocker` under
  `~/Library/Application Support` and `~/.config`.
- **tflint, terraform-docs and yamllint**, unused. Nothing installed is removed.
  To clean up: `mise unuse -g tflint`, `brew uninstall terraform-docs
  yamllint`. ansible-lint brings its own yamllint.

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

- **Nimble Commander (`nimble-commander`) in the `apps` group**, a two-pane
  file manager: the macOS counterpart of OneCommander, which Windows gets and
  which has no macOS build. Free and open source, unlike Commander One, whose
  free edition holds back FTP, archives and root access for Pro. The
  `double-commander` cask, which Linux's choice would have matched, is disabled
  for failing Gatekeeper. Linux gets Double Commander.

### Changed

- **mise reads `.java-version` and `.sdkmanrc`**: `java` joins
  `idiomatic_version_file_enable_tools` in `mise/settings.conf`, so a Java
  project that pins its JDK the SDKMAN way gets that JDK on `cd`. The settings
  phase leaves a value you already have alone (it reports `present`), so on a
  machine bootstrapped before: `mise settings add
  idiomatic_version_file_enable_tools java`.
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
  Point the IDEs at the new JDK:
  `~/.local/share/mise/installs/java/temurin-25`.

### Removed

- **popeye**: no release since v0.22.1 in January 2025. The formula already
  installed is not removed: `brew uninstall popeye`.
- **k8sgpt**, no longer wanted. The copy already installed stays:
  `brew uninstall k8sgpt`.
- **The `network` group**, with everything in it: trippy, nmap and ffuf. The
  trippy config (`trippy/trippy.toml`), the phase that deployed it, its doctor
  check and the `trip` alias (`trip -u`) go with it.
  `--groups network` is now an unknown group.
- **mitmproxy** from the `dev` group, and **OrcaSlicer** from `creative`.
  Nothing installed is removed: `brew uninstall trippy nmap ffuf`, `brew
  uninstall --cask mitmproxy orcaslicer`, and `rm -r ~/.config/trippy`.

## [2.8.0]

### Added

- **UniGetUI in the `apps` group** on all three platforms. There is no cask,
  so Devolutions' notarized `UniGetUI.app` comes from the GitHub release's
  `UniGetUI.macos-{arm64,x64}.tar.gz`. It is copied into `/Applications` only
  after its signature checks out, and replaced when a newer tag appears. A
  `UniGetUI.app` with another bundle id is left alone. Linux installs the
  release's `.deb`, and Windows already had `Devolutions.UniGetUI` on winget.
  Turn it off with `UNIGETUI_ENABLED=no`.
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
- **tflint comes from mise** (`mise/tools.conf`), not Homebrew. homebrew-core
  dropped the formula, so a machine that had it stayed on 0.61.0 with no
  `brew outdated` warning, and a new Mac had nothing to install; the
  `terraform-linters/tap` now ships only a cask, which Homebrew 6 refuses until
  the tap is trusted. `TAPS` is empty. The old copy is not removed:
  `brew uninstall tflint && brew untap terraform-linters/tap`.
- **lazygit shows diffs through delta**, the same rendering as `git diff`:
  `git.diffRenderers` in `lazygit/config.yml`. `|` cycles to delta side by side
  and back to git's raw diff.
- **An installed package with a newer version says so in its group**:
  `outdated  jetbrains-toolbox  3.9.1 -> 3.10, upgraded below`, instead of
  `current` and then turning up again under Upgrades. `current` meant only
  "installed"; it now also means nothing newer is in Homebrew. The list is read
  once, from `brew outdated --verbose`, and is display only - the Upgrades phase
  still asks brew itself. `outdated` has its own line in the summary.

### Removed

- **`HELD`** in `packages.conf`, and the `held` lines every run printed for
  Rider and DataGrip. Upgrades now take everything `brew outdated` lists. A
  `rider` or `datagrip` cask still in Homebrew's records would now be upgraded
  over JetBrains Toolbox; drop the record and keep the app with
  `rm -rf "$(brew --caskroom)/rider" "$(brew --caskroom)/datagrip"`.

## [2.6.0]

### Changed

- **Readest (`readest`) replaces Koodo Reader in the `apps` group.** Readest
  syncs progress, highlights and notes across Windows, Android and e-ink
  (Boox), and speaks KOReader's KOSync. The bootstrap never uninstalls, so
  Koodo Reader stays on a machine that has it; `brew uninstall --cask koodo-reader` cleans it up.

## [2.5.0]

### Added

- **Koodo Reader** in the `apps` group (cask `koodo-reader`). An ebook reader for EPUB,
  MOBI, AZW3, PDF and comics, with highlights, notes and sync.

## [2.4.0]

### Removed

- **ripgrep.** `grep` is plain grep again, aliased to `grep --color=auto`.
  The `ripgrep/` config went with it, along with its deploy phase, the
  `RIPGREP_CONFIG_PATH` export and doctor check, and their tests. ripgrep and
  `~/.config/ripgrep/config` are left alone - the bootstrap never uninstalls -
  and `brew uninstall ripgrep && rm -r ~/.config/ripgrep` cleans up a machine.
- **sd.** `sed` does the same job and is already on every machine.
  `brew uninstall sd` cleans up a machine.

## [2.3.0]

### Removed

- **The libraries for building Python.** `openssl@3`, `readline`, `sqlite3`,
  `zlib`, `tcl-tk` and `libffi` were there for pyenv to compile CPython. mise,
  which replaced pyenv, installs prebuilt CPython, so nothing builds one. `xz`
  stays, as a command. Formulae that need these libraries still pull them in
  as dependencies. Installed ones are left alone - the bootstrap never
  uninstalls - and
  `brew tab --no-installed-on-request openssl@3 readline sqlite zlib tcl-tk libffi && brew autoremove`
  cleans up a machine: it drops the ones nothing else depends on.

### Fixed

- **Cask upgrades say which app wants your password.** All outdated casks
  were upgraded in one `brew upgrade --cask` with its output in the log, so a
  cask whose installer needs root showed a bare `Password:` - once per such
  cask, since sudo cannot reuse its ticket across brew's installer runs - and
  nothing said what was asking. Casks now upgrade one at a time, each named on
  an `upgrading` line before brew starts, and each gets its own result, so one
  failing cask no longer marks the rest failed.

### Changed

- **Ghostty's scrollback key is `scrollback-limit-bytes`.** Ghostty 1.4
  renamed `scrollback-limit`; the old name still works but is deprecated. The
  value is unchanged.

## [2.2.0]

### Removed

- **lnav, btop, glow, tealdeer and yazi.** Unused. Their configs went with
  them - `lnav/`, `btop/`, `glow/`, `tealdeer/` and `yazi/` - along with the
  phases that deployed and activated them, their doctor checks (the tldr page
  cache among them), the `y` yazi wrapper and their tests. `cheat` now previews
  a tool's `--help` instead of its tldr page. Everything already installed is
  left alone - the bootstrap never uninstalls - and so are the configs it
  deployed earlier. `brew uninstall lnav btop glow tealdeer yazi` cleans up a
  machine.

## [2.1.0]

### Added

- **Neovim with LazyVim in place of vim.** The `neovim` and `tree-sitter-cli`
  formulae replace `vim`, and a new `Neovim config` phase deploys LazyVim's
  starter with Catppuccin Mocha to `~/.config/nvim`: `init.lua`,
  `lua/config/lazy.lua` and `lua/plugins/colorscheme.lua` are the repo's, the
  rest of the directory is yours. An `init.vim` of yours is left alone. The
  first launch of `nvim` installs LazyVim and its plugins; tree-sitter and the
  Xcode compiler build the parsers. The zsh fragment aliases `vim` and `vi` to
  `nvim` and exports `EDITOR` and `VISUAL`.

### Changed

- **prek in place of pre-commit.** prek is a Rust rewrite that reads the same
  `.pre-commit-config.yaml` and runs the same hooks, from one binary and faster.
  It comes from Homebrew. A repo whose hooks came from `pre-commit install`
  keeps calling pre-commit until `prek install` rewrites them - pre-commit
  itself is not uninstalled.

- **`tree` is eza.** A `tree` alias runs `eza --tree` with the same icons and
  directories-first order as `ls`, in place of the tree package.

### Removed

- **The vim config and theme.** `vim/vimrc` and the Catppuccin colour scheme
  are gone, with the `vim config` phase and its doctor checks. Copies already
  in `~/.vim` are left alone; delete `~/.vim` to clean up.

- **xh.** curl does the job in practice. The `http` and `https` aliases, the
  `xh config` phase, its doctor check and `xh/config.json` went with it.

- **difftastic, procs, jnv, gping and tree.** Unused: delta already renders
  every diff, btop covers processes, fx covers interactive JSON, trippy
  graphs latency, and `eza --tree` draws trees. The `procs config` and `jnv
  config` phases and doctor checks went with them, and so did the difftastic
  git settings (`diff.tool`, `difftool.*`, `pager.difftool`).
  Everything already installed is left alone - the bootstrap never
  uninstalls - and so are configs it deployed earlier and the git aliases
  `dft`, `ddiff`, `dshow` and `dlog`, which now point at a missing `difft`.
  `brew uninstall difftastic procs jnv gping tree xh` and
  `git config --global --remove-section difftool.difftastic` clean up a machine.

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

## [1.52.1]

### Fixed

- **azure-cli is a cask now.** Homebrew moved it out of homebrew-core, so the
  manifest listed a formula that no longer exists and the Verify manifests
  workflow failed. It moves to `GROUP_cloud_CASK`. On a machine that still has
  the old formula, the cask is reported as `present` and not installed over it,
  because the formula's `az` link would collide with the cask's. `brew upgrade`
  migrates the formula to the cask.

## [1.52.0]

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

## [1.51.0]

### Added

- **Anki**, spaced-repetition flashcards, as the `anki` cask in the `apps`
  group. Linux gets it from Flathub and Windows from winget (`Anki.Anki`).

## [1.50.0]

### Added

- **ollama**, a local LLM runtime, in the `dev` group as the `ollama-app`
  cask. The app runs the server from login and updates itself; the `ollama`
  formula would need `brew services start`. k8sgpt can use it as an offline
  backend. The two both own `ollama` on PATH, so a Mac that already has the
  formula sees the cask fail on the binary link until one is removed.
- **procs config**, `procs/config.toml` at the repo root: the busiest process
  first, state and resident memory shown, elapsed time beside CPU time, and
  only the columns every platform has, so one file serves all three. Deployed
  to `~/.config/procs/config.toml` - procs hard-codes that path and ignores
  `XDG_CONFIG_HOME`. procs reads `~/.procs.toml` and
  `~/Library/Preferences/com.github.dalance.procs/config.toml` first, so a
  file of yours in either is reported as `present` and left alone. The colours
  are ANSI names, which Ghostty's Catppuccin palette maps. `--doctor` checks it.
- **trippy config**, `trippy/trippy.toml`: the AS name of each hop, hostname
  and IP side by side, the last frame kept on screen after quitting, and a
  Catppuccin Mocha theme. AS lookups need trippy's own resolver, so hop names
  come from Cloudflare's DNS: a name only a VPN resolver knows shows as an IP.
  `trip -c /dev/null` skips the file. Deployed to
  `~/.config/trippy/trippy.toml`, with the same rule as procs for a
  `trippy.toml` of yours in `~` or `~/.config`. The `trip -u` alias stays:
  unprivileged tracing is macOS-only, so it is not in the shared file.
  `--doctor` checks it.
- **`ports [filter] [signal]`** in the zsh fragment: listening TCP ports with
  pid and process, filtered by port number or name. With fzf at a terminal,
  Tab marks rows and Enter signals the owners, TERM by default.
- **xh config**, `xh/config.json` at the repo root: every request follows
  redirects and exits non-zero on a 4xx or 5xx. `--no-follow` or
  `--no-check-status` undoes one for a run. There is no `--timeout`: xh's
  bounds the whole wait for a response, not only the connection, so a slow
  endpoint would fail. Colours stay `auto`, the terminal's palette. JSON has
  no comments, so the file carries a `"//"` key, which xh ignores. Deployed to
  `~/.config/xh/config.json` - or to `~/Library/Application Support/xh` while
  that legacy directory is the one xh reads, or `$XH_CONFIG_DIR` when set.
  `--doctor` checks it.
- **jnv config**, `jnv/config.toml` at the repo root: jnv's own defaults with
  Catppuccin Mocha in place of its ANSI colours - blue keys, green strings,
  peach numbers and booleans. jnv does not merge a partial file with its
  defaults and silently falls back to them on a key it cannot read, so the
  file holds every key, and `tools/test.sh` starts jnv on a pseudo-terminal to
  see the theme drawn. Deployed to `~/Library/Application
  Support/jnv/config.toml`, the only place jnv looks on macOS; the defaults
  jnv wrote there on its first run are kept as `.bak`. `--doctor` checks it.
- **Git defaults**, each set only where unset like the rest:
  `branch.sort=-committerdate`, `diff.colorMoved=default` with
  `diff.colorMovedWS=allow-indentation-change`, `commit.verbose=true`,
  `help.autocorrect=prompt` and `init.defaultBranch=main`.

## [1.49.0]

### Added

- **jnv**, interactive jq: type a filter and watch the JSON it selects. In the
  `cli` group. It has no winget package, so Windows goes without, as with fx.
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

- **vim stopped on an E145 prompt in rvim and `vim -Z`.** Restricted mode
  refuses `mkdir()`, and the vimrc called it for `~/.vim/undo` whenever that
  directory was missing, so vim stopped on "Press ENTER" before opening
  anything. The call is now `silent!`. The undo file is turned on only once the
  directory exists, and until then undo lasts the session, vim's own default.

## [1.48.0]

### Added

- **Catppuccin Mocha for lazydocker**, from `lazydocker/config.yml` at the repo
  root - the colours lazygit already uses. As with lazygit, the theme lives in
  the one config file, so the whole file is the repo's and the first
  replacement of yours is kept as `config.yml.bak`. lazydocker has no
  `--print-config-dir`; the path follows its own lookup (`$CONFIG_DIR`, then
  `~/Library/Application Support/jesseduffield/lazydocker` if it exists, then
  `~/Library/Application Support/lazydocker`). `--doctor` checks it.

### Changed

- **mpv comes from the homebrew-core formula.** Homebrew disabled the
  `stolendata-mpv` cask on 2026-09-01 (it fails the Gatekeeper check), so a new
  Mac could no longer install it. Remove the old cask with
  `brew uninstall --cask stolendata-mpv`.

### Removed

- **tmux**, which was installed but never used or configured. An installed
  tmux is left alone; remove it by hand if you like.

### Fixed

- **The nightly run could unload its own agent.** When the plist on disk
  differed from the one it would write - after a `git pull` or a manifest
  change - the run started by launchd did `launchctl bootout` on itself, was
  killed by the SIGTERM, and never reached the `bootstrap` that reloads it: no
  agent at all until a manual run. A run started by the agent now leaves the
  agent alone and says it is out of date.
- **HELD casks are no longer upgraded.** A bare `brew upgrade --cask` moved
  rider and datagrip under Toolbox's feet; upgrades now name what they upgrade,
  minus HELD.
- **An app installed by something else is recognised again.** The check read
  the first `.app` string in brew's multi-line JSON - a path inside the
  download such as `artifacts/osx-arm64/ILSpy.app` - instead of the cask's
  install target, so the install then failed with "already an App at".
- **`--select` sees formulae listed under an alias** (`python3`, `sqlite3`)
  as installed, so unticking one offers its removal.
- **A broken mise config no longer ends the run silently** at the mise phase.
- **A dry run reports a config that is already identical as current**, the
  generated zsh, zshenv and Ghostty files included, and no longer asks about
  packages new to the manifest.
- **`--doctor` changes nothing and follows the `--select` pick**: glow, lnav
  and k9s are no longer run (each creates a config on first run) when they
  have none yet, and a package you unticked is noted as deselected rather than
  reported broken.
- `--groups` without a value says so instead of exiting 1 silently, and the
  rerun after an update no longer needs the script's exec bit.

## [1.47.0]

### Added

- **Catppuccin Mocha for eza, glow, lnav, vim and zsh-syntax-highlighting**,
  from the folders of the same names at the repo root. eza's `theme.yml` and
  vim's `vimrc` and colour scheme are the repo's (a file of yours already in
  their place is kept as `.bak`); glow and lnav get the theme file, and their
  style key is set only while it is unset; the syntax-highlighting styles are
  sourced just before the plugin. A `~/.vimrc` of yours still wins. `--doctor`
  checks each one, the highlighting by the style in effect in a login shell.
- **A `creative` group**, the counterpart of the one on Linux and Windows:
  Blender, Unity Hub, Clip Studio Paint, Flameshot, OBS, OrcaSlicer and
  Creality Print. 1.x left it out on purpose; the manifests are now meant to
  carry the same software wherever a package exists.
- **Chrome, Telegram, Zoom, mpv, qBittorrent and Steam in `apps`**, which
  Windows and Linux already install. Zoom and mpv return after 1.4.0 dropped
  them.
- **`--select` keeps an unticked formula that something installed still
  needs**, instead of failing on brew's "Refusing to uninstall". It is listed
  apart before the confirmation, with who needs it, and marked as a dependency
  (`brew tab --no-installed-on-request`), so `brew autoremove` takes it once
  nothing does. Unticking both ends - `deno` and `yt-dlp` - removes the
  dependent first, so both go.

### Changed

- **An agent plist from before `--scheduled` is recognised anyway**: a run with
  no terminal whose parent is launchd counts as the agent. 1.46.0 let the first
  run after an update read as automation, and that run installed packages new
  to the manifest that nobody had confirmed. `--doctor` notes such a plist.
- **`bitwarden-cli` moved from `apps` to `dev`.** `apps` is GUI-only, so
  `--no-gui` skipped a command-line tool with it, and the release check that
  GUI groups carry only casks refused 1.45.0 and 1.46.0.

### Removed

- **`shellcheck`** from `dev`.

## [1.46.0]

### Added

- **`--scheduled`**, passed by the launchd agent, so an unattended run can be
  told from the agent. Until now every run without a terminal was treated as
  the agent and left out any package new to the manifest since the last pick -
  right for the agent, wrong for Ansible or a CI job, whose whole purpose is to
  make the machine match the manifest.

### Changed

- **A run with no terminal and no `--scheduled` installs the packages nobody
  has decided on**, without asking and without saving anything (the next
  manual run still asks). A package unticked in the menu stays out for every
  kind of run - that is a decision, not a gap. The agent behaves as before.
- The agent's plist command now carries `--scheduled`. The next run rewrites
  the plist and reports it `upgraded`; until then the old agent runs without
  the flag and reads as automation.

## [1.45.0]

### Added

- **Antigravity CLI**, Google's agentic terminal tool, in the dev group
  alongside `claude-code`. The official Homebrew cask, current and
  auto-updating - unlike `gemini-cli`, which Homebrew has deprecated ahead of
  disabling it on 2026-12-18.
- **ffuf**, the fast web fuzzer, in the network group next to nmap - a
  Homebrew formula.
- **Deno** (formula), the **Bitwarden desktop app** and **`bw`** (cask and
  formula), and the **Claude desktop app** (cask) - each already on Windows,
  and Bitwarden on Linux too.

### Changed

- **The first manual run opens the `--select` menu.** With no saved pick, an
  interactive run no longer installs the whole manifest: it opens the menu
  first, as if `--select` had been passed. Esc, or declining the removal prompt,
  saves nothing and stops the run before anything is installed - carrying on
  would install everything, which is what the menu was opened to avoid.
  The launchd agent and a dry run skip it, as nobody is there to answer.
  A machine that already has a pick is unaffected.

## [1.44.0]

### Added

- **ILSpy is back** in the dev group, dropped in 1.43.0: decompiles any .NET
  assembly to C# - a NuGet package with no source, a Unity plugin, a build's
  Assembly-CSharp.dll. From the Homebrew cask. Linux still has none - its
  build is an amd64-only .deb. On a machine with a saved --select pick it is
  new to the manifest, so the next manual run asks whether to install it; the
  scheduled run leaves it out until then.

### Fixed

- **The summary counts what --select did.** 1.43.0 added the removed,
  would-remove and deselected results but left them out of the summary's list,
  so a run that uninstalled something reported nothing of it at the end.

## [1.43.0]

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
  launchd agent still finds the script. A download that fails or does not
  match leaves the install as it was. An archive from before this release has
  no RELEASE file; unpack this one once by hand and it updates from then on.
- **Update from a run**: when preflight finds a newer release, a run you are
  sitting at asks `Update to vX and rerun? [y/N]`. Yes fetches, moves the
  checkout to the tag - a branch fast-forwards, a detached checkout of a tag
  moves to the new one - and reruns the new script with the same arguments and
  `--skip-update-check`. Local changes, or a branch with commits the release
  lacks, and it refuses and says why rather than guessing. The launchd agent,
  `--dry-run` and `--doctor` only print the line. The rerun is an `exec`: bash
  reads a script as it runs, so the old process must not go on over a file
  that just changed under it.
- **`--select`: choose which packages this Mac has**, the same design as
  Windows 1.47.0. A menu of every formula and cask in the manifest, drawn by
  the script: a section per group with its packages beneath, each with a
  `[x]` or `[ ]` box and its installed version, the current pick pre-ticked.
  Space on a section ticks all of it, or clears it when all of it was ticked,
  and the section shows `[x]`, `[-]` or `[ ]`. Keys are read from `/dev/tty`
  a byte at a time; everything else - the rows, a toggle, a frame - is plain
  functions over indexed arrays, since bash 3.2 has no associative ones.
- **Unticked and installed is uninstalled** with `brew uninstall`, after one
  confirmation listing all of it; declining keeps everything and saves
  nothing. What is offered follows the machine - unticked, installed, offered
  before - so a formula brew refused to remove because another depends on it
  is offered again next time.
- **The pick is saved** to `~/.local/state/bootstrap-macos/selection` as plain
  `yes`/`no` lines, and every later run follows it, the launchd agent
  included. A line that is neither makes the file untrusted, and every package
  is wanted - a garbled file never unticks everything. No file, no change.
- **`REQUIRED` in `packages.conf`** - git, mise and uv - always installed and
  locked in the menu. Optional, so an older manifest still loads; an id no
  group lists fails the run up front.
- **New packages are asked about once** on a manual run and the answer kept;
  the agent installs none of them and reports each as `deselected`. A section
  with nothing ticked counts as switched off, and its newcomers are left out
  without asking.
- **The run history records a removal** as `-pkg`, and the menu restores the
  terminal on Ctrl-C as well as on exit.

### Removed

- **ILSpy**, added in 1.42.0: dropped before anyone depended on it. Taking it
  out of the manifest stops installs and upgrades; a copy already installed
  stays until `brew uninstall --cask ilspy`.

## [1.42.0]

### Added

- **popeye**, in the cloud group next to k9s - same author, other half of the
  job: k9s is for looking at a cluster, popeye scans one and grades it -
  orphaned ConfigMaps and Secrets, pods without limits, services with no
  endpoints. From Homebrew core.
- **k8sgpt**, beside it - the other question: popeye grades what is sloppy,
  k8sgpt lists what is broken right now (CrashLoopBackOff, Pending pods,
  unbound PVCs, an Ingress pointing at nothing). The scan is local; only
  `--explain` sends findings to an LLM backend, and `--anonymize` masks
  resource names before they leave the machine. From Homebrew core.
- Windows gets neither: no winget package exists for either tool.
- **mitmproxy** in the dev group - an HTTP(S) proxy that shows every request
  and response an app makes: Bruno sends requests, mitmproxy watches what your
  app, game or CLI sends. `mitmproxy` (TUI), `mitmweb` (browser UI) and
  `mitmdump`. HTTPS needs its CA certificate trusted, which stays a manual
  step - visit mitm.it through the proxy - since a bootstrap that silently
  trusts an interception CA is the wrong default. From the Homebrew cask;
  there is no formula.
- **ILSpy** in the dev group - decompiles any .NET assembly back to C#: a
  NuGet package with no source, a Unity plugin, a build's
  `Assembly-CSharp.dll`. Cross-platform since 11.0; from the Homebrew cask.

## [1.41.0]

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
  separately, the same three lines as Linux.

## [1.40.0]

### Added

- **yazi**, the terminal file manager, in the cli group, with the same `y`
  wrapper as Linux: yazi writes the directory you quit in to `--cwd-file` and
  `y` cds there. Outside the fzf guard the other pickers are behind - yazi has
  a finder of its own.
- **Catppuccin Mocha for k9s, lazygit and btop**, the same three theme files
  and the same rule as Linux: the file is the repo's, the key that names it is
  set only when unset, because k9s and btop both rewrite the file holding it.
  lazygit has no separate theme file, so its whole `config.yml` is the repo's
  and the first config that was not ours is kept as `config.yml.bak`.
- **`--doctor` checks that each theme is in effect**, reporting the file and
  the key separately - a skin deployed with nothing naming it looks installed
  and changes nothing - and **checks the `y` wrapper** alongside the pickers.

### Changed

- **k9s's paths come from `k9s info`**, not from guessing at XDG: on macOS they
  are under `~/Library/Application Support`, and the location moved in 0.30.
- **`tools/test.sh` covers theme activation**, driving the macOS copy of the
  writers here and the Linux copy on CI - `sed -i` takes a suffix argument on
  BSD and none on GNU.

## [1.39.0]

### Added

- **Four fzf pickers in zsh**, the same as on Linux: `gb` (branch switcher),
  `gs` (stash browser - Enter applies, ctrl-p pops, ctrl-x drops), `fkill`
  (pick your own processes, Tab for several) and `cheat` (search the `tools`
  list, preview the tldr page, command onto the prompt). `fkill` lists with
  `ps -U`, not `-u`: on macOS `-u` is an output format, not a user filter.
  `gs` is not defined where Ghostscript already owns the name.
- **`--doctor` checks that `tools` and the pickers loaded**, in a login shell.
- **`--doctor` reports the tldr page cache.** Absent is a note, since the
  first `tldr` fills it; nothing under 30 days old is a note too. It looks in
  both `~/.cache` and `~/Library/Caches` - the config moved to XDG in tealdeer
  1.9, the cache did not - and reads the directory rather than running `tldr`,
  whose `--show-paths` would download the pages.

### Changed

- **`tools` is generated by one function, `emit_tools_function`**, and leaves
  its rows in `_TOOLS_ROWS` for `cheat`.

## [1.38.2]

### Changed

- **`tools` colours its columns.** The package name is dim, the command to
  type is green, the description is plain. The colours switch off when the
  output is not a terminal, so `tools | rg fd` still returns clean text. The
  generated function is one `printf` over an array of rows, every value
  single-quoted - an apostrophe in a description can no longer break the
  fragment.

## [1.38.1]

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

## [1.38.0]

### Added

- **tealdeer (`tldr`)** in the `cli` group. A handful of worked examples per
  command instead of the man page. Its config (`tealdeer/config.toml`,
  deployed to `${XDG_CONFIG_HOME:-~/.config}/tealdeer` - the path tealdeer
  prefers on macOS since 1.9) turns on `auto_update`: the pages download on
  the first `tldr` call and refresh themselves every 30 days. The bootstrap
  never runs `tldr` itself - with that key set, even `tldr --show-paths`
  reaches the network, which a dry run must not. `--doctor` compares the
  deployed config with the repo copy.
- **lazydocker** in the `cli` group, aliased `lzd`. lazygit's sibling for
  containers: logs, restarts, stats and prune in one screen.
- **`lg` for lazygit.**

### Changed

- **fzf lists files with fd, and previews them.** Ctrl-T and Alt-C walked the
  tree with fzf's own walker, `node_modules` and build output included, and
  showed nothing but names. They now take `fd --hidden --exclude .git` -
  `.gitignore` respected, dotfiles such as `.env` still findable - and Ctrl-T
  previews the file in bat, Alt-C the directory as an `eza --tree`.

## [1.37.1]

### Fixed

- **`github_latest_tag` was unauthenticated.** GitHub's API allows 60
  requests/hour per source IP without a token, shared with anything else on
  the same address; every release-tracked tool this call is used for is
  one more request against that budget. `GITHUB_TOKEN`/`GH_TOKEN` (read the
  same as `gh` itself reads them) or a `gh auth login` raise that to
  5000/hour; either is now picked up automatically, computed once per run
  rather than per tool.

- **`--doctor`'s carapace check looked for the wrong function.** carapace
  1.7 defines `_carapace_completer`, not `_carapace` - the fragment
  registers it with `compdef _carapace_completer <every command it
  covers>`. A working completer was reported as never initialised.

## [1.37.0]

### Removed

- **`docker-desktop`.** Docker Desktop's own installer owns it on this machine -
  every run found `/Applications/Docker.app` already there and reported it as
  installed by something else, which is a line about software this manifest
  does not manage. Out of the `apps` group, and out of the README passages that
  used it as the example of a cask.

- **`flameshot`.** Homebrew disabled the cask: it does not pass the macOS
  Gatekeeper check, so `brew install --cask flameshot` now fails outright and
  every run reported it as a failed step. Screenshots are `cmd-shift-5` in the
  meantime. The winget package on Windows is unaffected and stays.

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
  repo, whether the launchd agent is loaded. About a second for all of it; a shell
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
  run work". This answers the other half. A snapshot of `brew list --versions`, formulae and casks both is taken
  before the packages phase and another after the upgrades, and the difference -
  `node 24.20.0>24.21.0`, `+ripgrep 14.1.1` - goes into the run record and into
  one line per run in `history`, next to it.

  The snapshot is allowed to fail, in pieces. A package listing can exit
  non-zero for reasons that have nothing to do with this run, and one that
  fails prints nothing at all rather than a shorter list - so taking the
  formulae and the casks together meant losing both. Worse, under `set -e` a
  snapshot taken for the *history* could end the run before it installed
  anything, which is exactly what it did on the machine this was written on,
  between the taps phase and the first package. Each listing now runs
  separately and each may fail; what still answers is recorded, and the run
  carries on either way.

  That is what *actually* moved, rather than what scrolled past in the output:
  Homebrew keeps no log of what it upgraded. One line per run, oldest first, capped at 200 lines, which is
  eight months of nightly runs. `--history=n` for a narrower window; unattended
  runs are marked, because those are the ones nobody watched.

## [1.36.0]

### Added

- **`--status`: what did the last run do?** 1.35.0 added a launchd agent that
  runs at 04:20 and writes to a log file, which is to say it added a run nobody
  watches. Answering "did last night's work?" meant opening
  `~/Library/Logs/bootstrap-macos/bootstrap-<date>.log` and reading to the
  bottom, which is exactly the thing nobody does until something has been
  broken for a week.

  Every real run now leaves a record in
  `${XDG_STATE_HOME:-~/.local/state}/bootstrap-macos/last-run` - when, how
  long, the exit code, whether it was interactive, the counts, and the id of
  every step that failed. `--status` reads it back in the same format the run
  prints, and exits 1 if that run failed, so it works as a check rather than
  only as something to read.

  Written from the `EXIT` trap rather than at the end of the summary: a run
  that dies in preflight is exactly the run worth knowing about, and recording
  only at the end would have left yesterday's success sitting there looking
  current. `die` now keeps its message for the record, so an aborted run says
  `aborted  unknown group: nosuchgroup` rather than a bare `exit 1`.

  A dry run never writes the record. A dry run is a question, and it should not
  overwrite the answer to the last real one.

- **One notification when an unattended run fails.**
  `SCHEDULE_NOTIFY_ON_FAILURE=yes` in the manifest posts a Notification Center
  banner naming the count and the log file, or the abort message if the run
  died. Only unattended runs - an interactive run has already printed its
  failures in red, and a banner on top of that is noise - and only where
  `osascript` has a GUI session to post into, so an ssh login stays quiet.

## [1.35.0]

### Added

- **A daily unattended run, as a launchd user agent.** The last of the three
  platforms to get one: Linux has had a systemd timer and Windows a scheduled
  task for releases, and macOS had nothing, so a Mac only updated on the days
  somebody remembered to run this by hand. `SCHEDULE_*` in the manifest now
  writes `~/Library/LaunchAgents/com.github.bootstrap.macos.plist` and loads
  it, and `--skip-schedule` leaves it alone for one run.

  A user agent and not a daemon, because this script refuses to run as root
  and Homebrew refuses along with it - the job has to be the uid that owns the
  prefix. launchd starts a calendar job that came due while the Mac was asleep
  as soon as it is awake again, so `SCHEDULE_TIME` means "about then".

  The agent passes `--skip-cask-upgrade`. A cask whose upgrade shells out to
  `sudo` - `dotnet-sdk` and anything else with a `pkg` artifact - has no tty to
  ask for a password from and would fail every single night; formulae, which
  is most of what moves, still upgrade daily, casks that update themselves were
  never ours to begin with, and the rest come with the next interactive run.
  A launchd job also inherits almost no environment, so the plist sets `PATH`
  to the Homebrew prefix, `~/.local/bin` and the system directories, otherwise
  the mise, bat, carapace and git phases would all report their tool missing.

  One `bootstrap-YYYY-MM-DD.log` per run in `SCHEDULE_LOG_DIR`, pruned after
  `SCHEDULE_KEEP_LOG_DAYS` - the same arrangement as the Windows task, and the
  reason the plist runs the script through `bash -c` with a redirect rather
  than `StandardOutPath`, which cannot put the date in a file name.

- **`--skip-cask-upgrade`**, above, is a flag of its own and not only what the
  agent passes: useful on any run where the formulae matter and the 2 GB of
  desktop apps do not.

- **Housekeeping: `brew cleanup`.** Every upgrade leaves the version it
  replaced in the Cellar and the bottle it downloaded in the cache, and nothing
  reads either again. This machine had 141 such files and 7.3 GB when the phase
  was first written - and that is *before* a nightly agent starts upgrading
  without anyone watching, which is what made this worth doing now.
  `BREW_CLEANUP_ENABLED` and `BREW_CLEANUP_PRUNE_DAYS` in the manifest,
  `--skip-cleanup` for one run.

  `brew autoremove` is printed and never run, which is the same line this
  script takes with `HELD`: it uninstalls formulae it believes nothing depends
  on any more, and a formula installed on purpose as a tool is indistinguishable
  from one orphaned by a dependency change. The list is reported; the decision
  is yours.

### Changed

- **A failed brew call now says what brew said.** Every `brew install`,
  `upgrade`, `tap` and `cleanup` here sent its output to `/dev/null` and
  reported `failed  <package>  brew install failed` - true, and of no use to
  anyone. The output goes to a scratch file instead (one, reused: the calls are
  sequential), and a failure reports brew's own `Error:` line, or the last line
  if there is none. "Cannot install under Rosetta 2 in ARM default prefix" is a
  diagnosis; "brew install failed" is a shrug. This matters more from this
  release on, because the launchd agent's failures are read hours later out of
  a log file, if at all.

## [1.34.0]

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

- **macOS note on the mise JDK:** it is not registered with
  `/usr/libexec/java_home`, so the JetBrains IDEs, Android Studio and anything
  else that auto-detects a JDK need the path once -
  `~/.local/share/mise/installs/java/temurin-21`, a symlink mise maintains
  across patch bumps. Shells are unaffected: `mise activate` exports
  `JAVA_HOME`. Registering it properly would mean a `sudo` symlink into
  `/Library/Java/JavaVirtualMachines`, and this script does not use sudo.


- **`~/go/bin` on `PATH`.** `go install` and the VS Code Go extension put
  `gopls`, `dlv` and `staticcheck` there, and nothing was adding it - the
  tools installed fine and then were not on `PATH`. Unrelated to where `go`
  itself comes from; it was missing before this release too.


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


- **`lazygit` in the `cli` group.** A git TUI: stage hunks, rebase, stash and
  branch without leaving the terminal. Same tool on all three platforms, so it
  gets a `cli-parity.conf` row and `tools/parity.sh` checks it.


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
  bat would otherwise render literally.

## [1.33.0]

### Removed

- **oh-my-zsh.** It was installing and sourcing a framework to do four things,
  and costing ~210ms of a ~500ms startup for them (measured on this machine:
  0.50s with, 0.29s without, same fragment otherwise). `ZSH_THEME` has been
  empty since starship took the prompt, which left the whole theme half dead
  weight, and history on this machine shows `git` typed in full 156 times and
  its plugin aliases - `gst`, `gco`, `gp` - zero times. `ZSH_THEME`,
  `ZSH_PLUGINS` and `ZSH_CUSTOM_PLUGINS` are gone from `packages.conf` and
  from the manifest validation; `ZSH_ENABLED` still gates the whole phase.
  An existing `~/.oh-my-zsh` is left alone - nothing sources it any more, so
  removing it is a manual `rm -rf` whenever you want the disk back.

### Added

- **The four things oh-my-zsh was actually still doing**, written into the
  fragment directly:
  - `compinit`, run security-checked once a day and from cache otherwise,
    rather than on every shell. Completion caching moves to `~/.cache/zsh`.
  - `source <(fzf --zsh)` for Ctrl-R, Ctrl-T and Alt-C, which only the omz
    `fzf` plugin was binding - fzf-tab covers Tab and nothing else.
  - The completion styles worth keeping from `lib/completion.zsh`:
    case-insensitive matching, `special-dirs`, group names, `WORDCHARS=''`.
  - The keys from `lib/key-bindings.zsh`: Home, End, Delete, PageUp/PageDown,
    Ctrl-arrow word motion, `magic-space`, `^X^E` to edit the line in
    `$EDITOR`, and `bindkey -e` so the keymap no longer depends on `$EDITOR`.

  Plus the two small things that would have been missed: the `..`/`...`/`-`
  directory aliases with `AUTO_CD` and `AUTO_PUSHD`, and the tab title from
  `termsupport.zsh`.

## [1.32.0]

### Changed

- **The `Manual - reported only` phase is skipped when `MANUAL` is empty**,
  instead of printing a header with nothing under it in every run.

- **`MANUAL` is empty.** `mas` and `colima` were the only entries; neither is
  wanted on this machine, and both were reported `missing` on every run.

### Added

- **`jetbrains-toolbox` in the `dev` group, and `rider`/`datagrip` in
  `HELD`.** Toolbox installs and self-updates both IDEs, so a `rider` or
  `datagrip` cask would fight it - the same reasoning the `Managed` section of
  `windows/packages.psd1` already carried for Toolbox, Rider and Android
  Studio. `HELD` was empty until now, which made the omission look like an
  oversight rather than a decision.

- **`sd`, `xh` and `doggo` in `cli`.** A `sed` replacement that takes literal
  strings, an HTTP client that speaks JSON without a row of curl flags, and a
  `dig` that prints a readable table. The zsh fragment aliases `dig` to
  `doggo` and adds `http`/`https` for `xh`; `sd` deliberately gets no `sed`
  alias, since its pattern syntax is not sed's and anything pasted from a
  script would quietly do something else.

## [1.31.0]

### Added

- **A self-update check in Preflight.** If the checkout is a git clone with a
  GitHub `origin` and at least one tag, `bootstrap.sh` compares it against
  that repository's latest release and prints one line when it's behind -
  `BOOTSTRAP_VERSION` is this script's own number and never lines up with the
  bundle's `vYYYY.MM.DD` tag, so the two are compared separately. Never
  installs anything itself, never fails the run: no git, no GitHub origin
  (a fork hosted elsewhere), no tags, or no network all skip silently.
  `--skip-update-check` opts out.

## [1.30.0]

### Added

- **`VSCODE_EXTENSIONS` in `packages.conf`, and a new phase in
  `bootstrap.sh` that installs them.** Curated from `code --list-extensions`
  on the Windows machine, same list on all three platforms. Install-only:
  never uninstalls an extension that isn't listed. Skips with `no-gui` on a
  headless box (VS Code itself needs a desktop) and with `missing` if the
  `code` CLI isn't on PATH yet; `--skip-vscode-extensions` opts out.

## [1.29.0]

### Added

- **A `network` group: `trippy`, `gping` and `nmap`.** Per-hop loss and
  latency in one live view, a ping graph for one host or several, and what a
  host exposes. The zsh fragment aliases `trip` to `trip -u`: macOS is the one
  platform where trippy traces without root.

- **The `flameshot` cask in `apps`.** Screenshots annotated before they are
  copied: arrows, boxes, numbered markers, blur. macOS asks for the Screen
  Recording permission on first capture.

- **`kubecolor` in `cloud`, `uv` in `dev`, `carapace` in `shell`.**
  - `kubectl` is now an alias for `kubecolor`, which passes every argument
    through and only adds colour, and `k` one for `kubectl`.
  - carapace completes the CLIs zsh has nothing for. git is excluded
    (`CARAPACE_EXCLUDES=git`): zsh's own completion for it is better.
  - uv handles Python packages and venvs; mise still picks the Python version.

- **`difftastic` in `cli`, and git settings for it.** A structural diff: it
  compares syntax, so a reformat is not a change. delta stays the pager for
  `git diff`, `show`, `log` and `add -p`; difftastic is asked for per command:
  - `git difftool` or `git dft` (`diff.tool=difftastic`, no prompt, paged)
  - `git ddiff`, `git dshow <rev>`, `git dlog` - difftastic in place of the
    patch

  Never `diff.external` globally: its output is not a patch, so
  `git diff > x.patch` and `git apply` would stop working. delta passes
  difftastic's output through byte for byte, so the pager needs no exception.
  Like delta's, each key is set only when unset.

- **`git sdiff`** - the delta view side by side
  (`-c core.pager='delta --side-by-side' diff`), set with delta's keys.

- **Completion for the CLIs carapace has no completer for.**
  - **stern and yq:** carapace specs in `carapace/specs/`, deployed to
    `~/Library/Application Support/carapace/specs` - Go's config directory on
    macOS, which carapace uses unless `$XDG_CONFIG_HOME` is an absolute path.
    Both are Cobra apps, so each spec is one line handing Tab to the tool's
    own `__complete`.
  - **mise:** `mise completion zsh` in the fragment - small, and it asks mise.
  - **uv:** its zsh script is ~570 KB, so the fragment registers a stub that
    loads it on the first Tab after `uv` and replaces itself with the real
    `_uv`; a new shell pays nothing for it.

- **The `onlyoffice` cask in `apps`.** An office suite built around .docx,
  .xlsx and .pptx, so files from Microsoft Office keep their layout more often
  than in LibreOffice. AGPL-3.0: free for personal and company use.

### Changed

- **`atuin/config.toml` points sync at the self-hosted server**
  (`sync_address = "http://192.168.50.6:8087"`) instead of atuin's own
  `api.atuin.sh` default. That is `roles/atuin` on raspberrypi_master in
  `mpostument/raspberry-setup`, on the house LAN only - 8087 because the
  OpenTelemetry collector holds 8888 there.

  Sync is still off until you run `atuin register` (or `atuin login` with the
  key `atuin key` prints): this says where, not whether. Off that network a
  machine records locally and syncs when it is back.

## [1.28.0]

### Added

- **`atuin` in the `shell` group, and a zsh init line that gives it Ctrl+R.**
  It replaces the history *search*, not the history file: every command is
  also recorded in SQLite with its exit code, duration, working directory
  and session, so the search can filter on all of it. `~/.zsh_history` keeps
  being written, which is what makes this reversible.

  Init runs *after* the fzf and fzf-tab bindings because the last `bindkey`
  wins, and it is passed `--disable-up-arrow` so Up stays on
  `history-substring-search-up`. Up continues a prefix you have started
  typing; Ctrl+R searches everything you have ever run. Sync is opt-in and
  off until you run `atuin login`.

- **`atuin/config.toml` and a Catppuccin Mocha theme, deployed the way
  `starship.toml` is** - one copy at the repository root, identical on all
  three platforms. The search opens 20 lines tall rather than taking the
  whole window, previews the selected command in full, shows the filter
  tabs, runs on Enter, restores your original line on Esc, and drops bare
  `ls`/`cd`/`clear`-class commands from history. Theme hexes are upstream
  catppuccin/atuin's mocha-blue - the same ones `starship.toml` and Ghostty
  already use.

- **`mise` in the `dev` group.** One formula in place of four.

### Removed

- **pyenv, pyenv-virtualenv, nvm and tenv - `mise` replaces all four.** The
  `pyenv` oh-my-zsh plugin goes with them, and the fragment's `pyenv init`,
  `pyenv virtualenv-init` and the whole lazy-loading `nvm` shim - the
  `_bootstrap_load_nvm` function and the four command stubs that triggered
  it - collapse to one `mise activate zsh`.

  **This is the breaking half.** tenv provided `tofu`, `terraform` and
  `terragrunt`; they are gone until mise is told to provide them:

  ```
  mise use -g opentofu@latest terraform@latest terragrunt@latest
  ```

  Existing `.python-version` and `.nvmrc` files keep working, since mise
  reads both, but the interpreters are not inherited: what pyenv and nvm
  installed stays in `~/.pyenv` and `~/.nvm`, unmanaged and off PATH.
  Re-install what you still use with `mise use -g python@3.14 node@lts`,
  then `brew uninstall` is unnecessary - the formulae are already gone from
  the manifest, so a run will report them as externally managed, not remove
  them. Delete the two directories by hand when you are ready.

## [1.27.0]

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

## [1.26.0]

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

  A straight swap, and it has to be: Homebrew's `tenv` declares
  `conflicts_with tofuenv` - both install a `tofu` binary - so carrying the
  two in the same group would fail the install rather than shadow one.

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

- **The JDK comment no longer rests on a claim with an expiry date.** It
  explained the pin at 21 partly by saying Linux's `default-jdk` was frozen
  there for trixie's whole release life - accurate, and accurate only until
  the next Debian stable. linux/packages.conf now names `openjdk-21-jdk`
  outright, so this says that instead.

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
## [1.25.0]

### Added

- **A comment in the `apps` group explaining why there is no PDF reader
  cask here.** Windows and Linux both gained one this release (see
  windows/CHANGELOG.md and linux/CHANGELOG.md) - Okular was tried on all
  three platforms first and reverted, not the right fit anywhere. macOS
  needed no replacement pick: Preview already ships on every Mac and is a
  real reader, not a thumbnailer, so installing a second one by default
  would be the actual gap to avoid, not the absence of a cask.

### Fixed

- **`starship.toml`'s `[profiles]` table had no `ctx_kube`/`ctx_aws`/
  `ctx_azure`/`ctx_gcloud`/`ctx_terraform`/`ctx_dotnet` entries**, even
  though the `starship-context-prompt` zle widget added in 1.24.0 below
  calls `starship prompt --profile ctx_$group` for exactly those six
  names. Every one of those calls has been erroring since - `Profile
  "ctx_kube" not found` - rather than rendering anything, which is why the
  1.24.0 entry's own description of the feature was never actually true:
  the right side swapped to nothing, silently, wherever `$time` should
  have been replaced. Found while wiring up the same feature for Windows,
  which makes the same call and surfaced the same error there. Fixed at
  the shared file - see linux/CHANGELOG.md and windows/CHANGELOG.md for
  the same entry on the other two platforms. `$format` itself is
  untouched: aws/azure/gcloud/terraform/kubernetes still render inline on
  the left exactly as before whenever they have something to say, on all
  three platforms - only the right-side, command-gated path was broken.

## [1.24.0]

### Added

- **A right prompt, and context that appears only while you are typing the
  command that would use it.** The left side is now one line and fixed in
  shape - path, branch, git status, the arrow - and everything that depends
  on *what you are about to run* moved right:

  ```
  ~/projects/omnistrate-poc  main ?1 ❯            ☸ prod-eu (payments)  14:49
  ```

  Type `kubectl` and the cluster and namespace appear on the right; type
  `terraform` and the workspace does; `aws`, `az` and `gcloud` bring the
  profile, subscription and account. Delete the word and they go away
  again. An active Python virtualenv and the toolchain versions for the
  directory you are in are always there, because those do not depend on the
  command.

  `dotnet`, `msbuild` and `nuget` are a special case worth knowing about.
  The always-on part of the right prompt already reports the .NET *project*
  - its target framework - whenever you are standing in one. Typing a
  dotnet command swaps that for `dotnet --version`, which is the SDK that
  command is actually about to use, `global.json` pin included. Those are
  different answers on any machine with more than one SDK installed, and
  the second one is the one that decides whether the build works.

  p10k called this `SHOW_ON_COMMAND` and Starship has no equivalent - it
  renders once, before anything is typed. So the gate is a
  `zle-line-pre-redraw` hook: it works out which group the first word of
  the line belongs to (skipping `sudo` and `VAR=value` prefixes) and, only
  when that answer changes, points `RPROMPT` at the matching `ctx_*`
  profile in `starship.toml` and redraws. One `starship` process per change
  of group, not per keystroke.

### Changed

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

- **`format` and `right_format` in `starship.toml` were never in effect.**
  Both are top-level keys and both sat *below* `[palettes.catppuccin_mocha]`,
  so TOML filed them as two more keys of the palette table. Starship reads a
  palette table for colour names, ignores anything else in it without a
  warning, finds no `format` at the top level and falls back to its own
  default - `format = "$all"`, every module it knows, in its order, on two
  lines. That is why the prompt showed a gcloud account and an Azure
  subscription permanently: not because this file asked for them, but
  because nothing in this file was being read. The two keys now sit above
  the first table header, where top-level keys have to be, and
  `starship print-config | head` prints the format actually in force.

- **Every prompt after the first was a bare `❯`.** The transient-prompt
  widget assigned to `PROMPT` and `RPROMPT` to collapse a submitted line to
  a single arrow - and those are globals, so the assignment stuck. Nothing
  ever put the originals back, and from the second prompt onwards the
  *live* prompt was the transient one too: no path, no branch, no status,
  forever, until the shell was restarted. It looked like a theme that had
  failed to load rather than a prompt that had been overwritten, which is
  why it survived. The full pair is now saved as
  `STARSHIP_FULL_PROMPT`/`STARSHIP_FULL_RPROMPT` the moment
  `starship init zsh` produces it, and a `precmd` hook restores both before
  each new prompt is drawn.

## [1.23.0]

### Fixed

- **The script runs on the bash macOS actually ships.** `declare -A` and
  `declare -n` are bash 4 features and macOS is still on bash 3.2.57 - the
  2007 release, frozen when bash went GPLv3 - so `/usr/bin/env bash` finds
  3.2 on any Mac that has not already installed a newer one. Neither is a
  syntax error there: both parse and then fail at run time, which is why a
  run installed and upgraded everything normally and only died in the zsh
  phase with `declare: -A: invalid option`. The fragment it was midway
  through writing was a temp file, so nothing landed half-written, but the
  phases after it - prompt config, terminal config, the manual list - never
  ran. `--list-groups` and `--list-packages` died the same way, at their
  first group.

  The three group arrays now go through a `group_array` helper and the
  cli-parity lookup through parallel arrays walked by `parity_row`, both
  documented where they are defined. Two things that look like detail and
  are not: under 3.2, expanding an array that was never declared is a fatal
  `set -u` error rather than an empty expansion, and `"${a[@]:-}"` on an
  empty array yields one empty string rather than nothing - so a group with
  no casks has to be recognised as absent, not copied. Linux and Windows are
  unaffected; they run bash 5 and PowerShell respectively.

## [1.22.0]

### Fixed

- **`microsoft-openjdk@21` replaces `temurin` in the `dev` group's
  casks.** Temurin was an undocumented divergence: the Windows manifest
  picked Microsoft's OpenJDK build over Oracle's deliberately (no
  click-through licence) and its own comment claimed macOS matched Linux's
  default-jdk - which was never true for macOS, which ran a different
  vendor entirely, floating to whatever major Homebrew currently packages
  (Java 26 by the time this was caught). Same vendor, same major (21) on
  all three platforms now; Linux stays there because Debian trixie's
  default-jdk is frozen at 21 for the release's whole life either way.
  Same fix in windows/CHANGELOG.md.

## [1.21.0]

### Added

- **`starship.toml` (repo root, shared with Linux and Windows) now shows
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

## [1.20.0]

powerlevel10k replaced with Starship, matching the same move on the Linux
and Windows sides. The reason: powerlevel10k is "basically unmaintained" as
of 2026, in its own maintainer's words - and Starship reads the exact same
`starship.toml` on all three platforms instead of a separate theme per
shell.

### Changed

- **`starship` replaces `powerlevel10k` in the `shell` group's formulae.**
  `starship.toml` at the repo root - not a per-platform file - is copied
  to `~/.config/starship.toml` unchanged (nothing here is generated from
  manifest values, so there is nothing to template). `ZSH_THEME` stays
  empty in `packages.conf`, now because Starship owns `PROMPT`/`RPROMPT`
  directly via `starship init zsh` rather than because the theme could not
  be found by name.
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

## [1.19.0]

### Changed

- **`tools` now prints only the `cli` group**, not every group in the
  manifest. Requested directly: the other groups have no cmd/desc data and
  were just noise next to the enriched cli listing - `--list-packages` is
  still the full, every-group reference. Same change in
  windows/CHANGELOG.md and linux/CHANGELOG.md.

## [1.18.0]

### Added

- **`tools` now shows what to actually type and what it does, for the `cli`
  group.** Requested directly. Sourced from `tools/cli-parity.conf`'s new
  `cmd`/`desc` columns, matched by the exact Homebrew formula/cask name.
  Everything outside `cli` is unaffected - a formula or cask name already
  is the run command for the rest of the manifest, or is not a CLI thing
  at all. Same change in windows/CHANGELOG.md and linux/CHANGELOG.md.

## [1.17.0]

### Added

- **`tools`, a shell function always available at a prompt, no repo needed.**
  Same muscle-memory idea as `cat`/`ls`/`find`/`grep` above: baked directly
  into the managed `.zshrc` fragment on every run, from `packages.conf` as
  of that run. Stale exactly the way the other aliases are if the manifest
  changes and this script does not run again - `--list-packages` is the
  live version for when that matters. Same command in windows/CHANGELOG.md
  and linux/CHANGELOG.md.

## [1.16.0]

### Added

- **`--list-packages`, printing every package name in every group and
  exiting without touching anything.** Requested directly: the manifest
  has grown past the point of remembering what is in it. `--list-groups`
  still gives the short, count-only version. Same flag added in
  windows/CHANGELOG.md and linux/CHANGELOG.md.

## [1.15.0]

### Added

- **`du`/`df` aliases in the zsh fragment, to `dust`/`duf`.** Same
  muscle-memory idea as cat/ls/find/grep above, requested explicitly rather
  than assumed - dust prints a tree with bars and duf a table with
  different columns, so neither is a drop-in for a script parsing
  traditional du/df output; that script should keep calling the real
  binary. Same pair added in windows/CHANGELOG.md and linux/CHANGELOG.md.

### Fixed

- **The DBeaver Community comment overstated what it covers.** It has no
  driver at all for MongoDB, Cassandra, Redis or InfluxDB - those need the
  paid Lite/Enterprise/Ultimate editions - rather than a limited one.
  Comment corrected; same fix in windows/CHANGELOG.md and
  linux/CHANGELOG.md.

## [1.14.0]

### Added

- **`lnav` in the `cli` group.** Log file navigator - auto-detects format
  and timestamps, highlights ERROR/WARN levels. Same addition in
  windows/CHANGELOG.md and linux/CHANGELOG.md; `tools/cli-parity.conf`
  updated to match.

## [1.13.0]

### Added

- **`fx` in the `cli` group.** Interactive JSON viewer/processor - macOS
  only, since it has no winget package and is not in the Debian archive.
  `tools/cli-parity.conf` records the gap.

## [1.12.0]

### Removed

- **`sd`, `hyperfine`, `fastfetch` and `direnv`, all reverting 1.11.0.**
  Added without asking first; taken back out at the user's request rather
  than kept because they happened to already be there. The direnv hook in
  the zsh fragment is removed with it. Same reversion in
  windows/CHANGELOG.md and linux/CHANGELOG.md.

## [1.11.0]

### Added

- **`sd`, `hyperfine` and `fastfetch` in the `cli` group.** A sed
  alternative, a benchmarking tool, and a fast neofetch replacement -
  neofetch itself has been unmaintained since 2024.
- **`direnv` in the `cli` group, hooked in the zsh fragment** next to
  zoxide (`eval "$(direnv hook zsh)"`), not just installed - per-directory
  environment variables need the shell hook to do anything.

Same additions land in windows/CHANGELOG.md and linux/CHANGELOG.md;
`tools/cli-parity.conf` updated to match.

## [1.10.0]

### Added

- **`procs`, `dust`, `duf` and `glow` in the `cli` group.** Modern
  replacements for `ps`, `du`, `df`, and a markdown reader for the
  terminal - same "modern CLI bundle" as bat/eza/fd. Same four land in
  windows/CHANGELOG.md and linux/CHANGELOG.md; `tools/cli-parity.conf`
  updated to match.

## [1.9.0]

### Added

- **`dbeaver-community` in the `apps` group.** A DB client, fully open
  source rather than a free tier of a paid app like TablePlus. Added to
  all three manifests - see windows/CHANGELOG.md and linux/CHANGELOG.md.

## [1.8.0]

### Added

- **`bruno` in the `apps` group.** An API client, chosen over Postman:
  collections are plain-text files that diff in git, not a vendor account.
  Added to all three manifests - see windows/CHANGELOG.md and
  linux/CHANGELOG.md.

### Changed

- **`tofuenv` in the `dev` group, replacing `tfenv`.** Manages OpenTofu
  instead of Terraform - HashiCorp's 2023 BSL relicensing and its 2025
  acquisition by IBM pushed this manifest to the open fork. `tofu` on PATH
  instead of `terraform`. Same swap in windows/CHANGELOG.md and
  linux/CHANGELOG.md.

## [1.7.0]

### Added

- **`~/.zshenv`, so Homebrew is on PATH in non-interactive shells.** The two
  places this script put `brew shellenv` both miss the case: `~/.zprofile` runs
  for login shells only, and the `~/.zshrc.bootstrap` fragment for interactive
  ones. `.zshenv` is the only file zsh reads on *every* invocation, so without
  it `zsh -c 'bat file'` - and anything an editor, a GUI app, or a coding agent
  spawns to run one command - started with no Homebrew prefix on PATH and
  failed on binaries the manifest had installed. The symptom is easy to
  misread, because the aliases survive: the fragment defines `cat` as `bat
  --paging=never` behind a `command -v bat` guard, so a shell that loaded the
  rc and then had PATH replaced keeps an alias pointing at a binary it can no
  longer resolve.

  Written as `~/.zshenv.bootstrap` plus a source line in `~/.zshenv`, the same
  fragment-and-hook shape as `.zshrc`, so an existing `.zshenv` is left alone.
  The fragment holds `brew shellenv` and nothing else on purpose: `.zshenv` is
  read by scripts too, so anything that prints there corrupts their output and
  anything slow is paid for by every zsh. The `.zprofile` line stays - shellenv
  prepends, so a login shell re-asserts the prefix ahead of anything that
  reordered PATH, and the duplicate entry is one modern shellenv dedupes.

## [1.6.0]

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

## [1.5.0]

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

### Added

- **The ghostty config is more than one line now.** `scrollback-limit` was all
  it had, which meant every other decision - font, palette, Option-key
  handling, window state - was ghostty's default rather than this manifest's.
  Seven new knobs, each in the manifest with a paragraph of why, rendered into
  `~/.config/ghostty/config` the same way scrollback already was.

  - `theme = Catppuccin Mocha`. A name that matches a row from
    `ghostty +list-themes`; ghostty ships 463 of them, so changing palette is
    a one-line edit to the manifest and nothing else. Ghostty's own default
    on macOS is a plain dark; Catppuccin Mocha is the widely used dark across
    dev tooling in 2026.
  - `font-family = MesloLGM Nerd Font Mono`. The Meslo Nerd Font this
    manifest has installed since the first release, matched by its face-table
    name (spaces) rather than the ttf filename. Ghostty's default is empty
    which falls back to SF Mono, so p10k's glyphs were rendering from a
    different font than the one the manifest ships.
  - `font-size = 16`. Ghostty's default is 13; 16 matches the iTerm2 profile
    this manifest replaces and is comfortable at a normal seating distance
    on a Retina display.
  - `macos-option-as-alt = true`. Option-f/b/arrows produce the word-wise
    escape sequences readline, zsh and vim recognise. macOS's default keeps
    the typographic bindings (Option-e for é, and the rest), which nobody
    uses at a terminal - the shortcut half of that keyboard is what
    everything on the command line actually uses.
  - `window-save-state = always`. Restores tabs and splits across a plain
    Cmd-Q and relaunch. The default `default` only restores when the OS asks
    (login-item restart, or a reboot with "Reopen windows" ticked); it drops
    the state on a hand quit, which is the case anyone not running tmux was
    silently losing.
  - `copy-on-select = clipboard`. Selecting text puts it on the clipboard
    Cmd-V pastes from. **Not `true`**, which Ghostty documents as valid and
    is not the same thing - `true` copies to the X11-style primary selection,
    a separate buffer on macOS that nothing reaches with Cmd-V. The trade-off
    is a stray selection replaces whatever was on the clipboard.
  - `quit-after-last-window-closed = true`. Match CLI-tool convention. macOS's
    default is to keep the app alive with no visible window, which is right
    for a mail client and wrong for a terminal - the Dock icon lingers and
    Cmd-Q is the only way out.
  - `shell-integration-features = cursor,sudo,title,ssh-env,ssh-terminfo`.
    Ghostty auto-installs the shell hooks; this opts INTO the extras.
    `cursor` follows zsh vi-mode with a bar/block change, `sudo` preserves
    the prompt state through sudo, `title` keeps the terminal title tracking
    cwd. `ssh-env` carries `TERM=xterm-ghostty` and `COLORTERM=truecolor`
    through ssh, and `ssh-terminfo` pipes `infocmp -x xterm-ghostty` through
    `tic -x -` on the remote on first connect - installing the entry under
    the remote user's `~/.terminfo`, cached locally afterwards. Together
    they solve the caveat this manifest carried in a comment since 1.0.0:
    "a Debian box that has never heard of that terminfo entry will complain
    until you use ghostty's SSH integration or force TERM=xterm-256color."
    The two features go together - adding `ssh-env` alone actually makes
    the problem worse on hosts without the entry, because the remote now
    thinks it can drive an xterm-ghostty it does not understand.
  - `keybind = global:cmd+\`=toggle_quick_terminal`. Quake-style drop-down
    terminal summoned from any app, including full-screen ones. `global:`
    scopes the binding to the OS rather than a ghostty window, so it fires
    even when ghostty is not focused. Blank in the manifest disables it.
  - `window-padding-x = 10`, `window-padding-y = 10`. Ghostty's default 2/2
    is visually cramped at 16pt - the prompt sits right against the frame.

## [1.4.0]

### Removed

- **`zoom` and `stolendata-mpv` are no longer installed.** Neither is wrong to
  want; neither is something a fresh machine needs before its owner asks. `vlc`
  stays and covers the same ground as mpv for the case this manifest is for.

  The comment `stolendata-mpv` carried is kept, moved up to the group preamble
  where it applies to every token rather than to one departed package. The
  lesson is not about mpv: Homebrew renames casks and keeps the old name
  resolving for a while, so a stale token can install a SECOND copy that `brew
  list` reports under a name this file never mentions. `gcloud-cli` was
  `google-cloud-sdk` and does exactly this. Check `old_tokens` before adding a
  cask; CI checks it too.

## [1.3.0]

### Fixed

- **`zsh-history-substring-search` was sourced and inert.** The formula ships
  no keybindings — upstream leaves that to the caller — so the fragment loaded
  it, its widgets were defined, and nothing you pressed ever reached them. The
  fragment now binds up/down and vi `k`/`j`.

  Easy to miss because oh-my-zsh bundles a copy that *does* bind keys: moving
  from the bundled plugin to the newer standalone formula silently turns the
  feature off. Both spellings of the arrow keys are bound — the terminfo
  sequence and the raw escape — because which one a terminal sends depends on
  application cursor mode.

- **`fzf-tab` was sourced and inert for the same class of reason.** Without
  `zstyle ':completion:*' menu no`, zsh's own menu selection owns the
  completion UI and fzf-tab is never invoked. The fragment now writes that,
  the `fzf-tab:*` settings, `list-colors`, and binds Tab to `fzf-tab-complete`
  — guarded on the widget existing, so a failed install leaves Tab doing the
  normal thing rather than nothing.

- **Installing `zsh-completions` could leave you with fewer completions than
  before it.** The fragment puts `<prefix>/share/zsh-completions` on `fpath`,
  which brings it and its parents into oh-my-zsh's startup audit. Homebrew
  creates `<prefix>/share` group-writable, zsh treats a group-writable `fpath`
  entry as untrusted, and oh-my-zsh responds by loading **no** completions at
  all and printing "Insecure completion-dependent directories detected".

  A new `completion perms` step chmods `g-w,o-w` on the affected directories —
  the same fix the formula prints in its own caveat. It is fixed rather than
  reported because this script creates the condition. `brew` may recreate the
  group bit on a later install into `share/`; a re-run puts it back.

### Added

- **The powerlevel10k instant prompt**, at the top of the fragment. It was
  never emitted, so the headline feature of the theme the manifest installs
  was off unless you had written the block yourself.

  It only works if it runs before everything else, so the fragment now reports
  `zshrc hook order` when the `source` line has executable code above it. It
  does not rewrite `~/.zshrc` to fix that — that file is the user's.

- **`~/.p10k.zsh` is sourced** after the theme. Without it powerlevel10k runs
  its configuration wizard on every new shell until you answer it, and then
  the answers it writes are never read back.

- **`alias find="fd"`**, which was the one member of the cli bundle with no
  alias while `bat`, `eza` and `ripgrep` all had one.

### Changed

- **`cat` and `ls` aliases now behave like the commands they replace.** `bat`
  pages by default and `cat` does not, hence `--paging=never`; `eza --icons`
  emits icons into a pipe where they become mojibake in whatever reads them,
  hence `--icons=auto`, which ties them to stdout being a terminal.

  The Linux fragment has the same two aliases and has not been changed.

## [1.2.0]

### Removed

- **`curl` is no longer installed.** Homebrew marks it `keg_only
  :provided_by_macos`, so it is never linked into `<prefix>/bin`. Installing it
  left a newer curl in `<prefix>/opt/curl/bin` that nothing on `PATH` reached,
  and `curl` in a shell stayed the system one — the manifest claimed an upgrade
  it was not delivering.

  `git` stays, and the contrast is the whole point: git is not keg-only, so
  Homebrew's really does shadow `/usr/bin/git`. Same reasoning, opposite answer.

  What is given up is an OpenSSL backend instead of SecureTransport, and
  HTTP/3. A machine that needs either wants `<prefix>/opt/curl/bin` prepended
  in the managed fragment, which is a deliberate change and not a line in an
  array. `bootstrap.sh` still calls the system `curl` to fetch the Homebrew and
  oh-my-zsh installers, which is what it always did — neither can wait for a
  package manager that is not there yet.

## [1.1.0]

### Changed

- **pyenv, pyenv-virtualenv, tfenv and nvm are Homebrew formulae**, not git
  clones under `$HOME`. `TOOLS` is now empty on macOS, and the four moved into
  the `dev` group where brew version-checks, upgrades and reports them with
  everything else.

  What it costs is worth naming: `$HOME/.pyenv` is the same path on Linux and
  macOS, so the two managed fragments used to say the same thing about it and
  no longer do. What it buys is one owner and one upgrade transaction instead
  of four `git pull`s that can each fail differently.

  None of the four needs a `PATH` line any more — `brew shellenv` already puts
  them in front. The Linux fragment still prepends `$HOME/.pyenv/bin` and
  `$HOME/.tfenv/bin`, because there they really are clones.

- **`pyenv virtualenv-init` is now run**, which the clone-based setup never
  did. Without it the plugin is installed and inert: `pyenv virtualenv` still
  creates environments and none of them ever activate on `cd`.

### Fixed

- **nvm would have broken silently under Homebrew**, and avoiding that is why
  the `nvm` oh-my-zsh plugin is no longer in the macOS plugin list.

  The plugin only falls back to a Homebrew nvm when `NVM_DIR` is *empty*, and
  when it does it points `NVM_DIR` at the Cellar — which is exactly the
  configuration Homebrew's own caveat warns "will destroy any nvm-installed
  Node installations upon upgrade/reinstall", because `brew upgrade nvm`
  replaces that directory wholesale. Set `NVM_DIR` correctly instead and the
  plugin finds no `nvm.sh` there and quietly does nothing at all.

  So the fragment splits the two halves by hand, as Homebrew documents:
  `NVM_DIR` at `~/.nvm` for the data, `nvm.sh` sourced from the brew prefix.
  The lazy loading the plugin provided is written out explicitly rather than
  lost — stubs for `nvm`, `node`, `npm` and `npx` that replace themselves on
  first use, so a shell that never runs node still starts instantly.

- **The .NET SDK is the `dotnet-sdk` cask**, not Microsoft's install script
  into `$HOME/.dotnet`. The phase is gone, `DOTNET_ENABLED`, `DOTNET_CHANNEL`
  and `DOTNET_DIR` with it, and so are the fragment's `PATH` and `DOTNET_ROOT`
  exports — the cask installs to `/usr/local/share/dotnet` and links `dotnet`
  and `dnx` from a directory already on `PATH`, so there is nothing left for
  the shell to arrange.

- **The zsh theme and the four add-on plugins are Homebrew formulae** rather
  than git clones into oh-my-zsh's custom directory. `ZSH_CUSTOM_PLUGINS` is
  now empty and `ZSH_THEME` is now blank; nothing is cloned on macOS at all.

  Both blanks are load-bearing rather than tidy. oh-my-zsh resolves a name in
  `plugins=()` and `ZSH_THEME` against its own directories only, so naming a
  brew-installed plugin there finds nothing, and naming the theme there makes
  oh-my-zsh report it missing and fall back to its default. They are sourced by
  path after `oh-my-zsh.sh` instead.

  **The ordering rules moved with them.** They used to be encoded in the order
  of `ZSH_PLUGINS`; nothing enforces them now except the fragment, so they are
  written where the sourcing happens: `fzf-tab` after compinit, then
  autosuggestions, then `zsh-syntax-highlighting` last but one because it wraps
  every ZLE widget in existence when it loads, then history-substring-search,
  the documented exception that must follow it.

  `zsh-completions` is the odd one and goes the other way: it ships completion
  functions rather than a script to source, so its directory joins `fpath`
  *before* `oh-my-zsh.sh` runs compinit. Adding it afterwards is the classic
  way to install it and see no new completions at all.

- **The `fzf-tab` path is `fzf-tab.zsh`, not `fzf-tab.plugin.zsh`.** Upstream
  names it the second way and so does every oh-my-zsh guide; the Homebrew
  formula installs the first. The wrong name fails the readability guard and
  loads nothing, silently — the same shape as every other bug in this release.

### Notes

- **oh-my-zsh itself is the one thing here not from Homebrew**, and not by
  choice: there is no formula for it, so the framework is still installed by
  its own script. Everything that plugs into it now comes from brew.

- **helm is 4.2.4 on all three platforms** — winget `Helm.Helm`, the `helm`
  formula, and the Linux `RELEASES` entry that tracks the newest tag. No pin
  was needed; all three were already there.

## [1.0.0]

First release. A Homebrew counterpart to the Windows and Linux bootstraps,
built on the same idea: one command that both builds a fresh machine and
updates an existing one, a manifest that says what rather than how, and one
printed line per decision so a run that changes nothing says so.

### Added

- **An architecture check that survives Rosetta, which is the reason the
  Homebrew prefix is ever right.** Homebrew lives at `/opt/homebrew` on Apple
  silicon and `/usr/local` on Intel, and installing into the wrong one produces
  no error — just a second, parallel Homebrew the shell never picks up.

  `uname -m` is the obvious signal and it lies: under Rosetta it reports
  `x86_64` on an Apple silicon Mac, because that is what a translated process
  is entitled to believe, and a Terminal with *Open using Rosetta* ticked is
  enough to trigger it. `sysctl -n sysctl.proc_translated` is asked instead —
  the kernel sets it to `1` when this process is translated, and it is absent
  on a real Intel Mac, so a missing value and a `0` both mean native. A run
  from a Rosetta shell says so and targets the native prefix anyway.

- **Formulae and casks looked up separately, never with a bare `brew list`.**
  The same name can be both. `docker` is a formula — the CLI client on its own,
  with no engine behind it — and `docker-desktop` is the cask with the engine
  and the app. A check that does not say which kind it means reports one as
  installed when the other is, and the symptom is a working `docker` command
  that cannot reach a daemon.

- **`--no-gui`, as a flag rather than a probe.** Groups marked
  `GROUP_<name>_GUI=yes` are skipped for a headless build agent. This is
  deliberately not auto-detected the way the Linux script detects a desktop:
  every Mac has a window server, and the signals that do differ — a console
  user, `$SSH_CONNECTION` — describe the session rather than the machine, which
  is the exact mistake the Linux check exists to avoid. Groups are kept
  homogeneous so the gate cannot take the linters down with Docker Desktop.

- **A refusal to run as root.** The inverse of the Linux script, which calls
  `sudo` for the steps that need it. Homebrew refuses to operate as root, and a
  run that got far enough would leave root-owned files in the prefix and in
  `$HOME` that later normal runs cannot write.

- **Upgrades that report what actually moved.** `brew upgrade` exits 0 whether
  it moved forty packages or none, so `brew outdated` is asked first and the
  count is both the decision and the detail printed. Nothing outdated means
  `current`, and the upgrade is not run at all.

- **No `--greedy` on cask upgrades, on purpose.** Casks that declare
  `auto_updates` — VS Code, Docker Desktop, Chrome — keep themselves current,
  and `--greedy` makes Homebrew download and reinstall them on top of an app
  that has already updated itself. That is two installers fighting over one
  `.app`, and the visible symptom is a large download on every run for
  something that was never out of date. They are named in the output instead.
  An app already in `/Applications` that Homebrew did not put there is likewise
  reported as `present` and left alone.

- **The managed zsh fragment, compared before it is replaced.** oh-my-zsh,
  powerlevel10k and the plugin list, written to `~/.zshrc.bootstrap` and
  sourced from a `.zshrc` this script never rewrites. The fragment is rendered
  to a temp file beside the target and compared, so a run that changes nothing
  reports `current` rather than claiming an install.

  `brew shellenv` goes first and unconditionally: nothing below it can find a
  Homebrew-installed binary until the prefix is on PATH, and on a first run the
  calling shell has not read a profile since Homebrew appeared.

- **Xcode Command Line Tools checked, never installed by force.**
  `xcode-select --install` opens a modal dialog and waits for a human, which
  would hang an unattended run with no output explaining why. Homebrew's own
  installer brings them in, so the check only has to be fatal when Homebrew is
  already present.

- **The Meslo Nerd Font**, which powerlevel10k needs and which the Windows
  manifest has installed since its first release. Without it the prompt is not
  merely plain — it is boxes, because p10k draws from the private-use area.

- **Ghostty as the terminal.** Windows gets Windows Terminal and a merged
  settings file; macOS was being left with Terminal.app. Ghostty over iTerm2
  because its config is a plain text file this script could manage the same way
  it manages the zsh fragment, where iTerm2 keeps its settings in a plist.

  Worth knowing before you SSH anywhere: ghostty sets `TERM=xterm-ghostty`, and
  a Debian box that has never heard of that terminfo entry will complain until
  you use ghostty's SSH integration or force `TERM=xterm-256color`.

- **Claude Code**, as the `claude-code` cask in the `dev` group — not the
  vendor script the Linux side uses. Homebrew carries it, so it is installed,
  version-checked and reported by the phase that already does that for every
  other package, rather than by a phase of its own that could only ever say
  `present`.

  The "two installers fighting" objection does not apply here the way it first
  appears. Claude Code still updates itself, and `brew upgrade` is not greedy —
  this script never passes `--greedy`, which is the flag that would let brew
  reach past a self-updating package and stamp on it. So brew installs it once
  and then defers, which is exactly what the hand-rolled phase was doing.

- **tflint and terraform-docs**, the Terraform counterpart to the `ansible-lint`
  and `yamllint` pair.

### Notes

- **Three names in this manifest were wrong, and all three were found by
  machine rather than by a failed install.** `verify-manifests.yml` checks every
  formula and cask against the Homebrew index, and its first run caught:

  - `google-cloud-sdk` → **`gcloud-cli`**. The cask was renamed and the old
    token resolves to nothing.
  - `mpv` → **`stolendata-mpv`**. Also renamed. Homebrew records this in the
    cask's `old_tokens`, which is how the new name was recovered rather than
    merely the absence noticed.
  - `tflint` is **not in homebrew-core at all** and needs the
    `terraform-linters/tap` now declared in `TAPS`. Without it the infra group
    failed with "No available formula".

  Each was a `brew install` that could only ever fail. The check reads the
  whole index once instead of asking per name, which is what lets it tell a
  rename from a disappearance — and what stops it calling `python3` and
  `sqlite3` bugs, since both are aliases with no page of their own.

- **GNU make installs as `gmake`.** `/usr/bin/make` is BSD make and Homebrew
  will not shadow a system binary, so the formula lands under a different name
  — the macOS counterpart to Debian's `fdfind` and `batcat`. The managed zsh
  fragment aliases `make` to it, guarded on `command -v`.
- **`bat` and `fd` keep their real names**, unlike on Debian, so the fragment
  is simpler here. Every alias is still guarded, because the same fragment has
  to work on a machine where one of those installs failed.
- **Temurin rather than the `openjdk` formula.** `openjdk` is keg-only on
  macOS: it installs where `/usr/libexec/java_home` cannot see it, and
  Homebrew's own caveat tells you to finish the job with a `sudo` symlink. The
  cask puts a real JDK bundle where every Java launcher already looks.
- **Ansible is not installed by Homebrew.** It comes from a per-project
  virtualenv instead, so its version is a decision the playbook repository
  makes rather than one brew makes for every project on the machine at once.
  The Linux manifest does install it from the distribution, where it is the
  control node for a fleet — a different job. `ansible-lint` is still here and
  does pull `ansible-core` in behind it; that copy sits in the brew prefix and
  does not shadow a virtualenv, and the manifest says how to drop it too.
- **No creative group**, and no Telegram, qBittorrent or Unity Hub. The Linux
  manifest carries a creative group for Blender, GIMP, Inkscape and OBS, plus
  those three elsewhere; this one carries none of them.
- **Homebrew's zsh is not in the manifest.** macOS has shipped zsh as the
  default login shell since Catalina, and installing a second one that a login
  shell will not use without `chsh` is worse than useless. The system zsh is
  reported and used as-is.
