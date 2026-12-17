# re-mixer — complete handoff for an AI assistant (ChatGPT, Claude, etc.)

Read this whole file before touching the code. It was written from the real
source (build `2026-11-29 09:15 UTC`, ~580 KB, ~5,120 lines), not from memory.
`NOTES.md` in the same folder is the shorter running changelog; this file is
the map.

---

## 0. The five rules (read these even if you read nothing else)

1. **The owner is not a programmer.** Explain in plain language. Say exactly
   what you changed. Never say something works unless you ran it and say how
   you checked. If you could not check something (audio quality, the real
   phone, the live website), say so plainly.
2. **Read the real code before editing.** Search for the exact text you will
   replace. Many past bugs came from editing against imagined function names.
   Earlier in this project an assistant pasted "code" for functions that did
   not exist (`drawFish` with made-up arguments, `FISHWIDTH`, etc.) and said
   it was done. Nothing had changed.
3. **Every edit must prove it applied.** Use a patch script that counts each
   target string and stops if it isn't found exactly once (examples in §12).
   A failed edit writes nothing, the app still loads, and a later test passes
   while proving nothing.
4. **Bump the build stamp on every change** (`const BUILD='…'`, search for
   it). The owner checks it under the waveform and in the **?** window to know
   which copy a device is running.
5. **Syntax-check, then test the patched copy.** Extract both `<script>`
   blocks and run `node --check` on each. A page with a syntax error still
   draws its window frame and can look fine in a screenshot.

### Owner's standing preferences
- Suggest ways to save tokens when possible (search the big file instead of
  reading it whole).
- If a task is easy for the owner but token-heavy for the assistant, say so
  plainly in CAPITALS before doing it.
- Offer options (mockups/screenshots) **before uploading visual changes**
  such as logos or new layouts. "Uploading" = pushing to GitHub.
- When making or editing 3D models: no gaps or holes you can see through.
- The owner says **"push"** when they want GitHub updated. Don't push
  without that (or an explicit "go ahead and push").

---

## 1. What the app is

A single-file web app for performing live audio and video effects over songs
(and music videos), styled like Windows 98. Used on **Android Chrome** (main
target) and **desktop Chrome**.

- Working copy on the owner's PC: `C:\Users\sonic\Desktop\re-mixer\index.html`
- Repo: https://github.com/ahab20xx/re-mixer (branch `main`)
- Live site: https://ahab20xx.github.io/re-mixer/ (GitHub Pages from `main`,
  takes 1–2 minutes to update after a push)
- Everything is in `index.html`. No build step, no framework, no npm.
- The Desktop folder also contains many big song/video files used for
  testing, a `Claude outputs` folder (screenshots/mockups), and an old
  `Re-mixer.html` that is **not** part of the app (it was removed from the
  repo because Pages served a frozen copy from it). Don't recreate it.

### Getting the latest onto a device
After a push: open the site → **?** (top right of the player's title bar) →
**Reload fresh copy** (clears caches/service workers, reloads with a
cache-busting query, keeps settings). **Clear saved data** does the same and
also deletes every `remixer.*` storage key. On the PC with the local file,
Ctrl+F5.

### Dependencies (all of them)
- **98.css** 0.1.21 from jsDelivr (unpkg fallback) — Windows 98 look
- **Google Fonts** — the pixel typeface
- **lamejs** 1.2.1, loaded lazily the first time you export MP3
Nothing else. WAV/FLAC/AIFF writers, tempo/key/bar detection, melody
analysis, the drum duck (FFT) are all hand-written in the file. There is no
audio-analysis library and no MIDI. (An old version falsely claimed Meyda and
MIDI.)

---

## 2. File layout (top to bottom)

1. `<style>` — all CSS. Win98 bevels come from variables: `--raised`,
   `--sunken`, `--win`, `--face` (#c0c0c0), `--dither` (checkered grey),
   `--title` (navy). Responsive: phone first; `@media (min-width:980px)`
   puts the player and the Video viewer side by side on desktop.
2. HTML:
   - `#desk` / `#deskImg` — the cloud desktop background (parallax).
   - `#app` — the player window: title bar (`.tbar` with `#logo`, `#song`,
     `.tbtns` = **?** `#aboutBtn`, _, □, ×), `#menu` (Layout button + `#mix`
     Vol/L-R sliders), `#wave` (waveform canvas `#wcan`, `#waveMsg`, `#time`,
     zoom buttons, `#wScroll`/`#wThumb` scrollbar, `#selBtn`, `#loopBtn`),
     `#trans` (⏮ `#tStart`, ■ `#tStop`, ▶ `#play`, ⏭ `#tNext`, ● `#rec`,
     `#tempo` display with `#bpmVal`/dots/KEY `#kpBtn`/AUTO `#bpmAuto`,
     TAP `#tap`),
     `#fx` (module grid + settings `#panel`), `#edbar` (Layout edit bar).
   - `#taskbar` — always visible bottom bar: buttons with `data-w` = `app`,
     `viewer`, `plist`, plus buttons created in JS for open windows
     (`chaos`, `sheet`, `recDlg`, `picker`, `about`) and `.tray` with the
     Rainbow switch `#tbRain`.
   - `#viewer` — Video viewer window (desktop only), menu bar, `#vcan`.
   - `#chaos` — chaos toy window (floating, draggable).
   - `#picker` (module picker), `#recDlg` (save recording), `#plist`
     (playlist — floating, draggable, NOT modal), `#about` (help: build stamp,
     font picker `#fontSel`, reload / clear data), `#sheet` (Tempo sheet:
     song speed + beat grid). Dialogs share class `.sheetIn`.
   - `#mpop` — the dropdown menu used by every module menu bar.
3. `<script>` #1 — the **AudioWorklet processor** source (class `Remixer`),
   loaded into the audio thread as a Blob. Also run on the main thread by
   `fallbackEngine()` if worklets fail.
4. `<script>` #2 — everything else (main thread).

Searching tips: function names below are exact; search `function name(` or
`name=`. Line numbers drift; don't rely on them.

---

## 3. The audio engine (worklet `Remixer`, script #1)

### Two clocks — the most important concept
- `this.pos` — the **read head** (what you hear). Stutter, reverse, loops,
  tape stop and the chaos-reel shuttle move it around.
- `this.ghost` — the **true timeline** ("where the song would be"). Every
  beat-locked thing (stutter grid, gate, pump, the drum module, loop region
  end) counts on `ghost`.
- Both advance by `rate × (Pitch speed ratio psR, unless Pitch is in
  keep-tempo mode 'k') × this.tempo` per sample (ghost ignores stutter/
  reverse). `this.tempo` is the song-speed control (glides to `tmT`).
  Before this was fixed, Pitch speed mode moved only `pos`, so beat effects
  drifted and releasing Pitch jumped back ~0.8 s.

### Song storage
`this.L` / `this.R` are **Int16Array** (16-bit, half the memory of floats —
an hour-long mix is 0.69 GB instead of 1.38 GB). The only sample read is
`rd(p)` (linear interpolation × 1/32767). The next-deck read is inline in
the crossfade block. Recordings/exports use separate buffers.

### Messages the engine accepts (`send({t:…})` from the main thread)
`load play pause seek region grid speed kp pitch stut stdir stp shuttle tape
rev pump gate crush ring smear xy xyp nload nxstart ncancel dk`
- `load {L,R}` — new song (transfers the Int16 buffers); clears next deck.
- `region {a,b,loop}` — trim A/B in samples, loop flag.
- `grid {spb,off}` — samples per beat and first-beat offset.
- `speed {v}` — song speed (0.25–4, UI limits 0.5–2).
- `kp {on}` — KEY: keep the original pitch when the song speed isn't 1.
  Reuses the Pitch module's shifter (two crossfaded moving taps on a delay
  line, `psTap`): the shifter ratio becomes (Pitch module's ratio) × 1/tempo.
  Measured: 440 Hz tone at 1.25× → 550 Hz with KEY off, 441.7 Hz with KEY on;
  with Pitch +5 (keep-tempo) on top → 587.2 Hz (exactly +5). During a
  crossfade the correction follows the current song's speed, so an incoming
  song at a different speed is only corrected once it takes over.
- `nload {L,R,start,rate}` — load the **next deck** for a crossfade, starting
  at sample `start` (the next song's trim start), playing at `rate`.
- `nxstart {at,len}` — start the fade when `ghost ≥ at`, over `len` timeline
  samples (equal-power cos/sin). When done (or the current song reaches its
  end) the next deck is **promoted**: becomes the song, `pos=ghost=nPos`,
  `tempo=nRate`, posts `{t:'promoted',p}`.
- `ncancel` — drop the next deck.
- `dk {run,a,lvl}` — drum duck (see §8). `run` toggles the stage (adds
  1535 samples ≈ 32 ms delay while on), `a` 0..1 amount, `lvl` `l|m|f`.

### Messages the engine posts
- `{t:'pos', p:ghost, q:pos, r:read-head speed, ct:audio time it's heard,
  gr:timeline speed}` every 4 blocks while playing.
- `{t:'ended'}` at the end of the region (no loop).
- `{t:'promoted', p}` after a crossfade.

### Processing order inside one sample
tape stop / warble → `rd(pos)` (+ seek anti-click `xf`) → **crossfade next
deck mix** → **drum duck STFT stage** → glitch slices → … effects (crush,
ring, smear, gate, pump…) → output gain → region end check (promote / loop /
ended). Note the old internal `this.xf` is the anti-click jump fade, NOT the
song crossfade (that's `nx…`).

---

## 4. Main-thread audio graph and timing

`ensureAudio()` builds: `node` (worklet) → `hp` (high-pass, used by the
Pump·Duck "duck") → `hs` (high-shelf) → … → `bus` → `comp` (limiter:
threshold −1 dB, ratio 20) → `mPan` → `mVol` → destination; `recDest`
(MediaStream for recording), `analyser`, echo/reverb sends from `bus`. The
drum module's synth (`dn.out`/`dn.lvl`) connects to `bus` (`dn.bus`).

Timing globals (main thread):
- `posS` (= ghost, from reports), `posAt` (performance.now of report),
  `posQ`, `rateR` (read-head speed), `posCt` (audio time), `ghostR`
  (timeline speed).
- `estPos()` = posS advanced by elapsed × ghostR; `heardPos()` = estPos minus
  output latency.
- `bpm`, `offSec` (beat grid), `detected` (auto-detected grid), `speed`
  (song speed), `keepPitch` (KEY button; `setKeepPitch()`, `kpPaint()`;
  sent again in `sendGrid()` after every load), `barOff` (beats from grid origin to the song's beat 1,
  from `detectBar`), `songKey`, `songAna` (melody/harmony analysis).
- `schedBase()` → `[posQ,posCt]` for read-head-locked schedulers (Acid,
  bubbles). The drum module uses the **timeline** instead: `dnbBase()` →
  `[posS,posCt]`, `dnbR()` timeline rate, `dnbO()` bar origin in samples,
  `songLat` extra delay while the drum duck runs.

---

## 5. Loading songs

- `loadFile(file)` = `xfCancel()` → pause → `mountVideo(file)` →
  `decodeSong(file)` → `useSong(d)` → `send load` → reset trims →
  `sendGrid()`, `applyAll()`, `sendPump()`. Returns **true** on success.
- `mountVideo(file)` creates `vid` (+ `vidB`, a spare copy parked at the
  loop start for seamless loops) inside a hidden `#vhold` div.
- `decodeSong(file)` decodes and analyses WITHOUT touching what's playing:
  `computePeaks`, `detectTempo`, `detectBar`, `analyzeSong` (this writes the
  global `songAna`, so decodeSong saves and restores it), converts to Int16.
- `useSong(d)` applies peaks/tempo/key/analysis/bar/length.
- Video sync: `syncVideo()` keeps `vid` in step with the read head (rate
  nudging instead of seeking — seeking freezes video), keeps a ~3.5 s frame
  history (`grabFrame`, `frameAt`) to replay during stutter/reverse. The
  picture used by the viewer and pads is `vshow` / `vHi`.

---

## 6. Playlist, sets, crossfade

### Playlist (`PL`)
`PL={items,cur,gone,loading,sel,tempo,setBpm,baseFx,lastPinned}`. Item =
`{file, fname, name, id, dur, cfg, fx}`. `file` is a `File` (in memory only
— browsers can't reopen files after reload, so the list empties on reload).
Missing songs (from an opened set) have `file:null` and are skipped.
- `plAdd(files, loadFirst)`, `plGo(i, autoplay)`, `plNextIdx()` (skips
  missing; wraps if Repeat), `plEnded()` (auto-next), `plRender()`,
  `plReorder(ids)`, `plRemove(id)`, `plDurations()` (reads lengths from file
  headers one at a time), `plToggle()` (opened from the taskbar — there is
  no Playlist button in the menu any more).
- Tap a row = select; tap again / double-click = play. Drag ≡ to reorder.
- "Load song…" button was removed; the Playlist's **Add…** adds songs, and
  tapping the empty waveform opens the file picker.

### Per-song setup
`songCapture(it)` (when leaving a song) stores `it.cfg={trimA,trimB,selOn,
bpm,off,speed,kp}` (`kp` = KEY on/off); pinned songs (`it.fx`, shown ✦) also store their effect
settings. `songRestore(it)` puts them back after the song loads.
Tempo modes: `PL.tempo='song'` (each song's own speed) or `'set'` (one BPM
`PL.setBpm`; speed = setBpm / song bpm).

### Saved sets
`setSnapshot(name)` → `{app:'re-mixer set', v:1, name, saved, cur, tempo,
setBpm, opts:{auto,rep,fade,fadeLen,kp}, songs:[{file,name,dur,cfg,fx}], fx,
layout, locks}`. Stored in `remixer.sets` (object keyed by name) and
exportable as `<name>.remixset.json`. `setOpen(s, files)` matches picked
files by exact file name, then by lower-case base name; unmatched songs stay
as missing rows (yellow note + **Find missing…**); extra picked files go on
the end. `fxSnap()` / `fxApply()` copy effect settings but skip the looks
(`viewer`, `wave`, `tempo` namespaces). `lockSnap()` / `lockApply()`
restore locked effects.

### Crossfade (`XF`)
`XF={id,prep,busy,armed,at,len,start,rate,nlen,nv,gen}`. A 200 ms interval:
when "Fade songs together" is on and the song is ~45 s from its end, it
decodes the next song (`decodeSong`) and sends `nload` with the next song's
trim start and speed (set-BPM aware). ~2 s before the fade point it sends
`nxstart` with `xfAt()` (a bar line so the fade ends exactly at the song
end). Auto length = 4 bars at the song tempo (3–20 s), or 3/6/10 s.
`xfPromoted(pos)` finishes the take-over (captures outgoing song, hands over
the already-playing next video, `useSong`, `songRestore`). `xfCancel()` on
any manual change. `xfNow()` gives fade progress `k` and the next song's
position from what you hear — used by:
- the **waveform overlay** (pink next-song waveform over the fade section,
  drawn in the waveform draw loop with `lighter` blending),
- `xfMixVideo()` — blends the next video (`XF.nv`) over the current picture
  with alpha sin(k·π/2) into canvas `xfMix`, which becomes `vshow`/`vHi`.

### Staying alive when minimized (phones)
`keepAlive(on)` loops a silent 10 s WAV in an `<audio>` element while
playing and sets Media Session state; `mediaMeta()` sets the title; Media
Session handlers map to play/pause/stop/previous/next. Not verifiable from
a headless test — only on the real phone.

---

## 7. Modules, settings, locks, layout

### Modules (`MODS`, arranged on the grid by the owner)
| id | name |
|---|---|
| `xy` | FX PAD A |
| `xy2` | FX PAD B |
| `pd` | PUMP · DUCK |
| `rt` | REVERSE · TAPE (old separate `rev`/`tape` layouts migrate) |
| `stut` | STUTTER |
| `pitch` | PITCH (8 pad sets; modes Speed / Keep tempo / Keep pitch) |
| `aquaM` | AQUA (water scene, fish, bubbles, fishing) |
| `acidM` | ACID 303 |
| `angelM` | ANGEL VOICES |
| `dnb` | PS DRUM & BASS |
| `trip` | TRIP HOP DRUMS |
| `gate` | GATER |

### Settings
- `cfg` (a `const` object, persisted as `remixer.cfg`) via `getV(ns,k)` /
  `setV(ns,k,v)`; `setV` saves and calls `applyCfg(ns)` + `refreshMenus()`.
  `aquaM/acidM/angelM` settings live under namespace `fx`.
- Tables: `SPEC` (per module), `FXSPEC` (per effect), `screenRows()` (per
  screen); `panelRows(id)` assembles them; `adv:1` rows hide behind "More
  settings". Menus: `MENUS[id]`. Chaos toy looks: `CHAOS_STYLE`, `VAPOR`.
- `defOf(ns,k)` resolution: `PADDEF` → `SCREENS` → spec tables. A new
  screen setting needs its default in `SCREENDEF`/`SCREENS` or it shows
  `undefined%`.

### Locks and fingers
`fx[k].latch` = locked. Lock buttons react on **pointerdown** (phones only
send `click` for the first finger). Fingers are tracked so unlocking keeps
whatever is still held: `fx.*.down`, `fx.pitch.down`, `fx.stut.held`,
`dn.down`. `toggleLatch(k)`.

### Layout
`layout` (array of `{id,w,h}`), `saveLayout()`, `buildLayout()` (rebuilds
the grid). `buildLayout` calls `allOff()` — which now **only lets go of
held (unlocked) effects; locked effects keep running and stay locked**, and
`repaintFx()` relights locks/pads afterwards. `fxLive(id)` = on screen OR
locked, so XY pads, Aqua, Acid, Angel keep working with their module
removed. `onPage(id)` = module in the layout.

---

## 8. Drum modules (`dnb`, `trip`) and the shared drum duck

- Both are instances of one engine: `makeDrums({ns,banks,beats,fills,kits,
  tgt,out,extra,...})` -> `DNB`, `TRIP` (also in the `DRUMS` list). State is in
  `D.th`, settings in `cfg.dnb` / `cfg.trip`. Fix a drum bug once, both get it.
- DNB extras (`thExtra`): held SNARE / HATS rolls, REESE on/off, SUB, DUCK.
- DNB kits with `old:[rate,bits,smooth]` are the original sounds.
- Number pad goes to the drum module touched last (`npNow()`).
- **Drum duck** (top row DUCK Light/Med/Full + AUTO; DUCK pad hold/lock):
  worklet STFT 1024 pt, 75 % overlap, L/R packed in one complex FFT,
  harmonic/percussive mask (time level = running mean of log magnitude over
  31 frames ≈ 1/6 s; frequency level = median of 17 bins; Full squares the
  mask), extra low cut under 150 Hz for Med/Full. Measured on a synthetic
  mix: off = bit-identical (1e-7); Full ≈ snare −10 dB, kick −20 dB, held
  chord −0.5 dB; ~6 % CPU on the test machine. `dnbDuck()` sends state
  every 300 ms. It cannot fully remove drums from a finished mix — nothing
  can.

## 8b. The drum engine in detail, and the beat map (used by EVERY module)

- **Beat map**: `beatEnv(buf)` (onset envelopes, sliced on the main thread) ->
  `beatFit(E,tempo)` (pure maths, run in a Worker via `beatMap()`; must stay
  self-contained because it is sent as text). Returns `{t:[beat seconds],bar,
  steady}`. Programmed songs (phase agreement `coh>.6`) get one straight grid,
  live bands a smoothed dynamic-programming beat track. Arrives ~1 s after the
  song loads; until then, or if the BPM is set by hand, the plain grid is used
  (`thGrid()` decides). `thB(sec)` / `thS(beat)` convert between time and beats.
- **Who uses it**: `decodeSong` waits for the map (max 9 s) and replaces the
  first BPM guess. `BG.map` / `BG.shift` (BEAT 1 button) hold it; beat 0, 4, 8…
  are bar starts. `sendBeats()` (from `sendGrid()`) gives the engine `{T,b0}`:
  it sets `this.spb` / `this.off` per beat in `local()`, with `beatAt`,
  `posOf`, `grid(p,div)`. (`this.seg` is an OLD loop field: don't reuse it.)
  Main-thread note schedulers use `beatBase()` + `flatB()` / `realB()`, which
  straighten song time onto an even grid. Visuals use `thB(heardPos()/sr)`.
  Never write `(pos-offSec*sr)/step` again: it ignores the map.
- **Switch**: `tempo.lock` = `track` / `fixed`. A hand-set BPM also turns the
  map off until Redetect.
- **Clock** `thClock()`: rides the song; runs free when paused, or when FOLLOW
  is off and the song's speed differs from `th.R0`. Relocks when it returns.
- **Scheduler** `thSched()` (25 ms timer, 160 ms look-ahead) keeps no cursor:
  each pass works out every hit in the window and skips ones already in
  `th.hits`. `thCancel(t)` takes back hits that haven't sounded; any press or
  speed change cancels and re-plans immediately (`thKick()`). Loop wrap handled.
- **Beats** `TH_BEATS` (digits = velocity 1-9, <=3 ghost; `sw` swing; `ly`
  lay-back in 16ths). Checked against published transcriptions: Funky Drummer,
  Impeach, Amen, Levee, Apache, Cold Sweat, Soul Pride, Mardi Gras, God Made Me
  Funky, Funky Penguin, Tighten Up, Meterman, Runnin. The rest are style beats.
- **Kits** `TH_KITS` + `thMake()` (also sent to a Worker as text, so it must
  stay self-contained). ~75 ms per sound: never build them during a press.
- **Waiting for the song**: `th.arm` = beat picked while paused. `togglePlay`
  sets `playP0` (where Play was pressed) and clears the stale `posCt`; the
  engine's first position report calls `D.launch(p0)`, which sets `th.from`
  (the first 16th allowed to sound). The drum duck's 32 ms song delay is what
  gives time to hit a beat right at the start.
- **Repeats** in patterns: `u` 2 hits in a 16th, `t` 3 in one, `v` triplet over
  two, `w` 4 over two (`TH_RAT`).
- **Cowbells** (`C.bell`, rows `e`/`E`) have their own step loop in `thSched`
  (speed `bSpd`) and all follow `th.bs` (ConstantSource, cents) for the slide.
- **Keys** (capture-phase listener, uses `e.code`, so Num Lock doesn't matter):
  1-9 beats, 0 fill, . drop, + 1/8, - 1/16, / half time, * chop, Enter
  stop/start, left/right bank, up/down kit. Only while the module is on screen.
- `rowsOf(e)` gives this module at least 4 grid rows (5 on phones).
- The drum duck (`dk`) is shared: DUCK SONG uses `trip.dkLvl`.
- Tests: drums vs known beat times in headless Chrome, steady song <=0.3 ms,
  drifting song <=7 ms, through speed changes, seek and loop.

---

## 8c. Stutter slide (`STSL`)

`stutSlide(v,pad)` (v -1..1) looks up `stut.up` / `stut.down` in `STSL`. An
entry returns any of `{st, lp, hp, x, fx, t}`: pitch, filters, engine settings,
shared effects (merged into `eff` in `pushFX` via `ST.fx`), pad text. `x` goes
to the worklet as `stfx` -> `this.sx` `{gate,mul,climb,fade,move,pan}`. The
stutter keeps `base` (pad's length), `div` (= base/mul) and `mv` (slice shift).
To add an action, add one `STSL` line; menus and settings pick it up.

## 9. Windows, taskbar, rainbow, waveform UI

- **Minimize**: `body.minApp`, `body.minView` (separate). Taskbar buttons
  minimize/restore; `minimize(w)`, `restore(w)`, `tbSync()` (300 ms).
  Taskbar buttons can be **dragged** to reorder (`remixer.tbOrder`); only
  visible buttons count; neighbours are moved, never the dragged one.
- **Z-order**: windows (`#app,#viewer,#plist,#chaos`) come to the front on
  pointerdown (z 20–79). Dialogs z 86, taskbar z 90, `#mpop` menus z 95.
- **Playlist window** is floating, dragged by its title bar
  (`remixer.plPos`); the chaos window drags the same way.
- **Rainbow** (`body.rainbow`, switch: viewer menu `.vrain` or taskbar tray
  `#tbRain`, stored as `viewer.vrain`): every window (`#desk, #app, #viewer,
  #plist, #chaos, #taskbar, .sheetIn, #mpop`) gets `::after` (colour layer,
  `mix-blend-mode:color`) and `::before` (overlay layer: beat flash + glint).
  A requestAnimationFrame driver sets CSS variables per window (`--rx/--ry`
  position, `--rf` flash, `--gx` glint) — each window has its own speed,
  direction, phase and flash beat. It is driven by JS because a CSS
  animation version froze when Windows has animations turned off. Lit pads
  and drum step lights sit above the wash with their own cycling colours.
  The clouds are inverted (`#deskImg` filter).
- **Waveform**: view `vS..vE` (`setView(s,e,user)`); scrolling/zooming by
  hand sets `vFree` so the view stops chasing the playhead until the
  playhead is inside the view again. Scrollbar 16 px with an invisible grab
  zone above it. Trim brackets: `hitHandle(e)` — extra grab reach is
  **outside** the brackets (8 px mouse / 26 px touch); inside only the line
  and the tab grab, so you can seek right up to the end. Snap-to-beat
  setting affects seeks.

---

## 10. Storage keys (localStorage)

`remixer.cfg` (all settings), `remixer.layout3` (layout; `layout2` legacy,
migrated), `remixer.v`, `remixer.font`, `remixer.viewer`, `remixer.mix`,
`remixer.vlock`, `remixer.vpan`, `remixer.recfmt`, `remixer.chLive`,
`remixer.more.*`, `remixer.dnbAdded`, `remixer.tapMode`, `remixer.plAuto`,
`remixer.plRep`, `remixer.plFade`, `remixer.plFadeLen`, `remixer.plPos`,
`remixer.plTempo`, `remixer.plSetBpm`, `remixer.sets`, `remixer.tbOrder`,
`remixer.kp` (KEY).
Values are JSON. "Clear saved data" removes all of them.

---

## 11. Traps that have actually bitten (don't repeat them)

- **Brace-less loops**: appending to `for(…) x();` puts the new statement
  outside the loop.
- **`<select>` returns strings**; numeric option values never match stored
  numbers. And the **settings chip handler converts number-looking strings
  to numbers** — so chip values like `'2'` become `2` and stop matching.
  Use text values (`x2`, `r16`, `l/m/f`).
- **`defOf` order** (see §7).
- **Per-key scene state**: `scn[key]` gives each screen its own particles;
  comparing two screens' pixels always shows small differences.
- **The animation loop clears per-frame arrays** (e.g. `FISHLIT`); read them
  in the same pass that filled them.
- **Temporal dead zone at load**: code that runs while the script first
  executes can't use things declared later with `const/let` (e.g. `store`
  is declared after much of the UI code). One build broke completely because a playlist
  setting was read with `store.get` too early. Read `localStorage` directly
  or defer.
- **Name clashes**: e.g. `loopOn` is a variable, not a function.
- **Moving a dragged element in the DOM drops pointer capture** (drag stops
  after one step). Move its neighbours instead.
- **Hidden elements report a 0-size rect at 0,0** — exclude them from
  hit-testing / reorder maths.
- **CSS animations stop when the OS has "animations off"** if you add a
  `prefers-reduced-motion` rule — the owner's Windows has that, so drive
  animation from JS when it must move.
- **`send` is a `const`** — can't be wrapped in tests; spy on
  `node.port.postMessage` or check state instead.
- **Waveform double-tap**: two quick taps act differently from one; space
  out test clicks (~700 ms).
- **Pixel art column spacing**: drawing N columns spread over N+1 pixels
  leaves see-through gaps (the old fish bug). Draw one column per pixel.
- **Stale files on Pages**: anything left in the repo is served. Only
  `index.html` (and notes) should be there.
- **Writing to the owner's PC through the Claude device bridge** once
  delivered an older copy because the file was committed right after being
  written; wait ~20 s, then read the file back and compare checksums.

### Commit messages known to be wrong
- `137723c` "feat: add Radiation FX option to Old TV filter" contains no
  radiation code (it has the settings-menu reorganisation, the Angel swell
  toggle and Aqua bubble voices). Radiation landed later.
- `f5eff0f` describes ripple and vowel work but also rewrote fish plop
  sounds.
Read diffs, not subject lines.

---

## 12. How to work safely (the method that has worked)

1. Get the current file (from the repo or the owner's PC). Confirm it
   matches what's on GitHub before you build on it (`cmp`), so you never
   overwrite someone else's change.
2. Find exact anchors with `grep -n` (search, don't read the whole 577 KB
   file).
3. Write a patch script. Pattern used throughout:
   ```python
   def rep(old, new, label, count=1):
       n = src.count(old)
       if n != count: sys.exit(f'PATCH FAILED [{label}]: found {n}')
       src = src.replace(old, new)
   ```
   Also bump `const BUILD='…'` with a regex that must match exactly once.
4. `node --check` both script blocks.
5. Test with the harness below. Measure, screenshot, compare old vs new.
6. Save to the owner's PC (if you have access), read it back, compare.
7. Update `NOTES.md` (newest first) and this file if architecture changed.
8. Commit with a message that describes the diff. Push only when told.

### Test harness
- **Playwright + headless Chrome** (`/usr/bin/google-chrome` in Claude's
  sandbox). Copy `index.html` to a test file, injecting
  `window.__G=c=>eval(c);` before `function padAmts(id){` so tests can reach
  inside the main closure: `page.evaluate('c=>window.__G(c)', 'bpm')`.
- Seed `localStorage` (`remixer.v`='4', `remixer.dnbAdded`='true',
  `remixer.layout3`=JSON) then reload.
- Load songs via the file chooser: `with page.expect_file_chooser(): click
  '#wave'` then `set_files([...])`. Short WAV/WebM test files can be made
  with Python `wave` / ffmpeg (tones, synthetic drum loops, solid-colour
  videos).
- **Audio-engine tests in Node**: eval script #1 with stub
  `AudioWorkletProcessor`/`registerProcessor`/`sampleRate`, create the
  processor, post messages, call `process()` and inspect output, `pos`,
  `ghost`, posted messages. Used to verify speed/timeline, crossfades, the
  16-bit change (output identical within half a 16-bit step) and the drum
  duck (identity at amount 0, dB reduction per level).
- **Rendering scheduled audio offline**: replace `ctx` with a Proxy around
  an `OfflineAudioContext` whose `currentTime` you control, step the
  scheduler, then `startRendering()` and analyse the buffer.
- **Multi-touch**: Chrome DevTools Protocol `Input.dispatchTouchEvent`
  (context `has_touch=True`). It cannot lift one finger of two; use the mouse
  as the second pointer for that case.
- **Reduced motion**: `browser.new_context(reduced_motion='reduce')`.
- What can't be checked from a headless test: how it *sounds*, the real
  phone (background playback, Media Session, touch feel), the live site
  (Pages serves within 1–2 min; fetching it from a sandbox often fails).
  Say so.

---

## 13. Known limitations / not done

- Playlist files aren't kept across reloads (browser rule). Sets remember
  settings and file names; songs are re-picked and matched by name.
- Next-song preparation starts ~45 s before the end; a huge video that takes
  longer to decode won't fade (it switches when it can).
- Set-BPM mode only matches tempo; it doesn't auto-align beats inside songs
  beyond starting the fade on a bar line and starting the next song at its
  trim start (set trims on beats for seamless blends).
- Bar detection assumes a backbeat (snares on 2 and 4).
- Drum duck reduces, can't erase, drums; ~32 ms delay while the drum module
  is on screen (the module's drums are delayed to match).
- Gater was shelved early on (module still exists). An automatic "find songs
  inside a long mix and re-detect BPM" feature was discussed and dropped.
- Background playback on Android (keep-alive) is implemented but has only
  been tested in a desktop browser.

---

## 14. History (newest first, short)

See `NOTES.md` for details. Recent large pieces: KEY (keep original pitch
when sped up/slowed down, saved per song and in sets); drum duck; crossfade
waveform + video blend; bar-locked drum & bass; window z-order; rainbow over
the sky; saved sets and set-BPM; script-driven rainbow with flashes; fish
column fix + glow scanlines; taskbar (always on, window buttons, drag order,
tray Rainbow); one-row phone header; waveform follow/scrollbar/bracket fixes;
playlist (Win98 + green LCD) with crossfade; media controls; staying alive
when minimized; locks survive layout changes; two-finger locking; song speed
with timeline-locked effects; drum & bass module with chops.
