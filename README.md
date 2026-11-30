![logo](https://github.com/timewasternl/Pioneered/blob/master/images/pioneered_logo.png?raw=true)

Pioneer-inspired Mixxx theme **plus a patched Mixxx build** that together turn a
Raspberry Pi and a Pioneer DDJ-400 into a standalone XDJ-style console: boot the
Pi, plug in your rekordbox USB sticks, and DJ — no laptop.

This is a fork of [timewasternl/Pioneered](https://github.com/timewasternl/Pioneered)
(original Pi standalone mod [video](https://www.youtube.com/watch?v=kyrJW7Vaf68)),
extended with a set of Mixxx source patches (`mixxx-patch/`), a Pi USB
auto-mount layer (`pi/`), and prebuilt arm64 packages.

## Screenshot
![skin_preview](https://github.com/timewasternl/Pioneered/blob/master/skin_preview.png?raw=true)

## Features

### Skin (upstream + this fork)
* Tabbed view: Overview, Browse and Samples — inspired by the Pioneer XDJ interface
* Fully scalable, minimum resolution 480x420; tiny resource footprint
* Small waveform overviews at the bottom, keylock and quantize buttons
* BeatFX section with one effect, like Pioneer gear, driven by the DDJ-400's
  BEAT FX controls (BEAT ◀ / ▶ pick the effect, ON/OFF works from the first
  press, LEVEL/DEPTH takes effect wherever the knob is), with on-screen ◀ / ▶
  and ON too
* **Color FX buttons** under the Beat FX: **SPACE**, **DUB ECHO**, **NOISE**
  and **FILTER** pick what both FILTER knobs do, as on a Pioneer mixer
  (quiet at the centre, low-pass sweep to the left, high-pass to the right)
* **RMX mode** (the RMX button under the Color FX): drum pads in place of
  the waveforms, a few of the RMX-1000's X-PAD tricks. **KICK**, **SNARE**,
  **CLAP** and **HAT**: tap for one hit, hold to roll in time with the
  master deck at the **ROLL** rate (1/1 to 1/16 beat, or 1 SHOT). **BUILD**
  plays a two-bar snare roll that speeds up into the drop. Several pads can
  be held at once on the touchscreen. The drums play on the master *and*
  always in the headphones, so you can practise quietly, and they always go
  through the Beat FX (LEVEL/DEPTH adds echo or reverb to them), whatever
  channel CH SELECT is on. Their own **FX** row (ECHO, FILTER, CRUSH,
  PITCH) colours the drums alone, and two touch faders set the drums'
  **LEVEL** and how much **FX**. SNARE is the big pad
* Screens fade from one to the next, the menus and the keyboard fade in,
  and the playlist and track lists scroll with a finger drag or flick, like
  a phone
* Touch-optimized Browse tab: two-pane playlist/track view, one-tap
  **USB A / USB B** source buttons, and full-width deck overviews along the
  bottom (loading is the DDJ-400's own LOAD 1 / LOAD 2 buttons — no duplicate
  on screen)
* Loops are Pioneer orange — the loop region and the LOOP IN / LOOP OUT
  markers on the waveform and both overviews, and the loop size readout

### Patched Mixxx (mixxx-patch/, prebuilt in Releases)
* **USB workflow like a real XDJ**
  * Plug in a rekordbox stick and it opens by itself, straight to its
    playlists — no button press. The USB A / USB B buttons switch between
    sticks, and a press on the open stick goes back to its top
  * The library sidebar only ever shows your sticks, never Mixxx's own
    folders (Tracks, Auto DJ, Crates, Computer...)
  * Hold a USB button ~5 s to safely eject: playing decks block the eject
    ("USB LOCKED"), paused decks are auto-unloaded, and the stick is unmounted
    so it is safe to pull
  * Sticks plugged in after startup are picked up automatically
* **Library built for a small touch screen**
  * "Tracks visible in list" zoom preference (default 8 rows): row height *and*
    font scale to fit exactly N tracks in the list
  * Fixed column set — **#, Title, Artist, BPM, Key, Duration** — with
    proportional widths that always fill the screen
  * Track lists always open sorted by # ascending
  * **LOAD returns you to the Overview tab** once the track is actually on the
    deck — a load refused because the deck is still playing leaves you in the
    browser with the "PAUSE DECK TO LOAD" banner and your place in the list
  * **Tracks with accented filenames load** ("La Mamá …"), however the stick
    happens to be mounted: FAT sticks are mounted with UTF-8 names, and when a
    path with non-ASCII characters is not found as written the import retries
    the other Unicode normalisation form and then matches the file by the
    ASCII part of its name. A row whose file really is missing shows a
    **TRACK FILE NOT FOUND ON USB** banner instead of ignoring the tap
  * **Key traffic light**: the Key cell lights up green when the track is
    Camelot-compatible with the master deck (the deck that started playing
    most recently); keys are always shown as note names (Am, F♯m, …)
  * **Played tracks are greyed out**: a track that has played on a deck for
    30 s shows dimmed in every list until its stick is ejected or pulled
  * **A search only filters the Search page**: Browse always shows the whole
    folder, and your query is still there when you go back to Search
* **Waveforms & playback like Pioneer gear**
  * Rekordbox-style **red bar markers** on the beatgrid (first beat of every
    bar), with the grid correctly anchored on rekordbox's "1"
  * Waveform frequency bands are not affected by the EQ knobs (a closed EQ
    still shows the track's content, like on CDJs)
  * **BROWSE knob zooms the waveforms** while the Overview tab is up (both
    decks together, clockwise to zoom in, ten steps); on Browse/Search the
    same knob scrolls the track list as before
  * Loop-out with no loop-in starts the loop from the cue point
  * **Loops that stay in time**: a loop point always snaps to the beat you
    were nearest when you hit the button, whether it has just gone by or is
    just ahead, and the deck keeps its place in the bar when it does. The
    DDJ-400's SHIFT + LOOP IN / OUT adjust can no longer arm itself on a deck
    with no loop (which used to leave the platter unable to scratch), and a
    jog-wheel loop adjust can no longer push the two loop points together and
    destroy the loop. QUANTIZE comes up on for both decks at every start, as
    on a Pioneer player
  * Filter effect with a Pioneer-style response curve and gentler default Q
* **Hardware robustness**
  * DDJ-400 (or any PortMidi controller) **auto-reconnects** if the USB
    connection drops — no trip to the preferences, no restart
  * On track load the deck tempo jumps to the physical position of the DDJ-400
    tempo fader (no more dead slider until you cross the old value)
  * **Jog wheel nudge that beatmatches like Pioneer gear**: the side of the
    wheel is always a pitch bend and can never scratch the track, and the
    nudge follows your hand instead of lagging half a second behind it (the
    smoothing window is a fixed slice of time now, not a fixed number of audio
    buffers, so the feel no longer depends on the audio latency setting). How
    hard it pushes is yours to set, from the touchscreen — Cog → **JOG
    SENSITIVITY** — and the setting survives a reboot
  * **Backspins that sound like a backspin**: let go of a platter that is
    still spinning and the track follows the wheel until it has spun down,
    then eases back into play, instead of snapping straight back to forward
    playback
  * **Hot cue pads play like a CDJ**: a pad pressed on a paused deck starts
    playing from the cue and keeps playing after you let go (a saved loop pad
    starts its loop)
  * **Tracks load at their first hot cue**: a track with hot cues loads at
    the first of them (pad A), and a track without any at its first rekordbox
    memory cue, instead of at 0:00
  * **Headphone cue that can't blast you**: the headphone level still goes
    loud enough for a quiet cue, but a limiter stops hot tracks, both decks
    cued at once, or master bleed from HEADPHONES MIX from going past full
    scale
* **Reliability**
  * Hardened rekordbox database parser: corrupt/truncated `EXPORT.PDB` files
    (e.g. from pulling a stick mid-write) can no longer crash Mixxx
  * **Restart from the touchscreen**: Cog → **RESTART MIXXX** kills and
    relaunches Mixxx — recover a misbehaving session with no keyboard
* **On-screen settings menu**
  * Cog button in the top-right corner opens a centered settings panel with
    **Power off**, **Restart Mixxx** and **Back** — shut the unit down cleanly
    without a keyboard or an ssh session
  * Both actions are **tap-again-to-confirm**: the first tap turns the button
    red ("TAP AGAIN TO …"), a second tap commits, and it disarms itself after
    5 s. Back never asks.
  * Opening the menu does **not** interrupt playback — a set keeps running
    underneath, though the panel blocks taps so you cannot hit a deck control
    by accident while it is open
  * **Tap anywhere outside the panel to dismiss it** (clearing any armed
    confirm), or use BACK. Taps on the panel's own empty space do nothing, so
    missing a button never closes the menu under you
  * Power off uses `systemctl poweroff`, falling back to passwordless `sudo`
    (the same rule the USB eject relies on); if both are refused you get a
    POWER OFF FAILED banner rather than a dead button
  * **SOFTWARE UPDATE** opens a page that runs the updater on the Pi and
    shows its **terminal output live**, so a new build can be installed from
    the touchscreen with no ssh session. UPDATE is tap-again-to-confirm;
    while it runs the buttons withdraw (apt is mid-way through dpkg) and the
    log scrolls, dragged with a finger. When it finishes, **RESTART NOW**
    appears. Closing the page leaves a running update running
  * **JOG SENSITIVITY** opens a page with one setting: how far a nudge of
    the jog side ring bends the pitch, from 20% to 200% of the built-in feel
    in 10-point steps. Every step applies to the decks straight away, so you
    tune it with a hand on the wheel; **SAVE** writes it to `mixxx.cfg` and
    flushes it there and then, so it survives a reboot — and a power cut. The
    button reads SAVE while there is something to write and SAVED once there
    is not
  * **WI-FI** opens a full-screen page: connection status with IP address,
    the networks in range (strongest first, tagged CONNECTED / SAVED / OPEN /
    ENTERPRISE), RESCAN and PREV/NEXT paging. Tap a network to join it —
    open and saved networks connect straight away, a new secured one asks
    for its password on the **on-screen keyboard** (now with SHIFT and a
    ?123 punctuation layer, shared with the Search page). Tap the connected
    network twice to forget it. Driven through NetworkManager's `nmcli`
  * **LEDS** sits beside WI-FI and shows the room lights at a glance:
    **green** while the LedFx service is running and the Pi is on a network,
    **red** when it is off or offline. Tap it to stop LedFx when green, or
    start it when red (see *Room LEDs* below). LedFx is off after every
    boot, so the lights only react to the music once you tap it
* **Screen sleep**: after 5 minutes with no touch, no DDJ-400 input and no
  deck playing, the display switches off; a touch or any control on the
  DDJ-400 wakes it, and the waking touch presses nothing. A playing deck
  keeps it on. `[Pioneered] ScreenSleepMinutes` in `mixxx.cfg` sets the time
  (0 = never)

## Requirements

* Raspberry Pi 4B (or better) running Raspberry Pi OS 64-bit **trixie**
  (the packages are built against Debian trixie's Mixxx 2.5.0 source)
* A touch display (the skin is designed for small screens)
* Pioneer DDJ-400 (other controllers work, minus the DDJ-400-specific tempo
  fader sync)
* USB sticks exported from rekordbox

## Installation

### 1. Patched Mixxx packages

Download `mixxx_*.deb`, `mixxx-data_*.deb` (and optionally `mixxx-dbgsym_*.deb`
for crash diagnostics) from the
[**Releases page**](https://github.com/marcosseris/Pioneered/releases), copy them to
the Pi, then:

```bash
sudo apt-mark unhold mixxx mixxx-data 2>/dev/null || true
sudo apt install -y ./mixxx_*.deb ./mixxx-data_*.deb ./mixxx-dbgsym_*.deb
sudo apt-mark hold mixxx mixxx-data   # stop apt upgrades replacing the patched build
dpkg -s mixxx | grep Version          # should show a +usbbrowse.rNN suffix
```

### 2. Skin

```bash
git clone https://github.com/marcosseris/Pioneered.git
cp -r Pioneered ~/.mixxx/skins/
```

Start Mixxx and select **Pioneered** in *Preferences → Interface*.
Library sizing is automatic ("Tracks visible in list", *Preferences →
Library*, default 8 — set to Off for the stock manual row height).

### 3. USB auto-mount layer

The skin's USB A/B buttons expect sticks at `/media/USBA` and `/media/USBB`.
Install the udev/systemd machinery from `pi/` (`update-pioneered.sh` does this
for you on every update):

```bash
sudo cp pi/99-usb-automount.rules /etc/udev/rules.d/
sudo cp pi/usb-mount@.service /etc/systemd/system/
sudo cp pi/usb-mount.sh pi/usb-umount.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/usb-mount.sh /usr/local/bin/usb-umount.sh
sudo udevadm control --reload && sudo systemctl daemon-reload
```

### 4. Eject permission

Hold-to-eject runs `sudo umount` from inside Mixxx, which needs a passwordless
sudoers rule (replace `youruser`):

```bash
echo 'youruser ALL=(ALL) NOPASSWD: /usr/bin/umount /media/USBA, /usr/bin/umount /media/USBB' \
  | sudo tee /etc/sudoers.d/mixxx-usb-eject
```

### 5. Wi-Fi permission (only if WI-FI reports it is not authorised)

The Wi-Fi page talks to NetworkManager through `nmcli`. On Raspberry Pi OS the
login user is in the `netdev` group and polkit lets it manage connections, so
nothing is needed. If connecting or forgetting a network fails with a
permission error in the Mixxx log, add a passwordless `sudo` rule and Mixxx
will retry through it:

```bash
echo 'youruser ALL=(ALL) NOPASSWD: /usr/bin/nmcli' | sudo tee /etc/sudoers.d/mixxx-wifi
```

### 6. Update-button permission

The settings menu's **SOFTWARE UPDATE** button runs the updater as root via
`sudo -n`, so it needs a passwordless rule. Without it the page says so and
changes nothing; updating from a shell keeps working either way.

```bash
echo 'youruser ALL=(ALL) NOPASSWD: /usr/local/bin/update-pioneered.sh' \
  | sudo tee /etc/sudoers.d/mixxx-update
```

That rule lets anyone at the touchscreen install whatever the configured
GitHub repo publishes, which on a stage box is the point — but it is real
root access, so leave it out if the unit is not yours alone.

`/usr/local/bin/update-pioneered.sh` is put there by the updater itself from
r29 on, so run it once from a shell before the button can work.

### 7. Controller

Plug in the DDJ-400 and enable it in *Preferences → Controllers* with the
built-in **Pioneer DDJ-400** mapping (the patched `mixxx-data` package contains
the tempo-fader-sync version). Thanks to the reconnect watchdog this is a
one-time setup: replugging or plugging in after startup reconnects
automatically.

### 8. Room LEDs (optional, LedFx)

[LedFx](https://github.com/LedFx/LedFx) can run on the Pi and drive WLED
(ESP32/ESP8266) strips around the room from the music Mixxx is playing.
Mixxx holds the DDJ-400 exclusively, so the audio reaches LedFx through an
ALSA loopback fed by Mixxx's **Booth** output. You configure LedFx from any
computer on the same network.

```bash
sudo ./pi/ledfx-install.sh     # loopback, LedFx in /opt/ledfx, service, LEDS-button rule
```

Then, once:
1. Mixxx → *Preferences → Sound Hardware → Output*: **Booth** =
   `Loopback: PCM (hw:10,0)`, channels 1-2. Keep the DDJ-400 as the clock
   reference.
2. On a laptop open `http://<pi-hostname>.local:8888`. Set *Settings → Audio
   Device* to **`ALSA: ledfx_in`**, add your WLED device(s) and pick an
   effect. Don't pick the raw Loopback devices: LedFx opens them mono, and
   Mixxx's 2-channel Booth is then refused ("invalid number of channels").

LedFx does **not** start at boot: the room lights stay off until you tap
**LEDS** in the settings menu (tap again to turn them off). It runs niced on
a single core so it cannot take CPU from the decks. If
the master ever clicks after you assign Booth, unassign it. A cheap USB
line-in fed from the DDJ-400's master out works as a capture source instead,
with no change to Mixxx. Details are in `docs/pi-deploy.md`.

## Using the console

* **Plugging in a stick** opens it: its playlists appear within a second or
  two, no press needed. **Short-press USB A/B**: switch to that stick (a press
  on the stick already open goes back to its top). **Hold ~5 s**: eject; safe to pull when
  its playlists disappear. "USB LOCKED" means a deck is *playing* from that
  stick — pause it first.
* **Key traffic light**: green Key cells are harmonically compatible with the
  deck you started most recently. Pause everything and the lights go out.
* **BROWSE knob**: on the Overview tab it zooms both waveforms, one step per
  detent, clockwise to zoom in. On Browse/Search it scrolls the list. Press
  (and SHIFT + press) still move the focus between list and tree.
* **Rows shown in the list**: *Preferences → Library → Tracks visible in
  list*.

## Building the packages yourself

The GitHub Actions workflow `build-mixxx-deb.yml` (manual dispatch, `master`
branch) fetches Debian trixie's `mixxx` source, applies the patch series from
`mixxx-patch/` in order (usb-browse → pdb-corruption-hardening → xdj-behavior →
library-ui → xdj-hardware), and uploads the three .debs as an artifact. See
`mixxx-patch/VERSION.md` for the patch changelog and `docs/pi-deploy.md` for
deploy notes.

## Crash diagnostics

```bash
sudo apt install -y systemd-coredump gdb   # one-time, plus the mixxx-dbgsym deb
coredumpctl list mixxx
DEBUGINFOD_URLS="https://debuginfod.debian.net" coredumpctl gdb mixxx
```

## Contributors
* [timewasternl](https://github.com/timewasternl) (original skin)
* [GorgiAstro](https://github.com/GorgiAstro)
* [BvOBart](https://github.com/bvobart)
* [bencejuhaasz](https://github.com/bencejuhaasz)
* [ogg755](https://github.com/ogg755) (Mixxx patch series, Pi integration)

## License

GPL — see [LICENSE](LICENSE). Mixxx itself is GPL-2.0+; the patches in
`mixxx-patch/` are derivative works of Mixxx source and carry the same license.
