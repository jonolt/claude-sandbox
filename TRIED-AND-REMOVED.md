# Tried and removed

Approaches that were implemented or tested and then dropped, with the reason – so they are
not tried again without new information. Newest topic first.

---

## Sandbox colours in the terminal tab (claude-box-start, Dec 2026)

**Goal:** while a sandbox session runs, give the Konsole tab a striking look (the colours of a
Konsole profile `claude-sandbox-session`, created by the user) and restore the tab's own look
on exit.
**Constraint:** must not require Konsole's setting *"Enable the security sensitive parts of the
DBus API"* (`[KonsoleWindow] EnableSecuritySensitiveDBusAPI` in konsolerc) – enabling it lets any
host program type into any Konsole tab.
**Result:** removed entirely. Only the title marking (below, "What stayed") was kept.

Tested on Konsole 26.08.3 (Arch/CachyOS), `Built-in` profile, tab title format `%d : %n`.

| # | Approach | Result | Why dropped |
|---|----------|--------|-------------|
| 1 | OSC 50 `Profile=claude-sandbox-session` (commit a93ff55) | no effect | OSC 50 only sets single profile *properties*; a `Profile=` key is ignored. |
| 2 | D-Bus `org.kde.konsole.Session.setProfile` (commit 830a7e7) | refused | Gated by the security-sensitive DBus setting since Konsole/Gear 25.12 (MR !1123; Yakuake bug 513428). |
| 3 | OSC 50 `ColorScheme=<scheme of the sandbox profile>` (commit 30146dd; what Konsole's own `konsoleprofile` does) | no effect, also when typed by hand (`printf '\e]50;ColorScheme=BlackOnLightYellow\a'`) | Konsole 26.08.3 accepts only cursor properties via OSC 50 (commit 67f1f225 "Vt102: Only accept cursor commands", backport f18710cf; KDE bug 528418). 26.08.2 still worked. No setting to re-enable it. |
| 4 | OSC 11 / OSC 10 (set default background / text colour, colours read from the scheme's `.colorscheme` file), reset with OSC 111 / OSC 110 | set works, **reset does not** | OSC 111/110 are ignored by Konsole 26.08.3 – the tab stays red after exit. |
| 5 | as 4, but restore by setting OSC 11/10 explicitly to the colours of the tab's own profile scheme (`Built-in` → Breeze) | not adopted | Brittle: guesses the "old" colours from files (the tab's runtime colours may differ), only background/text change (palette, font etc. not), and any program inside the sandbox can send OSC 11 itself. Not worth it. |
| 6 | OSC 34 (Konsole tab colour), `printf '\e]34;#c00000\a'` | set works, **cannot be cleared** (`\e]34;\a` and `\e]34;none\a` do nothing) | Tab would stay coloured after the session. |
| – | Turning on the security-sensitive DBus API, then approach 2 | not done | Constraint above. |

### Other findings worth keeping

- **Read-only D-Bus calls are not gated:** `Session.profile` and `Session.tabTitleFormat 0` work
  without the setting (tested). Use `qdbus6` (package `qt6-tools`).
- **OSC 30 in Konsole sets the tab title *format*** (`_localTabTitleFormat`), not just the shown
  text. Undo it by sending the old format back (e.g. `%d : %n`); an empty OSC 30 is not a reset.
- **Konsole ignores the xterm title stack** (`CSI 22;0t` push / `CSI 23;0t` pop). Other terminals
  (xterm, VTE, kitty, foot, WezTerm, Alacritty) support it.
- **The window title shows the active tab's title** in Konsole; with one tab the tab bar is hidden.
- **Working alternative for a full profile** (not implemented): start the sandbox in its own tab
  or window with the profile, e.g.
  `konsole --new-tab --profile claude-sandbox-session -e claude-box-start PROJECT`.
  Nothing to restore – the tab closes with the session (messages at exit vanish with it).

Research: three independent web searches (Dec 2026). They could only use search-result
excerpts (KDE sites were not reachable from the sandbox), so code-level details are second-hand;
the table rows above are confirmed by hand tests.

### What stayed (claude-box-start)

- Title `🔒 SANDBOX – <project>` via OSC 0 (window title) and OSC 30 (Konsole tab title).
- `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` so Claude Code does not overwrite it.
- On exit: Konsole gets its old tab title format back via OSC 30 (read via D-Bus beforehand,
  else from the profile file, else `%d : %n`); other terminals pop the title with `CSI 23;0t`.
