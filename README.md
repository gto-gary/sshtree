# sshtree

A terminal UI for browsing, connecting to, and editing hosts in
`~/.ssh/config`. Originally written in Python, rewritten in Go with [Bubble Tea](https://github.com/charmbracelet/bubbletea),
[Bubbles](https://github.com/charmbracelet/bubbles), and
[Lip Gloss](https://github.com/charmbracelet/lipgloss).

Instead of hand-editing `~/.ssh/config` and running `ssh <alias>` from
memory, `sshtree` gives you an easy to use, live, grouped, searchable list of your hosts
with one-key connect. Where you can add, edit, and delete, while leaving the rest of
your file (comments, spacing, quirky formatting) untouched.

![sshtree demo: grouped host list, live reachability dots, search, and the add-host form](assets/demo.gif)

## Features

- **Grouped, searchable host list** — hosts nest by `--` in their alias
  (`srv--nas--x` → group `srv` > subgroup `nas` > host `x`), with a live
  reachability dot per host and mouse or keyboard navigation.
- **Connect, record, sftp, scp** — `ssh` to a host directly, optionally
  logging the session to a file, drop into an `sftp` prompt, or copy a file
  in either direction with a real file picker.
- **Add / edit / clone / delete hosts** — a form with dedicated
  Hostname/User/Port fields, a scrollable list of any other `ssh_config`
  directive, and a searchable picker for common directive names.
- **Non-intrusive edits** — comments, formatting, and untouched directives
  are preserved exactly on save; only what you actually change gets
  rewritten.
- **Automatic backup** — snapshots `~/.ssh/config` before the first write
  in any run, saved to `$XDG_CONFIG_HOME/sshtree/backups/` (defaults to
  `~/.config/sshtree/backups/`), or to a folder of your choice via
  `SSHTREE_BACKUP_DIR` (see [Backing up to another
  folder](#backing-up-to-another-folder)).
- **Mouse support** — click a row to select it, double-click a host to
  connect, click a group to expand/collapse, scroll to move the list.
- **Single static binary** — no runtime dependencies.

## Requirements

- Go 1.24.2+ to build from source (nothing extra needed to just run the
  binary once built)
- macOS or Linux (anywhere `ssh`/`sftp`/`scp` and a terminal are available)

## Installation

Pick one of the following:

- **Install script (simplest):**

  ```sh
  curl -fsSL https://raw.githubusercontent.com/gto-gary/sshtree/main/install.sh | sh
  ```

  This downloads the latest release for your OS and architecture, verifies
  its checksum, and installs it to `~/.local/bin`. Set
  `SSHTREE_INSTALL_DIR` to install somewhere else, or `SSHTREE_VERSION`
  (e.g. `v0.1.0`) to install a specific release.

- **Or download a prebuilt release manually:**

  Grab the archive for your platform from the [Releases
  page](https://github.com/gto-gary/sshtree/releases), then:

  ```sh
  tar -xzf sshtree_<os>_<arch>.tar.gz
  mv sshtree ~/.local/bin/   # or any other directory on your PATH
  chmod +x ~/.local/bin/sshtree
  ```

- **Or build from source, then place it on your `PATH` yourself:**

  From the root directory of this repo:

  ```sh
  go build -o sshtree ./cmd/sshtree
  ```

  Then put the resulting `sshtree` binary somewhere on your `PATH` (e.g.
  `~/.local/bin/`).

- **Or install it directly into your Go bin directory:**

  ```sh
  go install ./cmd/sshtree
  ```

### Updating

If you used the install script, run it again. If you downloaded a
release manually, download the newer release and repeat the steps above. If you built from source, pull new code, rebuild, and
replace the binary.

### Uninstalling

Delete the binary from wherever you put it.

## Usage

Run `sshtree` from any shell. By default it reads and writes
`~/.ssh/config`; use `--config` to point it at a different file instead:

```sh
sshtree --config ~/.ssh/config.work
```

| Key | Action |
|---|---|
| `↑`/`k`, `↓`/`j` | Move selection |
| `Enter` / `Space` | Connect via `ssh` (on a host) or expand/collapse (on a group) |
| `R` | Connect and record the session (see [Recording a session](#recording-a-session)) |
| `f` | Drop into an `sftp` prompt on the selected host |
| `s` | Copy a file to/from the selected host via `scp` |
| `a` | Add a new host |
| `e` | Edit the selected host |
| `c` | Clone the selected host into a new one |
| `d` | Delete the selected host (asks for confirmation) |
| `r` | Refresh reachability checks for all hosts |
| `/` | Focus the search box |
| `Escape` | Clear the search filter and return focus to the list |
| `q` / `Ctrl+C` | Quit |

Click a row to select it, double-click a host to connect, click a group to
expand/collapse it, or scroll the wheel to move the selection.

### Searching

Press `/` to focus the search box, then type to filter the list live:

- Plain text matches against alias, hostname, user, and port.
- `extra:yes` or `extra:no` matches hosts by whether they have any directives
  beyond Hostname/User/Port.
- `status:up`, `status:down`, or `status:unknown` matches by live
  reachability (`reachable`/`unreachable`/`checking` also work).

Press `Enter` to jump back into the filtered list, or `Esc` to clear the
filter and return to the full list.

### Adding or editing a host

Press `a` to add a new host, or `e` to edit the one currently selected.
Move between fields with `Tab`/`Shift+Tab` or `↑`/`↓`:

1. Fill in the **alias** (required) and any of **Hostname**/**User**/**Port**
   you need, leave a field blank to omit that directive entirely. An empty
   **Port** defaults to `22`.
2. To add anything else (`ProxyJump`, `IdentityFile`, and so on), tab to the
   **`+ Add parameter`** button and press `Enter`. A new row appears with a
   directive-name field, a value field, and a **`✕`** button to remove it
   again.
3. On the directive-name field, press `Enter` to search a list of common
   directive names, or just type your own, either way works the same.
   Fill in the value field next to it.
4. When you're done, tab to **Save** and press `Enter`, or **Cancel** to
   discard your changes. `Esc` also cancels from anywhere in the form.

### Copying a file

Select a host and press `s` to open the copy form. Move between fields and
buttons with `Tab`/`Shift+Tab` or `↑`/`↓`:

1. Fill in the **local path** yourself, or tab to **`Browse...`** and press
   `Enter` to pick one with a real file picker, it can navigate both up
   and down freely, not just downward from where it starts.
2. Fill in the **remote path**.
3. Tab to **`Upload →`** and press `Enter` to send the local file to the
   host, or **`← Download`** to pull the remote file down. **Cancel** (or
   `Esc` from anywhere in the form) backs out without copying anything.

### Recording a session

Select a host and press `R` to connect via `ssh` while logging the entire
terminal session (everything printed to your screen, not just what you
type) to a file. Under the hood, `sshtree` execs the `script` command
wrapped around `ssh <alias>` — `script -q <path> ssh <alias>` on
macOS/BSD, `script -q -c "ssh <alias>" <path>` on Linux — so recording
starts the moment the connection opens and ends when you disconnect.

The log is written to `~/Documents/sshtree/<alias>-<timestamp>.log`, where
`<timestamp>` reflects the moment recording starts (format
`YYYYMMDDTHHMMSS`, e.g. `myhost-20260919T143012.log`). The `~/Documents/sshtree/`
directory is created automatically if it doesn't already exist.

### Reconnecting with the up arrow

Since `sshtree` execs `ssh`/`sftp`/`scp` directly, your shell history only
ever shows "ran `sshtree`", so the up arrow just reopens the picker instead
of recalling the actual command. To make it recall the real command
instead, add this to your shell rc file and reload your shell:

```sh
# ~/.zshrc
eval "$(sshtree --shell-init zsh)"
```

```sh
# ~/.bashrc
eval "$(sshtree --shell-init bash)"
```

No file to find or path to hardcode — the shell integration is built into
the binary itself. This defines a shell function named `sshtree` that
shadows the installed binary for interactive use: it runs `sshtree
--print-only`, then runs the real `ssh`/`sftp`/`scp` command itself
afterward, recording it in your shell history. Use `command sshtree` to
bypass it if you need the plain installed command directly.

## Data files

| Path | Purpose |
|---|---|
| `~/.ssh/config` | The source of truth. Read on every screen refresh, written on every save. |
| `$XDG_CONFIG_HOME/sshtree/history.json` | `{alias: {count, last_used}}` (defaults to `~/.config/sshtree/history.json`). |
| `$XDG_CONFIG_HOME/sshtree/backups/config-<timestamp>` | Snapshot of `~/.ssh/config` taken before the first write each run (defaults to `~/.config/sshtree/backups/`). See [Automatic backup](#features). |
| `~/Documents/sshtree/<alias>-<timestamp>.log` | Recorded session logs (from `R`). See [Recording a session](#recording-a-session). |

### Backing up to another folder

Set `SSHTREE_BACKUP_DIR` to save backups somewhere else, such as a
cloud-synced folder (Google Drive, OneDrive, Dropbox, iCloud Drive) or a
network share. For example, Google Drive on macOS:

1. Create the folder once (in Finder, or with `mkdir`):

   ```sh
   mkdir "$HOME/Library/CloudStorage/GoogleDrive-you@gmail.com/My Drive/sshtree-backups"
   ```

2. Point sshtree at it in `~/.zshrc`:

   ```sh
   export SSHTREE_BACKUP_DIR="$HOME/Library/CloudStorage/GoogleDrive-you@gmail.com/My Drive/sshtree-backups"
   ```

sshtree never creates this folder itself. If it's missing when a backup
is due (the sync app isn't running, the share isn't mounted, or you
haven't created it yet), the backup goes to the default location instead
and a warning is shown. Your edit is still saved. Creating it
automatically would risk putting backups on your local disk where the
synced folder or share should be.

## Known limitations

- **Doesn't follow `Include` directives** — only one file is read and
  written per run, so hosts pulled in via `Include` aren't visible unless
  you point `--config` directly at that file instead.
- **Grouping is alias-based** — grouping is purely a string convention
  (every `--`-separated segment of the alias becomes a nesting level), not
  a configurable taxonomy.
- **No Windows support** — relies on `syscall.Exec` and POSIX terminal
  semantics.

## License

[MIT](LICENSE)
