# found-issues

Issues noticed outside the current task scope. Format: `- [status] YYYY-MM-DD path:line — symptom (suggested: fix)`. Statuses: `open`, `deferred`, `fixed`.

Maintained automatically by Claude. See <https://github.com/AltDoug/found-issues> for docs.

- [open] 2026-10-30 ManicEmu/ManicEmu/Sources/Business/RetroAchievements/Views/RetroAchievementsListCell.swift:202 — item widths come from env.container.contentSize, the pattern that made iPhone Duo game-list covers overlap (84 pt side safe-area inset on the outer screen); same in SkinSettingsView.swift:504, LibretroCoverSearchView.swift:159, SymbianDeviceView.swift:121; not yet seen on device (suggested: open each page on the folded Duo, switch to effectiveContentSize where items overlap) (manual: needs an on-device look on the folded iPhone Duo)
- [open] 2026-10-31 wanda-msg watch cursor race — two sessions running `~/.claude/bin/wanda-msg watch --thread iphone --until-message` share ~/.claude/state/wanda-cursor/iphone.tmp; one watcher exits 1 with "mv: …/iphone.tmp: No such file or directory" (2026-10-31, Duo Playtest vs ReSkate Night) (suggested: write the cursor via mktemp per process + atomic mv, or per-session cursor files) (decide: Fix in agent-config [per-process temp cursor] or rule that only one session per thread may watch?)
