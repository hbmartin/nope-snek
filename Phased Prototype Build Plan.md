# Nope Snek — Phase 0–3 Build Plan (bite-size steps)

A followable breakdown of Sections 6 Phases 0–3 of your dev plan, written for a strong engineer who hasn't run a hardware product before. Every subsystem below is broken into concrete steps with a **"Done when"** acceptance criterion so you always know whether a step is finished. Specific parts, part numbers, and links are collected in the **Bill of Materials** at the end; subsystem sections reference them by name.

How to read this:
- **Phases run partly in parallel.** Phase 0 procurement + recall pre-training start immediately; the six Phase 1 breadboards are independent and can be built in any order (or in parallel if you have the bench space).
- **The critical path is the aversive subsystem + its interlocks.** Everything else can be imperfect in early builds; the fire path cannot. Treat §1.6 and §2.4 as the highest-rigor work in the whole project.
- Cost and lead-time notes are 2026 ballpark figures in USD — verify at purchase.

---

## Before you start: two things to lock in

**1. Keep a professional aversion trainer in the loop from Phase 0, not just Phase 4.** Aversive snake-avoidance is effective and widely practiced, but it is genuinely debated, and the failure mode you already identified (mis-association) plus welfare fallout are real. The evidence-based programs all emphasize correct *level selection* and *timing* per individual dog — things a device can execute but not judge ([Free Range Dogs' method write-up](https://freerangedogs.com/aversion-training/) is the most detailed public description of the three-association approach; [Rattlesnake Ready](https://www.rattlesnakeready.com/the-training) documents the scent/sound/sight station structure). There is also a credible force-free camp that argues the fallout risk isn't worth it ([Training to a T](https://trainingtoat.com/2020/05/24/rattlesnake-avoidance-without-shock-collars/)). Reading both, and having a pro set the collar level on Macc *before* you ever arm the device, is the single highest-leverage risk reduction available. Your positive-reinforcement retreat half (§5 of your plan) is exactly what the better programs bolt on — build it first (§0.6).

**2. Two sensing caveats that affect the whole design.** The VL53L5CX ToF is your reliable primary — it measures true distance to any object regardless of fur color or lighting. The 24 GHz mmWave radar (LD2410 family) is tuned for *human* presence (it keys off breathing-level micro-motion at roughly chest height); it will see a moving dog but its "still target" logic and gate calibration are not designed for a low, fast, quadruped. Treat radar as an optional second-vote you must validate against a real dog, not as a co-primary. Keep the ToF as the sensor the fire decision depends on.

---

# Phase 0 — Decisions & de-risking

Goal: retire the legal, sourcing, and behavioral risks, and get every long-lead part on order, before you touch a breadboard. None of this is R&D; it's procurement and homework.

## 0.1 Freedom-to-operate / patent search

You already flagged the app-controlled aversion-snake concept (the "DogProtect" idea — a smartphone-controlled fake snake that sprays water or diluted lemon juice; the domain is now parked/for-sale, so treat it as prior *concept* rather than an active competitor). This is a route-to-counsel task, not something you resolve yourself — but do the legwork so Gunderson Dettmer's time is cheap.

1. **Do a first-pass yourself on Google Patents** to build a reference list. Search terms that surface the relevant art: *animal deterrent device*, *dog training snake*, *electronic aversion training dog*, *motion-activated animal spray*. Real hits to read and log: [US9204622B2 "Animal deterrent device"](https://patents.google.com/patent/US9204622B2/en) and its publication [US20140299071A1](https://patents.google.com/patent/US20140299071A1/en) (motion-sensing spray deterrent), and the CPC class **A01K15/021** (electronic training devices for dogs) as a browse anchor. **Done when:** you have a spreadsheet of ~10–20 references with number, assignee, status (granted/abandoned/pending), and one-line relevance.
2. **Separate the two questions.** FTO ("can I build/sell this without infringing?") is different from patentability ("can I patent this?"). For a personal device to protect your own dog, FTO risk is effectively zero — you're not selling. The patent questions only matter if Phase 5 (productization) happens. Note which of your features are novel (the *combined* isolatable scent+sound+sight with a synced mechanical rattle and a single-fire-interlocked commercial-collar trigger is the non-obvious combination) in case you later want to file. **Done when:** you've written a half-page "novelty memo" for counsel.
3. **Route to Gunderson Dettmer** with the reference list + novelty memo, and ask specifically: (a) any *pending* applications you couldn't see (18-month publication delay means recent filings are invisible), (b) whether keying a commercial e-collar changes any regulatory posture. **Done when:** you have written counsel guidance on file. *(I'm not a lawyer; this is a process, not legal advice.)*

## 0.2 Confirm the aversive path and pick the e-collar

This decision drives the whole aversive subsystem. Recommendation: **commercial e-collar, keyed via its own transmitter** (your primary path). Rationale: current-limiting, certification, and liability all stay inside a proven consumer device; you never build a stim circuit.

1. **Choose a collar with a discrete momentary/"nick" button and an available spare transmitter.** Good candidates, all well-regarded and widely serviced: **Educator ET-300 Mini** (patented "blunt" stim, gentler feel, 100 levels — the most common first recommendation), **Dogtra 200C / 280X**, or **SportDOG FieldTrainer 425X**. See the [Canine Journal cross-brand comparison](https://www.caninejournal.com/educator-vs-dogtra-vs-sportdog-vs-petsafe/). **Done when:** you've picked a model and confirmed you can buy a **second/spare transmitter** for it (or budget a second full unit).
2. **Plan the two-transmitter architecture** (details in §1.6): one **intact** transmitter stays in the handler's hand as an independent manual fire + master; one **spare** transmitter is dedicated to the device and gets a solid-state switch across its momentary button. **Done when:** you've ordered the collar + spare transmitter.
3. **Buy the documented fallbacks so you can A/B humaneness/efficacy later:** a citronella/air spray module and an ultrasonic module. These are swappable if you decide against the e-collar path. **Done when:** fallbacks are on the shelf (low priority; can trail the main order).
4. **Have your trainer set Macc's working level on the intact transmitter and record it.** The device will only ever fire that preset. **Done when:** the level is set, tested on the handler's own forearm, and written down.

## 0.3 Procure electronics (place the BOM order)

Order everything in the **Core / Sensing / Audio / Rattle / Aversive / Scent / Remote** BOM sections now — most are in-stock hobby parts, but a few (linear actuator, some ToF boards, e-collar spare transmitters) have variable lead times. **Done when:** all Phase 1 parts are ordered; you have a tracking sheet.

Buy **two of every cheap breakout you'll be soldering to** (ToF, MAX98357A, PhotoMOS). You will kill at least one, and re-ordering a $6 part stalls a whole weekend.

## 0.4 Build the scent stock (real source, curated + labeled)

Shed skins and dried skins are legally and readily obtainable; the constraint is *consistency*, because biological material varies and degrades.

1. **Source fresh molted sheds, not tanned leather, for scent.** Tanned/glycerin skins (e.g., [Natural Exotics legal Texas WDB skins](https://www.naturalexotics.com/store/c/1749-Rattlesnake-Skins.aspx), [Claw Antler & Hide dried skins](https://www.clawantlerhide.com/leathers-rawhides/prairie-rattlesnake-skins)) are great for the *visual/field* generalization work but chemically processed — muted or off scent. For scent training, the freshest signal comes from a **recently molted shed off a live captive rattlesnake**, obtained from a licensed venomous keeper, reptile educator, or local herp society. Etsy/eBay sheds are a fallback but provenance/freshness is uncontrolled. **Done when:** you have multiple fresh sheds from ≥2 individual snakes if possible.
2. **Curate and label.** Bag each source separately with species, date, and source individual. Freeze what you're not using to slow degradation. **Done when:** a labeled, frozen scent library exists.
3. **Match species to your v1 shell** (Western Diamondback, *Crotalus atrox*) where you can, but scent generalization across pit vipers is fine for a first build. **Done when:** you've noted which sheds match the shell species.
4. **Legality gut-check for your state (California).** Possessing a shed skin/rattle is generally unproblematic; possessing/keeping the live animal is heavily regulated. You are only handling sheds and dried parts — but confirm nothing you buy crosses a protected-species or CITES line, and keep receipts showing legal harvest/captive origin. **Done when:** provenance documented.

## 0.5 Build the rattle stock (real dried + 3D-printed)

1. **Buy several real dried rattles** (sold with the craft skins above, or separately). Treat them as consumables — keratin is fragile and *will* fatigue under 50–90 Hz drive. **Done when:** you have 3–5 spares.
2. **Print a batch of test rattles** in semi-rigid TPU (e.g., 95A) with loose interlocking segments, plus a rigid nylon variant, for the durable/repeatable alternative. **Done when:** ≥3 printed rattles in ≥2 materials exist for bench comparison.
3. **Design the quick-release socket now** (collet or bayonet) so both real and printed rattles share one interface. You'll tune retention/resonance in §1.4; here you just freeze the mechanical interface. **Done when:** a first socket + adapter is printed.

## 0.6 Pre-train the recall / "to my side" behavior (parallel track — start today)

This is the reward half that fixes the #1 failure mode, and it needs zero hardware. It's the highest-value thing you can be doing while parts ship.

1. **Train a rock-solid, high-value recall to your side** with a marker (clicker or a distinct verbal/tone marker) and a jackpot reward, snake-free, in multiple locations. Model it exactly on your §5.1. **Done when:** Macc reliably peels to your side on the marker, around distractions, in ≥3 environments.
2. **Pick and freeze your marker sound** — you'll reproduce it as the device's reward-marker tone (§1.6), so choose something you can synthesize cleanly (a crisp 1 kHz double-beep, or a recorded clicker). **Done when:** the marker is chosen and (if a tone) its frequency/pattern is written down.
3. **Don't introduce any snake cue yet.** The device isn't ready and premature exposure without correct timing risks a bad first association. **Done when:** recall is fluent and you've resisted the temptation.

## 0.7 Stand up your dev environment and tracking

1. **Toolchain:** ESP-IDF or Arduino-ESP32 (Arduino is faster to prototype; the S3 audio + state machine fit fine). Install board support for the **Adafruit Feather ESP32-S3**. **Done when:** blink + serial works on the actual board.
2. **Repo + backlog:** mirror your existing SPA-style Linear workflow — one epic per subsystem (Sensing, Audio, Rattle, Scent, Aversive, State-machine, Enclosure), safety items tagged. **Done when:** the seven epics exist with the Phase 1 steps below as tickets.
3. **Bench safety kit:** a variable bench PSU with current limiting, a multimeter, and — before any e-collar work — a way to verify "fire" events *without a dog and without the collar on any animal* (collar contacts on a damp sponge / your own forearm at low level, or the collar's own tester light). **Done when:** you can observe a fire event safely on the bench.

---

# Phase 1 — Subsystem breadboards (independent)

Goal: prove each subsystem alone, then prove the state machine ties them together — all on the bench, no enclosure, no dog.

## 1.1 Firmware skeleton + state machine scaffold (do this first)

The state machine in §4 of your plan is the spine; build the empty skeleton before the subsystems so each one plugs into a real slot.

1. **Implement the states as an explicit enum + transition table:** `IDLE/DISARMED`, `ARMED_STANDBY`, `DETECTION`, `WARNING`, `STRIKE`, `LOCKOUT`, plus the override paths. Use a hierarchical/flat state-machine pattern you're comfortable with (a plain switch works; given your FP leanings, a transition table is cleaner and testable). **Done when:** you can drive states from serial commands and see them logged.
2. **Stub every I/O as a function** (`raiseTail()`, `startRattle(level)`, `openLouver()`, `fireCorrection()`, `markerTone()`) that just logs. **Done when:** a scripted "approach" prints the correct cue escalation and a single simulated fire + lockout.
3. **Bake in the interlocks at the state-machine level from day one:** armed-required, single-fire-per-approach, lockout timer, level cap (conceptually — level lives on the collar), inactivity auto-disarm. **Done when:** no code path can call `fireCorrection()` twice within a lockout or while disarmed, proven by a unit test.
4. **Add structured session logging** (timestamp, zone entries, cue states, would-fire/fire, retreat) over serial/flash now — it's far cheaper to add here than later, and it's how you'll validate everything downstream. **Done when:** a session produces a parseable log.

## 1.2 Sensing → zone logic (with a moving "dog proxy")

1. **Wire the VL53L5CX over I²C/Qwiic** to the Feather (STEMMA QT makes this solderless). Run the [SparkFun VL53L5CX Arduino library](https://github.com/sparkfun/SparkFun_VL53L5CX_Arduino_Library) `Example1_DistanceArray`. Note: this sensor needs the ESP32's RAM/flash (it loads ~90 KB firmware at boot) — the Feather is fine, an Uno is not. **Done when:** you see a live 8×8 (or 4×4 at higher rate) distance grid in serial.
2. **Reduce the grid to a single "nearest approaching object" distance + rough direction.** Take the min valid zone distance; use column-of-min for crude bearing. Run 4×4 @ up to 60 Hz for latency, or 8×8 @ 15 Hz for resolution — test both. **Done when:** waving a target in/out prints a stable nearest-distance.
3. **Define the three zones as tunable thresholds:** Detection ~2–3 m, Warning ~1–1.5 m, Strike ~0.3–0.6 m. Add hysteresis + a dwell requirement (object must persist N ms in a zone) to kill jitter. **Done when:** a slow push-in triggers Detection→Warning→Strike exactly once each, no chatter.
4. **Build a repeatable "dog proxy"** — a fur-covered ~40 cm target on a string or a slow RC car at roughly Macc's height. Real dogs are low and fast; validate at that geometry, not with your hand at desk height. **Done when:** the proxy reliably drives correct zone transitions across 20 passes.
5. **(Optional) Add the LD2410C as a second vote.** Wire over UART (256000 baud, hardware UART, 3.3 V logic — see the [DroneBot Workshop LD2410C guide](https://dronebotworkshop.com/ld2410c-human-sensor/) and [how2electronics ESP32 guide](https://how2electronics.com/ld2410-sensor-with-esp32-human-presence-detection/)) using the MyLD2410 library. Configure per-gate max distance to your room. **Done when:** you've characterized whether it reliably adds signal for a *dog-height* target — and if not, you shelve it without guilt.
6. **(Optional) Add a PIR as a low-power wake trigger** so the ToF/radar sleep until something enters the room. **Done when:** PIR wake → ToF ranging works.

## 1.3 Audio subsystem (library + amp + proximity scaling)

1. **Wire a MAX98357A I²S amp** to the Feather's I²S pins (BCLK/LRC/DIN) driving a small 4 Ω full-range speaker. Follow the [Adafruit MAX98357 guide](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/pinouts). Play any WAV to confirm the chain. **Done when:** clean audio out of the speaker.
2. **Assemble a rattle recording library:** multiple individuals, tempos, durations. Store as WAV/compressed in the S3's flash (LittleFS) — the **8 MB Feather (PID 5323)** leaves ~3.8 MB usable, enough for several clips; the **4 MB/2 MB-PSRAM Feather (PID 5477)** has less flash but the PSRAM helps audio buffers. Add a microSD breakout if you want a big library. Use Earle Philhower's ESP8266Audio library (works on ESP32) for playback. **Done when:** you can trigger named clips on command.
3. **Implement proximity-scaled patterns:** intermittent→sustained→escalating tempo, amplitude and tempo mapped to zone (quiet/slow at Detection, loud/fast at Strike). Target a realistic ~60–80 dB @ 1 m. **Done when:** zone changes audibly and smoothly change the rattle pattern.
4. **Expose a clock/phase signal** the rattle oscillator (§1.4) can lock to, so mechanical buzz and speaker track together. **Done when:** the audio engine emits a sync tick per rattle "pulse."

## 1.4 Rattle mechanism (the hardest bench task — budget the most time)

Two decoupled motions: a slow one-shot **tail raise** and a fast **rattle oscillation**.

**Tail raise (slow, one-shot):**
1. **Prototype the tail-raise linkage** driving just the terminal ~5–8 cm to near-vertical, with the rest of the body rigid. Start with an **MG90S metal-gear micro servo** for cheap iteration; if you want quiet, precise, life-like motion, step up to an **Actuonix PQ12-R linear actuator** (RC-servo interface, much nicer motion, ~10× the price). **Done when:** the tip raises to near-vertical in a natural ~0.5–1 s and returns on disarm/lockout.
2. **Route the linkage inside a flexible tail sleeve** so the articulation is hidden (you finalize the cosmetic sleeve in Phase 3; here just prove the kinematics). **Done when:** raise/lower works through a rough sleeve without binding.

**Rattle oscillation (fast buzz, 50–90 Hz):**
3. **Mount a tactile transducer at the tail base** — a **Dayton Audio TT25 "Puck" mini bass shaker** is the classic small choice; a lighter **Dayton DAEX25 exciter** is the alternative if the puck's mass loads the tail too much (see the [Dayton exciter buyer's guide](https://www.daytonaudio.com/topic/excitersbuyerguide) and [exciter/transducer catalog](https://www.daytonaudio.com/category/273/exciters-and-tactile-transducers)). Drive it from a **second MAX98357A** (or a small analog amp) so frequency/amplitude are DSP-controlled and synced to §1.3. A servo can't reach these rates — that's why this is a transducer, not a geared actuator. **Done when:** the transducer produces a continuous 50–90 Hz vibration you can sweep in software.
4. **Tune mechanical resonance of the mount+rattle assembly** so its resonance sits in the 50–90 Hz band — you get a strong, realistic buzz at low drive power. Adjust mount stiffness/mass; measure with a phone accelerometer app or a cheap accelerometer breakout. **Done when:** a resonance peak is measured inside the target band and the buzz is loud at low drive.
5. **Prove positive retention under drive:** the socket must not shed the rattle at 50–90 Hz. Use set-screw or detent + captive lip, and a compliant coupling so the transducer excites the rattle without hammering the socket. Run a 30-minute continuous-drive shake test. **Done when:** neither a real nor a printed rattle loosens or walks out after 30 min.
6. **Verify quick-swap** between a real dried rattle and a printed one with no tools beyond the set-screw. Characterize the acoustic difference so firmware can choose "physical primary" (real rattle mounted) vs "speaker primary + visual buzz" (printed rattle mounted). **Done when:** swap takes <30 s and firmware has a per-rattle profile.

## 1.5 Scent subsystem (bench diffusion, sealing, cartridge life)

1. **Build the cartridge + fan path:** a small 5 V blower pulls air across the scent cartridge (headspace diffusion). Print a cartridge that holds a shed fragment behind a fine mesh, sized so a **synthetic cartridge drops into the same slot later** with zero mechanical change (your Phase 2 upgrade path). **Done when:** fan-on moves detectable scent to ~1 m.
2. **Add the servo-actuated louver** (an SG90 is plenty) that seals the outlet when idle so the room doesn't saturate between reps and cartridge life is preserved. **Done when:** closed louver measurably slows scent escape (do a simple smell A/B, or use a VOC sensor if you want numbers).
3. **Add the optional low-temp PTC heater (<40 °C)** to raise volatile release. Use a self-limiting PTC element rated to ~45 °C surface temp so it *cannot* cook the scent even at fault. **Done when:** heater raises diffusion rate without exceeding 40 °C at the cartridge (verify with a thermocouple/IR thermometer).
4. **Characterize cartridge life with real material:** how many "open + fan" reps before the scent noticeably weakens. **Done when:** you have a rep-count-per-cartridge number to feed the session protocol.

## 1.6 Aversive subsystem (highest rigor — e-collar trigger + exhaustive interlocks)

This is the safety-critical subsystem. Do not rush any acceptance criterion here.

1. **Sacrifice the *spare* transmitter, keep the handler's intact.** On the spare, identify the two pads of the **momentary/"nick" stim button** (fixed short pulse — *not* the continuous-hold button). **Done when:** you've confirmed on a meter which pads close on a nick press.
2. **Bridge those pads with a PhotoMOS solid-state relay** (e.g., **Panasonic AQY212** — optically isolated, no mechanical contacts, bidirectional). The ESP32 GPIO drives the PhotoMOS LED through a resistor; the PhotoMOS closes the button. This is the isolated, reversible way to "press" the button — cleaner than soldering the MCU directly to the transmitter, and it keeps the two circuits electrically separate (the [optocoupler-keys-a-remote pattern](https://www.martyncurrey.com/activating-the-shutter-release/) is well documented). **Done when:** a GPIO pulse fires the collar (verified on a damp sponge / the collar's tester light / your own forearm at the preset low level — never on an animal during bench work).
3. **Tune the pulse:** the momentary button already yields a single brief stim; make the GPIO pulse match one clean nick. **Done when:** one GPIO command = exactly one nick, repeatable.
4. **Implement every interlock in hardware *and* firmware — test each to failure:**
   - **Arm-required:** no fire path exists unless the handler has armed via the remote. **Test:** attempt fire while disarmed, 20×, in every state — zero fires.
   - **Single-fire + lockout (20–30 s):** after one fire, physically/logically impossible to re-fire until lockout elapses. **Test:** hold the proxy in the strike zone for 60 s — exactly one fire.
   - **Hardware E-stop / disarm:** a physical switch that **opens the PhotoMOS output line** (breaks the fire circuit) independent of firmware — so even a hung MCU cannot fire. Ideally it also cuts power to the spare transmitter. **Test:** hang the firmware mid-approach (force a busy-loop) and confirm E-stop still prevents any fire.
   - **Max-level cap:** enforced physically by the collar's preset level (the device can't change it). **Test:** confirm the device has no path to raise level.
   - **ARMED indicator:** unmistakable LED + tone whenever armed. **Test:** every arm/disarm toggles both.
   - **Auto-disarm on inactivity timeout.** **Test:** arm, wait out the timeout with no activity — device disarms and announces it.
5. **Wire the reward-marker tone output:** a distinct, non-rattle sound (your chosen §0.6 marker — e.g., a crisp 1 kHz double-beep) through the speaker, auto-fired on correction/retreat and triggerable on handler command. Keep it acoustically unmistakable from the rattle so it reads as "safe/come," not "danger." **Done when:** marker fires on the right events and sounds nothing like the rattle.
6. **Belt-and-suspenders check on the collar's own safety:** confirm your chosen collar's receiver has a built-in continuous-stim cutoff (most cut off after ~10 s) as an independent backstop. **Done when:** documented.

## 1.7 Validate the full state machine on the bench

1. **Plug every real subsystem into the §1.1 skeleton** and run scripted approaches with the dog proxy, **disarmed** (dry-run): cues escalate by zone, "would-fire" logged at strike, marker on retreat, no correction. **Done when:** a full disarmed session logs correctly end-to-end.
2. **Run the armed path on the bench with the collar on a sponge/forearm, never an animal:** confirm exactly one correction at strike, marker, lockout, tail lowers, return to standby. **Done when:** 20 armed bench cycles each produce exactly one fire + correct sequencing.
3. **Exercise every override** (manual-fire, manual-disarm, E-stop) from the remote and the hardware switch in every state. **Done when:** all overrides behave identically regardless of state.

---

# Phase 2 — Integrated alpha

Goal: everything in one rough enclosure, zones and latency tuned on real geometry, and — the point of this phase — **every safety interlock re-verified end-to-end in the integrated build**, because integration is where interlocks quietly break.

## 2.1 Consolidate the power architecture
1. **Draw the power tree.** 1S LiPo (≈2500 mAh) → Feather's onboard USB-C charger + MAX17048 fuel gauge (see [ESP32-S3 Feather power management](https://learn.adafruit.com/adafruit-esp32-s3-feather/power-management)). The 3.3 V regulator on the Feather only supplies ~500 mA peak, so **do not** run the amps/shaker/fan/heater off it — take those from the LiPo through a dedicated **5 V step-up** (e.g., a Pololu 5 V boost) sized for their combined peak. **Done when:** a one-page power schematic exists with a current budget per rail.
2. **Budget peak current** — the bass shaker + speaker amp + blower + PTC + servo can spike together. Confirm the LiPo C-rating and boost converter handle the worst-case sum. **Done when:** measured peak draw is within the LiPo/boost limits with margin.
3. **Decide wall-vs-battery.** Your fallback (USB-C wall power) is simpler if placement allows; battery lets the device sit in the open where a dog will actually approach. **Done when:** chosen, and the fuel gauge reports sane %.

## 2.2 Rough enclosure + mechanical integration
1. **Print a rough "hide" base** that houses all electronics with apertures for the ToF/radar, speaker port, scent louver, and status LED — cosmetics come in Phase 3; here it just has to hold everything and place the sensors correctly. **Done when:** all subsystems mount and the sensor apertures aren't occluded.
2. **Place the ToF/radar at dog height and aimed at the approach path.** Mounting geometry dominates detection quality far more than software. **Done when:** integrated sensing matches the §1.2 bench performance with the real dog proxy.

## 2.3 Tune zones + latency
1. **Re-tune zone thresholds and dwell in the integrated geometry** (reflections off the base/shell shift things). **Done when:** clean single transitions with the proxy, 20 passes.
2. **Measure end-to-end latency** from strike-zone entry to correction. It must be tight enough that the correction lands on the *cue engagement*, not seconds later. **Done when:** measured strike→fire latency is consistently low (target well under ~200 ms) and logged.

## 2.4 Re-verify EVERY safety interlock end-to-end (the reason this phase exists)
1. **Re-run the entire §1.6 interlock test matrix on the integrated device** — arm-required, single-fire+lockout, hardware E-stop with firmware hung, auto-disarm, ARMED indicator. Integration commonly breaks a shared GPIO, a ground, or a timing assumption. **Done when:** every interlock passes in the integrated build, re-documented.
2. **Single-fire lockout is the one that must never fail.** Give it a dedicated adversarial test: hold the proxy in-zone, spam the remote, brown-out the 5 V rail mid-approach, yank the scent servo — in no case may a second correction occur inside lockout. **Done when:** you've tried hard to make it double-fire and failed.

## 2.5 BLE app + session logging
1. **Build the BLE app** for zone tuning, cue-isolation mode select (scent-only / sound-only / sight-only / combined), and session logging (timestamped approaches, cues presented, would-fire/fire, retreat). You don't need to *prove* efficacy — the log just makes running a clean multi-session protocol far easier and lets you watch the retreat response strengthen. **Done when:** app can set zones/modes and pull a session log.
2. **Keep arm/disarm/manual-fire/E-stop on the low-latency RF remote, not the app.** BLE latency and phone unreliability are unacceptable for safety controls. The app is for setup and review only. **Done when:** safety controls are remote-only by design.

## 2.6 Disarmed dry-run validation gate
1. **Before any armed live use, run a full disarmed dry-run protocol with Macc:** cues on, no correction, reward every retreat, and confirm detection/zoning/timing are correct on a real dog. This is your validation that the sensing won't mistime a shock before you ever arm it. **Done when:** multiple clean disarmed sessions with Macc, logs reviewed, and your trainer agrees timing looks right.

---

# Phase 3 — Industrial design

Goal: turn the rough alpha into a life-size, matte, species-accurate coiled *Crotalus atrox* whose cues are the salient thing — killing plastic sheen and hiding every aperture, so the dog cues on "snake," not "gadget."

## 3.1 Master + core
1. **Sculpt or source a life-size coiled master** (sculpt in clay/oil-based, or kitbash a realistic toy snake as the master). Rigid ABS/PLA (or resin) core carries the electronics and the tail articulation. **Done when:** a coiled master + printed rigid core exist, with the articulated tail region isolated.

## 3.2 Mold + silicone skin
1. **Make a platinum-silicone mold of the master** (e.g., Smooth-On **Rebound 25** brush-on) and cast the skin in a translucent platinum silicone (**Dragon Skin** for durability, **Ecoflex** for softer feel). Smooth-On has a step-by-step [realistic prop-rattlesnake tutorial](https://www.smooth-on.com/tutorials/making-extremely-realistic-rattler-dragon-skin-silicone/) that is almost exactly your visual shell. Use **Ease Release 200** and wipe residue with solvent before painting. **Done when:** a clean silicone skin pulls from the mold.

## 3.3 Species-accurate paint, matte finish
1. **Airbrush the pattern with silicone paint** — **Psycho Paint** base + **Silc Pig** pigments, thinned with NOVOCS, applied in translucent layers exactly as in the Smooth-On tutorial ([Psycho Paint product page](https://www.smooth-on.com/products/psycho-paint/)). Build the diamondback dorsal pattern and the black/white tail bands in stippled layers. **Done when:** the pattern reads as *C. atrox* at arm's length under room light.
2. **Kill the sheen.** Finish matte (matting agent or a silicone matte topcoat) so there's no plastic gloss — this is what separates "realistic" from "toy." **Done when:** no specular hotspots under a bright light.

## 3.4 Articulated tail sleeve
1. **Integrate the raised-tail sleeve so only the terminal tip articulates** and the seam is invisible in both rest and raised positions. Cast the sleeve in a stretchier silicone so it flexes with the raise without tearing or revealing the linkage. **Done when:** 100+ raise/lower cycles with no visible seam failure and no binding.

## 3.5 Finalize scent cartridge + swappable rattle mount
1. **Finalize the scent cartridge** as a clean, replaceable unit that seats behind the louver and accepts both real-source and (future) synthetic cartridges in the same slot. **Done when:** cartridge swaps toollessly and seals.
2. **Finalize the quick-release rattle mount** in its production form (collet/bayonet + set-screw/detent + captive lip + compliant coupling), concealed in the cosmetic tail tip, still passing the §1.4 retention and quick-swap tests. **Done when:** cosmetic tail retains a rattle through a 30-min drive test and swaps in <30 s.

## 3.6 Hide base + aperture concealment
1. **Finish the "rock/brush" hide base** concealing electronics, and hide the scent louver, speaker port, ToF/radar apertures, and status LED behind the shell/base so nothing plastic is visible from the dog's approach. Radar sees through plastic, so the mmWave aperture can be fully hidden; the ToF needs an unobstructed (or IR-transparent, xtalk-calibrated) window — plan its aperture carefully. **Done when:** from a dog's-eye approach, only "snake + rock" is visible.

## 3.7 Polish app + logging
1. **Polish the app** (zone presets per environment, one-tap cue-isolation modes, readable session history showing correction-vs-retreat trend). **Done when:** you can run a full multi-session protocol from the app + remote without touching a laptop.

**After Phase 3 you're ready for Phase 4** — controlled first live use with Macc under your professional trainer, framed as controlled first-use for safety, iterating cue realism and correction timing. (Out of scope for this document, but everything above is built to make that session safe and clean.)

---

# Bill of Materials

Prices are 2026 ballpark **USD**, single-unit hobby quantities; verify at purchase. "×2" notes where you should buy a spare of anything you'll solder. Links go to a representative vendor — shop around.

### Core control & power
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| MCU + charger + fuel gauge | **Adafruit ESP32-S3 Feather, 4 MB/2 MB PSRAM (PID 5477)** — PSRAM helps audio buffers | 1 | $17.50 | [adafruit.com/product/5477](https://www.adafruit.com/product/5477) |
| MCU alt (bigger flash) | Adafruit ESP32-S3 Feather, 8 MB no-PSRAM (PID 5323) — more flash for audio clips | (alt) | $17.50 | [adafruit.com/product/5323](https://www.adafruit.com/product/5323) |
| Battery | 1S LiPo ~2500 mAh (Adafruit 328) | 1 | $14.95 | [adafruit.com/product/328](https://www.adafruit.com/product/328) |
| 5 V rail | Pololu 5 V step-up (e.g., U3V16F5) for amps/fan/heater | 1 | $9–15 | [pololu.com](https://www.pololu.com/category/132/step-up-voltage-regulators) |
| Fuel gauge (standalone, only if not using Feather) | Adafruit MAX17048 (PID 5580) | 0–1 | $9.95 | [adafruit.com/product/5580](https://www.adafruit.com/product/5580) |

### Sensing
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| ToF (primary) | **ST VL53L5CX 8×8** — Pololu carrier #3417 *or* SparkFun Qwiic | 1 (×2) | $20–25 | [pololu.com/product/3417](https://www.pololu.com/product/3417) · [SparkFun guide](https://learn.sparkfun.com/tutorials/qwiic-tof-imager---vl53l5cx-hookup-guide/all) |
| mmWave radar (optional 2nd vote) | HLK-**LD2410C** 24 GHz | 0–1 | $6–10 | [DroneBot guide](https://dronebotworkshop.com/ld2410c-human-sensor/) |
| PIR wake (optional) | Panasonic EKMB series *or* HC-SR501 | 0–1 | $3–12 | [how2electronics LD2410 + PIR context](https://how2electronics.com/ld2410-sensor-with-esp32-human-presence-detection/) |

### Audio
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| I²S amp (speaker) | **MAX98357A** — Adafruit 3006 (or SparkFun) | 1 (×2) | $5.95 | [adafruit.com/product/3006](https://www.adafruit.com/product/3006) |
| Speaker | 3 W 4 Ω full-range mini (Adafruit 3351 or CUI) | 1 | $2–5 | [adafruit.com/product/3351](https://www.adafruit.com/product/3351) |
| Audio storage (optional) | microSD breakout (if flash library too small) | 0–1 | $4–8 | — |

### Rattle actuation
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| Rattle oscillator | **Dayton Audio TT25 "Puck" mini bass shaker** (295-248 8 Ω) | 1 | $16–20 | [Dayton exciters](https://www.daytonaudio.com/category/273/exciters-and-tactile-transducers) |
| Oscillator (lighter alt) | Dayton **DAEX25** exciter (if puck mass loads tail) | (alt) | $12–15 | [Dayton buyer's guide](https://www.daytonaudio.com/topic/excitersbuyerguide) |
| 2nd I²S amp (drives shaker) | MAX98357A (Adafruit 3006) | 1 | $5.95 | [adafruit.com/product/3006](https://www.adafruit.com/product/3006) |
| Tail-raise (cheap) | **MG90S** metal-gear micro servo | 1 (×2) | $4–6 | — |
| Tail-raise (premium, lifelike) | **Actuonix PQ12-R** linear actuator (RC-servo interface) | (alt) | $70 | [actuonix.com](https://www.actuonix.com/pq12-r-linear-actuator) |
| Rattle mount | 3D-printed collet/bayonet + M3 set-screw + spring detent | 1 | ~$5 hw | — |
| Real rattles (consumable) | Dried rattlesnake rattles (craft supplier) | 3–5 | $3–8 ea | [naturalexotics.com](https://www.naturalexotics.com/store/c/1749-Rattlesnake-Skins.aspx) |
| Printed rattles | TPU 95A + nylon filament (interlocking segments) | batch | filament | — |

### Aversive (safety-critical)
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| Commercial e-collar | **Educator ET-300 Mini** (or Dogtra 200C / SportDOG 425X) | 1 | $130–200 | [Brand comparison](https://www.caninejournal.com/educator-vs-dogtra-vs-sportdog-vs-petsafe/) |
| Spare transmitter (device-dedicated) | Same-brand spare remote (or 2nd full unit) | 1 | $60–120 | (via same vendor) |
| Solid-state switch | **Panasonic AQY212** PhotoMOS relay (×2 spare) | 1 (×2) | $2–4 | — |
| Hardware E-stop | NC mushroom pushbutton / hard-cut toggle | 1 | $5–12 | — |
| Fallback: spray | Citronella/air-blast bark-style spray module | 0–1 | $20–40 | — |
| Fallback: ultrasonic | Ultrasonic deterrent module | 0–1 | $10–20 | — |

### Scent
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| Blower fan | 5 V micro centrifugal blower (~30 mm) | 1 | $5–10 | — |
| Louver servo | SG90 micro servo | 1 | $2–3 | — |
| PTC heater (optional) | Self-limiting PTC element, ~45 °C surface | 0–1 | $3–8 | — |
| Cartridge | 3D-printed holder + fine SS mesh | 1 | ~$3 | — |
| Scent stock | Fresh molted sheds (licensed keeper/herp society) + dried skins | lot | $15–60 | [naturalexotics.com](https://www.naturalexotics.com/store/c/1749-Rattlesnake-Skins.aspx) · [clawantlerhide.com](https://www.clawantlerhide.com/leathers-rawhides/prairie-rattlesnake-skins) |

### Handler remote (low-latency, ESP-NOW)
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| Remote MCU | **Seeed XIAO ESP32-C3** (ESP-NOW to the device — no extra RF module, low latency) | 1 | $5 | [seeedstudio.com](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) |
| Buttons/LEDs/case | Arm, disarm, manual-fire (guarded), mode; + tiny LiPo + printed case | lot | $10–15 | — |

### Enclosure / industrial design (Phase 3)
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| Skin silicone | Smooth-On **Dragon Skin 10/30** (trial) | 1 | $30–45 | [smooth-on.com](https://www.smooth-on.com/products/psycho-paint/) |
| Mold silicone | Smooth-On **Rebound 25** brush-on | 1 | $40–90 | (smooth-on.com) |
| Silicone paint | **Psycho Paint** set + **NOVOCS** solvent | 1 | $30 | [Psycho Paint](https://www.smooth-on.com/products/psycho-paint/) |
| Pigments | **Silc Pig** color set | 1 | $25 | (smooth-on.com) |
| Release | **Ease Release 200** | 1 | $12–18 | (smooth-on.com) |
| Core / rattle filament | PLA/ABS/resin (core) + TPU/nylon (rattle) | lot | $25–40 | — |
| Tutorial reference | Smooth-On realistic prop rattlesnake walkthrough | — | free | [tutorial](https://www.smooth-on.com/tutorials/making-extremely-realistic-rattler-dragon-skin-silicone/) |

### Shop consumables / tools (have on hand)
Perfboard/FeatherWing proto, JST-PH leads, hookup wire, resistor assortment, JST/Dupont connectors, heat-shrink, thermocouple or IR thermometer (scent heater check), cheap accelerometer breakout or a phone vibration app (resonance tuning), bench PSU with current limit, multimeter. ~**$40–80** if you're not already stocked (you likely are).

### Estimated BOM totals

| Build tier | What's included | Estimated total |
|---|---|---|
| **Electronics core only** (no e-collar, no ID) | Core, sensing, audio, rattle actuation, scent, remote | **≈ $180–260** |
| **+ Aversive** (collar + spare transmitter + interlocks) | adds e-collar system | **+ $200–330** |
| **+ Industrial design** (Phase 3 casting/paint) | adds silicone/mold/paint/filament | **+ $150–230** |
| **Full Phase 0–3 build** | everything above | **≈ $530–820** |
| Lean path (cheap servo, skip radar/PTC/SD, single collar) | — | **≈ $450** |

The e-collar + spare transmitter is the biggest single line and the one to shop hardest (buying two identical units is sometimes cheaper than a unit + a separately-priced spare remote).

---

# Critical path & sequencing cheat-sheet

1. **Day 0, parallel, no hardware:** start recall/"to-my-side" pre-training (§0.6); place BOM order (§0.3); start FTO homework (§0.1).
2. **While parts ship:** dev environment (§0.7), scent stock (§0.4), rattle stock (§0.5), state-machine skeleton (§1.1).
3. **Parts arrive:** build the six Phase 1 breadboards — sensing, audio, rattle, scent are independent; **aversive (§1.6) is the gate** for anything armed.
4. **Bench-integrate (§1.7)** disarmed first, then armed on a sponge/forearm — never an animal.
5. **Phase 2:** integrate, tune, then **re-verify interlocks (§2.4)** and run the **disarmed dry-run with Macc (§2.6)**.
6. **Phase 3:** make it look like a snake.
7. **Only then:** Phase 4 armed live use, trainer present.

# Consolidated safety checklist (must all be true before the first armed rep with Macc)
- [ ] Trainer has set and recorded Macc's collar level; you've felt it on your own forearm.
- [ ] Arm-required, single-fire-per-approach, 20–30 s lockout all pass adversarial tests **in the integrated build**.
- [ ] Hardware E-stop breaks the fire circuit even with the firmware hung.
- [ ] Collar's own continuous-stim cutoff confirmed as an independent backstop.
- [ ] Strike→fire latency measured and tight (correction lands on cue engagement).
- [ ] Full disarmed dry-run with Macc looks correctly-timed to you and the trainer.
- [ ] ARMED indicator (LED + tone) unmistakable; auto-disarm works.
- [ ] Handler controls are on the low-latency remote, not BLE.

# Open decisions to resolve as you go
- **Radar keep/cut:** decide after §1.2 step 5 whether the LD2410C earns its place for a dog-height target.
- **Servo vs linear actuator** for tail raise: cheap MG90S to prove kinematics; upgrade to Actuonix only if motion realism matters for Macc.
- **Real vs printed rattle as default:** driven by your §1.4 acoustic characterization and how fast real keratin fatigues in your drive test.
- **Battery vs wall power:** placement realism vs simplicity (your plan already leans battery so the device sits in the open).
- **Flash vs microSD** for the audio library: 8 MB Feather may be enough; add SD only if your library outgrows it.

## Legal

Nope Snek © 2026 by Harold Martin is licensed under CC BY-NC-SA 4.0. To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/
