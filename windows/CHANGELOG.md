# Changelog

Versions of `windows/bootstrap.ps1` and the manifest it reads.

The version lives in one place, `$script:BootstrapVersion` in `bootstrap.ps1`,
and its notes live here. The release workflow reads both, and refuses to
publish a release in which this version has no section below — so an entry
here is not optional.

All three platforms ship in one GitHub release, tagged `vX`. That tag names the
bundle, not a version: the platforms version independently, because a fix on
one is not a reason to renumber the other two, and the release states which
version of each is inside.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning is [SemVer](https://semver.org/spec/v2.0.0.html), read as:

- **major** — a flag or manifest key changed shape, so an existing invocation or
  a hand-edited `packages.psd1` could stop working.
- **minor** — packages added or removed, new flags, new behaviour.
- **patch** — fixes that change nothing about how you call it.

## [2.10.0]

### Added

- **Terraform 1.5.7**, from `mise/tools.conf` on all three platforms: the last
  release under the MPL, before 1.6 moved to the Business Source License. A
  project's `mise.toml` can pin another one.

### Changed

- **.NET SDK 11** (`Microsoft.DotNet.SDK.11`) replaces 10. Both are supported
  until 2028-11-14. The installed SDK 10 stays but is no longer upgraded:
  `winget uninstall Microsoft.DotNet.SDK.10` once no `global.json` pins it.
- **Python comes from the Python install manager**:
  `Python.PythonInstallManager` replaces `Python.Python.3.15` and
  `Python.Launcher`, and a new phase installs the version in the manifest's
  new `Python` key and keeps it on the latest patch. Upstream deprecated the
  classic installer, and Python 3.16 will not have one. A 3.15 from the classic
  installer is reported and left alone. To switch: `winget uninstall
  Python.Launcher`, whose `py` otherwise wins, then `winget uninstall
  Python.Python.3.15` and run again. Packages installed into the old Python with
  pip go with it, and virtual environments made from it have to be recreated.

### Removed

- **Clip Studio Paint** from the `creative` group. The copy already installed
  stays: `winget uninstall Celsys.ClipStudioPaint`.
- **Antigravity CLI, ILSpy and Ollama** from the `dev` group and **Portmaster**
  from `apps`. Nothing installed is removed: `winget uninstall` each of
  `Google.AntigravityCLI`, `icsharpcode.ILSpy`, `Ollama.Ollama` and
  `Safing.Portmaster`.
- **lazygit and lazydocker** from the `cli` group, with their configs, the steps
  and doctor checks for them, and the `lg` and `lzd` functions. To clean up:
  `winget uninstall` `JesseDuffield.lazygit` and `JesseDuffield.Lazydocker`, then
  delete `lazygit` and `lazydocker` under `%LOCALAPPDATA%` and `%APPDATA%`.
- **CompletionPredictor**, without a release since May 2023. Predictions come from
  history. `Uninstall-PSResource CompletionPredictor` removes the module.
- **tflint, terraform-docs and yamllint**, unused. Nothing installed is removed.
  To clean up: `mise unuse -g tflint`, `winget uninstall
  Terraform-docs.Terraform-docs` and `uv tool uninstall yamllint`.

### Fixed

- **A machine set up with Java 21 now moves to 25.** The mise step looked only at
  whether a tool was there, so the change in 2.9.0 never reached it and it was
  reported `current`. A version you chose yourself is left alone and reported.

## [2.9.1]

### Fixed

- **A release zip unpacked inside another git repository now offers
  updates.** The update check asked git first and read `RELEASE` only when git
  said no, so a zip unpacked anywhere under a git work tree (a dotfiles repo
  in the profile, a projects folder) took that repository's origin and tags for
  its own and stayed silent. `RELEASE` is now read first; a checkout never has
  one.

## [2.9.0]

### Added

- **OneCommander (`MilosParipovic.OneCommander`) in the `apps` group**, a
  two-pane file manager. It is Windows-only; macOS gets Nimble Commander in its
  place, and Linux Double Commander.
- **A `WSL - Ubuntu` phase**: when no Ubuntu distro exists, it runs `wsl
  --install -d Ubuntu-26.04 --no-launch`; the first `wsl -d Ubuntu-26.04`
  creates your user. An Ubuntu already there, of any release, is reported
  `current` and left alone. It follows `Microsoft.WSL` in the pick.

### Changed

- **mise reads `.java-version` and `.sdkmanrc`**: `java` joins
  `idiomatic_version_file_enable_tools` in `mise/settings.conf`, so a Java
  project that pins its JDK the SDKMAN way gets that JDK on `cd`. The settings
  phase leaves a value you already have alone (it reports `present`), so on a
  machine bootstrapped before: `mise settings add
  idiomatic_version_file_enable_tools java`.
- **starship shows how long AWS credentials have left.** `[aws]` adds
  `[$duration]`, the time left on SSO or assumed-role credentials, so an
  expiring session shows before EKS starts answering 401; long-lived keys show
  nothing.
- **Java 25 from mise** (`java@temurin-25` in `mise/tools.conf`), the current
  LTS, on all three platforms. Only a new machine gets it unasked: the mise
  phase leaves a runtime that is already set alone. To move: `mise use -g
  java@temurin-25`; the next run points `JAVA_HOME` at the new JDK. 21 stays
  installed until `mise uninstall java@temurin-21`.

### Removed

- **`Canonical.Ubuntu`** from the `dev` group: it installed an Ubuntu 22.04
  image from January 2022, and the versioned winget ids stop at 24.04. The new
  WSL phase replaces it. The distro you have is not touched.
- **`Insecure.Nmap`** from the `network` group: winget is stuck at 7.80 (2019)
  with its old Npcap, since later Nmap installers cannot run silently. Use nmap
  from WSL. The installed copy stays: `winget uninstall Insecure.Nmap`.
- **The `network` group**, with what was left in it: trippy and ffuf. The
  trippy config, the step that deployed it, its doctor check and the `trip`
  function in `profile.ps1` (gsudo) go with it.
  `-Groups network` is now an unknown group.
- **mitmproxy** from `dev`, **OrcaSlicer** from `creative`, and **HWiNFO**,
  **CrystalDiskInfo** and **Bulk Crap Uninstaller** from `apps`.
  Nothing installed is removed: `winget uninstall` each of `FujiApple.Trippy`,
  `ffuf.ffuf`, `mitmproxy.mitmproxy`, `SoftFever.OrcaSlicer`, `REALiX.HWiNFO`,
  `CrystalDewWorld.CrystalDiskInfo`, `Klocman.BulkCrapUninstaller`; and
  `%APPDATA%\trippy`.

## [2.8.0]

### Added

- **Suspended and background jobs in the prompt**: `$jobs` joins the
  starship format, before the exit code. A Ctrl+Z'd editor or a `&` job shows
  `✦`, or `✦2` for two or more; before, nothing showed one was still there.

### Changed

- The `python` prompt format drops `${pyenv_prefix}`, empty since mise
  replaced pyenv.
- The comment beside `Devolutions.UniGetUI` in `packages.psd1` no longer
  calls it Windows-only: macOS and Linux now install it from its GitHub
  release.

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
- **tflint comes from mise** (`mise/tools.conf`), not winget
  (`TerraformLinters.tflint`), so all three platforms get it the same way. The
  winget package is not removed: `winget uninstall TerraformLinters.tflint`.
- **lazygit shows diffs through delta**, the same rendering as `git diff`:
  `git.diffRenderers` in `lazygit/config.yml`. `|` cycles to delta side by side
  and back to git's raw diff.

## [2.6.0]

### Changed

- **Readest (`chrox.Readest`) replaces Koodo Reader in the `apps` group.** Readest
  syncs progress, highlights and notes across Windows, Android and e-ink
  (Boox), and speaks KOReader's KOSync. The bootstrap never uninstalls, so
  Koodo Reader stays on a machine that has it; `winget uninstall AppByTroye.KoodoReader` cleans it up.
- **Python 3.15 (`Python.Python.3.15`) replaces 3.14 in the `dev` group.**
  The bootstrap never uninstalls, so 3.14 stays beside it on a machine that
  has it; `winget uninstall Python.Python.3.14` cleans it up.

## [2.5.0]

### Added

- **Koodo Reader** in the `apps` group (`AppByTroye.KoodoReader`). An ebook reader for EPUB,
  MOBI, AZW3, PDF and comics, with highlights, notes and sync.

## [2.4.0]

### Changed

- **Okular (`KDE.Okular`) replaces SumatraPDF in the `apps` group.** Okular
  reads more than PDF - EPub, comics, Markdown, images - and annotates.
  The bootstrap never uninstalls, so SumatraPDF stays on a machine that
  has it; `winget uninstall SumatraPDF.SumatraPDF` cleans it up.

## [2.3.0]

### Removed

- **ripgrep.** The `grep` function no longer calls rg. Windows has no grep of
  its own, so it now runs the GNU grep Git for Windows ships in `usr\bin`,
  with `--color=auto`, and is defined only when no `grep.exe` is on PATH
  already. The `ripgrep/` config went with it, along with its deploy step,
  the `RIPGREP_CONFIG_PATH` setting and doctor check, and their tests.
  ripgrep and `%APPDATA%\ripgrep` are left alone - the bootstrap never
  uninstalls - and `winget uninstall BurntSushi.ripgrep.MSVC` then deleting
  `%APPDATA%\ripgrep` cleans up a machine.
- **sd.** Use `sed`: a new `sed` function runs the GNU sed from Git for
  Windows' `usr\bin`, the same way `grep` does, when no `sed.exe` is on
  PATH. `winget uninstall chmln.sd` cleans up a machine.
- **memo.** mpv has kept its own watch history since 0.40, so the
  recently-played menu on `h` now comes from `save-watch-history=yes` in
  `mpv.conf` and mpv's `select/select-watch-history`. The installed script
  keeps running until it is removed: delete `memo.lua` and `.memo-version`
  from `%APPDATA%\mpv\scripts` and `%APPDATA%\mpv` respectively. Its old
  history does not carry over.

### Added

- **Always on top for mpv.** A pin button on the uosc control bar, from a new
  managed `script-opts/uosc.conf`, toggles mpv's `ontop` property so the window
  stays above the others. `Shift+T` - mpv's own default key for it - now also
  has a menu entry, "Always on top". The `ontop-playback` script from mpv's
  own `TOOLS/lua` comes with it: while paused, a pinned window stops covering
  the others, and it is pinned again when playback resumes.

## [2.2.0]

### Removed

- **lnav, glow, tealdeer and yazi.** Unused. Their configs went with them -
  `lnav/`, `glow/`, `tealdeer/` and `yazi/` - along with the steps that
  deployed and activated them, their doctor checks (the tldr page cache among
  them), the `y` yazi wrapper and their tests. `cheat` now shows a tool's
  `--help` instead of its tldr page. btop was never installed here. Everything
  already installed is left alone - the bootstrap never uninstalls - and so are
  the configs it deployed earlier. `winget uninstall charmbracelet.glow
  tstack.lnav sxyazi.yazi dbrgn.tealdeer` cleans up a machine.

## [2.1.0]

### Added

- **Neovim with LazyVim.** `Neovim.Neovim` and `tree-sitter.tree-sitter-cli`
  join the cli group, and a Neovim config step deploys LazyVim's starter with
  Catppuccin Mocha to `%LOCALAPPDATA%\nvim`: `init.lua`, `lua\config\lazy.lua`
  and `lua\plugins\colorscheme.lua` are the repo's, the rest is yours. An
  `init.vim` of yours is left alone. The first launch of `nvim` installs
  LazyVim and its plugins. Parsers also need MSVC, which nothing installs - the
  step reports `C compiler` missing when no Visual Studio C++ tools are found.
  The profile maps `vim` and `vi` to `nvim` and sets `EDITOR` and `VISUAL`.

### Changed

- **prek in place of pre-commit.** prek is a Rust rewrite that reads the same
  `.pre-commit-config.yaml` and runs the same hooks, from one binary and faster.
  It comes from winget (`j178.Prek`), not as a `uv tool` as pre-commit did. A
  repo whose hooks came from `pre-commit install` keeps calling pre-commit until
  `prek install` rewrites them - pre-commit itself is not uninstalled.

- **`tree` is eza.** A `tree` function in the profile runs `eza --tree` with
  the same icons and directories-first order as `ls`, in place of `tree.com`.

### Removed

- **xh.** curl does the job in practice. The `http` and `https` profile
  functions, the `xh config` step, its doctor check and `xh/config.json` went
  with it.

- **difftastic, procs and gping.** Unused: delta already renders every diff,
  trippy graphs latency, and the process view is left to Task Manager - btop
  has no winget package. The `procs config` step and doctor check went with
  them, and so did the difftastic git settings and the `Git.DifftasticEnabled`
  key; a hand-edited `packages.psd1` that still sets it loads fine, the key is
  just ignored.
  Everything already installed is left alone - the bootstrap never
  uninstalls - and so are configs it deployed earlier and the git aliases
  `dft`, `ddiff`, `dshow` and `dlog`, which now point at a missing `difft`.
  `winget uninstall Wilfred.difftastic dalance.procs orf.gping ducaale.xh`
  cleans up a machine.

## [2.0.1]

### Fixed

- **`cat` prints the file and nothing else.** The `cat` function ran `bat --paging=never`,
  which keeps bat's default style: a line-number gutter and a grid. Selecting
  the output in the terminal copied the numbers and `│` along with the text.
  It now passes `--style=plain` too, so syntax highlighting stays and the
  decorations go. `bat` itself is unchanged.

## [2.0.0]

### Removed

- **VS Code extensions.** `VsCodeExtensions` is gone from `packages.psd1`,
  along with Phase 7 that installed them and the `-SkipVsCode` switch, which
  an invocation can no longer pass. Extensions already installed are left
  alone; VS Code itself still comes from the manifest. A hand-edited
  `packages.psd1` that still has a `VsCodeExtensions` key loads fine - the key
  is just ignored.

## [1.56.0]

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
  numbers link to `vscode://file/{path}:{line}`, so Cmd/Ctrl-click opens VS Code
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
- **Piping into `cat`, `grep`, `http` and `https` works.** These profile
  functions passed only `@args` to bat, rg and xh; PowerShell hands a
  function's pipeline input to `$input`, not to the native command's stdin.
  `kubectl get pods | grep nginx` searched the current directory instead, and
  `... | cat` waited on the keyboard. Piped input is now forwarded, so
  `'{...}' | http POST url` sends it as the body.

## [1.55.0]

### Added

- **Anki**, spaced-repetition flashcards, as `Anki.Anki` in the `apps` group.
  Linux gets it from Flathub and macOS from the `anki` cask.

## [1.54.0]

### Added

- **Ollama**, `Ollama.Ollama` in the `dev` group: a local LLM runtime, and an
  offline backend for k8sgpt (`k8sgpt auth add --backend ollama`). The
  installer is per user and starts a tray app at sign-in.
- **procs config**, `procs/config.toml` at the repo root: the busiest process
  first, a state and resident-memory column, elapsed time, and colours that
  land on Catppuccin Mocha through the terminal's palette (procs takes ANSI
  names only). Every column exists on all three platforms, since procs
  rejects a column its OS lacks rather than skipping it - `Tty` is gone for
  that reason; `procs -i <kind>` adds one for a run. Deployed to
  `~\.config\procs\config.toml`, which procs reads on Windows too. procs
  stops at the first config it finds, so a `~\.procs.toml` or
  `%APPDATA%\dalance\procs\config\config.toml` of yours is left alone and
  reported instead. `-Doctor` checks it.
- **trippy config**, `trippy/trippy.toml` at the repo root: the AS name of
  every hop, host and IP side by side, the last frame left on screen after
  quitting, and a Catppuccin Mocha theme. AS lookups need trippy's own
  resolver, so hop names come from Cloudflare's public DNS - a name only a VPN
  resolver knows shows as its IP; `trip -c NUL` skips the file for one run.
  Deployed to `%APPDATA%\trippy\trippy.toml`. The `trip` function elevates
  through gsudo as the same account, so the elevated trace reads the same
  file. A `trippy.toml` or `.trippy.toml` of yours in `~` or `%APPDATA%` is
  read first, so it is left alone and reported. `-Doctor` checks it.
- **`ports [filter]`** in `profile.ps1`: every listening TCP port as PID, port,
  address and command - the columns the zsh side prints. The filter is a port
  number or part of a process name. With fzf it is a picker: Tab marks
  several, Enter prints `Stop-Process -Id ...` and runs it, the way `fkill`
  does on zsh. Without fzf it returns the table. `-Doctor` checks that it is
  defined.
- **xh config**, `xh/config.json` at the repo root: every request follows
  redirects and exits non-zero on a 4xx or 5xx. `--no-follow` or
  `--no-check-status` undoes one for a run. There is no `--timeout`: xh's
  bounds the whole wait for a response, not only the connection, so a slow
  endpoint would fail. Colours stay `auto`, the terminal's palette. JSON has
  no comments, so the file carries a `"//"` key, which xh ignores. Deployed to
  `%APPDATA%\xh\config.json`, or `%XH_CONFIG_DIR%` when set. `-Doctor` checks
  it. (jnv's matching theme is Linux and macOS only: jnv has no winget
  package.)
- **Git defaults**, set only while unset like the others:
  `branch.sort=-committerdate` (the branch you touched last first),
  `diff.colorMoved=default` with `diff.colorMovedWS=allow-indentation-change`
  (moved code painted apart from real changes, through delta too),
  `commit.verbose=true` (the diff under the message in the editor),
  `help.autocorrect=prompt` (`git stauts` offers `status`) and
  `init.defaultBranch=main`.

## [1.53.0]

### Added

- **ripgrep config**, `ripgrep/config` at the repo root: `--smart-case`,
  `--hidden` with `.git/` left out (the same reach as the fzf file widgets),
  and long lines cut at 200 columns with a preview. Deployed to
  `%APPDATA%\ripgrep\config`. rg reads it only through `RIPGREP_CONFIG_PATH`,
  which `profile.ps1` sets for the session when the file exists. It is not a
  user variable, because an editor's bundled rg would read that too. The
  `grep` function calls `rg`, so `grep` at the prompt picks up the same flags.
  `rg --no-config` or `--case-sensitive` overrides it for one search.
  `-Doctor` checks the file and the variable.
- **yazi config**, `yazi/yazi.toml` at the repo root: dotfiles shown,
  natural sort (`file2` before `file10`) and each file's size beside its name.
  It sets only the keys that differ from yazi's preset. yazi never writes to
  the file, so the whole file is the repo's, like lazygit's `config.yml`, and
  the first replacement of yours is kept as `yazi.toml.bak`. `theme.toml`
  stays yours. `-Doctor` checks it.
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
  - `-Doctor` checks both files.
- **kubecolor theme**, `kubecolor/color.yaml`: Catppuccin Mocha, so
  `kubectl` output matches the k9s skin. It sets only the base colours and a
  few data types, and kubecolor derives the rest. Deployed to
  `%USERPROFILE%\.kube\color.yaml`, or wherever `KUBECOLOR_CONFIG` points. The first
  replacement of yours is kept as `color.yaml.bak`. `-Doctor` checks it.
- **yt-dlp config**, `yt-dlp/config`, deployed to `%APPDATA%\yt-dlp\config`.
  - Downloads go to `%USERPROFILE%\Downloads` wherever you run yt-dlp from (`-P .` for
    the current directory).
  - Metadata and chapters, the thumbnail as cover art, and English or
    Ukrainian subtitles are embedded in the file rather than left beside it.
  - Merges go into `.mkv`, because yt-dlp cannot embed a thumbnail in `.webm`,
    YouTube's default merge, and would end the download in a post-processing
    error.
  - The file name stays yt-dlp's default. `--ignore-config` skips the config
    for one download, and `-Doctor` checks it.
- **glow wraps at 100 columns** rather than 80, set only while `width` is
  still at the value glow writes into a new `glow.yml`. The pager setting that
  Linux and macOS get is left off here: glow pages through `less`, which is not
  on PATH on Windows.

### Fixed

- **The lnav theme never took.** The winget lnav is an MSYS2 build, and
  `lnav -h` names its config directory as it sees it,
  `/cygdrive/c/Users/<you>/AppData/Roaming/lnav`. `Join-Path` hung that off the
  root of the current drive. The theme landed in `C:\cygdrive\c\...`, and
  lnav refused `/ui/theme catppuccin-mocha` ("lnav did not take
  catppuccin-mocha"). The path is converted to `C:\Users\...` now. A
  `C:\cygdrive` folder left by an earlier run is not used, and can be deleted.
- **Windows PowerShell 5.1 threw on a native command's stderr.** With
  `$ErrorActionPreference = 'Stop'`, every stderr line of a redirected native
  command became a terminating error under 5.1. That covers git in the update
  check, `uv tool`, `mise use`, `lnav -h`, `code --install-extension` and
  others. Each redirected call goes through `Invoke-Native` now, which runs it
  under `Continue`. Callers already read the exit code.
- **`-Doctor` created configs for glow, lnav and k9s.** Each of the three
  writes a default config the first time it runs, `--help` included. The
  doctor asks a tool only once its config directory exists:
  `%LOCALAPPDATA%\glow\Config`, `%APPDATA%\lnav` or `%LOCALAPPDATA%\k9s`, or
  `GLOW_CONFIG_HOME`, `K9S_CONFIG_DIR` and `XDG_CONFIG_HOME` when they are set.
  Before that, it reports "not deployed - <tool> has no config directory yet",
  as macOS does.

## [1.52.0]

### Added

- **Catppuccin Mocha for lazydocker**, from `lazydocker/config.yml` at the repo
  root - the colours lazygit already uses. As with lazygit, the theme lives in
  the one config file, so the whole file is the repo's and the first
  replacement of yours is kept as `config.yml.bak`. lazydocker has no
  `--print-config-dir`; the path follows its own lookup (`$env:CONFIG_DIR`,
  then `%APPDATA%\jesseduffield\lazydocker` if it exists, then
  `%APPDATA%\lazydocker`). `-Doctor` checks it.

### Fixed

- **The daily task read as attended**, so it could sit on a prompt at 04:20
  until the two-hour limit killed it: the update offer, the first-pick menu, or
  a package new to the manifest. Its `Tee-Object` is a PowerShell pipeline, not
  a redirect, and an Interactive-logon task has a console of its own. The task
  is now unattended because it says `-Scheduled`, and it runs with
  `-NonInteractive`, so a stray prompt fails instead of waiting. Failure
  notifications and the run record's `*` mark work for it for the same reason.
- **A task registered before `-Scheduled`** is recognised by its command line,
  so its first run after an update no longer installs packages nobody
  confirmed. `-Doctor` notes such a task.
- **An un-elevated uninstall that failed aborted `-Select`**: winget's HRESULT
  exit codes overflowed an `[int]` cast.
- **`-Doctor`'s probe under Windows PowerShell and pwsh before 7.3** goes
  through `-EncodedCommand`; its embedded quotes were stripped on the way to
  the child.
- **The mise phase kept `%VAR%` entries in the user PATH**: it read the value
  expanded and wrote it back as a plain string.
- **Windows PowerShell's module step no longer waits on an invisible NuGet
  prompt**: the provider is installed first, and the child runs
  `-NonInteractive`.
- **The profile no longer errors on PSReadLine 2.0**, the one Windows
  PowerShell ships: the prediction view, its colour and F2 need 2.2.
- **The rerun after an update** returns its own exit code and is recorded once.

## [1.51.0]

### Added

- **Catppuccin Mocha for eza, glow and lnav**, from the folders of the same
  names at the repo root, as on Linux and macOS. eza's `theme.yml` is the
  repo's (a file of yours already there is kept as `.bak`); glow and lnav get
  the theme file, and their style key is set only while it is unset. There is
  no vim or zsh here, so their themes are not deployed.

## [1.50.0]

### Added

- **`-Scheduled`**, passed by the daily task, so an unattended run can be told
  from the task. Until now every run without a terminal was treated as the
  task and left out any package new to the manifest since the last pick - which
  is right for the task, and wrong for Ansible or a CI job, whose whole purpose
  is to make the machine match the manifest.

### Changed

- **A run with no terminal and no `-Scheduled` installs the packages nobody has
  decided on**, without asking and without saving anything (the next manual
  run still asks). A package unticked in the menu stays out for every kind of
  run - that is a decision, not a gap. The daily task behaves as before.
- The scheduled task's command now carries `-Scheduled`, so the next elevated
  run reports the task as `upgraded`. Until it does, the old task runs without
  the switch and reads as automation.

## [1.49.0]

### Added

- **Claude Code**, the terminal agent itself, as `Anthropic.ClaudeCode` on
  winget - a portable package landing `claude.exe`. Only the desktop chat app
  (`Anthropic.Claude`, in apps) and the VS Code extension were installed on
  this platform before.
- **Antigravity CLI**, Google's agentic terminal tool, in the dev group as
  `Google.AntigravityCLI` on winget - the same shape as Claude Code above.
- **ffuf**, the fast web fuzzer, in the network group next to nmap, as
  `ffuf.ffuf` on winget.
- **`yamllint`** as a `uv tool` in `infra`, which Linux and macOS already had.
  `ansible-lint` stays off: it stands on ansible-core, which does not run on
  Windows natively.

### Changed

- **The first manual run opens the `-Select` menu.** With no saved pick, an
  interactive run no longer installs the whole manifest: it opens the menu
  first, as if `-Select` had been passed. Esc, or declining the removal prompt,
  saves nothing and stops the run before anything is installed - carrying on
  would install everything, which is what the menu was opened to avoid.
  The scheduled task and `-WhatIf` skip it, as nobody is there to answer.
  A machine that already has a pick is unaffected.

## [1.48.0]

### Added

- **ILSpy is back** in the dev group, dropped in 1.47.0: decompiles any .NET
  assembly to C# - a NuGet package with no source, a Unity plugin, a build's
  Assembly-CSharp.dll. From winget, `icsharpcode.ILSpy`. On a machine with a
  saved -Select pick it is new to the manifest, so the next manual run asks
  whether to install it; the scheduled run leaves it out until then.

## [1.47.0]

### Added

- **A release archive is a whole install now.** It used to hold the platform
  directory alone, without the configs the script deploys from the repo root -
  starship.toml, the tool themes, mise/, tools/cli-parity.conf - so an install
  from it could not finish its shell and theme phases. Each archive now
  unpacks to one bootstrap/ directory laid out as the repo: the platform's own
  directory and every top-level entry but the other two platforms. It also
  carries a RELEASE file naming the tag and the repo.
- **An archive install updates itself** like a checkout: when a newer release
  is out, a run you are sitting at offers it, downloads that release's zip,
  checks it against the published .sha256, unpacks it into a temp directory
  and copies it over the install - the same directory, so the daily task still
  finds the script. A download that fails or does not match leaves the install
  as it was. An archive from before this release has no RELEASE file; unpack
  this one once by hand and it updates from then on.
- **Update from a run**: when preflight finds a newer release, a run you are
  sitting at asks `Update to vX and rerun? [y/N]`. Yes fetches, moves the
  checkout to the tag - a branch fast-forwards, a detached checkout of a tag
  moves to the new one - and reruns the new script with the same arguments and
  `-SkipUpdateCheck`. Local changes, or a branch with commits the release
  lacks, and it refuses and says why rather than guessing. The daily task,
  `-WhatIf` and `-Doctor` only print the line, as before.
- **`-Select`: choose which packages this machine has.** A menu of every
  winget package and uv tool in the manifest, drawn by the script itself: a
  section per group with its packages beneath, each with a `[x]` or `[ ]` box,
  the installed version and the current pick pre-ticked. Space on a package
  ticks it; on a section it ticks all of it - or clears it, when all of it was
  ticked - and the section shows `[x]`, `[-]` or `[ ]` for all, some or none.
  Not fzf: fzf marks only ticked lines, with no empty box for the rest, and a
  whole-section toggle from inside it takes a shell command per keypress. It
  needs no fzf, so it works on a first run too. Ticked is installed; unticked
  and installed is uninstalled, after one confirmation listing all of it.
  Declining abandons the whole pick rather than saving it without the
  removals, which would leave those packages installed but unwanted, and
  never offered for removal again.
- **The pick is saved** to `%LOCALAPPDATA%\windows-bootstrap\selection.json`,
  beside `last-run`, and every later run follows it, the daily task included.
  It keeps two lists: `Selected`, what was ticked, and `Known`, everything the
  menu offered - so an unticked package can be told from one the manifest
  gained since. With no file every package is wanted, exactly as before.
- **`Required` in `packages.psd1`**: ids that are always installed and show
  locked in the menu - pwsh, git, uv and mise, which other phases stand on.
  Optional, so an older manifest still loads; an id no group lists fails the
  run up front.
- **New packages are asked about, not assumed.** A manual run asks once per
  package the manifest gained since the last pick and remembers the answer
  either way. An unattended run installs none of them and reports each as
  `deselected`, so nothing arrives on the machine that nobody chose. A
  section with nothing ticked counts as switched off: its newcomers are left
  out without asking.
- **User-scope packages uninstall from an elevated run.** winget refuses
  (`0x8A15007D`) to remove a package installed per user - most portable CLIs -
  from an administrator process. That one call is rerun un-elevated as the
  same user, through a throwaway scheduled task with `RunLevel Limited` that is
  removed when it finishes.
- **What the menu offers to remove follows the machine**: anything unticked
  and still installed that a menu has offered before. A removal that failed
  is offered again on the next `-Select` instead of being stranded as
  unticked-but-installed.
- **Result actions `removed`, `would-remove` and `deselected`**, and the run
  history now records a removal as `-id`.

### Removed

- **ILSpy**, added in 1.46.0: dropped before anyone depended on it. Taking it
  out of the manifest stops installs and upgrades; a copy already installed
  stays until `winget uninstall icsharpcode.ILSpy`.
- **Sysinternals Suite**, added in 1.46.0: winget's manifest pins the hash of
  `SysinternalsSuite.zip`, which Microsoft replaces in place at the same URL
  without a new version, so the install fails the hash check - and an
  elevated winget rightly refuses to skip it - every time the zip moves until
  the manifest catches up.

## [1.46.0]

### Added

- **Sysinternals Suite** in the apps group - Process Explorer for what holds a
  file or DLL open, Autoruns for everything that starts with the system,
  Procmon for every file and registry access a process makes. winget versions
  it by date (`2026-07-09`) rather than semver; it upgrades like any other
  package, since winget compares its own version strings.
- **UniGetUI**, beside it - one window for what is outdated across winget,
  pip, npm and dotnet tools. It can update packages on its own schedule too;
  leave that off if the daily bootstrap task is meant to be the only updater.
- **HWiNFO** - hardware and sensor inspection: temperatures, clocks, voltages
  and WHEA memory errors, with a sensor log for a run under load.
- **CrystalDiskInfo** - SMART health for SSDs and HDDs, wear and reallocated
  sectors behind a Good / Caution / Bad verdict.
- **Bulk Crap Uninstaller** - everything installed, including orphans with no
  uninstaller and what a removal left behind, and removes them in bulk.
- **Portmaster** - which app connects where: domains, countries and
  connection counts per process, with a per-app block list. It installs a
  network filter driver and answers DNS itself, so if WSL, Rancher Desktop or
  a VPN loses name resolution after install, that is the first place to look.
- **ILSpy** in the dev group, beside the .NET SDK - decompiles any .NET
  assembly back to C#: a NuGet package with no source, a Unity plugin, a
  build's `Assembly-CSharp.dll`, without opening a solution in Rider first.
- **mitmproxy** in the dev group - an HTTP(S) proxy that shows every request
  and response an app makes: Bruno sends requests, mitmproxy watches what your
  app, game or CLI sends. `mitmproxy` (TUI), `mitmweb` (browser UI) and
  `mitmdump`. HTTPS needs its CA certificate trusted, which stays a manual
  step - visit mitm.it through the proxy - since a bootstrap that silently
  trusts an interception CA is the wrong default. `mitmproxy.mitmproxy`.

### Not added

- **popeye and k8sgpt**, which Linux 1.39.0 and macOS 1.42.0 gained: neither
  publishes a winget package. `packages.psd1` says so beside the cloud group.

## [1.45.0]

### Added

- **Catppuccin Mocha for yazi**, the last tool in the set still on its own
  colours. The flavor is a directory rather than a file - `flavor.toml` and
  the `tmtheme.xml` the preview pane highlights code with - and it is
  deployed whole to `%APPDATA%\yazi\config\flavors\` - yazi's own location on Windows, not the XDG path the zsh platforms use. What catppuccin publishes for yazi instead is a
  `theme.toml` naming a `.tmTheme` by absolute path, which one copy shared by
  three platforms cannot carry; the flavor package from `yazi-rs/flavors`
  (MIT) is self-contained, so it is the one vendored here.
- **`theme.toml` keeps the same rule as k9s and btop**: the file is yours, and
  `dark` is set only when it is unset - a flavor you chose is a choice, not
  drift. Both spellings count as set, the `[flavor]` table and a dotted
  `flavor.dark`, so a run cannot append a table that is already there.
- **`--doctor` checks the flavor**, the two files and the key that names them
  separately, alongside the k9s and lazygit checks.

## [1.44.0]

### Added

- **yazi** (`sxyazi.yazi`) in the cli group, and a `y` function in the profile:
  yazi writes the directory you quit in to `--cwd-file` and `y` sets the
  location there. Outside the fzf block the other pickers are in - yazi has a
  finder of its own.
- **Catppuccin Mocha for k9s and lazygit.** The two of the three the other
  platforms theme that exist here; there is no btop on Windows, and
  `cli-parity.conf` already says why. The skin file is deployed like any other
  config and `k9s.ui.skin` is set only when unset, because k9s rewrites
  `config.yaml` on every quit. lazygit has no separate theme file, so its whole
  `config.yml` is deployed, with `Deploy-ManagedFile`'s usual `.bak` for
  whatever was there first.
- **`-Doctor` checks that each theme is in effect**, file and key separately,
  and **checks the `y` function** alongside the pickers.

### Changed

- **`Set-YamlKey` passes the value through `strenv`** rather than a quoted yq
  expression: PowerShell before 7.3 mangles embedded quotes on the way to a
  native command, and `ConvertTo-NativeArgument` is defined too late in the
  script to help here.
- **The file comparison behind `-Doctor`'s config checks is its own function**,
  `Test-DoctorFile`, now that the theme checks want it too.

## [1.43.0]

### Added

- **`gb`, `gs` and `cheat` in the PowerShell profile.** `gb` switches branch -
  local and remote, newest first, the log as the preview, `--track` for a
  remote one. `gs` browses stashes with the diff (through delta) as the
  preview: Enter applies, ctrl-p pops, ctrl-x drops. `cheat` searches the
  `tools` list and shows the pick's tldr page; unlike zsh it cannot put the
  command on the prompt, since a running function has no way to type into it.
  `fkill` is not redefined - PSFzf already provides it (`-EnableAliasFuzzyKillProcess`).
  `gs` is not defined where Ghostscript already owns the name.
- **`-Doctor` checks that `tools` and the pickers loaded**, in a shell that
  loads the profile.
- **`-Doctor` reports the tldr page cache.** Absent is a note, since the
  first `tldr` fills it; nothing under 30 days old is a note too. It reads
  `%LOCALAPPDATA%\tealdeer\cache` rather than running `tldr`, whose
  `--show-paths` would download the pages.

### Changed

- **`tools-list.ps1` is generated by `New-ToolsListContent`**, apart from the
  file and result handling, and keeps its rows in `$global:ToolsRows` for
  `cheat`. It is tested with a description made of an apostrophe, `&`, a
  backslash and `$(...)`.

## [1.42.1]

### Changed

- **`tools` colours its columns instead of printing everything grey.** The
  package id stays dim, the command to type is green, the description is in
  the normal foreground. The generated `tools-list.ps1` is now a table of
  rows and one loop, so the colours are set in one place rather than on
  every line.

## [1.42.0]

### Added

- **tealdeer (`tldr`)** in the `cli` group (`dbrgn.tealdeer`). A handful of
  worked examples per command instead of the man page - with Windows pages of
  its own: `tldr -p windows robocopy`. Its config (`tealdeer/config.toml`,
  deployed to `%APPDATA%\tealdeer\config`) turns on `auto_update`: the pages
  download on the first `tldr` call and refresh themselves every 30 days. The
  bootstrap never runs `tldr` itself - with that key set, even
  `tldr --show-paths` reaches the network, which `-WhatIf` must not.
  `-Doctor` compares the deployed config with the repo copy.
- **lazydocker** in the `cli` group (`JesseDuffield.Lazydocker`), aliased
  `lzd` in the profile. lazygit's sibling for containers: logs, restarts,
  stats and prune in one screen.
- **`lg` for lazygit** in the profile.

### Changed

- **fzf previews.** Ctrl+T now shows the file in bat beside the list, Alt+C
  the directory as an `eza --tree`, through `FZF_CTRL_T_OPTS` and
  `FZF_ALT_C_OPTS`, which PSFzf appends for that key only. The list itself is
  still PSFzf's default - fzf's native walker, relative paths - rather than
  PSFzf's fd mode, which would insert absolute ones.

## [1.41.1]

### Fixed

- **`-Doctor` stopped at its first check.** `ok` and `broken`, the two
  verdicts the doctor exists to give, were never added to the `ValidateSet`
  on `Add-Result`, so the probe shell's own `ok` threw before a single tool
  was looked at. Both are in the set now, green and red.

- **`starship prompt` reported "no prompt function" with the profile
  loaded.** A function's `Definition` starts with a newline, and the probe
  answers one `key=value` per line - so `fn:prompt=` always arrived empty.
  The definition is flattened onto one line before it is sent.

- **The mise checks looked in the Linux data directory.** Windows mise keeps
  its shims under `%LOCALAPPDATA%\mise\shims`, which is what the mise phase
  puts on the user `PATH`; the doctor looked in `~\.local\share\mise\shims`
  and reported it missing on every machine. And `node`, `go` and `java`
  resolving to `mise\installs\...` is `mise activate` working as intended -
  it puts those ahead of the shims - so that is `ok` now, not a note. Only a
  runtime from outside mise is flagged.

- **Housekeeping threw on an empty download cache.** On PowerShell 7,
  `Measure-Object` emits nothing at all for empty input, so
  `(... | Measure-Object -Sum).Sum` is `$null.Sum`, which strict mode rejects.
  That ran before the "nothing to prune" check, so a clean cache - the usual
  case - was enough. Sizes are summed by `Format-Size` instead, which is
  `0.0 MB` for no files.

## [1.41.0]

### Added

- **`-Doctor`: is any of it actually in effect?** Every phase in this script
  asserts that a package is *installed*. Nothing asserted that it works, and
  the difference is where this changelog's bugs live: `%USERPROFILE%\go\bin`
  missing from the user `PATH`, the mise shims missing from it, `JAVA_HOME`
  unset for the IDEs that read it, a profile deployed to one of the two
  Documents directories and never loaded from the other.

  So the questions go to a shell with the profile loaded - one probe, and
  pointedly not `-NoProfile`, because the profile is the thing under test. What
  each tool resolves to and how many copies of it are on `PATH`, whether the
  prompt function came from starship, what `node`, `go` and `java` resolve to,
  whether the deployed config still matches the repo, whether the scheduled
  task exists and is enabled.

  Three verdicts. `broken` is wrong, `ok` is right, and `present` is a
  judgement call left to the reader - two copies of a command on `PATH` is
  exactly how a stale one wins for months, but which one is wanted is not this
  script's call to make. A doctor that cries wolf is a doctor nobody runs.

  PSReadLine is the honest exception: it loads only in an interactive console
  host, so a probe shell cannot observe it. That check is that the module is
  installed and that the profile configures it, and it says so rather than
  implying it watched it work. 7-Zip is skipped outright - winget's package
  puts no `7z` on `PATH`, which `tools/cli-parity.conf` has noted for as long
  as it has listed it.

- **`-History`: and what did it move?** Phase 1 already takes a `winget export`
  to decide what to install. A second one after it, compared with the first,
  is what actually changed - `Microsoft.PowerShell 7.4.6>7.5.0`,
  `+JesseDuffield.lazygit 0.44` - and that goes into the run record and into
  one line per run in `history`, next to it. Unattended runs are marked,
  because those are the ones nobody watched. Capped at 200 lines and at eight
  changes per line, with a count of what it left out.

  This completes the record all three platforms now write: the same ten keys
  plus `changed`, the same shape, whichever machine you are reading.

## [1.40.0]

### Added

- **`-Status`: what did the last run do?** The task has been running at 04:20
  and teeing into `%LOCALAPPDATA%\windows-bootstrap\logs` for releases, and
  the only way to know whether it worked was to open the file. Every real run
  now leaves a record next to those logs, in the same key=value shape the Linux
  and macOS scripts write: when, how long, the exit code, whether it was
  interactive, the counts, the id of every step that failed, and the message it
  died with. `-Status` prints it and exits 1 if that run failed, so it works as
  a check and not only as something to read.

  Written from the Summary *and* from a script-level `trap`. Everything here
  runs under `$ErrorActionPreference = 'Stop'`, so an unhandled throw in phase 1
  used to end the run with nothing recorded - and that is exactly the run worth
  knowing about. The trap records, notifies, then `break`s so the error still
  surfaces as before. `-WhatIf` never writes the record: a dry run is a
  question, not an answer.

  Interactive is `-not [Console]::IsOutputRedirected`, the same test the other
  two scripts make with `[ -t 1 ]`. The scheduled task pipes through
  `Tee-Object`, so it always reads as unattended - which is the point, since
  that is the run nobody is watching.

- **One notification when an unattended run fails**, via
  `Schedule.NotifyOnFailure`. No single channel exists on every Windows, so
  three are tried in order and all are optional: a BurntToast toast if that
  module happens to be installed, `[System.Diagnostics.EventLog]` into the
  Application log otherwise - which needs nothing installed and works with
  nobody logged on - and `msg.exe` last, which Home editions lack. An
  interactive run is never notified; it printed the failures in red already.

- **A housekeeping phase**, `Housekeeping` in the manifest. winget upgrades in
  place, so unlike Homebrew there is no superseded version to remove - but the
  installer it downloads in order to *perform* the upgrade stays in
  `%TEMP%\WinGet` forever, and on a machine the task upgrades nightly that is
  every installer of every package. `PruneDays` is the age past which one goes,
  and `-SkipCleanup` skips the phase for a run.

  Nothing is uninstalled. winget's own state under `Microsoft.DesktopAppInstaller`
  is reported with its size and left alone: that is state, not a download it can
  fetch again. A file an installer still holds open is skipped rather than
  retried to death - pruning by age means the next run takes it.

### Changed

- **Phase numbers in the comments shifted by one** where housekeeping landed
  between packages and externally-managed software. Comments only; no phase
  changed what it does.

## [1.39.0]

### Added

- **`TerminalSetPwshDefault`** in the `Shell` manifest (default `$true`).
  `merge-terminal-settings.ps1` now writes Windows Terminal's
  `defaultProfile` to the PowerShell 7 profile guid it already creates, so
  a new terminal tab opens PowerShell 7 instead of whatever Windows
  Terminal picked on its own.

- **F2 flips PSReadLine predictions to `ListView`** for the current line -
  see Changed below for why `InlineView` is now the default. `F2` runs
  `SwitchPredictionView`, so the full dropdown of matches is still one key
  away without it appearing unprompted.

### Changed

- **PSReadLine `PredictionViewStyle`: `ListView` → `InlineView`.** `ListView`
  rendered a dropdown of every history/plugin match for whatever was in the
  buffer, typed or pasted - pasting a multi-line command flooded the
  terminal with a page of unrelated history entries. `InlineView` shows one
  greyed suggestion on the current line instead, the same shape as zsh's
  `zsh-autosuggestions` on the other two platforms.

- **Prompt renders on one line.** `starship.toml` (shared by all three
  platforms) had a hardcoded leading newline in `format`, on top of
  `add_newline = false`, forcing a blank line above every prompt regardless
  of that setting. Removed, so the prompt is one dense line like a typical
  Mac/Linux shell.

## [1.38.0]

### Removed

- **posh-git**, replaced by carapace, which was already installed and
  completing every other command. `CARAPACE_EXCLUDES='git'` is gone here - the
  zsh platforms keep it, because zsh's own `_git` is better, but PowerShell has
  no native git completion, so the comparison on Windows is carapace against
  posh-git, and carapace wins on the cases that matter: branches split into
  local/remote/heads for `checkout` and `switch`, only *changed* files for
  `add` and `restore`, remotes for `push`, and the repository's own aliases
  listed with their definitions as descriptions.

  Upstream was idle anyway - v1.1.0 from 2022-03-31, last commit 2024-09-02 -
  and its prompt half was never in use: starship initialises after it and
  overwrites the prompt.

  One consequence: the carapace block is guarded to PowerShell 7+, because 5.1
  drops the empty argument carapace's completer needs and throws. Windows
  PowerShell 5.1 therefore has no git completion at all now, falling back to
  file names. 7 is this machine's default Windows Terminal profile.

  The module phase installs but never uninstalls, so an existing install stays
  until `Uninstall-Module posh-git`.

- **Terminal-Icons.** Last release 2023-07-06 on the PowerShell Gallery, last
  commit 2023-11-03, 63 open issues - three years idle, and there is no
  maintained module doing the same job. It is also largely redundant here:
  `ls` is a function around `eza --icons=auto`, so the listing this profile
  actually uses already has icons. Only a bare `Get-ChildItem`/`dir`/`gci`
  loses them.

  The module phase installs but never uninstalls, so an existing install stays
  until `Uninstall-Module Terminal-Icons`.

### Added

- **`%USERPROFILE%\go\bin` on the user `PATH`**, for the same reason as the
  shims: `go install` and the VS Code Go extension put `gopls`, `dlv` and
  `staticcheck` there, and VS Code and the IDEs read the user PATH rather than
  the PowerShell profile.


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

- **The mise shims directory on the user `PATH`, and `JAVA_HOME`**, both
  written persistently by the new phase. The shell activation in `profile.ps1`
  is not enough here: Rider, Android Studio, Unity and MSBuild start outside
  PowerShell and would never see a mise runtime. Both values are refreshed on
  every run, so a version bump cannot leave a stale path behind.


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


- **`JesseDuffield.lazygit` in the `cli` group.** A git TUI: stage hunks,
  rebase, stash and branch without leaving the terminal. Same tool on all three
  platforms, so it gets a `cli-parity.conf` row.


- **Catppuccin Mocha for bat, delta and fzf.** The palette was already deployed
  for starship, ghostty and atuin, and stopped at the three tools you read
  output in: `bat` rendered in its own default theme, `delta` in bat's, and
  `fzf` in its own colours.

  - `bat/config` and `bat/themes/Catppuccin Mocha.tmTheme` at the repo root,
    deployed to `%APPDATA%\bat` inside the Shell phase - the
    same shared-file shape `starship.toml` and `atuin/` already use. bat since
    0.24 reads the themes directory at startup, so the `bat cache --build`
    fallback is a no-op on anything current.
  - `delta.syntax-theme=Catppuccin Mocha` in the git config phase, set only
    when bat is installed: delta highlights through bat's theme store, so a
    diff and a `bat` of the same file now match.
  - `FZF_DEFAULT_OPTS` with the Catppuccin colours. fzf-tab shells out to fzf
    and inherits them.

## [1.37.0]

### Removed

- **`vim.vim` from `cli`.** 1.36.0 added it to close a documented parity GAP,
  but the winget package installs to `%LOCALAPPDATA%\Programs\Vim` and never
  puts itself on `PATH`, so `vim` was never actually runnable after a fresh
  bootstrap. Pulled back out until there's a phase to fix its `PATH` (or a
  package that does it itself). `tools/cli-parity.conf` carries the GAP note
  again.

## [1.36.0]

### Added

- **`UvTools` on a group, and a phase that installs it - so `pre-commit`
  finally runs on Windows.** 1.35.0 left `ansible-lint`, `yamllint` and
  `pre-commit` off Windows because none has a usable winget package and there
  was no `uv tool install`-style mechanism here to fall back to. This is that
  mechanism, the same shape as `GROUP_infra_UV` in `linux/packages.conf`:
  an entry is `name` or `name|extra arguments`, each tool gets its own
  environment, and uv links its commands onto PATH. `uv` is already
  `astral-sh.uv` in the `dev` group; the phase reports `missing` rather than
  failing when it isn't on PATH yet. Only `pre-commit` is listed for now - a
  repository with a `.pre-commit-config.yaml` was silently unhooked on this
  machine. `-ListPackages` prints uv tools beside the winget ids.

- **`chmln.sd`, `ducaale.xh` and `MrKaran.Doggo` in `cli`.** A `sed`
  replacement that takes literal strings, an HTTP client that speaks JSON
  without a row of curl flags, and a `dig` that prints a readable table -
  Windows had no DNS client at all beyond `Resolve-DnsName`. `profile.ps1`
  defines `dig`, `http` and `https`; `sd` deliberately gets no `sed` name,
  since its pattern syntax is not sed's and anything pasted from a script
  would quietly do something else.

- **`vim.vim` in `cli`.** `tools/cli-parity.conf` had carried this as a
  documented GAP - "not a decision, vim.vim is in winget and should be
  added". Now it is, and the note is gone.

## [1.35.0]

### Added

- **An `infra` group: `TerraformLinters.tflint`, `Terraform-docs.Terraform-docs`.**
  Linux and macOS both already install these; `ansible-lint`, `yamllint` and
  `pre-commit` stay off Windows for now since none of them have a usable
  winget package (checked with `winget search`) and there's no
  `uv tool install`-style mechanism here yet to fall back to.

- **`Kubecolor.kubecolor` in `cloud`, `Insecure.Nmap` in `network`,
  `koalaman.shellcheck` in `dev`.** Linux and macOS both already carry these;
  Windows had fallen behind. `btop` and `fx` are deliberately still not
  added - `btop4win` is a separate, less-maintained port (see
  `tools/cli-parity.conf`), and `fx` has no winget package at all.

## [1.34.0]

### Added

- **A self-update check in Preflight.** If the checkout is a git clone with a
  GitHub `origin` and at least one tag, `bootstrap.ps1` compares it against
  that repository's latest release and prints one line when it's behind -
  `$script:BootstrapVersion` is this script's own number and never lines up
  with the bundle's `vYYYY.MM.DD` tag, so the two are compared separately.
  Never installs anything itself, never fails the run: no git, no GitHub
  origin (a fork hosted elsewhere), no tags, or no network all skip silently.
  `-SkipUpdateCheck` opts out.

## [1.33.0]

### Added

- **`VsCodeExtensions` in `packages.psd1`, and a new phase in `bootstrap.ps1`
  that installs them.** Curated from `code --list-extensions` on this
  machine: install-only, so it never removes an extension that isn't listed,
  and it reports `missing` rather than failing when the `code` CLI isn't on
  PATH yet. `-SkipVsCode` opts out.

## [1.32.0]

### Added

- **`Bitwarden.CLI` in the `apps` group**, beside the desktop app. `bw` reads
  and writes the vault from a terminal or a script - `bw get password <item>`,
  or `bw unlock` once and a session token for the rest. Requested directly;
  1.31.0 had left it out until secrets were being copied into a terminal by
  hand.

## [1.31.0]

### Added

- **`Bitwarden.Bitwarden` in the `apps` group.** The desktop app: the vault
  outside the browser, and what lets the browser extension unlock with
  Windows Hello rather than the master password. Autofill itself comes from
  the extension, which winget cannot install - it comes from the Chrome Web
  Store.

  `Bitwarden.CLI` is deliberately not added: it only pays off once secrets
  are being copied into a terminal by hand, and it is one line away when
  that happens.

- **A `network` group: `FujiApple.Trippy` and `orf.gping`.** Per-hop loss and
  latency in one live view, and a ping graph for one host or several. Tracing
  needs an elevated shell on Windows, so the profile runs `trip` through
  `gsudo`.

  nmap is deliberately absent: winget's `Insecure.Nmap` is stuck at 7.80, from
  2019.

- **`Flameshot.Flameshot` in the `creative` group**, beside ScreenToGif.
  Screenshots annotated before they are copied: arrows, boxes, numbered
  markers, blur, or pinned on screen. Windows 11 still hands the Print Screen
  key to Snipping Tool until that is switched off in Settings > Accessibility
  > Keyboard.

- **`rsteube.Carapace` in `shell`.** Completion for 1000+ CLIs through one
  engine - flags and subcommands for kubectl, gh, az, helm and the rest, where
  PowerShell otherwise offers file names. git is excluded
  (`CARAPACE_EXCLUDES=git`) and stays with posh-git. Colour is off
  (`CARAPACE_COLOR=0`): PSFzf's Tab list prints completion labels verbatim,
  and carapace's colour codes showed up there as raw escape sequences.

  The trailing space carapace puts on each value is off
  (`CARAPACE_NOSPACE=*`): PSFzf quotes any completion containing whitespace and
  adds a space of its own, so picking `get` from `kubectl <Tab>` inserted
  `kubectl "get " ` and kubectl answered `unknown command "get "`.

  PowerShell 7 only. Windows PowerShell 5.1 drops empty arguments to native
  programs, including the `''` carapace's completer passes for the word under
  the cursor; carapace answers `[]`, its script throws on that, and 5.1 fell
  back to file names after a wasted carapace run on every Tab.

- **`astral-sh.uv` in `dev`.** Python packages and venvs; mise still picks the
  Python version.

- **`k` for `kubectl`** in the profile. kubecolor, which the Linux and macOS
  fragments alias `kubectl` to, has no winget package.

- **`Wilfred.difftastic` in `cli`, and git settings for it.** A structural
  diff: it compares syntax, so a reformat is not a change. delta stays the
  pager for `git diff`, `show`, `log` and `add -p`; difftastic is asked for
  per command:
  - `git difftool` or `git dft` (`diff.tool=difftastic`, no prompt, paged)
  - `git ddiff`, `git dshow <rev>`, `git dlog` - difftastic in place of the
    patch

  Never `diff.external` globally: its output is not a patch, so
  `git diff > x.patch` and `git apply` would stop working. delta passes
  difftastic's output through byte for byte, so the pager needs no exception.
  Like delta's, each key is set only when unset, and `Git.DifftasticEnabled`
  turns them off. `tools` lists it, from its new row in `tools/cli-parity.conf`.

- **`git sdiff`** - the delta view side by side
  (`-c core.pager='delta --side-by-side' diff`), set with delta's keys.

- **Completion for the CLIs carapace has no completer for.**
  - **stern and yq:** carapace specs in `carapace/specs/`, deployed to
    `%APPDATA%\carapace\specs` (or an absolute `XDG_CONFIG_HOME`) through
    `Deploy-ManagedFile`. Both are Cobra apps, so each spec is one line handing
    Tab to the tool's own `__complete`.
  - **uv:** its PowerShell script is ~750 KB and took ~200 ms to load, so the
    profile registers a stub that loads it on the first Tab after `uv` and
    answers through it from then on (8 ms a Tab afterwards). The real completer
    is captured by shadowing `Register-ArgumentCompleter` while the script runs,
    because a completer cannot re-run completion from inside itself.
  - **mise:** loaded the same way, with a fix. mise 2026.9's script cuts the
    command at the cursor with `Extent.Text`, which ends at the last word, so
    `mise <Tab>` completed the word `mise` again and offered file names. The
    profile pads the text out to the cursor first; `mise <Tab>` now lists its
    99 subcommands.

- **`ONLYOFFICE.DesktopEditors` in `apps`.** An office suite built around
  .docx, .xlsx and .pptx, so files from Microsoft Office keep their layout more
  often than in LibreOffice. AGPL-3.0: free for personal and company use.

### Changed

- **`atuin/config.toml` points sync at the self-hosted server**
  (`sync_address = "http://192.168.50.6:8087"`) instead of atuin's own
  `api.atuin.sh` default. That is `roles/atuin` on raspberrypi_master in
  `mpostument/raspberry-setup`, on the house LAN only - 8087 because the
  OpenTelemetry collector holds 8888 there.

  Sync is still off until you run `atuin register` (or `atuin login` with the
  key `atuin key` prints): this says where, not whether. Off that network a
  machine records locally and syncs when it is back.

### Removed

- **`OpenTofu.Tofu` from the `dev` group - mise owns OpenTofu, as on Linux and
  macOS.** Terraform projects pin a required version, and a winget `tofu`
  upgraded on every daily run drifts from it; mise switches version per
  directory. The other winget runtimes stay: Windows tooling looks for
  Python, Node and Java where their installers put them.

  Run once: `mise use -g opentofu@latest`. The bootstrap installs what the
  manifest lists and never uninstalls, so an existing copy stays until
  `winget uninstall OpenTofu.Tofu`.

### Fixed

- **Tab never opened fzf.** `Set-PsFzfOption -TabExpansion` only reaches git,
  through PowerShell's legacy `TabExpansion` hook; it does not bind the key.
  Tab stayed on `MenuComplete`, which prints a flat, unselectable list once the
  menu outgrows the window - `kubectl <Tab>`, 46 described subcommands, did.
  Tab is now bound to `Invoke-FzfTabCompletion`: an fzf list for every command,
  a single match inserted directly. Ctrl+Space is still `MenuComplete`.

- **git settings with double quotes in them lost the quotes under Windows
  PowerShell 5.1**, which hands `"` inside an argument to a native program
  unescaped. `mergetool.unityyamlmerge.cmd` was stored as
  `... merge -p $BASE $REMOTE $LOCAL $MERGED`, never matched what the script
  wanted, and was rewritten on every run. Quotes are now escaped for git's
  parser on 5.1 and 7.0-7.2; 7.3+ already passes them intact.

## [1.30.0]

### Added

- **`Atuinsh.Atuin` in the `shell` group, and Ctrl+R handed to it.** History
  goes into SQLite alongside PSReadLine's own file, carrying exit code,
  duration, directory and session per command, so the search can filter on
  all of it rather than matching substrings.

  Ctrl+R was PSFzf's. The PSFzf block now claims it only when atuin is
  absent, so the two do not race for the chord; Ctrl+T (files) is unchanged
  either way, and `Set-PsFzfOption` is called with one argument rather than
  two in that case. Up/Down are re-asserted to `HistorySearchBackward` /
  `HistorySearchForward` after atuin's init, which claims UpArrow itself -
  prefix search on a half-typed line is the better use of that key, and
  Ctrl+R is where the full search lives. Sync is opt-in, off until `atuin
  login`.

- **`atuin/config.toml` and a Catppuccin Mocha theme, deployed through
  `Deploy-ManagedFile` the way `starship.toml` and `profile.ps1` are** - one
  copy at the repository root, identical on all three platforms. atuin
  generates its own `config.toml` on first run, which carries no marker of
  ours, so that first deploy backs it up to `.bak` like any unmanaged file.

  The search opens 20 lines tall rather than taking the whole window,
  previews the selected command in full, shows the filter tabs, runs on
  Enter, restores your original line on Esc rather than the query, and drops
  bare `ls`/`cd`/`clear`-class commands from history. Theme hexes are
  upstream catppuccin/atuin's mocha-blue - the same values already in
  `Shell.TerminalColorSchemeDef` in this manifest.

- **`jdx.mise` in the `dev` group, activated in the profile.** Unlike Linux
  and macOS, Windows had no pyenv/nvm/tenv for it to replace: the winget
  runtimes (`Python.Python.3.14`, `OpenJS.NodeJS.LTS`, `GoLang.Go`,
  `Microsoft.OpenJDK.21`, `OpenTofu.Tofu`) stay exactly as they were, and
  mise sits alongside them. It wins only where a `.mise.toml` in the current
  tree pins a tool, which is the point - the winget versions remain the
  machine default, and a project overrides them without a global switch.

## [1.29.0]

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

## [1.28.0]

### Added

- **`dandavison.delta` in the `cli` group, and the existing git phase points
  git at it.** `core.pager = delta` covers `git diff`, `git show` and `git
  log -p`; `interactive.diffFilter = delta --color-only` covers `git add
  -p`, which is where word-level highlighting earns its place. The winget id
  is `dandavison.delta` and the command is `delta`, the usual winget
  mismatch; `tools` prints the pair. `Git.DeltaEnabled` in the manifest turns
  it off, the same shape as `LfsEnabled` and `UnityMergeEnabled` beside it.

  Delta shares its syntax-highlighting engine with `bat`, already in this
  group, so the two agree about what a file looks like.

  The two keys are set **only when unset**. An existing `core.pager` is
  somebody's decision, not drift, so it is reported `present` and left alone
  rather than replaced - the same rule already applied to software another
  installer owns.

### Changed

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

- **The right prompt is drawn here rather than configured, because
  configuring it cannot work.** 1.27.0 built the feature on six throwaway
  copies of `starship.toml` with `right_format` swapped out, pointed at
  through `STARSHIP_CONFIG` for the length of one `prompt` call. The premise
  under it - that PowerShell renders `format` and `right_format` as one
  combined string from one `starship prompt` call - is not what Starship
  does: `starship init powershell` never passes `--right` (grep its
  `--print-full-init` output: zero hits), and `starship prompt` without that
  flag prints `format` and nothing else. Rewriting `right_format` in a
  config copy therefore changed a key nothing on this platform reads, and
  the six copies rendered exactly what the original would have.

  So `prompt` is still wrapped, but it now fetches the right-hand text with
  its own `starship prompt --right` (or `--profile ctx_<group>`) call and
  positions it by hand: a cursor-column escape to near the right edge, the
  text, then a carriage return so the real prompt overwrites the left of the
  line. The leading newline `format` starts with is the anchor that finds
  the prompt's own row, and its absence is what identifies a transient
  render - which gets no right prompt, just an erase of whatever the last
  full render left out there.

  Kept from 1.27.0 unchanged: Space/Backspace/Delete as the redraw trigger,
  the `VAR=value`/`sudo`-style prefix skipping, and treating `kubectl-*` and
  `dotnet-*` plugin names as their parent tool.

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
## [1.27.0]

### Added

- **A context-sensitive right prompt: type `kubectl`, `aws`, `az`, `gcloud`,
  `terraform`/`tofu` or `dotnet` and the matching cluster/profile/
  subscription/project/workspace/SDK appears at the right in place of the
  clock, for as long as that word is on the line.** Requested directly,
  matching a feature that already existed on the zsh side
  (macos/CHANGELOG.md 1.24.0) but had no PowerShell equivalent at all.
  PowerShell has neither zsh's separate PROMPT/RPROMPT variables nor its
  `zle-line-pre-redraw` hook, so this reaches for what it does have: a
  wrapped `prompt` function that points `STARSHIP_CONFIG` at one of six
  throwaway copies of `starship.toml` (right_format swapped to the
  relevant module, regenerated from the deployed config on every shell
  start) only for the duration of the call that needs it, and Space/
  Backspace/Delete rebound in PSReadLine to redraw after they run - a
  word-boundary approximation of zsh's per-keystroke reactivity, not a
  literal port of it.
- **Local testing surfaced a bug in the shared file this depends on**:
  `starship.toml`'s `[profiles]` table had no `ctx_kube`/`ctx_aws`/
  `ctx_azure`/`ctx_gcloud`/`ctx_terraform`/`ctx_dotnet` entries at all, so
  `starship prompt --profile ctx_kube` - the exact call both this feature
  and the zsh one above make - errored with `Profile "ctx_kube" not
  found` instead of rendering anything. Fixed at the shared file; see
  linux/CHANGELOG.md and macos/CHANGELOG.md for the same entry on the
  other two platforms.

## [1.26.0]

### Added

- **`SumatraPDF.SumatraPDF` in the `apps` group.** A PDF reader was missing
  from the manifest entirely. Okular was the first pick and was reverted -
  not the right fit; SumatraPDF instead: fast, lightweight, no cloud
  account or update-nag dialogs, open source, no vendor telemetry riding
  along with it, same reasoning this manifest already applied to Bruno
  over Postman and OpenTofu over Terraform. Windows-only, unlike Okular:
  macOS uses the Preview that already ships on every Mac (see
  macos/CHANGELOG.md) and Linux takes evince from apt (see
  linux/CHANGELOG.md) - three different readers rather than one package
  name in three manifests, each the right fit for its own platform.

## [1.25.0]

### Fixed

- **The `Microsoft.OpenJDK.21` comment claimed this "matches what the
  Linux side gets" - true of Linux, false of macOS.** macOS ran Temurin
  (a different vendor) at whatever major Homebrew currently packages
  (Java 26 as of this fix), an undocumented divergence nobody had chosen
  on purpose. macOS now runs `microsoft-openjdk@21` - same vendor, same
  major, on all three platforms. See macos/CHANGELOG.md.

## [1.24.0]

### Added

- **`starship.toml` (repo root, shared with Linux and macOS) now shows AWS
  profile, Azure subscription, gcloud project, and the active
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

## [1.23.0]

Oh My Posh replaced with Starship, matching the same move on the Linux and
macOS sides. The reason: powerlevel10k, the theme the other two platforms
used, is "basically unmaintained" as of 2026 by its own maintainer's words -
and Starship reads the exact same `starship.toml` on all three platforms
instead of a separate theme per shell, so this closes a real gap rather
than trading one prompt for another for its own sake.

### Changed

- **`Starship.Starship` replaces `JanDeDobbeleer.OhMyPosh` in the `shell`
  group.** `starship.toml` at the repo root - not a per-platform file - is
  deployed to `%USERPROFILE%\.config\starship.toml` and pointed at
  explicitly via `$env:STARSHIP_CONFIG` in `profile.ps1`, rather than
  trusted to Starship's own Windows default
  (`{FOLDERID_RoamingAppData}\starship\config.toml`, a different path than
  the `~/.config` one Linux/macOS use). Transient prompt - the old
  `prompt-theme.omp.json` fork's whole reason to exist - is now
  `Enable-TransientPrompt`, a real Starship feature; that fork is deleted
  from the repo.
- **Nerd Font install no longer depends on Oh My Posh.** `oh-my-posh font
  install` was the only thing that ever put Meslo on a Windows machine,
  which is what made Oh My Posh un-removable even after Starship took over
  the prompt. `Install-NerdFont` fetches the release archive from
  `ryanoasis/nerd-fonts` directly (the same source the Linux/macOS sides
  already used independently of any prompt tool), installs the `.ttf`
  files into the per-user font store, registers each one under
  `HKCU:\...\Fonts` by its own face-table name, and broadcasts
  `WM_FONTCHANGE` so already-running windows - this console host included -
  see it without a logoff.
- **The Oh My Posh theme-sync phase is gone.** It existed to copy themes
  out of the versioned `ohmyposh.cli` MSIX folder on every update; nothing
  replaces it because nothing needs to - `starship.toml` is one file, not a
  themes directory to keep in sync.

### Removed

- **`prompt-theme.omp.json`**, the forked Oh My Posh theme. If you had
  further customised it by hand, port those changes into `starship.toml`
  (TOML, not JSON, and Starship's own module names rather than Oh My
  Posh's segment types) - this file is not read by anything any more.

## [1.22.0]

### Changed

- **`tools` now prints only the `cli` group**, not every group in the
  manifest. Requested directly: the other groups have no cmd/desc data and
  were just noise next to the enriched cli listing - `-ListPackages` is
  still the full, every-group reference. Same change in
  linux/CHANGELOG.md and macos/CHANGELOG.md.

## [1.21.0]

### Added

- **`tools` now shows what to actually type and what it does, for the `cli`
  group.** Requested directly: a package ID like `sharkdp.bat` is not the
  command you run, and Windows is the platform where that gap is worst -
  every winget id in the group is `Publisher.Name`, never the binary name.
  Sourced from `tools/cli-parity.conf`'s new `cmd`/`desc` columns, matched
  by the exact winget id, so there is no guessing which row a package
  belongs to. Everything outside `cli` is unaffected - `Google.Chrome`
  opens from the Start Menu, not a prompt, and has no row there anyway.
  Same change in linux/CHANGELOG.md and macos/CHANGELOG.md.

## [1.20.0]

### Added

- **`tools`, a shell function always available at a prompt, no repo needed.**
  Same muscle-memory idea as `cat`/`ls`/`find`/`grep` above: the shell phase
  writes `tools-list.ps1` next to the profile on every run, from
  `packages.psd1` as of that run, and `profile.ps1` dot-sources it if
  present. Stale exactly the way the other aliases are if the manifest
  changes and this script does not run again - `-ListPackages` is the live
  version for when that matters. Same command in linux/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.19.0]

### Added

- **`-ListPackages`, printing every package id in every group and exiting
  without touching anything.** Requested directly: the manifest has grown
  past the point of remembering what is in it. `-ListGroups` still gives
  the short, count-only version. Same flag added in linux/CHANGELOG.md
  and macos/CHANGELOG.md.

## [1.18.0]

### Added

- **`du`/`df` functions in `profile.ps1`, routing to `dust`/`duf`.** Same
  muscle-memory idea as cat/ls/find/grep above, requested explicitly rather
  than assumed - dust prints a tree with bars and duf a table with
  different columns, so neither is a drop-in for a script parsing
  traditional du/df output; that script should keep calling the real
  binary. Same pair added in linux/CHANGELOG.md and macos/CHANGELOG.md.

### Fixed

- **The DBeaver Community comment overstated what it covers.** It has no
  driver at all for MongoDB, Cassandra, Redis or InfluxDB - those need the
  paid Lite/Enterprise/Ultimate editions - rather than a limited one.
  Comment corrected; same fix in linux/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.17.0]

### Added

- **`tstack.lnav` in the `cli` group.** Log file navigator - auto-detects
  format and timestamps, highlights ERROR/WARN levels. Same addition in
  linux/CHANGELOG.md and macos/CHANGELOG.md; `tools/cli-parity.conf`
  updated to match.

## [1.16.0]

### Removed

- **`chmln.sd`, `sharkdp.hyperfine`, `Fastfetch-cli.Fastfetch` and
  `direnv.direnv`, all reverting 1.15.0.** Added without asking first;
  taken back out at the user's request rather than kept because they
  happened to already be there. The direnv hook in `profile.ps1` is
  removed with it. Same reversion in linux/CHANGELOG.md and
  macos/CHANGELOG.md.

## [1.15.0]

### Added

- **`sd`, `hyperfine` and `fastfetch` in the `cli` group.** A sed
  alternative, a benchmarking tool, and a fast neofetch replacement -
  neofetch itself has been unmaintained since 2024.
- **`direnv.direnv` in the `cli` group, hooked in `profile.ps1`** next to
  zoxide (`direnv hook pwsh`), not just installed - per-directory
  environment variables need the shell hook to do anything.

Same additions land in linux/CHANGELOG.md and macos/CHANGELOG.md;
`tools/cli-parity.conf` updated to match.

## [1.14.0]

### Added

- **`procs`, `dust`, `duf` and `glow` in the `cli` group.** Modern
  replacements for `ps`, `du`, `df`, and a markdown reader for the
  terminal - same "modern CLI bundle" bundle as bat/eza/fd. Same four land
  in linux/CHANGELOG.md and macos/CHANGELOG.md; `tools/cli-parity.conf`
  updated to match.

## [1.13.0]

### Added

- **`DBeaver.DBeaver.Community` in the `apps` group.** A DB client, fully
  open source rather than a free tier of a paid app like TablePlus. Added
  to all three manifests - see linux/CHANGELOG.md and macos/CHANGELOG.md.

## [1.12.0]

### Added

- **`Bruno.Bruno` in the `apps` group.** An API client, chosen over Postman:
  collections are plain-text files that diff in git, not a vendor account.
  Added to all three manifests - see linux/CHANGELOG.md and
  macos/CHANGELOG.md.

### Changed

- **`OpenTofu.Tofu` in the `dev` group, replacing `Hashicorp.Terraform`.**
  HashiCorp's 2023 BSL relicensing and its 2025 acquisition by IBM; OpenTofu
  is the actively maintained open fork. `tofu` on PATH instead of
  `terraform`. Same swap in linux/CHANGELOG.md and macos/CHANGELOG.md.

## [1.11.0]

### Added

- **`prompt-theme.omp.json`, our own fork of Oh My Posh's stock
  `jandedobbeleer.omp.json`, deployed alongside it and now what `profile.ps1`
  actually points at.** The stock theme rendered the full multi-segment bar
  (user, path, git, duration, shell, time...) for every past command, and
  left every one of those renders sitting in the scrollback - so copying a
  few lines out of the terminal dragged one full bar per line along with
  them. The fork adds a `transient_prompt` block, which Oh My Posh picks up
  automatically (no `Enable-*` call needed, confirmed against the installed
  v31.2.0): once a command is submitted, that now-historical prompt
  collapses to a single arrow, and only the live prompt at the bottom keeps
  the full bar. Deployed under its own filename so the existing stock-theme
  sync (which walks names out of the `ohmyposh.cli` appx package) never
  overwrites it.

## [1.10.1]

### Fixed

- **The whole script failed to parse under Windows PowerShell 5.1 - not just
  a feature, the entire file.** Two spots in the Git/UnityYAMLMerge step used
  the `?:` ternary operator, which is PowerShell 7.0+ only. PowerShell parses
  a script file in full before running a single line of it, so this wasn't a
  runtime error somebody could hit by using that feature - `.\bootstrap.ps1`
  under 5.1 (`powershell.exe`, not `pwsh`) failed at parse time before
  anything ran, including `-ShowVersion`. That is the exact invocation
  README.md documents (`powershell.exe -ExecutionPolicy Bypass -File
  .\bootstrap.ps1`) for a script that Windows has marked as downloaded, so it
  broke a path the docs call out as supported, for anyone not already on
  PS7. Introduced in the commit that added the Unity merge-tool step; shipped
  in v2026.09 through v2026.09.3 before anyone using 5.1 noticed, because the
  release workflow's parse check only runs under `pwsh` (7), which accepts
  the ternary fine. Replaced both with the `$(if(){}else{})` form already
  used elsewhere in this file for the same 5.1-compat reason - see the
  comment at the first site.

## [1.10.0]

Two additions to the `shell` phase: a real `sudo` for Windows, and git
tab-completion in the profile.

### Added

- **`gsudo` (`gerardog.gsudo`), added to the `shell` group.** Elevates one
  command without spawning a whole separate admin window/profile the way
  `Start-Process -Verb RunAs` does. Not added to the `cli` group: it is a
  shell-elevation tool, not part of the modern-CLI bundle, and Linux/macOS
  need no equivalent package - `sudo` already ships there. See
  `tools/cli-parity.conf` for how a platform-specific tool like this gets
  written down deliberately rather than just added quietly.
- **`posh-git`, added to `Modules51` and `Modules7`.** Tab-completion for git
  subcommands, branches and remotes in PSReadLine's menu - a different
  feature from Oh My Posh's git segment, which shows status *in* the prompt
  rather than completing anything. Imported in `profile.ps1` **before**
  Oh My Posh's `init`, deliberately: posh-git also defines its own `prompt`
  function, and whichever import runs last wins that fight. Oh My Posh
  already owns the prompt line, so it has to load second.

### Changed

- **`TerminalFontSize` is `14`, not `16`.** Deliberately not matching the 16
  ghostty/iTerm2 use on the other two platforms - 14 is the size actually
  used on Windows. `merge-terminal-settings.ps1`'s own `-FontSize` default
  stays at 16: it exists only as a standalone-invocation fallback (nothing
  in the real call path from `bootstrap.ps1` ever reads it, since every
  value is always passed explicitly from `packages.psd1`), so it mirrors the
  general 16pt intent rather than this platform's specific override.

## [1.9.0]

Windows Terminal `settings.json` gets the same treatment ghostty already has
on the Unix side: knobs declared in the manifest, merged into the live file,
never a wholesale overwrite. Also brings the PowerShell history size up to
match the Unix side, which had drifted apart quietly.

### Added

- **Windows Terminal is more than a font default now.** The merge script had
  been rewriting exactly two things - `profiles.defaults.font.face` and one
  `profiles.list[]` entry - and everything else was WT's default. Ghostty
  gets 14 knobs on the Unix side, so five of the ones that carry across land
  here too, each in `Shell = @{ ... }` in `packages.psd1` and each written
  into `settings.json` by an idempotent merge that never overwrites a value
  the user has hand-set to something different:

  - `TerminalFontSize = 16`. WT's default is 12; matches the ghostty side,
    which matches the iTerm2 profile before that.
  - `TerminalColorScheme = 'Catppuccin Mocha'` + the full palette under
    `TerminalColorSchemeDef`. The name is written into
    `profiles.defaults.colorScheme`; the palette is added to `schemes[]` on
    first run if no scheme by that name is already defined. **NEVER**
    overwritten - somebody's hand-tuned Catppuccin Mocha survives every
    subsequent run. Matches ghostty's `theme = Catppuccin Mocha`.
  - `TerminalCopyOnSelect = $true`. Selecting text copies to the clipboard
    Ctrl-V pastes from. WT has no separate primary-selection buffer the way
    ghostty does, so there is only one thing this means and no
    `clipboard`-vs-`true` trap of the kind the ghostty side had.
  - `TerminalPadding = '10, 10'`. WT's default is 8; matches ghostty's 10/10.
  - `TerminalHistorySize = 100000` (lines, WT's unit). WT's default is 9001,
    which is small on a machine that runs long log tails. Rough intent-match
    for ghostty's 256MB per surface without asking for `-1 = unlimited` and
    the memory it never gives back.

  The merge script never rewrites an existing value to itself, so a run that
  changes nothing reports `current` rather than claiming an install - same
  shape as the ghostty phase on Unix.

### Fixed

- **`Set-PSReadLineOption -MaximumHistoryCount 10000` was a tenth of what the
  Unix side keeps.** The profile said the number matched Linux, and it did
  at the time it was written, but the Unix side moved to 1000000 -
  `HISTORY_SIZE` and `HISTORY_FILE_SIZE` on both platforms - and this line
  never followed. So a busy user hit the ceiling on Windows weeks before
  they hit it on Linux, and the ListView / Up-arrow search silently forgot
  the older half. Comment rewritten to name the Unix variables it is
  tracking now.

## [1.8.1]

### Fixed

- **`-ShowVersion` could not run anywhere but Windows**, which is a problem
  because the release workflow runs it on a Linux runner to prove the script
  can start at all. The check found this on its first real release, which is
  the entire reason it exists.

  The version block sat *after* the path resolution, and three lines of that
  resolution read `$env:LOCALAPPDATA`, `$env:ProgramFiles` and `$env:WINDIR`.
  All three are null off Windows, so `Join-Path` threw "Cannot bind argument
  to parameter 'Path' because it is null" long before the version was printed.

  The early return is now the first thing the script does after
  `Set-StrictMode`, so nothing about the host has been assumed by the time it
  answers. Same shape as the `$PSScriptRoot` bug the file already documents:
  it parses, every line is right on its own, and only one invocation shows it.

## [1.8.0]

### Added

- **A `cloud` group** — kubectl, Helm, k9s, the AWS CLI v2, the Azure CLI and
  the Google Cloud CLI. Kept in step with the Linux and macOS manifests so the
  same commands exist wherever you land, which is the same reason the `cli`
  group is identical across the three.

  `stern` is deliberately absent: winget has no package for it, and an id that
  does not resolve fails on every single run rather than once.

- **A `git` phase, for two things a Unity checkout needs that installing
  software does not give you.**

  **Git LFS** is bundled with Git for Windows, so there is no package here —
  adding `GitHub.GitLFS` would put a second copy on the machine for winget to
  fight `Git.Git` over. What the phase does instead is check the part that
  actually matters: `git lfs install` writes the clean/smudge/process filters
  into the global config, and having the binary without the filters means
  checkouts silently produce pointer stubs instead of files. A Unity project
  full of those will not open.

  **UnityYAMLMerge** is registered as a mergetool. It is the difference between
  a merge conflict in a `.unity` scene or `.prefab` being resolvable and not:
  those files are enormous auto-generated YAML with unstable ordering, git's
  line-based merge cannot do anything sensible with them, and without this the
  practical answer to a scene conflict is to pick a side and redo the other
  person's work.

  Registered as a mergetool rather than a merge driver, on purpose. A driver
  runs automatically on every merge in every repository, and one that cannot
  find its executable breaks the merge; a mergetool is invoked deliberately
  with `git mergetool` and is inert until asked.

  Unity Hub installs editors side by side, so the newest one carrying the tool
  wins — sorted as versions rather than strings, because a string sort puts
  `2022.3.9f1` after `6000.0.58f1`.

### Fixed

- **A package winget cannot read the version of was reported as `failed`.**
  `Google.CloudSDK` is one — `winget list` shows it without a version number,
  so winget declines to upgrade it and says `--include-unknown` would force it.
  Nothing has gone wrong there: the SDK updates itself through `gcloud
  components update`, and overriding that would put two installers on one
  package. It reports `skipped` with a reason now, instead of a red line on
  every run for something behaving exactly as intended. `Ubisoft.Connect` is in
  the same category and gets the same treatment.

## [1.7.0]

### Added

- **`Zoom.Zoom.EXE`** joins the `apps` group. Note the id: winget publishes
  both `Zoom.Zoom` and `Zoom.Zoom.EXE`, the same product in two installer
  flavours. The copy already on this machine came from the EXE manifest, so
  naming the other one would have installed a second Zoom beside it instead of
  upgrading the one that is there — confirmed by the dry run reporting
  `would-upgrade 7.0.6` rather than `would-install`.

## [1.6.0]

### Added

- Packages, all of them chosen to keep the two platforms in step now that a
  Linux bootstrap exists alongside this one: `MikeFarah.yq` next to `jq`,
  `GoLang.Go`, and `Microsoft.OpenJDK.21` — Microsoft's build rather than
  Oracle's, since it is the same OpenJDK sources with no click-through licence
  and matches what the Linux side gets from `default-jdk`.

### Changed

- **Python moves from 3.12 to 3.14**, the newest stable line rather than the
  one the machine happened to have. `Python.Launcher`, already in the manifest,
  is what makes that safe: `py` picks between whatever is installed, and a
  project pinned to an older minor keeps working through `py -3.12`. Note that
  changing the id does not remove the old version — nothing here ever
  uninstalls — so 3.12 stays on disk and simply stops being upgraded.
- The release workflow is now `release-windows.yml`, alongside a
  `release-linux.yml`, since this repository releases each platform separately.

## [1.5.0]

### Added

- **A daily unattended run**, registered as a Windows scheduled task by a new
  schedule phase. This is what the rest of the tool was built for: every phase
  reports `current` when it changed nothing, so a daily run costs almost
  nothing and its log is only worth reading on the days it is *not* all
  `current`. Configured under `Schedule` in the manifest — time, task name, log
  directory, retention — and disabled either with `Enabled = $false` or, for a
  single run, `-SkipSchedule`.

  Logs go to `%LOCALAPPDATA%\windows-bootstrap\logs`, one file per day, pruned
  past `KeepLogDays`. Pruning happens on every run rather than only when the
  task changes, or a machine whose task is already correct would never clean up
  — which is every machine after the first run.

  The task runs as you, interactively, elevated, so nothing needs a stored
  credential; registering it therefore needs one elevated run, and an
  unelevated run reports the step as `skipped` with the reason rather than
  failing. `StartWhenAvailable` means a machine that was asleep at the trigger
  time catches up instead of silently missing the day, and the battery settings
  are deliberate: "only when plugged in" is how a laptop goes months without
  ever running this.

  The path to PowerShell is chosen carefully, and `(Get-Command pwsh).Source`
  is specifically *not* it. Where PowerShell came from the Store that resolves
  to `C:\Program Files\WindowsApps\Microsoft.PowerShell_7.6.5.0_x64__…`, a path
  with the version in it — the folder is renamed on the next update and the
  task then fails silently at 04:20 with nobody watching. It is the same shape
  as the versioned Oh My Posh MSIX directory the shell phase already works
  around. The task points at the WindowsApps execution alias, the Program Files
  install, or System32's `powershell.exe`, in that order — all of which stay
  put.
- `-SkipSchedule`, for symmetry with `-SkipShell` and `-SkipMpv`.
- `Schedule` joins the manifest sections checked at load and in CI.

## [1.4.0]

### Added

- **`Hashicorp.Terraform`** joins the `dev` group. The plain id, not `.Alpha`,
  `.Beta` or `.RC` — winget publishes all four and they share the `terraform`
  moniker, so it is worth being explicit that a routine update run should never
  pull a prerelease.
- **Two more mpv scripts**, chosen by looking at what the popular mpv config
  packs actually ship rather than from memory:
  - **chapterskip** — press `Ctrl+s` during an opening and it fast-forwards to
    the next silence, which is where an OP almost always ends. Deliberately not
    automatic: nothing is skipped unless you ask, which is the right default
    for a script that guesses. Taken from `dyphire/mpv-scripts` rather than the
    original `po5/chapterskip` — same lineage, but that one has not been
    touched since 2022 while this collection is actively maintained.
  - **auto-save-state** — `mpv.conf` already sets `save-position-on-quit`, but
    that only writes on a *clean* quit, so a crash or a killed process loses
    the position entirely. This re-saves periodically; the worst case becomes a
    minute of rewatching rather than starting the episode again.

  Note for anyone binding chapterskip themselves: it registers through
  `mp.register_script_message`, so `input.conf` needs `script-message
  skip-to-silence`. The script's own header comment says `script-binding`,
  which silently does nothing.

### Changed

- uosc stays as the on-screen UI, and that is a deliberate re-check rather than
  inertia. Measured against the alternatives: uosc 3.4k stars and last pushed
  days ago, ModernZ 1.2k and three months, ModernX 761 and seven. They all
  replace the OSC, so it is one or the other — and uosc is both the most
  capable and the most actively maintained. The `#!` menu entries in
  `input.conf` are a uosc convention, so switching would mean rewriting those
  too.

## [1.3.1]

### Fixed

- **1.3.0 shipped with the `Shell` section missing from `packages.psd1`
  entirely.** The whole shell phase — Nerd Font, Oh My Posh themes, PowerShell
  modules, the profile, execution policy, Windows Terminal — died on
  `The property 'Shell' cannot be found on this object`. An edit to the
  neighbouring `Mpv` block had taken the section that followed it along too.
  The section is restored unchanged.

  Two things let it through, and both are now closed. `Import-PowerShellDataFile`
  succeeds on a manifest that is short an entire section, so nothing objected
  until a phase 400 lines later tried to read it — and every verification run
  after that edit happened to pass `-SkipShell`, so the one phase that reads it
  was never exercised.

### Added

- **The manifest is checked for its required sections at load**, right after
  the import, instead of failing later with a StrictMode property error that
  names the consuming line and says nothing about the manifest. A missing
  section now stops the run immediately with the sections it wanted, the ones
  it found, and the path it read.
- The release workflow performs the same check, so a manifest short a section
  cannot be published.

## [1.3.0]

### Added

- **mpv is put on your `PATH`.** Its installer writes `mpv.exe` under Program
  Files and adds nothing to `PATH`, so `mpv file.mkv` from a prompt did not
  work even after a successful install. The mpv phase now appends the directory
  it actually resolved the player in to the **user** `PATH` — never the machine
  one, which would need elevation and is not this tool's to edit. Set
  `AddToPath = $false` in the manifest's `Mpv` section to opt out.

  The registry write is deliberately not the one-liner. Reading `PATH` through
  `[Environment]::GetEnvironmentVariable` *expands* it, so `%USERPROFILE%\bin`
  comes back as a literal path; writing that back both freezes every such entry
  to what it meant at that moment and downgrades the value from
  `REG_EXPAND_SZ` to `REG_SZ` for everything afterwards. The damage is silent
  and only surfaces later, on a machine whose profile directory moved. So the
  raw value is read with `DoNotExpandEnvironmentNames`, appended to, and
  written back with its original value kind. Verified on a real `PATH`
  containing `%USERPROFILE%\.dotnet\tools`, which survived unexpanded.

  Comparison ignores a trailing separator, so a re-run reports `current`
  instead of growing a duplicate entry. A `WM_SETTINGCHANGE` broadcast tells
  already-running shells to re-read the environment — without it a terminal
  opened *after* the change still inherits Explorer's stale copy and the entry
  looks like it did not take. The broadcast is best-effort: if it fails, the
  registry write, which is the part that persists, has already happened.

## [1.2.0]

### Added

- **Two mpv scripts.** `autoload` builds a playlist from the rest of the
  directory when a file is opened — without it the uosc playlist menu bound in
  `input.conf` is always empty, because nothing else ever puts anything in a
  playlist. `memo` is a recently-played menu that detects uosc and renders
  inside it. Both are single Lua files on the existing stamped download path.
- **`mpv/script-opts/autoload.conf`**, deployed to `%APPDATA%\mpv\script-opts\`,
  which is the only place mpv looks for a script's configuration. It restricts
  playlists to one media type, keeps images out, and ignores sample clips and
  in-progress downloads.
- PowerToys **Command Not Found** is imported from `profile.ps1`. PowerToys
  normally writes that import into the profile itself, fenced between two
  GUID-carrying comment lines — which cannot survive a managed profile, since
  the redeployed file replaces it and the replacement carries the "managed by"
  marker, so there is no `.bak` either. Declaring it here makes it survive.
- Packages: `Anthropic.Claude`, `Rufus.Rufus`, `OBSProject.OBSStudio`,
  `qBittorrent.qBittorrent`, `Ubisoft.Connect`.

### Changed

- **The four mpv add-ons are no longer pinned.** They now resolve the newest
  release tag (uosc) or commit (thumbfast, autoload and memo, none of which
  publishes releases or tags) on every run. This is desktop config on an
  interactive machine, where staying current beats reproducibility.

  Unpinned is not unversioned: the resolved value is still written to a stamp
  file, so a run that finds nothing new downloads nothing and the summary
  reports a real `0f711de -> a3c91b2`. An unreachable GitHub reports `current`
  with `(could not reach GitHub to check for newer)` rather than failing.
  `-SkipUpgrade` skips the lookup for anything already installed. The `autoload`
  lookup is narrowed to `TOOLS/lua/autoload.lua`, since tracking every commit to
  mpv itself would re-download a byte-identical script several times a week.

  Four near-identical install blocks collapsed into one loop over manifest data,
  which is what made the pinning question answerable in the manifest rather than
  in code.
- **Node moves from `OpenJS.NodeJS` to `OpenJS.NodeJS.LTS`, and `Pins` is now
  empty.** The pin existed because a hand-installed 24.x lived outside winget,
  where "install if missing" would have added 26.x alongside it. When that copy
  was later uninstalled the pin outlived what it protected: it went on refusing
  to install Node *and* on reporting a version that described nothing on disk.
  A pin is hands-off in both directions by design, so it cannot notice that the
  world moved. The LTS channel enforces the same rule upstream and needs no
  maintenance. Prefer a channel that encodes the rule; pin only when no id does.

### Removed

- `RaspberryPiFoundation.RaspberryPiImager`, superseded by Rufus for writing
  bootable media. Note what removal does and does not do: the manifest is the
  list of what this script *manages*, so a copy already installed stays exactly
  where it is and simply stops being upgraded. Nothing here ever uninstalls.

### Fixed

- **The whole mpv phase was skipped on machines where mpv was installed.** The
  probe was `Get-Command mpv`, which answers "can I type mpv at a prompt" — a
  different question. `shinchiro.mpv` is a plain installer, not one of winget's
  shimmed portable packages: it writes its exe under Program Files and adds
  nothing to `PATH`, nor a shim under `%LOCALAPPDATA%\Microsoft\WinGet\Links`.
  So a run reported `missing` while `winget list` reported a version, and the
  config, uosc and thumbfast were never deployed. `Update-SessionPath` could not
  help — there was nothing in the registry `PATH` to pick up. A new
  `Resolve-MpvExe` asks the installer instead: `PATH`, then `InstallLocation` on
  the uninstall keys, then the well-known directories.
- **PowerShell modules were re-downloaded on every run.** `Install-Module -Force`
  does not mean "make sure it is there", it means "fetch and write it again
  regardless". The check now runs inside the target edition — PS7 and 5.1 have
  different module paths, so one session's view says nothing about the other's —
  and installs only what is missing or behind. An unreachable gallery no longer
  counts as a failure when the module is present and past its floor.
- **A script passed to a child PowerShell lost every double quote.** Windows
  PowerShell 5.1 wraps a native-command argument in quotes without re-escaping
  the double quotes inside it, so `-Command` with a script string silently
  corrupts it and the child then fails to parse. It fires only when 5.1 is the
  *parent* — the invocation the README recommends — and not from a PowerShell 7
  parent, which makes it easy to miss. The child script is handed over as a file
  now; `-File` has no quoting rules to get wrong.
- **Anything a child process wrote to stderr ended the whole run.** Redirecting
  stderr into the output stream turns it into `NativeCommandError` records, and
  this script runs under a `Stop` error preference, so one stderr line from
  winget or a module install terminated the run instead of being reported as a
  failed step. Both call sites now drop to `Continue` for the duration of the
  native call only; output is still captured and the exit code still decides.
- **One versionless registry key would end the whole run.** The
  externally-managed scan read `DisplayVersion` straight off every matching
  uninstall key, and under `Set-StrictMode -Version Latest` a missing property is
  a *terminating* error, not a blank string. It stayed invisible because every
  entry then present happened to carry a version. The scan now requires a
  `DisplayName` before counting a key as real, reads values through a
  StrictMode-safe helper, and reports `version not recorded` instead of an empty
  gap.
- **Oh My Posh themes were reported as changed on every run.** The sync ran
  `Copy-Item -Force` unconditionally and then declared `installed`, so every
  theme file was claimed as a change by a run that changed nothing — which makes
  the summary useless for spotting the run that *did* change something. Source
  and destination are now compared on name, length and modification time, and
  only stale files are copied.
- **The release archive never contained `windows/mpv/`.** 1.1.0 shipped the mpv
  phase but staged only the top-level files, so a downloaded release on a machine
  with mpv installed reported the package as installed and then died copying a
  source file that was not there. Nothing caught it because every test run was
  from a git checkout, where the directory is always present.

## [1.1.0]

### Added

- **mpv, set up properly rather than just installed.** `shinchiro.mpv` joins the
  `apps` group, and a new phase deploys `%APPDATA%\mpv\`: `mpv.conf`
  (`gpu-next` on `d3d11`, `profile=high-quality`, `hwdec=auto-safe`, and a large
  cache tuned for network playback), `input.conf` (sane bindings plus the uosc
  menu on right-click), **uosc** (a real UI in place of the minimal built-in
  controller) and **thumbfast** (hover-preview thumbnails on the seek bar, which
  uosc picks up automatically).

  Both downloads are recorded in a stamp file, so a re-run that finds the wanted
  versions in place does nothing rather than re-fetching. The configs follow the
  profile's rule: replaced freely if this script wrote them, copied to `.bak`
  first if you did.
- `-SkipMpv`, for symmetry with `-SkipShell`.

### Fixed

- **`Set-ExecutionPolicy` could kill the entire run after doing its work.** It
  writes a *non-terminating* error when it succeeds but a more specific scope
  still wins. Under a `Stop` error preference that promotes to terminating — and
  it fires whenever the session was started with `-ExecutionPolicy Bypass`, which
  is what the README tells you to do with a freshly downloaded copy. The step now
  judges by re-reading the resulting policy rather than by the absence of a
  message.
- **`Update-SessionPath` discarded the caller's `PATH`.** It rebuilt the whole
  variable from the registry, silently dropping anything the calling session had
  added to its own process `PATH`. It merges now.

### Changed

- Profile and mpv config deployment share one `Deploy-ManagedFile`, so every
  managed file follows the same rule about backing up hand-written copies.

## [1.0.3]

### Fixed

- **A loop variable silently overwrote the tool's own directory.** The script
  kept its own path in a script-scoped variable, and an unrelated `foreach` over
  registry hives 300 lines later wrote to that same name — PowerShell variable
  names are case-insensitive, and an unscoped assignment writes to the enclosing
  scope. The profile path became a registry path, `Get-Content` dispatched to the
  registry provider, and the run died complaining about a `-Raw` parameter on an
  unrelated line. Every sibling path is now resolved once, up front.

### Added

- Every line shows what a package moves *to*, not just where it is, so a preview
  says what you are agreeing to.
- The release workflow walks the AST of every shipped script and fails if a loop
  variable shadows a script-scoped one. Nothing catches that by reading: it
  parses, and both halves look correct in isolation.

## [1.0.2]

### Fixed

- **`$PSScriptRoot` is empty while parameter defaults are evaluated** when an
  advanced script — one carrying `[CmdletBinding()]` — is launched with `-File`.
  The script threw before its first line, and only under `-File`, which is the
  invocation the README recommends for a downloaded copy. Paths are resolved in
  the body now, never in the param block.

### Added

- The release workflow launches the script with `pwsh -File` and checks that it
  can actually start, not merely parse.

## [1.0.1]

### Fixed

- **The Mark of the Web broke the download path outright.** Windows marks every
  file extracted from a downloaded archive as internet content, and the default
  `RemoteSigned` policy refuses to run a marked script. The script now unblocks
  its own directory during preflight and reports how many files it cleared. It
  cannot clear the mark from the file you are trying to *start*, so the README
  leads with `Unblock-File`.
- The deployed profile is unblocked after the copy, since `Copy-Item` carries the
  mark across.

### Changed

- Documentation is standalone: the README, the comment-based help and this
  changelog no longer assume you can see the rest of the repository.

## [1.0.0]

### Added

- `bootstrap.ps1` — one command that both builds a fresh machine and updates an
  existing one, working out per package which it is doing.
- `packages.psd1` — the manifest, sorted by who owns each piece of software:
  winget packages it installs and upgrades, pinned packages it leaves alone in
  both directions, and software owned by another installer that it only detects
  and reports.
- `-WhatIf` and `-Confirm` throughout, via `SupportsShouldProcess`.
- `-Groups`, `-SkipUpgrade`, `-SkipShell`, `-Silent`, `-IncludeUnknown`,
  `-ListGroups`, `-ShowVersion`.
- Shell setup: Nerd Font, Oh My Posh themes, PowerShell modules for both
  editions, the profile, execution policy, and a Windows Terminal settings merge
  that patches two keys instead of overwriting the file.

### Fixed

- The Nerd Font check looked only in `%WINDIR%\Fonts`, so it reinstalled the font
  on every run — `oh-my-posh font install` writes to the per-user store when not
  elevated.
- `PATH` is refreshed from the registry after the install phase, so a package
  installed at the top of a run is visible to a check at the bottom of it.
- winget reports "nothing to do" as a *failure* exit code with the reason only in
  the text, which turned clean runs into walls of red.
