# Pi Mixxx build facts (source of truth for the patch + CI)

- Installed package: mixxx 2.5.0 (Debian source package `mixxx_2.5.0+dfsg-3`; arm64 binary in the archive is the binNMU `2.5.0+dfsg-3+b1`)
- OS: Raspberry Pi OS 64-bit, Debian codename: trixie
- Arch: arm64
- Source pool: http://deb.debian.org/debian/pool/main/m/mixxx/
  - Files: `mixxx_2.5.0+dfsg-3.dsc`, `mixxx_2.5.0+dfsg.orig.tar.xz`, `mixxx_2.5.0+dfsg-3.debian.tar.xz` (SHA256 of both tarballs verified against the .dsc)
- Package origin: Debian archive (deb.debian.org), not the Raspberry Pi archive — Raspberry Pi OS arm64 pulls `mixxx` from Debian; archive.raspberrypi.com does not carry it.
- Debian packaging patches (`debian/patches/series`): `0001-disable_soundsourcem4a.patch`, `0002-desktop_file.patch`, `0004-remove_inappropriate_arm_flags.patch`, `0005-disable_soundproxy_test.patch` — **none touch `src/library`**, so our patch applies cleanly on top of them.
- Source tree verified after extraction (in `..\mixxx-src\mixxx-2.5.0`): `src/library/librarycontrol.cpp`, `src/library/librarycontrol.h`, `src/library/library.h` all present.
- Queried: 2026-07-08

> **Caveat:** Installed version 2.5.0 confirmed by user (SSH to the Pi was
> unavailable); Debian codename **trixie** inferred from archive contents —
> packages.debian.org/trixie/mixxx shows `2.5.0+dfsg-3`, and it is the only
> Debian release shipping a 2.5.0 build (bookworm has 2.3.3, sid/forky have
> 2.5.6). **Re-verify with `apt policy mixxx` on the Pi at deploy time
> (Task 7) before installing the built .deb.**

## Patch series (applied in this order by CI)

1. `usb-browse.patch` — touch browse + hold-to-eject (field-verified r8.1)
2. `pdb-corruption-hardening.patch` — PDB segfault fixes (field-verified r8.1)
3. `xdj-behavior.patch` — waveform EQ decoupling, loop from cue, Filter curve
   (shipped r9.1, awaiting field test). r23 (2026-08-14) also pins the overall
   waveform amplitude: `WaveformWidgetRenderer::onPreRender` sets `m_gain = 1.0`
   instead of reading `[ChannelN],total_gain`, so the channel gain/trim knob and
   replaygain no longer scale the waveform height — it is drawn at a fixed scale
   reflecting the track's content, like Pioneer hardware. total_gain still drives
   the audio path; the /2 EnginePregain compensation via `getGain()` is retained.
   Touches `src/waveform/renderers/waveformwidgetrenderer.cpp`.
   r36 (2026-09-24) raises `WaveformWidgetRenderer::s_waveformMaxZoom` from
   10.0 to 15.0 so the mouse wheel and the Overview-tab BROWSE encoder can
   zoom the waveforms out further (the encoder clamps to the same constant).
4. `library-ui.patch` (added 2026-07-11) — "Tracks visible in list" zoom
   preference (`[Library] VisibleRows`, default 8), rekordbox lists always
   open sorted by # ascending, Pioneer-style key traffic light vs the master
   deck (master = playing deck that started most recently; green = Camelot
   compatible; keys shown as note names), fixed rekordbox column set
   (#, Title, Artist, Key, Duration) with proportional widths filling the
   viewport (r13).
5. `xdj-hardware.patch` (added 2026-07-11, r14) — rekordbox-style red bar
   markers on the waveform beatgrid (importer anchors the grid on the first
   beat numbered "1"); controller auto-reconnect watchdog (PortMidi error
   counting + 5 s rescan/reopen of enabled devices, incl. plug-in after
   startup); DDJ-400 mapping jumps deck tempo to the physical fader position
   on track load (200 ms after load, then soft takeover resumes).
6. `search-osk.patch` (added 2026-07-12) — track Search tab replacing the
   Sampler tab. Adds `WSearchLineEdit::slotSetSearchText()` (sets text and
   re-runs the search, which `slotRestoreSearch()` does not) and
   `[Library],search_key_a..z` / `search_key_0..9` / `search_space` /
   `search_backspace` push controls, so the skin's on-screen QWERTY keyboard
   drives the native search box over the selected folder. Clearing reuses the
   existing `[Library],clear_search`. Touches `src/widget/wsearchlineedit.{h,cpp}`
   and `src/library/librarycontrol.{h,cpp}`.
7. `usb-force-eject.patch` (added 2026-07-12) — two-tier USB hold: at 5s a
   locked stick shows the explanatory banner and the hold continues; at 10s
   playing decks on that stick are stopped and the eject runs regardless.
   Also adds `[Library],load_blocked`, set by WTrackTableView when a load is
   silently rejected because the target deck is playing (skin shows
   "PAUSE DECK TO LOAD"). Touches `src/library/librarycontrol.{h,cpp}`,
   `src/widget/wtracktableview.cpp`.
8. `rekordbox-import-fixes.patch` (added 2026-07-17) — two upstream backports:
   (a) ANLZ cue/loop comments decoded as UTF-16**BE** (they were decoded LE,
   turning ASCII labels into CJK mojibake on the waveform; upstream
   d96cae92ca, fixes mixxx#14789); (b) PDB page header's row count is really
   a 13-bit `num_rows` + 11-bit `num_rows_valid` bitfield — the old
   `num_rows_small`/`num_rows_large` heuristic undercounted rows on pages
   with many small rows, so playlists imported with most/all entries missing
   (upstream 2144bf9075, PR mixxx#15745). Touches
   `src/library/rekordbox/rekordboxfeature.cpp`,
   `lib/rekordbox-metadata/rekordbox_pdb.{cpp,h}`.
9. `banner-overlay-transparency.patch` (added 2026-07-19, r20) — skin parser
   gains an optional `<TransparentForMouseEvents>true</...>` node on any
   widget, setting `Qt::WA_TransparentForMouseEvents`. The full-screen popup
   banner overlays use it so that showing a banner over the held USB button
   no longer sends the button a Leave event (WPushButton fakes a mouse
   release on Leave, which cancelled the 5-10s force-eject hold), and so
   visible banners don't swallow touches. Also bumps the banner clear timer
   2s -> 3s for readability. Touches `src/skin/legacy/legacyskinparser.cpp`,
   `src/library/librarycontrol.cpp`.
10. `headphone-gain-ceiling.patch` (added 2026-07-19) — raises the cue/PFL
    headphone gain ceiling from +14 dB to +30 dB (`[Master],headGain`). The
    DDJ-400 cue out (ch 3-4) maxed out far too quiet on the Pi; an aplay
    -6 dBFS bypass tone straight to hw ch 3-4 (Mixxx out of the loop) was
    loud and clean, exonerating the DAC/ALSA/format/PortAudio path and
    proving ~20 dB of clean headroom the +14 dB stage could not reach.
    Audio-taper pot, so unity stays at knob centre; only the top extends.
    Touches `src/engine/enginemixer.cpp`. If the physical HEADPHONES LEVEL
    knob is re-mapped to headGain, scale it to the new x31.6 max.
11. `hold-to-restart.patch` (added 2026-07-19) — keyboard-free recovery:
    holding either on-screen LOAD button for 7 s restarts Mixxx. The skin's
    LOAD buttons press `[Library],restart_hold_1/2` alongside
    `LoadSelectedTrack` (which still loads on press, unchanged);
    `LibraryControl` runs the hold with the same accelerating 250→80 ms
    flash as the USB eject hold (display control `[Library],load_flash_1/2`,
    0 normal / 1 flash-white), shows a `[Library],restarting` banner
    ("RESTARTING MIXXX…"), then `QProcess::startDetached`s a `/bin/sh`
    helper that survives the kill: `killall mixxx` (SIGTERM, clean library
    flush), up to 10 s wait, `killall -9` fallback, then relaunches with
    the original binary path + argv (quoted), exporting `DISPLAY=:0` if
    unset. Releasing before 7 s cancels; the first 600 ms never flash so
    normal load taps don't flicker. Only recovers *soft* hangs — if the Qt
    event loop is fully wedged the button can't fire (an external watchdog
    would be needed for that). Touches `src/library/librarycontrol.{h,cpp}`.
    Skin side (same release): `templates/load_button.xml` (2 states + new
    connections), `style.qss` (white flash + banner style), `skin.xml`
    (RestartingBanner overlay). **Dormant since r32**: the on-screen LOAD
    buttons were removed (they duplicated physical buttons and cost 220px of
    a 480px browse screen), so nothing presses `restart_hold_1/2` any more.
    The C++ side is left in place — it costs two controls and no work — and
    the cog menu's RESTART MIXXX reaches the same `triggerRestart()`.
12. `system-menu.patch` (added 2026-08-04) — on-screen settings menu behind a
    cog in the topbar. `LibraryControl` gains `[Library],menu_power`,
    `menu_restart`, `menu_disarm` (push, 1 on press / 0 on release) and the
    display controls `arm_power` / `arm_restart`, which drive the skin's red
    "TAP AGAIN TO …" button faces. First press arms, second commits; arming
    one option disarms the other, BACK and the cog press `menu_disarm`, and a
    5 s single-shot timer disarms both so a menu left open never leaves a live
    one-tap kill on screen. Restart reuses `triggerRestart()` from
    `hold-to-restart.patch` — one implementation, two entry points. Power off
    runs `systemctl poweroff || sudo -n poweroff || sudo -n shutdown -h now`
    via `QProcess` (logind/polkit normally grants a local session this with no
    sudo rule; the fallback is the same passwordless sudo the USB eject uses),
    showing `[Library],powering_off` and, if every route is refused,
    `power_off_failed`. Note `systemctl` returns 0 as soon as the job is
    queued, so exit 0 means "accepted", not "finished". Touches
    `src/library/librarycontrol.{h,cpp}`.
    Skin side (same release): new `settings.xml` panel template, `topbar.xml`
    (expanding `TabSpacer` + `SettingsCog`, so the cog pins to the corner and
    the tabs keep their rendered width), `skin.xml` (`SettingsOverlay` — the
    one overlay deliberately *not* `TransparentForMouseEvents`, which is what
    makes it modal — plus the two new banners and the `[Skin],show_settings`
    attribute), `style.qss`.

    Both CI workflows apply the series above. `publish-release.yml` had
    silently drifted, applying only patches 1-9 — releases cut from it shipped
    without the headphone gain ceiling or hold-to-restart. Resynced with
    `build-mixxx-deb.yml` in the same commit as this patch.
13. `perf-render-repaint.patch` (added 2026-08-13) — responsiveness pass over
    the hot paths the patches above introduced. No controls, no config keys,
    no observable behaviour change:
    * Waveform bar markers: the downbeat X list becomes a reused member
      instead of a QVector reallocated on every `draw()`; the two
      `drawPolygon()` calls per downbeat collapse into one reused
      `QPainterPath` filled with a single `drawPath()`; and `it - firstMarker`
      is computed once before the loop rather than per beat —
      `mixxx::Beats::const_iterator` is not guaranteed random-access, so
      `operator-` can degrade to an O(n) `std::distance()`, making that loop
      O(n²) per frame. The allshader/QOpenGL renderer gets the same iterator
      fix plus a `reserve()` on its downbeat vertex buffer.
    * Key traffic light: the refresh emitted `dataChanged` over the whole
      `rowCount() × columnCount()` rectangle on every deck play/pause and
      master-deck track change — i.e. continuously during a mix, through the
      sort/filter proxy, over playlists of thousands of rows. Only the Key
      column is invalidated now.
    * `KeyUtils::guessKeyFromText()` ran once per Key cell per repaint, and a
      second time in `roleValue()` for the displayed note name. Both share a
      memoized text→`ChromaticKey` hash on `XdjMasterKeyTracker`.
    * The visible-rows zoom and the fixed column layout both re-applied their
      derived values from inside `resizeEvent()`, and `setFont()` /
      `setDefaultSectionSize()` / `setColumnWidth()` each relayout the header
      and repaint the viewport. Both early-out when the derived numbers are
      unchanged, with explicit invalidation where the guard cannot see the
      change (a new base font, a newly loaded model).
    * The controller reconnect watchdog rescanned PortMidi + HID every 5 s
      *forever* when a controller was enabled in the preferences but absent.
      The first three attempts stay at 5 s so replugging still reconnects
      promptly, then the interval doubles to a 60 s ceiling and resets once
      everything enabled is open. Touches
      `src/waveform/renderers/waveformrenderbeat.{h,cpp}`,
      `src/waveform/renderers/allshader/waveformrenderbeat.cpp`,
      `src/library/basetracktablemodel.cpp`,
      `src/widget/wlibrarytableview.{h,cpp}`,
      `src/widget/wtracktableview.{h,cpp}`,
      `src/controllers/controllermanager.{h,cpp}`.
14. `usb-browse-one-tap.patch` (added 2026-08-13) — USB A/B navigates on the
    **first** press. The rekordbox device list only refreshes on activation, so
    a press on a freshly inserted stick used to kick off the async
    `QtConcurrent` device scan, return empty-handed, and do nothing visible;
    only a second press found the device. A press that cannot find its device
    now records the slot in `m_pendingUsb` and completes itself from the
    sidebar model's `rowsInserted`/`modelReset` signal when the scan lands. The
    retry deliberately does **not** re-prime the scan (that would restart it on
    every batch of inserted rows); a new press, an eject or a root restore
    supersedes the pending request; a 10 s single-shot timeout drops a request
    for a stick that never appears; and a pending request whose slot is already
    rooted is discarded rather than toggling the sidebar back off.
    Also stops discarding the tap that lands while a PDB parse is in flight —
    `activateChild()` queued behind a running parse used to be dropped with
    only a warning, which on a slow stick is seconds of UI that ignores you.
    The activation is stored as a `QPersistentModelIndex` and re-dispatched
    from `onTracksFound()` through the event loop, taken out of the queue slot
    *before* the future result is unwrapped so a failed parse releases it
    instead of wedging it. Touches `src/library/librarycontrol.{h,cpp}` and
    `src/library/rekordbox/rekordboxfeature.{h,cpp}`.
    Skin side (same release): `style.qss` only — button modernisation
    (consistent 3/4/8px radius tiers, `qlineargradient` fills so buttons read
    as moulded hardware, a dimmed border/inactive-chrome ladder, and a
    `:pressed` face on every button so a touch is acknowledged on touch-down
    instead of when the action lands). The Pioneer palette, the tab strip's
    proportions and the CDJ notch on `#WaveformInfo_Header` are unchanged.
    Note the `:pressed` rules for the USB, LOAD and sampler buttons are scoped
    to `[value="0"]`: a bare `:pressed` stays active for a whole hold and
    would outrank the `[value]` rules that drive the eject and
    hold-to-restart flashes, hiding them.
15. `beatgrid-ticks.patch` (added 2026-08-15, r24) — restyles the rekordbox
    beatgrid overlay from `xdj-hardware.patch` to the Pioneer CDJ/XDJ look.
    Every-beat marks become short ticks at the top and bottom edges instead of
    full-height lines, and the bar-start (downbeat) markers become thin red
    vertical bars top and bottom instead of large red triangles/arrows. Both
    the software (QPainter) and allshader (QOpenGL) renderers are changed in
    lock-step. Software: the top tick stays in `m_beats`, a new `m_beatsBottom`
    holds the bottom tick, and the downbeat `QPainterPath` draws `addRect`
    bars rather than triangles. Allshader: the top tick stays in `m_vertices`
    (so its `reserved`/`DEBUG_ASSERT` vertex count is unchanged), a new
    `m_beatBottomVertices` buffer holds the bottom tick (own draw pass, beat
    colour), and the two downbeat triangles become two rectangles (downbeat
    reserve doubles, 6→12 vertices per bar). Size is controlled by two named
    constants per renderer: `kBeatTickFraction` (tick/bar height as a fraction
    of the waveform height) and `kBarHalfWidth` (red bar half-width, px).
    Applied after `perf-render-repaint.patch`, on top of its batched
    `QPainterPath` / reused-member draw path. Touches
    `src/waveform/renderers/waveformrenderbeat.{h,cpp}` and
    `src/waveform/renderers/allshader/waveformrenderbeat.{h,cpp}`.
16. `jog-nudge.patch` (added 2026-08-17, r25) — two jog wheel nudge fixes on
    the DDJ-400.
    * **The side ring never scratches.** The stock mapping routes all three jog
      rotation messages — side `0x21`, platter `0x22` (vinyl on) and `0x23`
      (vinyl off) — to one `jogTurn()` that scratches whenever
      `[ChannelN],scratch2_enable` is set, with no regard for which part of the
      wheel moved. That flag outlives the touch: `scratchDisable()` does not
      clear it, it starts an alpha-beta ramp back to playback speed and only
      clears the flag once the rate settles within `1e-5` of target — and
      `scratchProcess()` starves that ramp while the wheel keeps moving
      (`m_lastMovement`, refreshed by every `scratchTick()`). So a side nudge
      in that window scratched the deck *and* held the window open, which is
      why it self-healed after a few seconds of leaving the wheel alone.
      `jogTurn()` now scratches only for CC `0x22` and only while the touch
      sensor (note `0x36`) says the platter top is held, tracked in the new
      `PioneerDDJ400.jogTouched` state — set *before* the loop-adjust early
      return, which fires on release as well as press and would otherwise
      strand the flag. A bend arriving while a stale scratch is still active
      calls `scratchDisable(deck, false)` first, so the nudge is not swallowed
      by `scratch2` driving the rate.
    * **Nudge response no longer depends on the audio buffer size.** The jog
      smoothing window was a `Rotary` moving average over a hard-coded 25
      *audio buffers* — ~125 ms at a 5 ms desktop buffer, but well over half a
      second at the Pi's buffer, and being a box filter it kept applying the
      nudge for that whole window after the hand stopped, so every beatmatch
      overcorrected. `RateControl::updateJogFilter()` now sizes the window from
      the real buffer duration (`kJogFilterWindowSeconds` = 60 ms, clamped to
      1..25 buffers) and normalises `jogSensitivity` against a reference
      1024-frame @ 44.1 kHz buffer (correction clamped to 0.5..2.0), so a
      detent shifts the track by the same amount at any latency. Both answer
      upstream `FIXME`s in `ratecontrol.cpp`. Recomputed only when the buffer
      size changes; `Rotary::setFilterLength()` allocates nothing (the vector
      is sized to `kiRotaryFilterMaxLen` in the constructor), and it now also
      clamps `m_iFilterPos` into the shortened window so no sample is written
      past its end. The mapping's `bendScale` — the per-detent sensitivity
      knob, and the one number to retune for feel — drops `0.8` → `0.4`.
    Touches `res/controllers/Pioneer-DDJ-400-script.js`,
    `src/engine/controls/ratecontrol.{h,cpp}`, `src/util/rotary.cpp`.
17. `load-returns-to-overview.patch` (added 2026-08-29, r26) — after a load
    that actually happened, the screen returns to the Overview tab, the way a
    CDJ puts the deck back in front of you once the track is on it. Until now
    every LOAD left you in Browse (or Search) and needed a second tap on the
    Overview tab. `WTrackTableView::loadSelectedTrackToGroup` writes 1 to
    `[Tab],overview` — the skin's WidgetStack trigger for the Overview page,
    the very control the Overview tab button writes, so the Browse/Search
    triggers are cleared by their existing `on_hide_select`. The write sits
    *after* every rejection path in that function, which is the whole point:
    a deck still playing the previous track takes the early return added by
    `usb-force-eject.patch` (raise `[Library],load_blocked`, show "PAUSE DECK
    TO LOAD") and never reaches it, so a refused load leaves the browser up
    with the banner and your place in the list rather than jumping the view
    away from something that did not happen. Same for an empty selection and
    for a row the model has no track for. Preview decks are excluded
    (`PlayerManager::isPreviewDeckGroup`) — previewing is a browsing action
    and must not throw you out of the browser. `[Tab],overview` is created by
    `LegacySkinParser` from the Overview `SingletonContainer`'s `trigger`
    attribute; skins that do not define it never create the control and
    `ControlObject::set()` on a missing key is a no-op, so this is inert
    outside Pioneered. Mirrors the existing `[Library],load_blocked` write a
    few lines above. Touches `src/widget/wtracktableview.cpp`.
    Skin side (same release, no patch needed): tapping the backdrop outside
    the settings panel now dismisses it. New `templates/settings_scrim.xml`
    (a transparent `#SettingsScrimArea` button pressing the same
    `[Skin],show_settings` toggle + `[Library],menu_disarm` pair as BACK),
    `settings.xml` (four of them fencing the panel — they also take over the
    centering `SettingsOverlay` did on its own), `style.qss` (clears every
    `WPushButton` face on `#SettingsScrimArea`, `[value="1"]` included: the
    scrims carry `show_settings` as their value, so they wear state 1 the
    entire time the panel is open). Fencing rather than one full-screen
    button behind the panel keeps the panel's own dead space inert — a tap
    that misses a button by a few pixels must not close the menu.
18. `rekordbox-playlist-order.patch` (added 2026-08-30, r27) — rekordbox
    playlists imported off a USB now keep their track order. `buildPlaylistTree`
    stored each entry keyed by rekordbox `entry_index` in a `QMap` (sorted by
    that key) but then read the entries back by looking up the synthetic indices
    `1..size` via `QMap::operator[]`, which is only correct when `entry_index` is
    exactly the contiguous set `{1..N}`. Real rekordbox exports write sparse and
    non-1-based `entry_index` values, so the lookup pulled tracks into the wrong
    slots — most visibly the trailing tracks of the device surfaced at the top
    of the playlist — and, because `QMap::operator[]` default-inserts on a
    missing key, injected phantom `track_id=0` rows for every index with no
    match. The loop now walks the inner `QMap` in its natural
    (`entry_index`-ascending) key order via `constBegin()`/`constEnd()` and hands
    out a fresh 1-based position, so it is correct for 0-based, 1-based, sparse
    or permuted `entry_index` and never materialises phantom rows. Only became
    visible once `rekordbox-import-fixes.patch` (8) fixed the PDB row count so
    playlists actually populate; before that they imported empty and the
    ordering weakness was hidden. Touches
    `src/library/rekordbox/rekordboxfeature.cpp`.
19. `rekordbox-unicode-paths.patch` (added 2026-09-14, r28) — the Mixxx half
    of "some tracks do not load". The reported file (`BASTI - La Mamá …mp3`)
    decodes cleanly (ffmpeg, CBR 320 kbps, ID3v2.3); what fails is *finding*
    it: the `á` makes the on-disk name depend on how the stick is mounted and
    on which Unicode normalisation form rekordbox wrote into `export.pdb`.
    The root-cause fix is in `pi/usb-mount.sh` (FAT sticks now mounted with
    `utf8=1`; without it the kernel names files in its default charset and
    the UTF-8 path from the PDB never matches, so `TrackDAO::addTracksAddFile`
    logs "File not found" and `loadSelectedTrackToGroup` silently drops the
    tap). This patch covers what Mixxx can do on its own: `insertTrack` in
    `rekordboxfeature.cpp` runs a non-ASCII path that does not exist as
    written through `resolveUnicodePath()`, which retries it in NFC and NFD
    (rekordbox on macOS writes decomposed names to FAT32 while the PDB string
    may be composed, or vice versa); ASCII paths never touch the disk. And
    `WTrackTableView::loadSelectedTrackToGroup` raises `[Library],load_missing`
    when the model has no loadable track for the row, which the skin shows as
    a "TRACK FILE NOT FOUND ON USB" banner (`LibraryControl` starts the shared
    banner timer and clears it, exactly like `load_blocked`). Touches
    `src/library/rekordbox/rekordboxfeature.cpp`,
    `src/widget/wtracktableview.cpp`, `src/library/librarycontrol.{h,cpp}`.
    Skin side: `skin.xml` banner + `style.qss`. Pi side: `pi/usb-mount.sh`,
    and `pi/update-pioneered.sh` now installs the `pi/` layer on every update
    so mount-script fixes actually reach the unit.
20. `wifi-settings.patch` (added 2026-09-14, r28) — WI-FI page in the
    settings menu, driven through NetworkManager's `nmcli`. New widget
    `src/widget/wwifipanel.{h,cpp}` (skin tag `<WifiPanel>`, registered in
    `LegacySkinParser::parseWifiPanel`, added to `CMakeLists.txt`) holds the
    dynamic part: status line with IP, up to N rows of networks (one per
    SSID, strongest first, CONNECTED / SAVED / OPEN / ENTERPRISE tags, signal
    bars), paging, and the password being typed. Every nmcli call is an
    async `QProcess` (a scan takes seconds; the GUI thread never waits),
    parsed from `-t --escape yes` output with a backslash-aware splitter,
    and retried through `sudo -n nmcli` when stderr says polkit refused.
    Connect is `nmcli -w 30 dev wifi connect <ssid> [password <pw>]` for
    saved, open and new networks alike; a failed attempt deletes the
    half-made profile so it cannot masquerade as SAVED, and a saved network
    whose stored password fails drops you into the password page with a
    hint. Tapping the connected network arms "TAP AGAIN TO FORGET" (5 s
    disarm, same pattern as POWER OFF). `LibraryControl` owns the controls
    (`wifi_open/back/rescan/prev/next/connect` presses, `wifi_page` and
    `wifi_entry` state) and forwards them to the bound panel via
    `Library::bindWifiPanel`, mirroring the search box; `menu_disarm` also
    closes the page so the cog always reopens on the main menu. The
    on-screen keyboard is generalised in `setupOnScreenKeyboard(prefix …)`:
    one control set per prefix (`search`, `wifi`), each with a one-shot
    `_shift` latch (drops on the shifted key's release), a `_symbols`
    latch, and punctuation keys named `_key_c<codepoint>` since the
    characters cannot name a ConfigKey. Both latches are TOGGLE-mode
    controls so a skin PushButton flips them per tap. `search_clear` joins
    `clear_search` so `keyboard.xml` can be one template. Touches
    `src/library/librarycontrol.{h,cpp}`, `src/library/library.{h,cpp}`,
    `src/skin/legacy/legacyskinparser.{h,cpp}`, `CMakeLists.txt`, plus the
    two new files. Skin side: `keyboard.xml` and `templates/kb_key.xml` are
    parametrised (`kb_prefix`, `kb_done_control`, `kb_done_label`; two faces
    per key bound to the shift latch; letter/symbol layers bound to the
    symbols latch), `search.xml` passes the search set (keyboard now 180f
    for 5 rows), `settings.xml` grows a WI-FI row (panel 354f) and wraps the
    menu in `SettingsMenuLayer` (hidden while `wifi_page`), new `wifi.xml`
    page, `style.qss` styles the page and the plain-Qt rows inside the
    panel by `QPushButton#WifiRow[rowstate=…]`.
21. `rekordbox-path-fallback.patch` (added 2026-09-14, r29) — the other half
    of "some tracks do not load", and the one that was actually biting.
    Patch 19 only covered a PDB/filesystem disagreement about Unicode
    *normalisation*; the field case was a FAT stick mounted without
    `utf8`/`iocharset=utf8`, where the kernel hands the accented character
    back in its default charset. No normalisation of the PDB name can equal
    that, so the load still did nothing. `pi/usb-mount.sh` fixes it at the
    mount (r28), but a stick mounted by anything else — an older
    `usb-mount.sh` that a partial update left in place, a desktop
    automounter, a hand-typed `mount` — still lands here. So after the exact
    path and both normalisations miss, `resolveUnicodePath()` lists the
    directory and matches on the name's *ASCII skeleton* (the name with every
    non-ASCII character removed): every mangling of an accent leaves the
    skeleton identical, so the file is found whatever the mount did to it,
    while a skeleton shared by two files — names differing only in accented
    characters — is refused rather than guessed. The listing is cached per
    directory and `thread_local`, so a whole stick in the wrong charset costs
    one `readdir` per folder instead of one per track and the concurrent
    per-device parse threads need no lock. A match logs a warning naming the
    mount fix, since needing it at all means the stick is still mounted
    wrongly. Touches `src/library/rekordbox/rekordboxfeature.cpp`.
22. `update-page.patch` (added 2026-09-14, r29) — SOFTWARE UPDATE in the
    settings menu: runs the on-Pi updater and shows its terminal output live,
    so the unit updates itself from the touchscreen. New widget
    `src/widget/wupdatepanel.{h,cpp}` (skin tag `<UpdatePanel>`, parsed by
    `LegacySkinParser::parseUpdatePanel`, added to `CMakeLists.txt`) runs
    `sudo -n /usr/local/bin/update-pioneered.sh --no-reboot`. The command is
    fixed in C++ rather than read from the skin deliberately: it runs as root
    and a skin is a folder of XML anyone can drop in. `-n` because nothing
    can answer a password prompt from there, so a missing sudoers rule fails
    at once with a readable message instead of hanging. Both streams are
    merged so the transcript reads as it would in a terminal; carriage
    returns become newlines so apt's progress lines stack rather than
    overwrite; ANSI escapes are stripped; `setMaximumBlockCount` caps the log
    so a long run cannot grow without bound on a 1 GB Pi; and `QScroller`
    makes it draggable, there being no wheel and no hitting that scrollbar
    with a finger. UPDATE is tap-again-to-confirm on the menu's existing 5 s
    disarm timer. While it runs, UPDATE and BACK are withdrawn; closing the
    page (or the whole menu) leaves the update running, and the destructor
    detaches from the process rather than killing it — a half-finished dpkg
    is much worse than a lost window. On success RESTART NOW appears, reusing
    the power-off ladder (logind, then passwordless sudo). Plumbing mirrors
    the Wi-Fi page: `LibraryControl` owns `[Library],update_*` and forwards
    to the panel bound via `Library::bindUpdatePanel`. One extra control,
    `menu_subpage`, is 1 while any sub-page is open, because a skin
    `Connection` drives a property from a single control and "menu hidden
    while Wi-Fi *or* update is open" would otherwise be two bindings fighting
    over `visible`. Touches `src/library/librarycontrol.{h,cpp}`,
    `src/library/library.{h,cpp}`, `src/skin/legacy/legacyskinparser.{h,cpp}`,
    `CMakeLists.txt`, plus the two new files. Skin side: new `update.xml`,
    `settings.xml` (SOFTWARE UPDATE row, panel 418f, menu now hides on
    `menu_subpage`), `style.qss`. Pi side: `pi/update-pioneered.sh` gains
    `--no-reboot` and installs itself to `/usr/local/bin/` — by temp file and
    rename, never a copy over itself, since bash reads a script as it runs
    and this script may *be* the one being replaced.

    Amended r30: `sudo -n` has two refusals of its own - `command not found`
    when the updater has never been installed at that path, and `a password
    is required` when the sudoers rule is missing - and both exit 1 with one
    line, exactly like an update that ran and failed. The page therefore
    ended at "UPDATE FAILED (exit 1)" for the only two problems a fresh unit
    actually hits; the readable message `-n` was chosen for only ever
    appeared when `sudo` itself could not be started, which never happens.
    `WUpdatePanel` now reads the two off the transcript as it scrolls past
    (`StartProblem`) and ends on "UPDATER NOT INSTALLED" or "UPDATE NOT
    PERMITTED", printing the command that fixes each. Neither can be fixed
    from the touchscreen: installing the updater is root work outside what
    the sudoers rule permits, which is why the page names a shell command
    rather than offering a button.

23. `browse-encoder-zoom.patch` (added 2026-09-15, r31; **rewritten r32**) —
    the BROWSE rotary becomes the waveform zoom while the Overview tab is up,
    and still scrolls the list in Browse/Search. One detent is one zoom step
    applied to every deck from a single target (the skin stacks both
    waveforms, and they only read against each other at a common scale);
    clockwise zooms in, which subtracts, because `waveform_zoom` counts how
    much track is on screen. Clamped to
    `WaveformWidgetRenderer::s_waveformMinZoom..MaxZoom` because
    `BaseTrackPlayerImpl::slotWaveformZoomValueChangeRequest` *ignores* an
    out-of-range request rather than clamping it; the current level is rounded
    first because `WWaveformViewer::wheelEvent` leaves fractional zooms behind.

    The r31 version did this in `res/controllers` — the encoder rebound to a
    `<Script-Binding/>`, the work in `Pioneer-DDJ-400-script.js` — and never
    fired on hardware. A mapping of the same name in the *user* mapping
    directory beats the one in `/usr/share/mixxx/controllers`
    (`DlgPrefController` consults the user enumerator last and lets its match
    win) and Mixxx writes a copy there whenever a mapping is dirty;
    `<scriptfiles>` resolve next to that XML. One stale
    `~/.mixxx/controllers/Pioneer-DDJ-400.midi.xml` therefore shadows both the
    patched mapping and the patched script, and no deb can fix that because no
    deb owns that directory. **Anything in `res/controllers` is unreliable on
    a unit that has ever had a user mapping — put behaviour in C++.**

    r32 decides it in `LibraryControl::slotMoveVertical`, the destination of
    the *stock* binding, so the mapping is left alone and any input reaching
    `[Library],MoveVertical` zooms on the Overview tab — including the Up/Down
    keys via `slotMoveUp()`/`slotMoveDown()`. `LibraryControl` creates
    `[Tab],overview`: the skin parser reuses an existing control, and
    `slotMoveVertical` reads that key on every detent — `ControlObject::get()`
    on a missing control asserts in a debug build — so it has to exist even
    under skins that never define it (there it stays 0 and the encoder only
    scrolls); owning it here also keeps it alive across a skin reload. Touches
    `src/library/librarycontrol.{h,cpp}` only.

24. `browse-bpm-column.patch` (added 2026-09-15, r31) — BPM joins the fixed
    Rekordbox column set: #, Title, Artist, BPM, Key, Duration. The value was
    already imported from the PDB and already in the track source's columns;
    it was only ever hidden. Three fixes were needed for it to actually show
    up and look right. (a) `WTrackTableView::setTrackModel()` re-shows every
    non-internal column for a `fixedColumnLayout()` model —
    `restoreHeaderState()` hides all sections and re-shows only what the saved
    state lists, and that state (in `mixxxdb.sqlite`, so it outlives the deb)
    records BPM as hidden from when it was internal; without this, *any*
    column added to the set is invisible on exactly the units that already
    have the product. (b) A model with no `bpm_lock` column no longer reports
    a `CheckStateRole` for BPM, which was falling through to `PartiallyChecked`
    and drawing an indeterminate lock in every cell. (c) `BPMDelegate` is only
    installed when the model has `bpm_lock` — it exists to draw that lock, and
    it paints through a hidden `LibraryBPMButton` the skin does not style, so
    the cell would not have matched the rest of the list. Nothing is lost:
    these views are read-only (`readOnlyFlags`) and the text comes from the
    model's `DisplayRole`. Sorting by BPM already worked
    (`initSortColumnMapping` maps `SortColumnId::Bpm`). Touches
    `src/widget/wtracktableview.{h,cpp}`, `src/library/basetracktablemodel.cpp`,
    `src/library/rekordbox/rekordboxfeature.cpp`.
25. `jog-sensitivity-setting.patch` (added 2026-09-19, r33) — JOG SENSITIVITY
    page in the settings menu: how far one detent of the jog side ring bends
    the pitch of a playing deck, 20%-200% of the built-in feel in 10-point
    steps, stepped with MINUS/PLUS and applied to the decks on every step so
    it can be tried on the wheel. SAVE writes `[Pioneered] JogNudgeSensitivity`
    to `mixxx.cfg` **and flushes the file immediately** — POWER OFF two rows
    up in the same menu never gives Mixxx a clean exit to save on, so the save
    Mixxx normally does at shutdown would be no save at all here. The button
    reads SAVE while the value differs from what is on disk and an inert SAVED
    once they match (`[Library],jog_dirty`). The value itself is a shared
    static in `RateControl` (the shape the rate-ramp settings already use),
    loaded from `mixxx.cfg` in its constructor so the saved feel is in force
    from the first audio buffer, and applied in the engine rather than in the
    mapping's `bendScale` so it holds for any controller, any mapping and the
    keyboard. Only the playing deck's nudge is scaled: the same jog factor
    scrubs a paused deck, and cueing should not change speed because the
    beatmatch nudge was tuned. New controls `[Library],jog_open` / `jog_back` /
    `jog_less` / `jog_more` / `jog_save` / `jog_page` / `jog_dirty` /
    `jog_value`, raised and cleared through the existing `menu_subpage`
    mechanism. Touches `src/engine/controls/ratecontrol.{h,cpp}`,
    `src/library/librarycontrol.{h,cpp}`, `src/library/library.h` (a `config()`
    accessor so LibraryControl can write and flush `mixxx.cfg`). Skin side:
    new `jog.xml`, plus `settings.xml` (the new row; the menu's rows shrink
    64f → 56f so six fit the same panel) and `style.qss`.

26. `bpm-readout.patch` (added 2026-09-20, r34) — the deck's BPM number sits
    still, reads to one decimal place, and is the deck's exact tempo rather
    than a rounding of it.
    * **Why it moved.** Rekordbox writes every beat's time rounded to a whole
      millisecond (44 frames at 44.1 kHz), and `Beats::fromBeatPositions()`
      keeps two consecutive beats in one tempo section only while their
      lengths agree to within *one frame*. So a perfectly steady track
      arrived as a variable-tempo grid carrying a tempo marker at nearly
      every beat, and `BpmControl::updateLocalBpm()`, which measures
      `local_bpm` over an eight-beat window (`kLocalBpmSpan` = 4), walked a
      few hundredths of a BPM up and down with the rounding as the track
      played. `[ChannelN],bpm` is `local_bpm * rate_ratio`, so the readout
      inherited the wobble. The fix is at the import: each beat also carries
      **the tempo at that beat, as BPM x 100**, and when that value never
      changes the track really is steady, so the grid is rebuilt with
      `Beats::fromConstTempo()` from that exact number. The anchor is the
      mean of the rounded beat positions measured against the fitted grid
      — the per-beat ±0.5 ms averages out instead of the whole grid hanging
      off whichever millisecond the first downbeat landed in — and it is
      still the first downbeat, so the red bar markers count from the same
      place. Positions that had to be clamped (`time < 1`) are left out of
      the fit, and a grid whose tempo does vary, or whose fitted anchor lands
      before the start of the file, keeps the old per-beat path. Bonus: with
      no markers, `getBpmAroundPosition()` and `getBpmInRange()` both return
      the stored tempo exactly, so `local_bpm`, `file_bpm` and the library's
      BPM column agree to the digit.
    * **One decimal, in whole 0.1 steps.** `DeckVisuals::process()` publishes
      `visual_bpm` rounded to `mixxx::kBpmDisplayStep` (0.1, new in
      `track/bpm.h`) with 0.075 of hysteresis, so the two cases the tempo
      snap below deliberately does not touch — a synced deck, and a track
      whose grid really does drift — cannot flicker the readout between two
      numbers. One whole step of the pitch fader always clears the
      hysteresis, so the number still follows the fader immediately.
    * **The tempo is held on the same grid.** Rounding only the display would
      leave two decks showing 140.1 while one ran at 140.14 and the other at
      140.06, which is the reading that matters most. `BpmControl::
      snapRateRatioToBpmStep()` returns the nearest rate ratio at which
      `local_bpm * rate_ratio` is a whole 0.1, and two paths use it:
      `RateControl::slotRateSliderChanged()` (the pitch fader, and the
      permanent rate keys, which call that slot themselves), and a
      `m_reSnapRatePending` flag raised in `BpmControl::trackBeatsUpdated()`
      and consumed by `updateLocalBpm()` once the new track's local BPM is
      known — without it a new track would inherit whatever rate the previous
      one left behind and sit off the grid until the fader was touched. Sync
      is deliberately left alone: it writes `rate_ratio` directly rather than
      through the slider, the re-snap skips a synced deck, and the leader it
      follows is on the grid already, so the follower's snap would be a
      no-op anyway. Setting our own `m_pRateRatio` proxy does not call our
      own slot back, so the re-snap calls `slotUpdateEngineBpm()` by hand.
      The DDJ-400 fader is 14-bit (`(MSB << 7) + LSB`, ~16000 positions
      across the range), so at 140 BPM and ±8% one step is about 0.45% of
      the fader's travel — far finer than it can be placed by hand.
    * **Four sync tests move with it.** `debian/rules` runs `mixxx-test`, so a
      deliberate behaviour change that any test reads back has to be answered
      in the test or the deb does not build — the first cut of this patch
      compiled clean and failed there. `UserTweakPreservedInSeek`,
      `FollowerUserTweakPreservedInLeaderChange` and
      `LeaderUserTweakPreservedInLeaderChange` each build a grid from
      `kDivisibleBpm` (44100/344 ≈ 128.1976 — picked for whole-sample beat
      positions, not for a round BPM) and then assert the deck's `bpm` equals
      it; they now expect the 128.2 it steps to (`kDivisibleSteppedBpm`).
      `SyncWithoutBeatgrid` exists to prove that enabling sync does not
      *reset* the rate (upstream issue #9391) and asserted `rate` to the last
      bit; enabling sync runs `slotRateRatioChanged`, which writes the slider
      back from the stepped ratio, so it moves by up to half a step — about
      0.001 of its travel there — and the assertion becomes an `EXPECT_NEAR`
      with 0.01, still orders of magnitude tighter than the reset it guards
      against. Nothing is skipped or disabled.
    Touches `src/library/rekordbox/rekordboxfeature.cpp`, `src/track/bpm.h`,
    `src/engine/controls/bpmcontrol.{h,cpp}`,
    `src/engine/controls/ratecontrol.cpp`,
    `src/waveform/visualsmanager.{h,cpp}`, `src/test/enginesynctest.cpp`.
    Skin side: `deck.xml` (`<NumberOfDigits>1</NumberOfDigits>` on `DeckBPM`).

27. `loop-behavior.patch` (added 2026-09-21, r35) — loops land on the beat
    they were meant to land on, and the loop section can no longer latch the
    platter.
    * **Loop quantise takes the nearest beat, passed or not.**
      `LoopingControl::setLoopInToCurrentPosition()` and
      `setLoopOutToCurrentPosition()` only snapped to the closest beat while
      no loop was running. Once one was — and the *press* half of every IN or
      OUT tap puts the deck in exactly that state, via `m_bAdjustingLoopIn` /
      `m_bAdjustingLoopOut` — loop-in took the previous beat and loop-out the
      **next** one, so a tap a few milliseconds late bought a loop a whole
      beat too long. Both now take the nearest beat, and fall back to the
      beat on the far side only when the nearest would put the point at or
      past the other end of the loop (or off the end of the track), which
      `setLoopInToCurrentPosition()` answers by clearing the loop out and
      dropping the loop. A point that lands behind the play position does not
      cost the deck its timing: the `LoopSeekMode::Changed` path walks the
      play position back in whole loop lengths through
      `adjustedPositionInsideAdjustedLoop()`, so the deck keeps its place in
      the bar — the same mechanism the existing
      `LoopInOutButtons_QuantizeEnabled` test checks when it expects the play
      position at frame 250 after a loop-out four beats along.
    * **One test moves with it.** `debian/rules` runs `mixxx-test`, so a
      deliberate behaviour change a test reads back has to be answered.
      `LoopInOutButtons_QuantizeEnabled` ends by shrinking a 4-beat loop to
      one beat to prove `beatloop_4_enabled` clears, and it did that by
      holding OUT, queueing a 1-beat jump and releasing — without ever
      processing a buffer, so the deck was still 250 frames past the loop in
      point when the button came up and only the old "snap to the next beat"
      rule moved the out point at all. It now processes the queued jump
      before releasing OUT (one added `ProcessBuffer()`); the nearest beat is
      then the one the jump landed on and the assertions are unchanged.
    * **The DDJ-400's SHIFT + LOOP IN / OUT could kill the platter.** The
      guard in `toggleLoopAdjustIn` / `toggleLoopAdjustOut` read
      `engine.getValue(group, "loop_enabled" === 0)` — the comparison is
      *inside* the call, so the mapping asked the deck for a control named
      `false`, got 0 back, and never refused anything. Arming the jog-wheel
      loop adjust on a deck with no loop leaves a flag that only a loop being
      enabled and then disabled clears, and while it is set `jogTouch()`
      returns early: the platter stops scratching, and the moment a loop does
      appear the wheel drags the loop in point instead of nudging the track.
      The guard now reads the control; the flags are also cleared on
      `track_loaded`.
    * **A jog-wheel loop adjust can no longer destroy the loop.** It wrote
      `loop_start_position` / `loop_end_position` straight through, and
      `LoopingControl::slotLoopStartPos()` throws the loop away the moment
      the in point reaches the out point — a flick of the platter on a short
      loop was enough. The adjust is clamped to leave
      `loopAdjustMinSamples` (300 engine samples, mirroring
      `kMinimumAudibleLoopSizeFrames`) between the two points, and the out
      point is kept inside the track.
    * **QUANTIZE comes up on at startup.** Mixxx defaults `[ChannelN],quantize`
      off per deck and then persists whatever it was last set to, so a rig can
      sit with one deck quantised and the other not — the deck-dependent half
      of "sometimes loops work". `PioneerDDJ400.init` sets it on both decks on
      every start, the way a Pioneer player boots; the on-screen QUANTIZE
      button still turns it off for the rest of the session. Done in the
      mapping rather than in `QuantizeControl` so that Mixxx's own default,
      which its sync and hotcue tests are written against, is untouched.
    * **A track loads with no loop** (added 2026-09-24). "Sometimes a track
      loads and halfway through there's a loop that keeps looping."
      `BaseTrackPlayerImpl::loadTrack()` armed the track's lowest-numbered
      loop cue on every load: the volatile loop `unloadTrack()` saves
      (hot cue index -1, whatever loop was set when the track was last
      ejected, even one that had been exited), or else the first rekordbox
      memory loop, which `rekordboxfeature.cpp` imports as a loop hot cue.
      It came up set but not running, drawn in dark orange, and one of two
      presses turned it into a trap. RELOOP/EXIT (`reloop_toggle`) enables
      a loop ahead of the play head without jumping, so the deck is caught
      when it gets there. LOOP IN anywhere before it kept the old out point
      and started a loop from there to the middle of the track. The restore
      is gone, so a loaded track has no loop. A deck cloned from another
      deck still copies that deck's loop, saved loops stay on their hot cue
      pads, and `unloadTrack()` still saves the volatile loop cue, which
      nothing reads back any more.
    * **With no loop running, LOOP IN starts a new loop** (added
      2026-09-24). The same stale-out-point trap still happened within a
      session after a loop was exited with RELOOP/EXIT. `slotLoopIn()` now
      drops the old out point when the loop is not enabled, before it sets
      the in point, so IN only arms the in point and OUT decides the end, as
      on a Pioneer player. IN/OUT on a running loop, LOOP OUT on its own
      (loop from the cue point, `xdj-behavior.patch`) and RELOOP/EXIT on a
      loop set in this session are unchanged. New tests:
      `LoopingControlTest.LoopInButton_StartsNewLoopWhileLoopDisabled` and
      `HotcueControlTest.LoadTrackDoesNotRestoreLoop`. No existing test
      reads a loop back after a load or presses IN on an exited loop, so
      none move.
    Touches `src/engine/controls/loopingcontrol.cpp`,
    `src/mixer/basetrackplayer.cpp`,
    `src/test/looping_control_test.cpp`,
    `src/test/hotcuecontrol_test.cpp`,
    `res/controllers/Pioneer-DDJ-400-script.js`. Skin side: `deck.xml`,
    `waveform.xml`, `style.qss` — everything to do with loops is Pioneer
    orange (`#ff8c00`, `#c06800` when the loop is set but not running)
    instead of the play button's green.
28. `usb-auto-load.patch` (added 2026-09-24, r36) — a rekordbox stick opens
    by itself when plugged in, and the stock Mixxx sidebar tree is never
    shown.
    * **Auto-load.** `LibraryControl` polls `/media/USBA` and `/media/USBB`
      once a second (`QStorageInfo` plus a check for
      `PIONEER/rekordbox/export.pdb`). A slot that newly holds a stick goes
      through `browseUsb()`, the same path as a button press, including the
      one-tap pending request while the device scan runs. A stick in at boot
      is picked up on the first tick after the skin has bound the sidebar. A
      new stick waits while a USB hold or eject is running; if both appear in
      the same tick, only the first is opened. A slot that stops being
      mounted (pulled without an eject) triggers a device rescan, so its row
      and a sidebar rooted at it go away.
    * **Playlists appear on the first press.** `parseDeviceDB()` attaches the
      playlists to the device's `TreeItem` on the worker thread without model
      notifications, so a sidebar rooted at the still-empty device stayed
      empty. Getting past that took two more presses: one un-rooted (showing
      the whole Mixxx tree) and one rooted again. `RekordboxFeature` now emits
      `devicePlaylistsReady()` from `onTracksFound()`, and `LibraryControl`
      re-applies the root (`m_rootAwaitingPlaylists`), which makes
      `QTreeView` lay out again.
    * **No Mixxx tree.** `restoreSidebarRoot()` roots the sidebar at the
      Rekordbox feature (just the inserted sticks, or nothing) instead of an
      invalid index. The same happens once the skin binds the sidebar, and
      again after a model reset (which drops a view's root). A USB press on
      the stick that is already open re-roots it (back to its top) instead
      of toggling it closed. `browseToggleUsb()` is renamed `browseUsb()`.
      Only with `[Library] ShowRekordboxLibrary=0` does the full tree show.
    * **Silent rescans.** `RekordboxFeature::rescanDevices()` scans without
      `activate()`'s side effects: switching the library pane to the
      Rekordbox help page (`REKORDBOXHOME`) and selecting the feature. A
      request that arrives mid-scan is queued, not dropped. Every rescan
      `LibraryControl` starts (one-tap priming, post-eject refresh, pulled
      stick) now uses it. A tap on the feature still calls `activate()`,
      but nothing in the Pioneered UI can reach it now.
    Touches `src/library/librarycontrol.{h,cpp}`,
    `src/library/rekordbox/rekordboxfeature.{h,cpp}`. Skin side: none.
29. `hotcue-instant-play.patch` (added 2026-09-24, r37) — a hot cue pad pressed
    on a paused deck starts playback from the cue and the deck keeps playing
    when the pad is let go, as on a CDJ. Mixxx previewed instead (play only
    while held, then jump back to the cue and stop on release), so a tap
    left the deck paused. `CueControl::hotcueActivate()` routes a paused,
    non-previewing press through `hotcueGotoAndPlay()` (hot cue) or
    `hotcueGotoAndLoop()` (saved loop: jump to the loop start, engage it,
    play). Playing decks, empty pads (set a cue) and presses during a
    running preview are unchanged, and the preview is still reachable as
    `hotcue_X_activate_preview`. Done in C++ rather than by rebinding the
    pads in the mapping, for the reason given under
    `browse-encoder-zoom.patch`: a stale user mapping would shadow it.
    **One test moves with it.** `EngineSyncTest.QuantizeHotCueActivate`
    previewed on a paused deck through `hotcue_1_activate`; it now previews
    through `hotcue_1_activate_preview`, which runs the same code that
    activate used to, and its assertions are unchanged. New tests:
    `HotcueControlTest.CueActivateWhilePausedStartsPlayback` and
    `SavedLoopActivateWhilePausedStartsLoop`. Touches
    `src/engine/controls/cuecontrol.cpp`, `src/test/enginesynctest.cpp`,
    `src/test/hotcuecontrol_test.cpp`.
30. `jog-backspin.patch` (added 2026-09-24, r37) — backspins follow the wheel
    after the hand lets go. `jog-nudge.patch` (16) scratches only for the
    platter message while the touch sensor is held, and ends any scratch
    still running when another rotation message arrives. A backspin trips
    both: the hand leaves a platter that is still spinning, the sensor
    releases, and the free-spinning wheel keeps sending rotation messages.
    The first one killed the scratch and the rest became pitch-bend nudges:
    forward playback dragged backwards through the 60 ms jog filter, which
    is the "weird" backspin sound. `jogTouch()` now checks on release
    whether the platter was still moving (a scratch tick within
    `spinReleaseMs` = 30 ms). If it was, the deck stays in scratch mode and
    every rotation message keeps driving it (`PioneerDDJ400.spinning`). A
    25 ms check (`spinCheckMs`) ends the spin when the wheel stops, or when
    it has slowed to the deck's playback speed going forwards. Then the
    normal `scratchDisable()` ramp hands the deck back. A new touch catches
    the spin. Lifting off a still platter releases at once, and a side-ring
    nudge after the spin still bends. Touches
    `res/controllers/Pioneer-DDJ-400-script.js` only, so it has the same
    stale-user-mapping caveat as the rest of `jog-nudge.patch`.
31. `load-first-cue.patch` (added 2026-09-24, r38; reworked 2026-09-25) — a
    track with hot cues loads at its first hot cue, like a CDJ. Mixxx's
    default `[Controls] CueRecall` is `SeekOnLoadMode::IntroStart`, and a
    rekordbox track has no intro cue until Mixxx has analysed it, so every
    track loaded at 0:00. `CueControl::firstCuePosition()` returns the hot
    cue on the lowest-numbered pad holding one (type HotCue; saved loops do
    not count), as in Mixxx's own FirstHotcue mode. With no hot cue it
    returns the main cue, which `rekordboxfeature.cpp` makes the first memory
    cue. The main cue is read from the `cue_point` CO, so it is quantized like
    the MainCue mode, and it counts only when the track really has a MainCue
    (a track without one still shows `cue_point` 0). `trackLoaded()` seeks
    there in every mode except `Beginning` (which still means 0:00, for the
    vinyl-control needle drop), and falls back to the configured mode when
    there is no cue. `trackAnalyzed()` applies the same rule to a deck that
    has not moved since the load: the silence analyser gives a cueless track
    a main cue at its first sound, so it moves there, and a track that loaded
    at a cue stays on it rather than following the intro start the analyser
    adds. **Why the rework:** r38 took the earliest of the main cue and the
    hot cues. The first memory cue usually sits on the first beat, at about
    0:00, so it almost always won and tracks still started at the beginning.
    Pad order is safe to use because the import puts the remaining memory
    cues on pads after all the rekordbox hot cues. No existing test moves:
    the tests that load a track carrying cues use the MainCue mode with only
    a main cue, where the rule picks the main cue. New tests:
    `CueControlTest.SeekOnLoadFirstHotcue` (pad 2's hot cue wins over an
    earlier main cue, an earlier hot cue on pad 3 and a saved loop on pad 1;
    analysis does not pull the deck to the intro start) and
    `SeekOnLoadMainCueWithoutHotcues`. Touches
    `src/engine/controls/cuecontrol.{h,cpp}`, `src/test/cuecontrol_test.cpp`.
32. `played-tracks-greyed.patch` (added 2026-09-24, r38) — tracks played for
    30 s are drawn in the played-track colour in every list until their
    stick is ejected or pulled, like the history on a Pioneer player. New
    `XdjPlayedTracks` singleton (`src/library/xdjplayedtracks.{h,cpp}`, added
    to `CMakeLists.txt`): a 1 s timer adds the measured elapsed time to each
    `[ChannelN]` deck whose `play` is on, resets it when `PlayerInfo` reports
    a different track on the deck, and adds the track's location to an
    in-memory set at `kPlayedThresholdMs` (30 s). Decks that do not exist
    yet are picked up on a later tick. `BaseTrackTableModel::data()` checks
    the row's `location` in its ForegroundRole — after the missing-file
    colour, before Mixxx's own played flag — and returns
    `m_trackPlayedColor` (`WTrackTableView::trackPlayedColor`, `#555555`
    unless the skin sets it); the rekordbox table stores the path
    `resolveUnicodePath()` resolved, which is the loaded Track's location,
    so the two match. The model repaints its ForegroundRole when the set
    changes (a track crossing 30 s, a stick going away — rare). LibraryControl
    calls `forgetUnder(mountPath)` when an eject's umount succeeds and when
    `slotPollUsbMounts()` sees a slot go away (a stick pulled without an
    eject). Nothing is written to the library and Mixxx's played flag is
    untouched. Touches `src/library/basetracktablemodel.cpp`,
    `src/library/librarycontrol.cpp`, `CMakeLists.txt`, plus the two new
    files.
33. `color-fx.patch` (added 2026-09-24, r38) — Color FX buttons for the
    FILTER knobs. The DDJ-400's per-channel FILTER knob drives
    `[QuickEffectRack1_[ChannelN]],super1`; new `ColorFxControl`
    (`src/effects/colorfxcontrol.{h,cpp}`, added to `CMakeLists.txt`, owned by
    `EffectsManager`) picks which chain that knob runs, for every deck at
    once. Four options, each silent at the centre:
    * **SPACE** — Reverb (decay 0.7), then Filter.
    * **DUB ECHO** — Echo (0.5 beat, quantized, feedback 0.75, so the repeats
      ring on after the knob is back at the centre), then Filter.
    * **NOISE** — White Noise, then Filter.
    * **FILTER** — Filter alone, the previous behaviour and the default.
    The effect's amount (`send_amount`, or `dry_wet` for noise) is linked
    `LINKED_LEFT_RIGHT`: 0 at the centre, full at either end. The filter keeps
    its manifest links (low-pass on the left half, high-pass on the right).
    The chains are built in C++ from each effect's manifest defaults, via
    `EffectPreset(manifest).toXml()` edited in the DOM and parsed back into an
    `EffectChainPreset` — the preset classes are read-only — so they never
    depend on the QuickEffect preset list in the preferences. Controls
    `[Pioneered],color_fx_space` / `_dub_echo` / `_noise` / `_filter` read 1
    while selected; a value-change request of 1 selects, one of 0 (a tap on
    the lit button) is refused, so two-state skin buttons act as radio
    buttons. Loading a QuickEffect preset resets the super knob to the
    preset's value, so `applyToChain()` restores the super knob afterwards:
    the hardware knob has not moved. The choice is saved as
    `[Pioneered] ColorFx` in `mixxx.cfg` and flushed at once (POWER OFF gives
    no clean exit). `EffectsManager::setup()` creates it after
    `readEffectsXml()` and applies it, so it wins over the chain effects.xml
    restored; `addDeck()` applies it to decks added later. `loaded_chain_preset`
    reads -1 for these chains (they are not in the preset list); nothing in
    the skin shows it.
    **White Noise is centred on zero.** `WhiteNoiseEffect` drew its noise
    from 0..1 — white noise on a DC offset of half full scale, which the low-
    pass behind it in NOISE turns into a large DC step into the amplifier. It
    now draws from -0.5..0.5, the same peak-to-peak level. Touches
    `src/effects/effectsmanager.{h,cpp}`,
    `src/effects/backends/builtin/whitenoiseeffect.cpp`, `CMakeLists.txt`,
    plus the two new files. Skin side: `effects.xml` (COLOR FX header and a
    2x2 grid), new `templates/color_fx_button.xml`, `style.qss`
    (`#ColorFxButton`, lit in the BeatFX blue).
34. `beat-fx-single.patch` (added 2026-09-24, r38) — one Beat FX, working from
    the first press. The mapping's BEAT FX handlers all acted on Effect Unit
    1's *focused* effect, and `focused_effect` starts (and is remembered) at
    0, meaning none, so ON/OFF toggled `[EffectRack1_EffectUnit1_Effect0]`
    until BEAT < or > had moved the focus onto a real slot. LEVEL/DEPTH had
    soft takeover on the unit's `mix`, which Mixxx persists, so the knob did
    nothing until it had crossed the stored value. `Pioneer-DDJ-400-script.js`
    now drives `PioneerDDJ400.beatFxGroup` (Effect 1) only: BEAT < / > send
    `prev_effect` / `next_effect` to it (the same as SHIFT + FX SELECT and FX
    SELECT), ON/OFF toggles it and its LED follows it, LEVEL/DEPTH writes
    `mix` directly, SHIFT + LEVEL/DEPTH writes its `meta` (soft takeover kept
    there, so letting go of SHIFT does not jump the parameter). `init()`
    switches Effects 2 and 3 off — the skin no longer shows them, so one left
    on could never be switched off — and sets the focus to 1.
    `StandardEffectChain`'s constructor also sets `focused_effect` to 1 when it
    comes up below 1, which covers a stale copy of the mapping in the user
    mapping folder (see `browse-encoder-zoom.patch`); the soft-takeover and
    BEAT < / > changes are script-only and carry that caveat. Touches
    `res/controllers/Pioneer-DDJ-400-script.js`,
    `src/effects/chains/standardeffectchain.cpp`. Skin side: `effects.xml`
    shows only Effect 1.
35. `headphone-limiter.patch` (added 2026-09-25, r40) — pressing CUE was
    sometimes painfully loud. `headphone-gain-ceiling.patch` lets
    `[Master],headGain` reach +30 dB, and that gain is applied to the whole
    headphone bus, so a hot track, both decks cued at once, or master bleed
    from the HEADPHONES MIX knob was pushed up to +30 dB and hard-clipped.
    The audio-taper pot is dB-linear above centre, so the knob at 3/4 was
    already +15 dB where it used to be +7 dB. `EngineMixer::processHeadphones()`
    now (a) holds the main mix's share of the headphones to the stock +14 dB
    ceiling, so only the PFL signal gets the extra boost, and (b) runs a peak
    limiter on the headphone bus after the gain stage: -1 dBFS ceiling,
    instant attack, 150 ms release (new member `m_headphoneLimiterGain`).
    Quiet cue material keeps the full boost. Touches
    `src/engine/enginemixer.{h,cpp}`.
36. `search-page-only.patch` (added 2026-09-25, r40) — a search only filters
    the Search page. Search and Browse share one track table
    (`LibraryTable_Singleton`), so a query typed on Search kept filtering
    Browse and the rest of the folder could not be seen. `WSearchLineEdit`
    overrides `hideEvent()`/`showEvent()`: when the Search page is swapped
    out (non-spontaneous hide with the window still visible, so closing or
    minimising is ignored) it parks the query in `m_hiddenSearchText` and
    emits an empty search so Browse shows the whole folder; on show it re-runs
    the query through `slotSetSearchText()` over whatever is selected then. If
    that view has no search (box disabled) the query stays parked. Touches
    `src/widget/wsearchlineedit.{h,cpp}`.
37. `rmx.patch` (added 2026-09-25, r40; reworked r41) — RMX mode: four drum
    pads (KICK, SNARE, CLAP, HAT) with beat-locked rolls and a BUILD snare
    roll, a few of the RMX-1000's X-PAD tricks. New `EngineRmx`
    (`src/engine/enginermx.{h,cpp}`), owned by `EngineMixer` and run once per
    callback right after `processChannels()`, so the master deck's
    `beat_distance` is the one for this buffer. The master deck is the one
    that started playing most recently (as for the key traffic light); with
    nothing playing the clock runs on at the last BPM (120 until a deck has
    played). A pad press plays at once; while held, roll steps land on the
    exact sample of each grid line of the ROLL rate (1/1..1/16 beat; 1 SHOT
    = no roll), skipping a line less than half a step after the last hit.
    Buffer-to-buffer phase drift under 0.05 beat is absorbed so no line on a
    buffer boundary is missed or doubled. The drums are synthesised per
    sample (no sample files); a retrigger fades the pad's previous hit over
    3 ms.
    **Beat FX on the drums, whatever CH SELECT says (r41).** `EngineMixer`
    registers a `[PioneeredRmx]` input channel with the effects manager, and
    `EngineRmx` sets `[EffectRack1_EffectUnit1],group_[PioneeredRmx]_enable`
    when RMX opens. The drum buffer goes through `processPostFaderInPlace()`
    on that input (beat length from the drums' own clock, for tempo-synced
    effects) before it reaches the headphones (at `pflMixGainInHeadphones`;
    the master share comes with the main mix) and the main mix. It joins
    `m_main` at the end of `applyMainEffects()`, so a Beat FX on MASTER does
    not process it a second time. After the last hit `process()` keeps
    returning silent buffers for 10 s so echo/reverb tails ring out.
    r40 also routed the DDJ-400's BEAT FX buttons to the pads while RMX was
    open (a hook in `MidiController::receivedShortMessage()`); r41 drops
    that, since the screen is multi-touch, so the BEAT FX section always
    drives the Beat FX and `midicontroller.cpp` is no longer touched.
    Controls, all `[Pioneered]`: `rmx_mode`, `rmx_pad1..4`,
    `rmx_pad1..4_hit`, `rmx_rate`, `rmx_rate_0..5`, `rmx_level`,
    `rmx_level_down` / `rmx_level_up`, `rmx_build`, `rmx_deck`, `rmx_bpm`,
    `rmx_beat`. Touches `src/engine/enginemixer.{h,cpp}`, `CMakeLists.txt`,
    plus the two new files. Skin side: `effects.xml` (RMX button),
    `overview.xml` (RMX panel in the waveforms' place), new `rmx.xml`,
    `templates/rmx_pad.xml`, `templates/rmx_rate_button.xml`, `style.qss`
    (`#Rmx*`).
38. `ledfx-status.patch` (added 2026-10-03) — LEDS button in the settings
    menu for the optional LedFx room lights (`pi/ledfx-install.sh`).
    `LibraryControl` gets read-only `[Library],ledfx_status`: 1 while
    `systemctl is-active ledfx` succeeds AND `nmcli -t networking
    connectivity` reports full or limited (WLED only needs the LAN), 0
    otherwise. It is checked by an async `/bin/sh` on a 3 s timer that only
    spawns the check while `[Skin],show_settings` is 1, plus once immediately
    when the cog presses `menu_disarm`. `[Library],ledfx_toggle` runs `sudo -n
    systemctl stop ledfx` when the status is 1 and `start` otherwise, then
    re-polls. Touches `src/library/librarycontrol.{h,cpp}` only; applied
    last, after `rmx.patch`. Skin side: `settings.xml` (the WI-FI row
    becomes horizontal, WI-FI | LEDS, so the panel keeps its 418 px height),
    `style.qss` (`#SettingsLedFx`, red / `[value="1"]` green).
39. `rekordbox-main-cue-crash.patch` (added 2026-10-13) — fixes an upstream
    2.5.0 segfault in `readAnalyze()`. The first memory cue becomes the main
    cue via `Track::setMainCuePosition()`, which returns early without
    creating a MainCue object when the stored position already matches, and
    the importer then called `setLabel()` on the null result of
    `findCueByType(MainCue)`. Mixxx died in `Cue::setLabel (this=0x0)` from
    `RekordboxPlaylistModel::getTrack` while browsing on 2026-10-13. If no
    MainCue exists after setting the position, the importer now sets it to
    invalid and back to force its creation, skips label/colour if it is still
    missing, and applies the colour only when the cue has one. Touches
    `src/library/rekordbox/rekordboxfeature.cpp` only; applied last, after
    `ledfx-status.patch`.
40. `screen-sleep.patch` (added 2026-11-27, r44) — the display switches off
    after `[Pioneered] ScreenSleepMinutes` (mixxx.cfg, default 5, 0 = never)
    with no touch, key, controller input or playing deck. New
    `mixxx::ScreenSleep` (`src/util/screensleep.{h,cpp}`, added to
    CMakeLists), owned by `MixxxMainWindow` (created after the keyboard event
    filter, reset first in the destructor): an application-wide event filter
    plus a 250 ms poll of `[ChannelN],play` and of a controller-activity
    timestamp that `Controller::triggerActivity()` stores in a relaxed atomic
    from the controller thread. The touch that wakes a dark screen is
    swallowed (press through release + 400 ms grace, capped at 5 s).
    Display control is a detached `/bin/sh -c xset ...`: DPMS force off/on
    when the server has DPMS, else `xset s activate` / `s reset` blanking.
    Startup zeroes X's own screensaver and DPMS timers. Needs the r44
    updater's `/etc/X11/xorg.conf.d/10-blanking.conf` (DPMS loaded, timers
    0) for a real panel power-down; raspi-config's version disables the
    DPMS extension. Applied last, after `rekordbox-main-cue-crash.patch`.
    Same release: `rmx.patch` default drum level 80 -> 30 (`kDefaultLevel`).
41. `rmx-fx.patch` (added 2026-11-30, r45) — drum effects for RMX mode, like
    the RMX-1000's: `[Pioneered],rmx_fx` (0 none, 1 ECHO, 2 FILTER, 3 CRUSH,
    4 PITCH), radio buttons `rmx_fx_1..4` (a tap on the lit one switches it
    off, so none is allowed) and `rmx_fx_depth` (potmeter 0..100, default
    50), which the skin's FX fader drives. All in `EngineRmx`, on the mono
    drum signal before the level, so they affect the drums only and the Beat
    FX still comes after them. ECHO: half-beat delay from the drums' clock
    (2^18-frame ring buffer, linear-interpolated read, the delay glides to a
    new tempo), feedback 0.2-0.75 and wet 0-1 with depth; it runs on through
    the 10 s effect tail with silence going in. FILTER: TPT state-variable
    high-pass, 20 Hz to 6 kHz (exponential), Q 1.4, coefficients per buffer.
    CRUSH: sample-and-hold every 1-16 samples, 15 down to 3 bits. PITCH:
    the voices are rendered at `rate / 2^depth`, so the synthesis runs up to
    an octave faster (retuned and shorter, like a sampler). A change of
    effect resets its state. Touches `src/engine/enginermx.{h,cpp}` only;
    applied after `screen-sleep.patch`.
42. `ui-motion.patch` (added 2026-11-30, r45) — motion and touch for the
    skin. (a) `<Transition>true</Transition>` on a `WidgetStack`: a page
    change grabs the old page, switches, and fades the snapshot out over the
    new page with a 16 px drift towards it (200 ms, OutCubic; a
    `QVariantAnimation` drives a mouse-transparent overlay painted with
    `QPainter::setOpacity`, so no graphics effect over the GL waveforms).
    (b) `<FadeIn>true</FadeIn>` on a `WidgetGroup`: a `QGraphicsOpacityEffect`
    0 -> 1 over 160 ms on `ShowToParent` (an explicit show, not a parent
    page appearing), removed when done. (c) Kinetic (finger drag and flick)
    scrolling of `WLibraryTableView` and `WLibrarySidebar`: `QScroller`
    `LeftMouseButtonGesture`, per-pixel scrolling, 100 ms press delay,
    vertical overshoot only (`src/widget/kineticscroll.h`, header only, so no
    CMakeLists change). (d) On-screen keyboard backspace repeats while held:
    400 ms, then every 90 ms, every 40 ms from the 10th repeat, stopped by
    the release, capped at 120. Touches `src/widget/wwidgetstack.{h,cpp}`,
    `src/skin/legacy/legacyskinparser.cpp`, `src/widget/wlibrarytableview.cpp`,
    `src/widget/wlibrarysidebar.cpp`, `src/library/librarycontrol.{h,cpp}`;
    applied last, after `rmx-fx.patch`. Older Mixxx builds ignore both skin
    tags.
    Amended r46 (2026-11-30): removed `<Transition>` (`WWidgetStack`) and
    `<FadeIn>` (`LegacySkinParser` / `QGraphicsOpacityEffect`) animations
    because offscreen compositing over OpenGL waveforms flashed the screen
    white on X11. Tuned `kineticscroll.h` for the Pi 4B (`Fps30`, vertical
    overshoot off, 60 ms press delay) and enabled uniform/fixed row heights on
    `WLibrarySidebar` and `WLibraryTableView`.
43. `perf-gui-responsiveness.patch` (added 2026-11-30, r46) — hot-path GUI
    responsiveness fixes for the Pi 4B. (a) `BaseTrackTableModel::data()` /
    `roleValue()`: short-circuit the played-track check when `XdjPlayedTracks`
    is empty (`hasPlayed()`), short-circuit the Key traffic-light background
    when no deck is playing (`hasCompatibleKeys()`), reuse a static `QBrush`,
    and cache `KeyUtils::keyToString(..., Traditional)` per `ChromaticKey`.
    (b) `LibraryControl::slotPollUsbMounts()`: read `/proc/self/mountinfo`
    once per tick in RAM instead of calling `QStorageInfo` (`statvfs()`) and
    `QFileInfo::exists()` twice a second on the GUI thread, and only check
    for `export.pdb` when a mount point newly appears. Touches
    `src/library/basetracktablemodel.cpp`, `src/library/xdjplayedtracks.h`,
    `src/library/librarycontrol.cpp`; applied last, after `ui-motion.patch`.
