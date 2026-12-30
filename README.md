<p align="center">
  <img src=".github/art/icon.png" width="96" height="96" alt="ente-import-watchdog icon" />
</p>

<h1 align="center">Ente Import Watchdog</h1>

<p align="center">
  Automatic macOS crash recovery for large <a href="https://ente.com/">Ente Photos</a> desktop imports and Google Takeout migrations.<br />
  Watches Ente's log for renderer crashes, clears hung helper processes, keeps your Mac awake, and relaunches Ente so its upload queue resumes untouched.
</p>

<p align="center">
  <a href="https://github.com/AlejandroAkbal/ente-import-watchdog/blob/main/pyproject.toml">
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square" alt="Python 3.10+" />
  </a>
  <a href="https://github.com/AlejandroAkbal/ente-import-watchdog/blob/main/ente_import_watchdog.py">
    <img src="https://img.shields.io/badge/macOS-Only-111827?style=flat-square" alt="macOS only" />
  </a>
  <a href="https://github.com/AlejandroAkbal/ente-import-watchdog/blob/main/pyproject.toml">
    <img src="https://img.shields.io/badge/Dependencies-Zero-059669?style=flat-square" alt="Zero third-party dependencies" />
  </a>
  <a href="https://github.com/AlejandroAkbal/ente-import-watchdog/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-15803D?style=flat-square" alt="License: MIT" />
  </a>
</p>

<p align="center">
  <img src=".github/art/preview.png" width="800" alt="Ente Import Watchdog four-step crash recovery loop on macOS showing ente.log render-process-gone detection and automatic relaunch log output" />
</p>

## Why large Ente Photos imports stall

Large desktop imports into [Ente Photos](https://ente.com/), such as multi-gigabyte Google Takeout migrations, can trigger Chromium renderer crashes (`render-process-gone: crashed` or `render-process-gone: killed`) inside the Electron desktop app. When that happens, the window can stay open and unresponsive while uploads stop. Reopening Ente usually lets the app resume from its own pending upload queue.

`ente-import-watchdog` automates that restart loop on macOS without touching your Ente account, upload queue, local files, albums, or metadata.

## Quick start on macOS

Start your import in the Ente Photos desktop app first, then run the watchdog in a terminal.

Run directly with [uv](https://docs.astral.sh/uv/) (one command, no manual clone):

```bash
uvx --from git+https://github.com/AlejandroAkbal/ente-import-watchdog ente-import-watchdog
```

Or clone and run with Python 3.10+ (standard library only, zero external packages):

```bash
git clone https://github.com/AlejandroAkbal/ente-import-watchdog.git
cd ente-import-watchdog
python3 ente_import_watchdog.py
```

Preview planned actions without killing or launching Ente:

```bash
python3 ente_import_watchdog.py --dry-run
```

Press `Ctrl-C` to stop the watchdog cleanly once your import finishes.

### Requirements

- macOS with default system utilities (`open`, `pgrep`, `pkill`, `caffeinate`)
- Python 3.10 or newer
- Ente Photos desktop app installed at `/Applications/ente.app` as `Ente` (see Troubleshooting if the app name or bundle path differs)

## Comparison with manual workarounds and alternatives

| Approach | Detects Electron renderer crashes | Detects full process exit | Keeps Mac awake | Setup | Touches Ente upload queue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ente-import-watchdog`** | Yes (`render-process-gone`) | Yes (`pgrep`, 15s grace) | Yes (`caffeinate -dimsu`) | One terminal command | Never |
| **Ente Desktop alone** | No (stalls on hung window) | No (manual relaunch) | No | Built in | Native |
| **[Ente CLI](https://github.com/ente/ente)** | Not applicable | Not applicable | No | CLI binary | Exports only (does not import photos) |
| **macOS `launchd` `KeepAlive`** | No (main process stays alive) | Yes | No | Custom plist file | Never |

## How recovery works

1. On startup, if `~/Library/Logs/ente/ente.log` exists, the watchdog seeks to the end of the file so existing lines already logged do not trigger a restart on launch. If Ente is not running, it launches `open -a Ente` unless `--no-launch-on-start` is set.
2. While running, it keeps macOS awake with `caffeinate -dimsu -w <watchdog-pid>` (unless `--no-caffeinate` is set) and polls every `3.0` seconds.
3. It watches new log output (following inode changes and file truncation across log rotation) for two crash markers:
   - `render-process-gone: crashed`
   - `render-process-gone: killed`
4. It also checks `pgrep -f /Applications/ente.app`. If the process is absent for `15.0` continuous seconds, it triggers a restart.
5. Before restarting, it checks `--restart-cooldown` (`20.0` seconds by default) to prevent rapid restart loops.
6. During a restart, it clears stale app and helper processes (`pkill -9` by default, or `SIGTERM` with `--no-force-kill`), waits `5.0` seconds, runs `open -a Ente`, and waits `15.0` seconds of post-start grace.

## CLI options

Run `python3 ente_import_watchdog.py --help` to inspect all flags. Every default below matches `ente_import_watchdog.py`:

| Option | Default | Description |
| :--- | :--- | :--- |
| `--app-name` | `Ente` | Application name passed to `open -a`. |
| `--app-process-pattern` | `/Applications/ente.app` | Pattern passed to `pgrep -f` and `pkill -f` to detect and clear the main app process (see Known limits before overriding). |
| `--app-helper-pattern` | `ente Helper` | Pattern passed to `pkill -f` to clear hung Electron helper processes (see Known limits before overriding). |
| `--ente-log` | `~/Library/Logs/ente/ente.log` | Path to the Ente desktop log file to tail. |
| `--watchdog-log` | `~/Library/Logs/ente-import-watchdog.log` | Path where watchdog status lines are appended. |
| `--poll-interval` | `3.0` | Seconds between log and process checks. |
| `--restart-cooldown` | `20.0` | Minimum seconds between consecutive restarts. |
| `--restart-delay` | `5.0` | Seconds to wait between killing stale processes and launching Ente. |
| `--post-start-grace` | `15.0` | Seconds to sleep immediately after launching Ente. |
| `--missing-process-grace` | `15.0` | Seconds Ente must stay missing before restarting after a full process exit. |
| `--no-force-kill` | `false` | Send `SIGTERM` instead of `SIGKILL` (`-9`) when clearing stale Ente processes. |
| `--no-caffeinate` | `false` | Skip starting `caffeinate -dimsu` to keep macOS awake. |
| `--no-launch-on-start` | `false` | Do not launch Ente at startup if it is not already running. |
| `--dry-run` | `false` | Log planned `pkill` and launch actions without killing or opening Ente. |

### Common examples

```bash
# Use SIGTERM instead of SIGKILL when clearing hung processes
python3 ente_import_watchdog.py --no-force-kill

# Increase cooldown if Ente crashes repeatedly on a corrupt file
python3 ente_import_watchdog.py --restart-cooldown 60

# Write audit logs to the current directory and watch a custom Ente log path
python3 ente_import_watchdog.py --ente-log /path/to/ente.log --watchdog-log ./watchdog.log

# Allow normal macOS sleep and skip launching Ente on startup
python3 ente_import_watchdog.py --no-caffeinate --no-launch-on-start
```

## Logs and audit trail

Watchdog activity prints to stdout and appends to `~/Library/Logs/ente-import-watchdog.log`:

```text
[2026-12-30T14:00:02] Watchdog starting
[2026-12-30T14:00:02] Watching Ente log: /Users/you/Library/Logs/ente/ente.log
[2026-12-30T14:00:02] Writing watchdog log: /Users/you/Library/Logs/ente-import-watchdog.log
[2026-12-30T14:00:02] Upload queue will not be modified
[2026-12-30T14:00:02] Keeping system awake with caffeinate
[2026-12-30T14:14:40] Restarting Ente: renderer crash detected in log
[2026-12-30T14:14:45] Starting Ente
```

## Safety and what this tool does not do

`ente-import-watchdog` only observes process state and `ente.log`, then kills and reopens the desktop app when a crash or exit occurs. It does not:

- Upload files or interact with Ente's API or account credentials
- Automate or click inside the Ente UI
- Read, edit, reset, or delete Ente's upload queue (`upload-status.json`)
- Move, rename, or delete local photos or Google Takeout archives
- Patch or modify the Ente application bundle

Run the watchdog only while an import is active. By default it uses `pkill -9` because a crashed Electron renderer can leave an unresponsive window that ignores `SIGTERM`; pass `--no-force-kill` if you prefer `SIGTERM`.

## Troubleshooting

**The watchdog starts but never restarts Ente.** Check that Ente writes renderer crash lines to `~/Library/Logs/ente/ente.log`:

```bash
grep 'render-process-gone' ~/Library/Logs/ente/ente.log | tail
```

**Ente restarts too frequently.** Raise the restart cooldown above the default `20.0` seconds (note that default restart delay plus post-start grace already takes `20.0` seconds):

```bash
python3 ente_import_watchdog.py --restart-cooldown 60
```

**Ente is installed under a different app name or bundle path.** Pass `--app-name` together with a bracketed `--app-process-pattern` (the `[E]` prevents `pgrep -f` and `pkill -f` from matching the watchdog's own command line):

```bash
python3 ente_import_watchdog.py --app-name "Ente Photos" --app-process-pattern "/Applications/[E]nte Photos.app"
```

## Known limits

- **macOS only.** Relies on `open`, `pgrep`, `pkill`, `caffeinate`, and macOS `~/Library/Logs/` paths. Windows and Linux are not supported.
- **Silent freezes are not detected.** If Ente stalls without exiting and without logging `render-process-gone: crashed` or `render-process-gone: killed`, the watchdog will not restart it.
- **Manual quit triggers a relaunch.** If you quit Ente yourself while the watchdog is running, it restarts Ente after `--missing-process-grace` (`15.0` seconds). Stop the watchdog with `Ctrl-C` first.
- **Exact `ente` executable kill.** During cleanup, the script also runs `pkill <signal> -x ente` in addition to `--app-process-pattern` and `--app-helper-pattern`.
- **Custom process pattern flags can self-match.** Passing a literal `--app-process-pattern` or `--app-helper-pattern` on the command line puts that string into the watchdog's own argv, so `pgrep -f` and `pkill -f` match the watchdog process itself. Leave both flags at their defaults, or use a character-class bracket such as `"/Applications/[E]nte Photos.app"` to avoid literal self-matching.
- **Resume depends on Ente Photos.** The watchdog assumes Ente can resume its own pending upload queue on launch; it cannot recover a corrupt queue or bypass upload errors on specific files.

## Development

Verify syntax and run a local dry run:

```bash
python3 -m py_compile ente_import_watchdog.py
python3 ente_import_watchdog.py --dry-run
```

## License

[MIT](LICENSE)
