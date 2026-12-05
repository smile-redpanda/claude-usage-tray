# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Windows tray app showing the user's Claude plan usage (5-hour and weekly limits), plus a Claude Code status line
and a skill. Moved here from the `fintek` repository (`C:\ekk\repositories\fintek`, where it was `src/usage_tray/`).
Remote: `https://github.com/ekkSoft/claude-usage-tray`. No tests or lint config.

- `.venv` (Python 3.14) with `requirements.txt` installed. Run with `.venv\Scripts\pythonw.exe tray_app.py` from the
  repo root. Both scripts run directly (no package, no `-m`).
- The desktop shortcut "Claude Usage Tray" starts it from this folder. After changing `tray_app.py`, restart it: stop
  the running `pythonw.exe ... tray_app.py` processes, then start it again.
- `build_exe.ps1` builds `dist\ClaudeUsageTray.exe` with PyInstaller (icon in `assets/`).

## tray_app.py

- Every 5 min a background thread fetches `https://api.anthropic.com/api/oauth/usage` (undocumented; what Claude
  Code's /usage uses) with header `anthropic-beta: oauth-2025-04-20` and the Claude Code login token from
  `<config folder>\.credentials.json` → `claudeAiOauth.accessToken`. **Never print or log the token.** It saves
  `{updatedAt, accountFolder, fiveHour: {percentUsed, resetsAt}, weekly: {...}}` to
  `C:\Users\USER\.claude\usage-watch.json`.
- 401 / missing token → `UsageLoginNeededError`: the label shows a `🔑 Log in` button (and the tray menu an item)
  that opens a console running `claude auth login` for the selected account; the user signs in themselves.
- 429 → wait the server's `Retry-After`. Fetching every 60 s got it rate limited for 9+ hours: keep ≥ 5 min.
- Label (tkinter, borderless, topmost, bottom-right above the taskbar, dragged only by the "⠿" grip at the text row's left end, right-click → Hide / Quit), top to
  bottom: a weekly-limit-left bar in 7 day segments (Claude orange #d97757, the partly used day white); a 7-day segment bar for how much SHOULD be left (time until the weekly reset:
  whole days only, in gray: the day in progress and empty parts are not drawn; `SegmentBar`); the text row
  "⚡ 081% (03%)  ⏳ 03h43m (06m)  FIN"; a blue time-left bar and the usage-left bar, both in 5 segments (an hour / 20% each)
  (1 px gaps within each bar pair).
  Numbers have a fixed length so the width never changes; each text sits in a fixed-size slot frame
  (`put_in_slot` / `set_slot_text`); leading zeros are drawn gray (`LeadingZerosGrayText`). No drop yet → gray
  "(00%)" / "(00s)" placeholders. Drop time is 2 digits + s/m/h.
- Two display modes: the label above is "maximize"; clicking its time ("⏳ 02h11m (06m)") switches to "minimize",
  a round mini clock (`MiniClock`, drawn by `draw_mini_clock_image` with PIL at 4x and shrunk; the parts that never
  move are cached in `draw_mini_clock_background`). It looks like a stopwatch: a Claude orange case and a gray bezel,
  both lit from above, a face lighter in the middle, a muted dark gray crown with grip lines at 3 o'clock
  (a band that follows the dial's edge, `MINI_CLOCK_CROWN_*`), tapered needles under an orange hub (no glass shine: it hurt
  readability). Colors and sizes
  are the `MINI_CLOCK_*` constants; the window is 10% wider than tall (room for the crown). Corners are see-through with
  `-transparentcolor`, which is all or nothing, so the outline can't fade and there is no shadow. Full circle = the
  5-hour window: hour + 10-minute ticks, long blue needle = time left (a faint blue track follows it from 12
  o'clock), short needle (always green) = usage left (full turn = 100%), the account name letter-spaced on the face
  above the hub like a watch brand (red when signed out); a small chronograph-style sub-dial at 6 o'clock
  (`MINI_CLOCK_SUB_DIAL_*`; two small needles and a hub on a plain dark disc, no rim or ticks) shows the other window (the week under the 5-hour dial and the other way round, its
  needle colors say which). Whichever dial shows the 5-hour window also gets a hairline blue needle (the time needle's blue) per other
  (not selected) account whose 5-hour window is still running (`MINI_CLOCK_OTHER_ACCOUNT_NEEDLE_COLOR`), shaped like a
  stopwatch's seconds hand (`draw_other_account_needle`): drawn over the main needles, reaching past the time needle's
  tip, with a hollow counterweight ring on the tail side, so it still shows when it lies right on the time needle; its time
  left from its latest `fiveHourResetsAt` in `usage-history.jsonl` (a window's reset time never moves until it
  resets; after that the next window starts only with that account's next message, so it's left out). Drag it from anywhere; a click without dragging on the
  name opens `AccountPanel` (above the clock); on the sub-dial it swaps the big dial and the sub-dial (5-hour
  window ⇄ week); on the crown or anywhere else it goes back to the full label (hand cursor over the crown, the
  sub-dial and the name). Week on the big dial: full circle = 7 days, day + 6-hour ticks, long
  gray needle = time left until the weekly reset (how much SHOULD be left), short Claude orange needle = weekly
  usage left (the weekly bars' colors). Saved as
  `clockMode` ("5h" / "week") in the settings.
  Resting the pointer on the clock for 0.5 s (`MINI_CLOCK_GRAPH_HOVER_DELAY_MS`) shows the usage history graph
  above it (the same `UsageHistoryGraph`); not over the crown or the sub-dial; a click or a drag hides it.
  Switching keeps the bottom-right corner; the mode is saved as `displayMode` ("full" / "mini") in the settings.
- Each successful fetch also appends a line to `~/.claude/usage-history.jsonl` (`at`, `accountFolder`,
  `fiveHourPercentUsed`, `fiveHourResetsAt`; kept 24 h). Hovering over the "⚡ 081% (03%)" text or the usage-left bar
  pops up `UsageHistoryGraph` above the label: 5-hour usage left over the last 10 h (two windows), one column per
  fetch in the usage colors, gaps > 10 min left empty, dashed blue lines at window resets, a blue "expected" line per window (even pace:
  100% left at its start to 0% at its reset, drawn up to now) with a dark blue area under it
  (`HISTORY_GRAPH_EXPECTED_AREA_COLOR`), both behind the columns: where they show above the columns, usage is running ahead of the pace (overlapping windows are a glitch of a fetch right at a reset: the one fewer
  fetches reported is dropped), hours along the bottom.
- Accounts: the default login (`~/.claude`) plus extra ones from `~/.claude/usage-tray-settings.json`
  (`defaultAccountName`, `extraAccounts` [{name, folder}], `selectedAccountName`). The user's: "fin"
  (fin.eakalak@gmail.com, `~/.claude`) and "dev" (dev.eakalak@gmail.com, `~/.claude-dev`, i.e. `CLAUDE_CONFIG_DIR`).
  Tray menu → Account picks one or adds one. On the label the selected account's (upper-case) name is a button (red
  unless logged in); it opens `AccountPanel` above the label: click a row to select it (closes the panel); per account a button by its
  login state (`read_login_state`, from `.credentials.json` expiry times only: `expiresAt` / `refreshTokenExpiresAt`,
  in ms): "in" → "Log out" (console running `claude auth logout`), "expired" (access token ran out, refresh token
  still good, or the last fetch got 401) → "Renew" (hidden `RENEW_LOGIN_COMMAND`: `claude -p` with a model that
  doesn't exist, so Claude Code renews the token first and then stops, sending nothing; `claude auth status` does NOT
  renew, it only marks the token expired). While it runs the row says "renewing…"; if the token is still expired
  afterwards the saved login was turned down: "can't renew: log in again" + "Log in" and a notification, until the
  credentials file changes. "out" → "Log in" (console running `claude auth login`); all with that account's `CLAUDE_CONFIG_DIR`. An
  account not used in Claude Code for hours shows "expired": its token lasts ~8 h. Each row also shows
  the time left in that account's 5-hour window from its latest line in `usage-history.jsonl` ("1h 25m left" / "n/a", right-aligned).
  Cross-check (`find_suspicious_account_pairs`): two accounts whose latest entries have the same 5-hour % and reset
  time (within a minute), or the same email, get an orange "⚠ … the numbers may be wrong (same login in both?)"
  alert under the rows: different accounts never match, so one was likely fetched with the other's login.
  Under the rows (and in the tray menu) "Log out all & log in again" (`open_relogin_all_window`), behind an OK /
  Cancel box (Cancel default): it writes `~/.claude/usage-tray-relogin-all.cmd` and runs it in one console: `claude
  auth logout` for every account, then per account a pause ("make sure claude.ai in the browser is signed in as
  <email>": the login takes whichever account the browser has, which is how two accounts end up sharing one) and
  `claude auth login`, each with its `CLAUDE_CONFIG_DIR`. The emails are read before logging out.
  The
  email comes from `.claude.json` (no token in it). Snapshots of another account (by `accountFolder`) are ignored.
- Tray menu → "Keep 5-hour window running": a check mark per account (`keepWindowRunningAccounts` in the settings).
  A thread (`keep_windows_running_forever`, every 60 s) looks at each checked account's latest `fiveHourResetsAt` in
  `usage-history.jsonl`; once that is 1 min past (or there is none) it runs, hidden, `claude -p hi --model haiku
  --tools "" --strict-mcp-config --no-session-persistence` as that account (its `CLAUDE_CONFIG_DIR`, from the empty
  folder `~/.claude/keep-window-running`), which starts the next window, then, 60 s later (fetched at once it still showed
  no window), fetches that account once so the new reset time is known (the selected account: via `fetch_now_event`). At most one try per account per 10 min; skipped
  when signed out. Each try is logged to `~/.claude/usage-tray-keep-window-running.log`. The user switches it off
  before sleeping; while the PC sleeps nothing runs anyway.
  On the mini clock a small alarm bell at 9 o'clock (`MINI_CLOCK_BELL_*`, drawn under the needles) shows it for the
  selected account (green on, gray off); clicking it (spot "bell" in `mini_clock_spot_at`) switches it.
- Tray icon shows the 5-hour % (green < 70, orange ≥ 70, red ≥ 90). Notifications once per 5-hour window at 70%
  and 30 min left (remembered in `~/.claude/usage-tray-shown-warnings.json`). Single instance via a named mutex.
  System DPI awareness (per-monitor made it land on the second monitor); placement corrections are logged to
  `~/.claude/usage-tray-placement.log`.

## status_line.py

Claude Code status line (`~/.claude/settings.json` → `statusLine`, `refreshInterval: 60`): prints
`⏳ 3h43m · 5h 9% · wk 0%` from `usage-watch.json`. It ignores the `rate_limits` on stdin (stale per session).

## skills/check-usage

The source of the user-level skill installed at `~/.claude/skills/check-usage/` (answers "how much usage is left?"
from `usage-watch.json`). After editing it here, copy it there again.

## Verifying changes

The user wants changes verified before they are called done: run the app (or a small script that builds
`FloatingUsageLabel` / `UsageTrayApp` with a fake `fetch_live_usage_snapshot`), check the label with
`PIL.ImageGrab` (call `ctypes.windll.shcore.SetProcessDpiAwareness(1)` first or the grab misses), then restart the
real app.
