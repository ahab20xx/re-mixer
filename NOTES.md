# re-mixer — handoff notes

> **AI assistants: read `AI_HANDOFF.md` first** — the full map of the code,
> the audio engine, every storage key, the test harness and the traps.

A single-file web app for playing live audio and video effects over a song,
styled like Windows 98. Runs on desktop Chrome and Android Chrome.

- Working copy: `C:\Users\sonic\Desktop\re-mixer\index.html`
- Repo: https://github.com/ahab20xx/re-mixer
- Live: https://ahab20xx.github.io/re-mixer/ — GitHub Pages, deployed from `main`

Everything is in `index.html` (~490 KB). There is no build step: open the file,
reload to see changes. Hard-reload (Ctrl+F5) after editing — the page caches
hard, and that has cost real time on this project.

---

## 2026-12-18 05:02 UTC — WOO YEAH plays the break
- One bar of the "Think" break (113.03 BPM, cut at the kick, 2.12335 s; Opus base64 `WY_BAR`) in 16 slices. PLAY BEAT loops a preset (`WY_PRE`, 32 steps of slice numbers, '.' = let the last slice ring): ORIGINAL, HALF TIME, BOOM BAP, CHOP SHOP, BREAKBEAT, FLIP, STUTTER, HIP HOP, TRAP HATS, BOUNCE, SPARSE, RANDOM. SHOUTS IN LOOP off (default) swaps the vocal slices (Woo 14,15,0,1 / Yeah 6,7,8) for drums-only ones (`WY_SUB`). BEAT level 35/55/75/100 %. Key B = beat on/off.
- Timing: while the song plays, `wyClock` uses the engine stamp (posS at posCt) + `thS` beat map + `songLat`, the same as the drum modules; tested hits land exactly on the beat map (constant = songLat). Paused / no song: free at song BPM × speed, or 113 BPM.

## 2026-12-18 04:39 UTC — WOO YEAH module + cowbell riff choices
- New module `woo` (WOO YEAH), modelled on the analog "Yeah Woo machine": YEAH / WOO pads (Lyn Collins "Think" shouts, cut from the owner's clean loop, embedded as base64 mp3; leading/trailing mp3 silence trimmed at decode so hits aren't late), 9-LED level meter (shows knob position when quiet), switches REVERSE / CRUNCH (small-speaker band + stepped drive) / RANDOM (random pitch ±5, sometimes reversed, random start, random pan) / MUSICAL (knob moves in steps of the song's scale and lands on its notes; follows `songPitchR`), PITCH knob ±12 (drag, wheel, − +, double-tap = 0), SNAP OFF / 1/4 / 1/8 / 1/16 (uses `thB`/`thS` beat map; a hit <35 ms late plays at once). Keys Y / W. Settings in `remixer.woo`. Code: `WY`, `wyInit`, `wyHit`, `wyBuild`. Added to layouts once (`remixer.wooAdded`).
- Trip hop: BELL BEAT row (`BRIFFS`, setting `trip.bPat`): OWN, CLASSIC, 3-3-2, FOUR, GALLOP, CLAVE, PHONK, SAMBA, SPARSE, TRIPLETS. A chosen riff replaces the beat's own bells while BELL is on; picking one turns BELL on. Tested: bell hit counts per 2 bars match each pattern.

## Latest change (2026-12-17, fourth build): choose what Stutter's slide does

- Pads work as before. "Slide up" and "Slide down" menus each pick one of 20
  actions (faster repeats, choppier, climb, fall, fade, move slice, bounce,
  filters, echo, crush, pitch...). Defaults: up = faster, down = choppier. The
  old behaviour was pitch AND a filter together; still there as "(old)".

## Third build the same day: wait for the song, Memphis, cowbell strip

- Both drum modules: a beat picked while the song is paused waits (striped pad,
  PLAY button says READY) and comes in when Play is pressed. Menus: "Comes in"
  next beat / next bar / next 16th, "Paused" wait for song / play now.
- Trip Hop Drums: MEMPHIS 1 and 2 (18 beats), kits TRUNK and 808 TAPE, real
  808 cowbell sound, triplet / 32nd hat and snare repeats.
- Cowbell strip: slide for pitch, STAY keeps it, BELL adds a riff to any beat,
  BELL SPEED 1/2 to 4x (always locked to the beat).
- Pages once failed to rebuild after a push (1e5bc19). After every push, check
  the build date on the live site.

## Second build the same day: one beat clock for everything

- Stutter, Gater, Pump, Acid, Angel harp/chords, Aqua bubbles/reel, the beat
  lights, snap-to-beat and crossfade bar lines all use the measured beat map
  now. On a drifting test song: pump 208 ms -> 3 ms typical error, stutter
  20-250 ms -> 3 ms. The detected BPM is replaced by the whole-song average.
- PS DRUM & BASS rebuilt on the trip hop drum engine (`makeDrums`): beats stay
  on, no sliding, 27 beats, 5 kits (Clean / PS1 / Crunchy are the original
  sounds), REVERSE and TRIPLET as buttons. Its lock button is gone.
- Ride cymbal rebuilt in every kit: it sounded like a church bell.
- BEAT 1 button now moves beat 1 for every module. Tempo settings has
  "Beat effects follow: the song's real beats / one fixed BPM".

## Earlier the same day: TRIP HOP DRUMS module (`trip`) + song beat map

- New module with 54 beats in 6 banks of 9, 10 synthesized kits, held moves
  (fill, half time, chop, rolls, drop) and number-pad control. No sliding on
  pads: every function is its own button. A beat stays on by itself, so one
  mouse can play fills over it. Details in `AI_HANDOFF.md` section 8b.
- The old fixed BPM grid was measured on 6 real songs: typical beat error
  73-146 ms on 5 of them (live bands drift; one BPM was detected wrong). The
  new module uses a beat map instead.
- Also documents: the PC copy had lyrics / viewer buttons / melody changes
  (build 2026-12-14) that were never pushed before this one.

---

## Read this first

The owner is not a programmer. Explain in plain language, say what you
actually changed, and do not describe anything as working until you have run
it. Several real problems in this project came from an assistant writing code
against assumed internals and then reporting success. See **Working on this
safely** at the bottom; it is the most important section here.

### Owner's standing preferences

- Suggest ways to save tokens when possible.
- If a task is easy for them but token-heavy for the assistant, say so plainly
  in capitals before doing it.
- Offer options before uploading visual changes such as logos.

---

## Dependencies (all of them)

- **98.css** 0.1.21 from jsDelivr, unpkg as fallback — the Windows 98 styling
- **Google Fonts** — the pixel typeface
- **lamejs** 1.2.1, loaded lazily the first time you export MP3

Nothing else. WAV, FLAC and AIFF are written byte by byte in this file. Beat
detection, key detection and the melody/harmony analysis are hand-rolled.
There is no audio-analysis library and no MIDI support. An earlier version of
this file credited Meyda and claimed MIDI; both were fabrications.

---

## How the code is laid out

**Audio** runs through a single `AudioWorkletProcessor` whose source sits in
this same file. It owns `pos` (the read head), `ghost` (the true timeline),
looping, stutter, reverse, tape stop and the chaos-reel shuttle. The main
thread talks to it with `send({t:'...'})`. Message types currently handled:
`load play pause seek region grid redetect xy xyp pitch stut stdir shuttle
tape rev pump gate crush ring smear stp half double close`.

**Video** is an HTML `<video>` kept in sync with the audio position, drawn to
canvas each frame: `drawVideoFx` (warble, aqua sway, etc.) → `drawScene`
(Aqua / Acid / Angel) → the CRT pass (`crtBegin`, `crtWarp`, `crtEnd`).

**Modules** are entries in `MODS`, arranged by the user on a grid:

| id | name |
|---|---|
| `xy` | FX PAD A |
| `xy2` | FX PAD B |
| `pd` | PUMP · DUCK |
| `rt` | REVERSE · TAPE |
| `stut` | STUTTER |
| `pitch` | PITCH |
| `aquaM` | AQUA |
| `acidM` | ACID 303 |
| `angelM` | ANGEL VOICES |
| `gate` | GATER |
| `dnb` | PS DRUM & BASS |

**Settings** come from three tables: `SPEC` (per module), `FXSPEC` (per
effect) and `screenRows()` (per screen). `panelRows(id)` assembles them. Rows
marked `adv:1` hide behind a "More settings" fold.

**Values** go through `getV(ns,k)` / `setV(ns,k,v)`, backed by
`localStorage['remixer.cfg']`. The full set of keys the app writes:
`remixer.cfg`, `remixer.layout3`, `remixer.layout2` (legacy, migrated),
`remixer.v`, `remixer.font`, `remixer.viewer`, `remixer.mix`, `remixer.vlock`,
`remixer.vpan`, `remixer.recfmt`, `remixer.chLive`, `remixer.more.*`, `remixer.tapMode`, `remixer.plAuto`, `remixer.plRep`, `remixer.plFade`, `remixer.plFadeLen`, `remixer.plPos`, `remixer.tbOrder`, `remixer.sets`, `remixer.plTempo`, `remixer.plSetBpm`, `remixer.kp`,
`remixer.dnbAdded` (one-time flag: puts the drum & bass module on an old
saved layout once; removing the module afterwards keeps it removed).

**Chaos toys** (`chaosDrive`) spin a 3D object to scramble a module's
settings. The tape one is different: it shuttles the transport instead.

---

## Traps that have already bitten

- **`defOf` resolution order.** It checks `PADDEF`, then `SCREENS`, then the
  spec tables. A new screen setting whose default is not added to
  `SCREENDEF`/`SCREENS` renders as `undefined%`.
- **`<select>` returns strings.** A numeric dropdown option carrying the
  number `3` never matches a stored `"3"`, so the control silently snaps back
  to its first entry. The handler now coerces numerics; keep it that way.
- **Brace-less loops.** Appending a statement to `for(…) doThing();` puts it
  outside the loop. This shipped a `ReferenceError` that only fired when a
  fish jumped.
- **Per-key scene state.** `scn[key]` holds separate bubbles and particles for
  each screen, so two screens never render identically. Any test that
  compares one screen against another will see a few hundred pixels of
  difference that are nothing to do with the change.
- **The animation loop clears per-frame arrays.** Reading something like
  `FISHLIT` in a separate call from the render that filled it returns zero.
  Measure inside the same expression.
- **Stale files served from Pages.** A leftover `Re-mixer.html` sat in the
  repo for a day serving a frozen copy of the app to anything bookmarked to
  it. Deleted. `index.html` is the only page the site serves.

---

## Build stamp and the reset dialog

`const BUILD='…'` near `const wcan` is bumped on every save. It shows under
the "Load song…" prompt and in the **?** dialog on the menu bar. **Bump it
whenever you change the file** — it is how the owner tells whether a device is
running the current copy, and it settled a long-running "why is my phone not
updating" question in one glance.

The ? dialog also has:

- **Reload fresh copy** — clears the Cache API, unregisters service workers,
  reloads with a cache-busting query. Settings kept.
- **Clear saved data** — the same, plus removes every `remixer.*` key.

---

## Testing

There is no test suite in the repo. Changes are checked with a throwaway
Playwright + headless Chrome harness:

1. Copy `index.html`, injecting `window.__G=c=>eval(c);` before
   `function padAmts(id){` so a test can reach inside the main closure.
2. Load over `file://`, seed `localStorage` with a layout, reload.
3. Drive it with `__G("…")`, assert on state, screenshot a module.

Two limits worth knowing:

- **No audio device in headless Chrome.** The worklet never starts, so
  anything downstream of `ctx` cannot be exercised — only message plumbing and
  pure logic. Sound changes are structural checks, never heard.
- **Syntax-check before screenshotting.** Extract the `<script>` body and run
  `node --check`. A page with a syntax error still draws a window frame and
  can look fine.

---

## Working on this safely

Every one of these comes from something that actually went wrong here.

1. **Read the real code before patching.** Do not write edits against what you
   assume the internals look like.
2. **Make patches assert that each target string exists, and check the patch
   reported success.** A failed patch writes nothing and the app still loads,
   so the next test passes and proves nothing. A radiation feature was
   described to the owner as finished, and committed, when the patch had
   aborted and written zero lines.
3. **Test the patched copy**, not the file you started with.
4. **Commit messages must describe the diff.** Two commits here were wrong
   about their own contents — see below.
5. **Verify before reporting.** Measure, screenshot, and say what the
   measurement was. If something cannot be verified from here — audio, or the
   live site — say so rather than implying it was checked.

### Known-bad commit messages

- `137723c` "feat: add Radiation FX option to Old TV filter" contains **no
  radiation code**. It actually holds the settings-menu reorganisation, the
  Angel swell toggle and the Aqua bubble voices. Radiation landed later, in
  the commit that also rewrote this file.
- `f5eff0f` describes ripple and vowel work but also contains a full rewrite
  of the fish plop sounds.

Read the diffs, not the subject lines.

---

## Recent work, for context

Newest first. All of this is in `main`.

- KEY button (tempo display, next to AUTO): keeps the
  song's original pitch when it plays faster/slower (`keepPitch`, worklet
  `kp` → Pitch shifter ratio × 1/tempo). Greyed at normal speed. Saved per
  song (`cfg.kp`) and in sets (`opts.kp`); key `remixer.kp`. Measured 440 Hz
  at 1.25×: 550 Hz off, 441.7 Hz on.
- Crossfade visuals: the next song's waveform is drawn (pink, brightening)
  over the fade section of the current one (`xfNow()`), and its video fades
  over the current picture (`xfMixVideo()`, same curve as the sound). At the
  take-over the already-running next video becomes the main video (no
  reload). `xfAt()` computes the bar-aligned fade start for both.
- drum duck in the drum & bass module. Worklet `dk` stage:
  1024-pt STFT, 75% overlap, L/R packed in one complex FFT; harmonic/
  percussive mask (time level = running mean of log magnitude over 31 frames
  ≈ 1/6 s, frequency level = median of 17 bins; Full squares the mask); low
  band <150 Hz extra cut at Med/Full. 2 frames look-ahead → 1535 samples
  (~32 ms) delay while it runs (`dkRun`, on while the module is on screen or a
  locked duck is on); drums compensate via `songLat`. Measured on a test mix:
  duck 0 = identical (1e-7); Full ≈ snare −10 dB, kick −20 dB, held chord
  −0.5 dB; ~6% CPU on the test machine. UI: rate buttons replaced by DUCK
  Light/Med/Full + AUTO (duck while a break plays); DUCK pad (hold/lock) under
  the pads. Keys `dnb.dkLvl`, `dnb.duck` (auto).
- Viewer menu button removed (taskbar's Video viewer button does it). Tray
  Rainbow button is a plain raised button, pressed only when on. Drum & bass
  breaks line up with the song's bars: `detectBar` scores which beat is "1"
  (bright hits on 2 and 4, kick on 1) at decode → `barOff`; drums count from
  `dnbO()` instead of `offSec`. Windows come to the front when touched or
  dragged (z 20–79; dialogs 86, taskbar 90, menus 95). Rainbow also covers
  the sky (`#desk`), with the clouds inverted.
- saved sets. Each playlist item keeps `cfg` (trimA/B,
  selOn, bpm, off, speed) captured on leaving the song (`songCapture`) and put
  back on load (`songRestore`), plus optional pinned effects `fx` (✦). Tempo:
  `PL.tempo` 'song' (each song's own speed) or 'set' (`PL.setBpm`, speed =
  setBpm/bpm). Crossfade passes the next song's trim start and speed to the
  engine (`nload{start,rate}`; promote keeps that speed). A set = songs (file
  names + cfg + fx), order, current, tempo, fade options, effect settings
  (`fxSnap` — skips viewer/wave/tempo looks), layout and locks (`lockSnap` /
  `lockApply`). Stored in `remixer.sets`; Export/Import `.remixset.json`.
  Opening asks for the songs (matched by file name); unmatched ones stay as
  missing rows (skipped) with Find missing…; extra picks go on the end.
- Rainbow is now driven by script (the CSS version froze
  when Windows animations are off: `prefers-reduced-motion`). More vivid:
  `::after` colour layer at .8, `::before` overlay layer with a per-window
  beat flash (windows flash on different beats of the bar) and a glint that
  sweeps every 2 bars. Lit pads (`.pad.on`) and drum step lights sit above
  the wash with their own cycling colours. Also tints `#mpop` menus.
  Fish: columns drawn one per pixel (`x0+k`) — the old spacing (L/(L-1) px)
  left see-through vertical lines in 14 of 16 test fish, now 0; glow gets
  scanlines (every other row darker), body drawn on top stays crisp.
  Taskbar: Playlist button removed from the menu (taskbar only, `plToggle`);
  chaos toy / Tempo / Record / Modules / Help get buttons while open (click =
  tuck away / bring back via `.tbHide`); buttons drag to reorder (visible ones
  only), order in `remixer.tbOrder`.
- trim-bracket grab zone (`hitHandle`) moved outward:
  extra reach (8 px mouse / 26 px touch) is on the outside of each bracket;
  inside, a bracket only grabs from its line and its drawn tab, so you can
  seek right up to the end of the selection.
- waveform follow: scrolling/zooming by hand sets `vFree`,
  which stops the view chasing the playhead (it used to snap back after
  1.5 s); following resumes once the playhead is inside the view.
- waveform scrollbar 16 px (was 11) with the checkered
  `--dither` track; invisible 6 px grab zone above the bar and thumb
  (`::before`) so near misses don't move the selection; clock lifts above it.
- font picker moved into the ? window; top menu is now one
  row (Playlist, Layout, [Viewer], Vol, L-R — `#mix` wraps only below 170 px).
  Rainbow switch `#tbRain` in the taskbar tray, kept in step with the viewer's
  `.vrain` via `refreshVLock()`.
- Rainbow (viewer menu) now tints every window: `body.rainbow`
  adds a `::after` layer (mix-blend-mode: color, keeps brightness) to #app,
  #viewer, #plist, #chaos, #taskbar and dialogs, each with its own speed
  (`--k`), direction, phase (`--d`) and axis. One cycle = 8 beats of the heard
  tempo (`--rbs`). Pointer-events none, so everything stays clickable.
- "Load song…" removed (Playlist adds songs; tapping the
  empty waveform opens the file picker; both warm up the audio engine). The
  ? help button moved into the player's title bar. Taskbar always shown
  (windows are 30 px shorter to make room) with buttons for re-mixer, Video
  viewer (desktop; reopens it after ×) and Playlist; click = minimize /
  restore, pressed-in = showing.
- player and viewer minimize separately (`body.minApp` /
  `body.minView`, was one `body.min`); a Win98 `#taskbar` appears with a
  button per minimized window; clicking the sky restores both. Playlist is a
  floating, non-modal window dragged by its title bar like the chaos toy
  (kept on screen, position in `remixer.plPos`).
- playlist restyled (Win98 window, green LCD list, song
  lengths read from file headers, total time, now-playing line). Tap = select,
  tap again / double-click = play; Remove / Shuffle (playing song to top) /
  Clear. Crossfade: worklet has a second deck (`nload`, `nxstart{at,len}`,
  `ncancel`, posts `promoted`); equal-power fade, effects apply to the mix.
  Main thread prepares the next song ~45 s before the end (`decodeSong`, which
  restores `songAna` so the current song's analysis isn't overwritten), arms
  the fade on a bar line so it ends exactly at the song end; Auto = 4 bars
  (3–20 s). `loadFile` split into `mountVideo` / `decodeSong` / `useSong`.
  Song speed carries over a crossfade. Keys `remixer.plFade`,
  `remixer.plFadeLen`.
- stay loaded when minimized. Nothing in the app unloads
  on hide — the phone discards the page. Fixes: (1) song kept as Int16 in the
  worklet (one read site, scaled by 1/32767) = half the memory; output matches
  the float version within half a 16-bit step. (2) `keepAlive()` plays a
  silent looping WAV `<audio>` while playing + Media Session (title, play,
  pause, stop, previous, next), so Android treats the page as a music player.
  Not testable from here on a real phone.
- Media controls + playlist. Transport: ⏮ `#tStart` (back to start; within
  2 s of the start → previous song), ■ `#tStop` (pause + back to start),
  ⏭ `#tNext`. Menu `#plBtn` opens `#plist`: tap a row to play, drag ≡ or
  ▲▼ to reorder, ✕ to remove (the playing song keeps playing). "Load song…"
  now takes several files and adds them to the list. Songs are File objects
  in memory (`PL.items`) — the list empties on reload. Auto-next on song end
  (`remixer.plAuto`, default on), repeat list (`remixer.plRep`). Drag trap:
  never move the dragged row in the DOM, it drops pointer capture — move its
  neighbours instead. `loadFile` now returns true on success.
- Layout changes keep locked effects. `allOff()` (run by `buildLayout`) now
  only lets go of what fingers held; locked effects keep running and stay
  locked. `repaintFx()` relights locks and pads after a rebuild. `fxLive(id)`
  = on screen OR locked: XY pads, Aqua, Acid, Angel and the viewer marks use
  it, so a locked effect keeps working with its module removed. Re-add the
  module to unlock it.
- Lock buttons react on `pointerdown` (phones send `click` only for the first
  finger, so a lock tapped while holding an effect was ignored). Turning a
  lock off keeps whatever a finger still holds until it lets go: `fx.*.down`
  for Pump/Duck/Reverse/Tape, `fx.pitch.down`, `fx.stut.held` (now tracked in
  lock mode too), `dn.down` + `dnbUnlatch()`. Tested with simulated
  multi-touch (CDP) — note CDP can't lift one finger of two.
- Aqua: touching the pad no longer plays bubble notes by default (visual
  bubbles still appear). Setting `aqTap` "Sound on touch" turns it back on.
- Song speed. The worklet has `tempo` (message `speed`), and **the ghost
  timeline now moves at tempo × Pitch speed** (Speed/Keep-pitch modes), so
  grid effects, loops, stutter and the drum module stay locked when the song
  is sped up. Pitch Speed mode no longer jumps back on release. Reports carry
  `gr` (timeline speed) → main-thread `ghostR`; `estPos`/`heardPos` use it.
  Main thread: `speed` (0.5–2), `setSpeed()`, Tempo sheet has a Song speed
  section; TAP sets speed or grid (`tapMode`, key `remixer.tapMode`). AUTO
  resets grid and speed. New song resets speed to 1. Echo delay and bubble
  timing use `bpm*speed`.
- Drum & bass chops: hold a break and slide up (CHOP edit, 1/8 repeat, 1/16
  and 1/32 stutter with rising pitch) or down (half-time, reverse, 3-step
  triplet loop); slide sideways in the same row to swap breaks mid-chop.
  Sliding on SNARE/HATS shifts roll speed. Chop changes land on the next
  step (`dn.chopPend`). Setting `cdist` = pixels per chop level.
- PS DRUM & BASS module (`dnb`). Four two-bar breaks
  (`DNB_PAT`), snare and hat rolls, a Reese bass and a sub drop, all
  synthesized in the file, rendered at 22 kHz / 10-bit for the PS1 feel.
  Scheduled from `dnbSched` (25 ms timer) on the song's *ghost* timeline, so
  stutter and reverse don't drag the drums; with the song paused it free-runs
  at the song's tempo. Beat rate Auto picks ½×/1×/2× nearest 172 BPM. Setting
  values are text (`x2`, `r16`) on purpose: the chip handler turns
  number-looking strings into numbers. Timing checked by rendering through an
  OfflineAudioContext with a proxied clock: hits within 0.0006 of a 16th.
  Not heard on a real device yet.
- Reverse and Tape Stop merged into one `rt` module; old layouts migrate
  automatically and the separate modules are retired.
- Module menu bars and the chaos readout locked to one line; overflow scrolls
  sideways instead of stealing height from the canvas.
- Acid 303's Accent and Slide pads hidden by default, behind a **Perform
  pads** setting.
- Fish: skeletons in the viewer at Radiation Hot and above; a green glow when
  acid is running, with the acid backdrop dimmed behind each fish so they read
  against it.
- Radiation screen effect — animated grain, monochrome, static tears, rolling
  tracking band, inverted frames. Viewer menu and a per-screen slider.
- Waveform scrollbar for panning while zoomed.
- Pitch module: eight selectable pad sets instead of one fixed row.
- Stutter: Direction (forward / reverse / ping-pong) replaced the old Slide
  mode chooser.
- Chaos reel winds the song; with Spin-up on it spins back up on release.
- Chaos toys: dragging up now tilts up.
- Aqua: musical bubble bloop, six fish plop voices with a picker, ripples
  confined to below the waterline.
- Angel: Volume swell mode picks its own vowel, OOH through AAH.
