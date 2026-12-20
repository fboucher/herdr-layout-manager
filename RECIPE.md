# Layout Manager

A full-window layout browser and two-way git sync manager for your personal Herdr layouts. Point it at any git repository (a GitHub `owner/name`, HTTPS/SSH URL, or local path) to see every local and remote layout as preview cards with sync states, inspect included mods/themes/files in a detail pane, and pull, push, switch to, or auto-sync layouts across machines while keeping a collapsible live terminal drawer in the footer.

![Layout Manager](preview.png)

## What you see

The layout uses your active Herdr theme (no hardcoded theme, so it follows light and dark appearances) on a `chrome` background, arranged top to bottom in three bands:

1. **Top bar** (`52px` high, `chrome` background, window-draggable, `18px` horizontal padding, `12px` gap):
   - Left: bold `14px` `"Layout Manager"` title (`foreground`).
   - Next to it, either:
     - **Display mode:** a `26px` rounded pill (`max-width: 320px`, `border` outline) showing the configured repo (shortened from GitHub URLs, or `"Choose a repository"`), a single-line status summary (`dim` text, or `blocked` for errors) showing total layouts, counts per sync state, conflict count when auto-sync is on, and time since last check, followed on the right by `24px` pill chips for **Open on GitHub** (shown for GitHub HTTPS URLs), **Auto-sync: on / off** (`working` tint when active), **Refresh** (labeled **Sync now** when auto-sync is on, `…` while busy), and **Gallery** (always shown at the far right, opens `https://herdr.dev/gallery/`).
     - **Edit mode** (shown automatically when no repository is set yet): a `28px` text input (`background` fill, `accent` border, placeholder `"owner/name, a GitHub URL or a git address"`), an active **Save** chip, a **Cancel** chip (when a repo was already set), and the **Gallery** chip on the right.

2. **Main stage** (fills remaining height, `1px` `border` horizontal divider that highlights `accent` on hover/drag when the terminal drawer is open):
   - **Body** (`weight: 1`, horizontal row with a `1px` `border` resizable vertical divider):
     - **Left card grid (`list`)** (`min: 330px`, `background` fill):
       - When no repo is set or while loading/errored with no data: a centered empty state (`30px` padding, `520px` max width) explaining the repository format and git auth.
       - When loaded: a `42px` filter strip (`16px` horizontal padding, `6px` gap) with five count chips (`24px` tall, `12px` radius): **All** (`accent`), **Changed** (`blocked`), **Only here** (`working`), **On GitHub** (`accent`), and **In sync** (`done`).
       - Below the filters: a vertical-scrolling wrapping card grid (`12px` gap, `16px` side/bottom padding). Column count adapts to pane width (`floor((width - 20) / 304)`, minimum `1`). Each card (`surface` fill, `10px` radius, `12px` padding, `1px` `border` or `accent` border when selected) displays a `16:10` preview thumbnail (`background` fill, `6px` radius, or `"No preview"`), a header row with bold `13.5px` title and an `18px` rounded status pill (`26` hex-alpha tinted background + matching tone text), and a `34px`-tall two-line clipped description (`11.5px`, `17px` line height).
     - **Right detail pane (`detail`)** (`460px` wide, `min: 300px`, `max: 720px`, `chrome` background):
       - With nothing selected: a `"How it works"` panel explaining Pull, Push, non-destructive syncing, and description sources (`layouts/<name>.md` or README table).
       - With a layout selected: a `48px` header with `15px` bold title, status pill, and `✕` close chip; a scrollable body (`16px` padding, `8px` gap) containing a `428 × 268px` preview thumbnail, full description, a wrapping row of `32px` action buttons (**Install from GitHub** / **Pull from GitHub** / **Overwrite my copy?**, **Push to GitHub**, **Use this layout**, and **View on GitHub**), inline busy or result feedback (`done` / `blocked` / `muted`), an **INCLUDED** metadata table (`Layout`, `Mod`/`Mods`, `Theme`/`Themes`, `Pictures`, `Files`), and — when files differ — a **DIFFERENT (N)** file list (up to 12 rows labeled `changed`, `not here yet`, or `not on GitHub`, plus `…and N more`).
   - **Collapsible terminal drawer (`terminal-drawer`)** (hidden by default, `260px` high, `min: 120px`, `background` fill): renders the active Herdr tab (`{ "tab": "active" }`) directly below the card browser.

3. **Footer strip** (`30px` high, `chrome` background, `12px` horizontal padding, `4px` gap, `11px` `dim` links):
   - **▸ Terminal** / **▾ Terminal** (`accent` when open), **⚙ Herdr settings**, and **‹ `<previous layout>`** (the layout immediately before Layout Manager in `ctrl-shift-l` order).

## How it behaves

- **Agent statuses:** Layout Manager does not display an agent list or status badges in its own UI; active terminals and agents live inside the collapsible bottom **Terminal** drawer when opened.
- **Sync states and card ordering:** Every non-shipped layout (`layouts/<name>.json` locally or on the remote default branch) is classified into one of four states, sorted in priority order then alphabetically by title:
  1. **Changed** (`differs`, `blocked` tone): exists on both sides with at least one differing file.
  2. **Only here** (`local`, `working` tone): exists in your Herdr home but not in the repository.
  3. **On GitHub** (`remote`, `accent` tone): exists in the repository but not installed locally.
  4. **In sync** (`same`, `done` tone): all bundled files match identically.
- **Clicks and hovers:**
  - Cards highlight to `raised` on hover; clicking selects a card (or deselects if already selected). Filter chips and buttons highlight on hover.
  - Clicking the repo pill opens the inline text input; pressing Enter or clicking **Save** stores the repository per machine (`localStorage`) and fetches it.
  - **Pull from GitHub** / **Install from GitHub** checks out only differing/missing files from `origin/<branch>` into your Herdr home without touching shipped files or deleting retired ones. On a `Changed` layout, the first click switches the button to **Overwrite my copy?** (`blocked` color) for 4 seconds; a second click confirms the overwrite.
  - **Push to GitHub** stages only differing/new files for that layout, optionally updates `manifest.txt` (if present in the repo) and appends a row to a bold-title layouts table in `README.md` (when pushing a new local layout), commits `"Add <name> layout"` or `"Update <name> layout"`, and pushes to the remote default branch.
  - **Use this layout** switches immediately to that layout. **View on GitHub**, **Open on GitHub**, and **Gallery** open the layout JSON, repository, or `https://herdr.dev/gallery/` in the default browser.
  - **Auto-sync** (off by default, persisted in `localStorage`) runs on startup, on **Sync now**, and every 10 minutes: it pulls `On GitHub` layouts, pushes `Only here` layouts, and compares FNV-1a fingerprints recorded the last time a layout was `In sync` (`lm.base`) to push or pull one-sided changes. Layouts modified on both sides (or never seen in sync on this machine) are never overwritten and are reported as needing a manual decision.
  - **▸ Terminal** toggles the bottom terminal drawer (`layout.toggle`). **⚙ Herdr settings** opens settings (`app.settings`). **‹ `<previous>`** switches back to the prior layout.
- **File watching and periodic refresh:** Adding, editing, or removing files under `<appHome>/layouts` (excluding `layouts/.state/`) automatically rescans local state. A timer fetches and refreshes every 10 minutes.
- **Key commands** (bindable in `keys.json` under `layout:layout-manager` or `global`):
  - `layout-manager.refresh`
  - `layout-manager.auto` / `layout-manager.auto:on` / `layout-manager.auto:off`
  - `layout-manager.select:<name>`
  - `layout-manager.filter:<all|differs|local|remote|same>`
  - `layout-manager.repo:<owner/name>`
  - `layout-manager.pull:<name>` (refuses to overwrite a `differs` layout; requires button confirmation)
  - `layout-manager.push:<name>`

## Built from

- **Layout tree (`layouts/layout-manager.json`):**
  - `root` (`column`, `title: "Layout Manager"`, `preview: "layouts/layout-manager.svg"`, `background: "chrome"`, `resizable: false`)
    - `bar` (`block`, `size: { px: 52 }`, `window_drag: true`, `mod: "layout-manager"`, `props: { part: "bar", repo: "" }`)
    - `stage` (`column`, `divider: { width: 1, color: "border", hover: "accent", active: "accent" }`)
      - `body` (`row`, `size: { weight: 1 }`, `divider: { width: 1, color: "border" }`)
        - `list` (`block`, `min: 330`, `mod: "layout-manager"`, `props: { part: "list" }`)
        - `detail` (`block`, `size: { px: 460 }`, `min: 300`, `max: 720`, `mod: "layout-manager"`, `props: { part: "detail" }`)
      - `terminal-drawer` (`block`, `hidden: true`, `size: { px: 260 }`, `min: 120`, `background: "background"`, `content: { tab: "active" }`)
    - `footer` (`block`, `size: { px: 30 }`, `mod: "layout-manager"`, `props: { part: "footer" }`)
- **Custom mod (`mods/layout-manager/`):**
  - `mod.json`: `{ "place": "none" }`
  - `main.js`: single `LayoutManager` `View` switching on `props().part` (`"bar"`, `"list"`, `"detail"`, `"footer"`). The `"bar"` instance owns the repo `InputState`, `nextCommand()` loop, `watchFolder` loop, and 10-minute `cx.timer.every` refresh timer. All four instances communicate via `shared`/`setShared` keys (`lm.repo`, `lm.auto`, `lm.editing`, `lm.data`, `lm.sel`, `lm.filter`, `lm.busy`, `lm.busyAt`, `lm.error`, `lm.msg`, `lm.confirm`).
- **Shipped mods used:** None (only the built-in `{ "tab": "active" }` terminal drawer).
- **`herdr` APIs and commands:**
  - Imports from `herdr`: `exec`, `props`, `shared`, `setShared`, `theme`, `appHome`, `readTextFile`, `writeTextFile`, `watchFolder`, `layouts`, `notify`, `run`, `checking`, `nextCommand`, `layout`, `window`.
  - Imports from `gpui-kit` / `gpui-base`: `View`, `div`, `image`, `v_flex`, `h_flex`, `InputState`, `Input`.
  - App commands called: `layout.toggle` (`terminal-drawer`), `app.settings`, `layout.switch`.
- **External programs run:**
  - `git` (with `--literal-pathspecs`, `--git-dir=<appHome>/layout-manager/<slug>.git`, `--work-tree=<appHome>`): `init --bare`, `rev-parse`, `config`, `ls-remote`, `fetch`, `symbolic-ref`, `reset`, `ls-tree`, `ls-files`, `status`, `hash-object`, `update-index`, `show`, `checkout`, `add`, `commit`, `push`.
  - `mkdir -p` / `rm -f` on Unix, or `cmd /c mkdir` / `cmd /c del /q` on Windows (for preview extraction and temporary index-staging files).
- **Art:** `layouts/layout-manager.svg` (`144 × 92` vector icon for Herdr's Settings layout picker).

## Watch out

- **Git work-tree trick and safety:** The cached git directory lives in `<appHome>/layout-manager/<slug>.git` with `core.bare = false` and `--work-tree=<appHome>`. Always pass explicit pathspecs (`-- <files>`) and `--literal-pathspecs` on every git command, and use mixed `git reset` (never `--hard`) so Herdr's own files and unrelated user data in `<appHome>` are never overwritten or deleted.
- **Remote-only previews:** A layout that only exists on GitHub has no local preview image yet. `scan()` extracts those preview images into `<appHome>/layout-manager/<slug>-previews/` using a separate `--work-tree` so cards can display them before the layout is pulled.
- **Shipped layouts and generated noise:** Read `<appHome>/installed.json` to skip shipped layouts (`layout:<name>`) and shipped mods, and filter out dotfiles, `node_modules`, `gpui-kit.d.ts`, `jsconfig.json`, and `backgrounds/desktop/` so auto-generated or per-machine files never cause false diffs or get pushed.
- **Windows command-line limits:** Chunk file lists passed to `git hash-object`, `git checkout`, and `git add` (`CHUNK = 120`) so layouts with large art/mod folders don't exceed Windows argument limits.
- **Stale busy lock across mod reloads:** Because `lm.busy` is stored in shared state, hot-reloading the mod while a git task is running would otherwise leave the UI stuck busy. Clear `lm.busy` on `"bar"` `init()` (when not `checking()`) and expire `lm.busyAt` after 3 minutes.
- **`checking()` guards:** Gate initial fetch, `watchFolder`, timer refreshes, and `setBusy` with `!checking()` so `herdr-app check` exits cleanly without spawning `git` or file watches.
- **Bundle discovery:** A layout's file bundle is inferred automatically from its JSON (`preview`, `toast`, `terminal_menu`, `link_handlers`, `theme` string or `{ light, dark }`, any nested `mod` property, any `mods/<name>/...` string, and relative image paths), plus `layouts/<name>.<ext>` and `layouts/<name>.md`. Files referenced only dynamically inside a mod's JS outside `mods/<name>/` won't be discovered automatically.
- **Setup assumptions:** Requires `git` on `PATH`. Pushing requires git `user.name`/`user.email` and non-interactive git credentials (`gh auth login`, SSH key, or credential manager). The target repository should store layouts in Herdr-home shape (`layouts/<name>.json`, `mods/<name>/`, `themes/<name>.json`), or be an empty repo ready for the first push.

## Done when

- `herdr-app check ~/.config/herdr-app/mods/layout-manager` exits 0 with no warnings.
- Switching to `layout-manager` displays the top bar, card grid, detail pane, and footer with no errors in `herdr-app status`.
- Entering a valid repository (e.g. `owner/repo` or an empty git repo) in the top bar persists it across reloads, scans local and remote layouts, and displays accurate counts and status pills (`In sync`, `On GitHub`, `Only here`, `Changed`).
- Clicking a card opens its preview, description, included file summary, and differing file list in the detail pane.
- Pulling a `Changed` layout requires a second confirmation click within 4 seconds; pulling an `On GitHub` layout installs it into `~/.config/herdr-app` and it appears in Herdr without a restart.
- Pushing a `Local` or `Changed` layout commits and pushes only that layout's differing files to the configured remote.
- Clicking **▸ Terminal** in the footer toggles the bottom active-tab drawer, and **‹ `<previous>`** switches back to the previous layout.
