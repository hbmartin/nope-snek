# Nope Snek — Phase 0–3 Build Plan (bite-size steps)

A followable breakdown of Sections 6 Phases 0–3 of your dev plan, written for a strong engineer who hasn't run a hardware product before. Every subsystem below is broken into concrete steps with a **"Done when"** acceptance criterion so you always know whether a step is finished. Specific parts, part numbers, and links are collected in the **Bill of Materials** at the end; subsystem sections reference them by name.

How to read this:
- **Phases run partly in parallel.** Phase 0 procurement + recall pre-training start immediately; the six Phase 1 breadboards are independent and can be built in any order (or in parallel if you have the bench space).
- **The critical path is safe sensing and reward-based behavior.** Everything else can be imperfect in early builds; the device must never convert an uncertain sensor reading into a harmful output. Treat §1.6 and §2.4 as the highest-rigor work in the whole project.
- Cost and lead-time notes are 2026 ballpark figures in USD — verify at purchase.

---

## Before you start: two things to lock in

**1. Keep a qualified trainer in the loop from Phase 0, not just Phase 4.** Mis-association and welfare fallout are real risks in snake-avoidance training. Build the positive-reinforcement retreat behavior first (§0.6), then have a qualified professional review the live-use plan. This device deliberately limits itself to cue presentation, a marker, and logging; it does not automate any aversive device. If a professional recommends an aversive intervention, that is a separate, manual process using an unmodified product.

**2. Two sensing caveats that affect the whole design.** The VL53L5CX is a strong primary ranging sensor: it offers 4×4/8×8 multizone output and operating rates up to 60 Hz. It is not immune to target reflectance, angle, cover-window effects, or ambient IR; validate it with dark and light fur and the brightest expected indoor lighting, especially direct sun from nearby windows. The 24 GHz mmWave radar (LD2410 family) is designed for *human presence*, not dog classification. It may detect a dog, but needs dog-height, speed, and environment-specific testing. Treat it as optional and keep it only if data show that it improves performance; a second vote is useful only when its errors are meaningfully independent.

---

# Phase 0 — Decisions & de-risking

Goal: retire the legal, sourcing, and behavioral risks, and get every long-lead part on order, before you touch a breadboard. None of this is R&D; it's procurement and homework.

## 0.1 Freedom-to-operate / patent search

You already flagged the app-controlled aversion-snake concept (the "DogProtect" idea — a smartphone-controlled fake snake that sprays water or diluted lemon juice; the domain is now parked/for-sale, so treat it as prior *concept* rather than an active competitor). This is a route-to-counsel task, not something you resolve yourself — but do the legwork so Gunderson Dettmer's time is cheap.

1. **Do a first-pass yourself on Google Patents** to build a reference list. Search terms that surface the relevant art: *animal deterrent device*, *dog training snake*, *electronic aversion training dog*, *motion-activated animal spray*. Real hits to read and log: [US9204622B2 "Animal deterrent device"](https://patents.google.com/patent/US9204622B2/en) and its publication [US20140299071A1](https://patents.google.com/patent/US20140299071A1/en) (motion-sensing spray deterrent), and the CPC class **A01K15/021** (electronic training devices for dogs) as a browse anchor. **Done when:** you have a spreadsheet of ~10–20 references with number, assignee, status (granted/abandoned/pending), and one-line relevance.
2. **Separate the two questions.** FTO ("can I build/sell this without infringing?") is different from patentability ("can I patent this?"). For a personal device to protect your own dog, FTO risk is effectively zero — you're not selling. The patent questions only matter if Phase 5 (productization) happens. Note which of your features are novel (the *combined* isolatable scent+sound+sight, synced mechanical rattle, and reward-based retreat workflow) in case you later want to file. **Done when:** you've written a half-page "novelty memo" for counsel.
3. **Route to counsel** with the reference list + novelty memo if Phase 5 becomes real, and ask specifically about any product claims and animal-welfare/regulatory posture. **Done when:** you have written counsel guidance on file. *(I'm not a lawyer; this is a process, not legal advice.)*

## 0.2 Confirm the response boundary and reward workflow

The device has **no automated aversive path**: do not electrically bridge, modify, emulate, or trigger a commercial e-collar transmitter. Electrical isolation of a button does not solve the control-error, welfare, or modified-product-certification risks.

1. **Choose the reward marker and the handler's reward.** The marker must be distinct from the rattle and coupled consistently with retreat to the handler's side. **Done when:** the marker and high-value reward are selected and working in snake-free recall training.
2. **Define the active response boundary.** The device may present cues, emit a handler-confirmed marker, and log events. It must not activate an e-collar, spray, ultrasonic device, or other aversive module. **Done when:** the written I/O list and state machine contain no automated aversive output.
3. **Have a qualified trainer review the non-aversive live-use plan.** If they recommend a different intervention, keep that intervention physically and operationally separate from this device. **Done when:** the reviewed plan specifies cue presentation, retreat criteria, reward timing, and stop conditions.

## 0.3 Procure electronics (place the BOM order)

Order everything in the **Core / Sensing / Audio / Rattle / Scent / Remote** BOM sections now — most are in-stock hobby parts, but a few (linear actuator and some ToF boards) have variable lead times. **Done when:** all Phase 1 parts are ordered; you have a tracking sheet.

Buy **two of every cheap breakout you'll be soldering to** (ToF, MAX98357A, and rail-protection parts). You will kill at least one, and re-ordering a $6 part stalls a whole weekend.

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
2. **Repo + backlog:** mirror your existing SPA-style Linear workflow — one epic per subsystem (Sensing, Audio, Rattle, Scent, Response/Safety, State-machine, Enclosure), safety items tagged. **Done when:** the seven epics exist with the Phase 1 steps below as tickets.
3. **Bench safety kit:** a variable bench PSU with current limiting, a multimeter, a USB power meter or current probe, and a thermocouple/IR thermometer. **Done when:** you can measure peak current, rail voltage, and heater temperature safely on the bench.

---

# Phase 1 — Subsystem breadboards (independent)

Goal: prove each subsystem alone, then prove the state machine ties them together — all on the bench, no enclosure, no dog.

## 1.1 Firmware skeleton + state machine scaffold (do this first)

The state machine in §4 of your plan is the spine; build the empty skeleton before the subsystems so each one plugs into a real slot.

1. **Implement the states as an explicit enum + transition table:** `IDLE/DISABLED`, `READY_STANDBY`, `DETECTION`, `WARNING`, `CLOSE_APPROACH`, `RETREAT`, and `FAULT`, plus the override paths. Use a hierarchical/flat state-machine pattern you're comfortable with (a plain switch works; given your FP leanings, a transition table is cleaner and testable). **Done when:** you can drive states from serial commands and see them logged.
2. **Stub every I/O as a function** (`raiseTail()`, `startRattle(level)`, `openLouver()`, `markerTone()`, `stopAllCues()`) that just logs. **Done when:** a scripted "approach" prints the correct cue escalation, a retreat marker, and a safe stop.
3. **Bake in fail-safe behavior at the state-machine level from day one:** cues are disabled at boot, sensor disagreement or invalid data ends cue output, inactivity returns to idle, and no code path can invoke an automated aversive output. **Done when:** unit tests prove all fault paths call `stopAllCues()` and no aversive-output interface exists.
4. **Add structured session logging** (timestamp, zone entries, cue states, sensor confidence, marker, retreat, and fault events) over serial/flash now — it's far cheaper to add here than later, and it's how you'll validate everything downstream. **Done when:** a session produces a parseable log.

## 1.2 Sensing → zone logic (with a moving "dog proxy")

1. **Wire the VL53L5CX over I²C/Qwiic** to the Feather (STEMMA QT makes this solderless). Run the [SparkFun VL53L5CX Arduino library](https://github.com/sparkfun/SparkFun_VL53L5CX_Arduino_Library) `Example1_DistanceArray`. The device transfers a roughly 90 KB firmware image during startup, so choose an MCU with adequate flash/RAM and boot-time headroom; the ESP32-S3 is suitable, but it is not the only viable MCU. **Done when:** you see a live 8×8 (or 4×4 at higher rate) distance grid in serial.
2. **Reduce the grid to a single "nearest approaching object" distance + rough direction.** Take the min valid zone distance; use column-of-min for crude bearing. Test 4×4 for latency and 8×8 for spatial resolution; 60 Hz is an upper operating rate, while 8×8 commonly trades update rate for resolution. **Done when:** dark-fur and light-fur targets both produce a stable nearest-distance under the intended indoor lighting.
3. **Define the three zones as tunable thresholds:** Detection ~2–3 m, Warning ~1–1.5 m, Close approach ~0.3–0.6 m. Add hysteresis + a dwell requirement (object must persist N ms in a zone) to kill jitter. **Done when:** a slow push-in triggers Detection→Warning→Close approach exactly once each, no chatter.
4. **Build a repeatable "dog proxy"** — a fur-covered ~40 cm target on a string or a slow RC car at roughly Macc's height. Real dogs are low and fast; validate at that geometry, not with your hand at desk height. **Done when:** the proxy reliably drives correct zone transitions across 20 passes.
5. **(Optional) Add the LD2410C as a second modality.** Wire over UART (256000 baud, hardware UART, 3.3 V logic — see the [DroneBot Workshop LD2410C guide](https://dronebotworkshop.com/ld2410c-human-sensor/) and [how2electronics ESP32 guide](https://how2electronics.com/ld2410-sensor-with-esp32-human-presence-detection/)) using the MyLD2410 library. Configure per-gate max distance to your room. Measure dog-height performance, false positives from people/fans/curtains, and whether its errors differ from ToF errors. **Done when:** the evaluation report says whether radar measurably improves the cueing decision; otherwise, remove it.
6. **(Optional) Add a PIR as a low-power wake trigger** so the ToF/radar sleep until something enters the room. **Done when:** PIR wake → ToF ranging works.

## 1.3 Audio subsystem (library + amp + proximity scaling)

1. **Wire a MAX98357A I²S amp** to the Feather's I²S pins (BCLK/LRC/DIN) driving a small 4 Ω full-range speaker. Follow the [Adafruit MAX98357 guide](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/pinouts). Play any WAV to confirm the chain. **Done when:** clean audio out of the speaker.
2. **Assemble a rattle recording library:** multiple individuals, tempos, durations. Store as WAV/compressed in the S3's flash (LittleFS) — the **8 MB Feather (PID 5323)** leaves ~3.8 MB usable, enough for several clips; the **4 MB/2 MB-PSRAM Feather (PID 5477)** has less flash but the PSRAM helps audio buffers. Add a microSD breakout if you want a big library. Use Earle Philhower's ESP8266Audio library (works on ESP32) for playback. **Done when:** you can trigger named clips on command.
3. **Implement proximity-scaled patterns:** intermittent→sustained→escalating tempo, amplitude and tempo mapped to zone (quiet/slow at Detection, loud/fast at Close approach). Target a realistic ~60–80 dB @ 1 m. **Done when:** zone changes audibly and smoothly change the rattle pattern.
4. **Expose a clock/phase signal** the rattle oscillator (§1.4) can lock to, so mechanical buzz and speaker track together. **Done when:** the audio engine emits a sync tick per rattle "pulse."

## 1.4 Rattle mechanism (the hardest bench task — budget the most time)

Two decoupled motions: a slow one-shot **tail raise** and a fast **rattle oscillation**.

**Tail raise (slow, one-shot):**
1. **Prototype the tail-raise linkage** driving just the terminal ~5–8 cm to near-vertical, with the rest of the body rigid. Start with an **MG90S metal-gear micro servo** for cheap iteration; if you want quiet, precise, life-like motion, step up to an **Actuonix PQ12-R linear actuator** (RC-servo interface, much nicer motion, ~10× the price). **Done when:** the tip raises to near-vertical in a natural ~0.5–1 s and returns on cue-disable, timeout, or fault.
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

## 1.6 Response and safety subsystem (highest rigor — no harmful output)

This is the safety-critical subsystem. The device must stay inside its stated response boundary under normal operation, faults, and resets.

1. **Remove automated aversive outputs from the electrical design.** There is no e-collar transmitter, switch, relay, RF emulation, spray, or ultrasonic module in the device BOM or firmware. **Done when:** schematic, PCB/wiring, firmware interfaces, and remote controls have no such path.
2. **Wire the reward-marker tone output.** Use a distinct, non-rattle sound (your chosen §0.6 marker) that is handler-confirmed and acoustically unmistakable from the rattle. **Done when:** the handler can trigger the marker at the correct retreat moment and it sounds nothing like the rattle.
3. **Implement every fail-safe and test it to failure:**
   - **Default-off:** boot, reset, watchdog recovery, and malformed commands begin with cues disabled. **Test:** power-cycle and reset in every state — no cue or marker activates without a valid handler action.
   - **Physical stop:** a dedicated switch immediately disables cue-actuator power independent of firmware. **Test:** hang firmware mid-cue and confirm the switch stops actuators.
   - **Invalid sensing:** invalid ToF data, sensor disagreement, or stale data stops cues and logs a fault. **Test:** unplug/block each sensor and inject invalid readings.
   - **Thermal protection:** independent heater cutoff limits cartridge temperature. **Test:** force a heater-control failure and confirm the independent cutoff works.
   - **Active indicator and timeout:** an LED/tone identifies active cueing; inactivity returns the device to idle. **Test:** every enable/disable and timeout produces the expected state.
4. **Validate the power-fault response.** Brown out the 5 V rail and create worst-case actuator load while logging MCU resets, sensor data integrity, and actuator state. **Done when:** any undervoltage or reset leaves cues off and produces a logged fault.

## 1.7 Validate the full state machine on the bench

1. **Plug every real subsystem into the §1.1 skeleton** and run scripted approaches with the dog proxy: cues escalate by zone, approach events log at the closest zone, the handler triggers a marker on retreat, and faults stop cues. **Done when:** a full session logs correctly end-to-end.
2. **Run 20 peak-load bench cycles.** Start shaker, speaker, blower, heater, and servo in the worst credible overlap while measuring battery/rail voltage, current, MCU resets, and sensor integrity. **Done when:** the system stays within thermal/electrical limits or safely stops and logs a fault.
3. **Exercise every safety override** (cue-disable, physical stop, reset, invalid-sensor condition) from every state. **Done when:** each path ends in cues-off and a correct log entry.

---

# Phase 2 — Integrated alpha

Goal: everything in one rough enclosure, zones and latency tuned on real geometry, and — the point of this phase — **default-off, thermal, brownout, and sensor-fault behavior re-verified end-to-end in the integrated build**, because integration is where safety assumptions quietly break.

## 2.1 Consolidate the power architecture
1. **Draw the power tree.** 1S LiPo (≈2500 mAh) → Feather's onboard USB-C charger + MAX17048 fuel gauge (see [ESP32-S3 Feather power management](https://learn.adafruit.com/adafruit-esp32-s3-feather/power-management)). The 3.3 V regulator on the Feather only supplies ~500 mA peak, so **do not** run the amps/shaker/fan/heater off it — take those from the LiPo through a dedicated **5 V step-up** sized for the actual combined peak. Separate the MCU/sensor rail from high-current/noisy loads, with a deliberate grounding and protection plan. **Done when:** a one-page power schematic exists with a current budget, protection device, wire/connecter rating, and return path per rail.
2. **Measure peak current and voltage sag.** The bass shaker + speaker amp + blower + PTC + servo can spike together. Measure the worst credible simultaneous startup/stall load at the battery and each rail; include boost-converter efficiency and wiring loss. Confirm the LiPo C-rating, BMS, converter, wiring, and protection ratings meet that load with engineering margin. **Done when:** measured peak draw and minimum rail/battery voltages are within every component limit, with no MCU reset or sensor-data corruption.
3. **Validate thermal and fault protection.** Give the PTC heater an independent temperature limit and fault-safe shutoff; add appropriately rated current protection and low-voltage behavior. **Done when:** heater-control failure, short/overcurrent protection, and undervoltage tests all stop cues safely and are logged.
4. **Decide wall-vs-battery.** Your fallback (USB-C wall power) is simpler if placement allows; battery lets the device sit in the open where a dog will actually approach. **Done when:** chosen, and the fuel gauge reports sane %.

## 2.2 Rough enclosure + mechanical integration
1. **Print a rough "hide" base** that houses all electronics with apertures for the ToF/radar, speaker port, scent louver, and status LED — cosmetics come in Phase 3; here it just has to hold everything and place the sensors correctly. **Done when:** all subsystems mount and the sensor apertures aren't occluded.
2. **Place the ToF/radar at dog height and aimed at the approach path.** Mounting geometry dominates detection quality far more than software. **Done when:** integrated sensing matches the §1.2 bench performance with the real dog proxy.

## 2.3 Tune zones + latency
1. **Re-tune zone thresholds and dwell in the integrated geometry** (reflections off the base/shell shift things). **Done when:** clean single transitions with the proxy, 20 passes.
2. **Measure end-to-end cue latency** from zone entry to the expected cue change and log it. **Done when:** latency is consistent enough that the presentation feels coherent, and no stalled sensor reading causes an unintended cue continuation.

## 2.4 Re-verify EVERY fail-safe end-to-end (the reason this phase exists)
1. **Re-run the entire §1.6 safety test matrix on the integrated device** — default-off boot/reset, physical stop with firmware hung, invalid/stale sensor data, heater cutoff, active indicator, timeout, and brownout. Integration commonly breaks a shared GPIO, ground, or timing assumption. **Done when:** every safeguard passes in the integrated build and is re-documented.
2. **Default-off is the one that must never fail.** Give it a dedicated adversarial test: hold the proxy in-zone, spam the remote, brown-out the 5 V rail mid-cue, and unplug the scent servo — in every case the device must stop cues or remain safe, then log the condition. **Done when:** you've tried hard to make it continue unexpectedly and failed.

## 2.5 BLE app + session logging
1. **Build the BLE app** for zone tuning, cue-isolation mode select (scent-only / sound-only / sight-only / combined), and session logging (timestamped approaches, cues presented, marker, retreat, sensor confidence, faults). You don't need to *prove* efficacy — the log makes running a clean multi-session protocol far easier and lets you watch the retreat response strengthen. **Done when:** app can set zones/modes and pull a session log.
2. **Keep cue-enable/disable and physical stop local, not dependent on the app.** BLE latency and phone unreliability make it unsuitable for the immediate stop control. The app is for setup and review only. **Done when:** a physical control can disable all cue actuators regardless of app/firmware state.

## 2.6 Live cue-and-reward validation gate
1. **Before longer live use, run short supervised sessions with Macc:** cues on, marker/reward every retreat, and confirm detection, zoning, lighting behavior, and timing are correct on a real dog. **Done when:** multiple clean sessions have reviewed logs and your trainer agrees cueing and reward timing look appropriate.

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
1. **Polish the app** (zone presets per environment, one-tap cue-isolation modes, readable session history showing approach/marker/retreat trend and faults). **Done when:** you can run a full multi-session protocol from the app + remote without touching a laptop.

**After Phase 3 you're ready for Phase 4** — controlled first live use with Macc under your qualified trainer, framed as controlled first-use for safety, iterating cue realism, reward timing, and retreat behavior. (Out of scope for this document, but everything above is built to make that session safe and clean.)

---

# Bill of Materials

Prices are 2026 ballpark **USD**, single-unit hobby quantities; verify at purchase. "×2" notes where you should buy a spare of anything you'll solder. Links go to a representative vendor — shop around.

### Core control & power
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| MCU + charger + fuel gauge | **Adafruit ESP32-S3 Feather, 4 MB/2 MB PSRAM (PID 5477)** — PSRAM helps audio buffers | 1 | $17.50 | [adafruit.com/product/5477](https://www.adafruit.com/product/5477) |
| MCU alt (bigger flash) | Adafruit ESP32-S3 Feather, 8 MB no-PSRAM (PID 5323) — more flash for audio clips | (alt) | $17.50 | [adafruit.com/product/5323](https://www.adafruit.com/product/5323) |
| Battery | 1S LiPo ~2500 mAh (Adafruit 328) | 1 | $14.95 | [adafruit.com/product/328](https://www.adafruit.com/product/328) |
| 5 V rail | Step-up regulator for amps/fan/heater, selected only after measured peak-load test | 1 | $9–25 | [Pololu regulators](https://www.pololu.com/category/132/step-up-voltage-regulators) |
| Fuel gauge (standalone, only if not using Feather) | Adafruit MAX17048 (PID 5580) | 0–1 | $9.95 | [adafruit.com/product/5580](https://www.adafruit.com/product/5580) |
| Rail safety | Per-rail current protection, physical cue-disable switch, and independent heater temperature cutoff | 1 set | $10–30 | — |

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

### Response & safety (safety-critical)
| Category | Specific part (PN) | Qty | ~Unit | Link |
|---|---|---|---|---|
| Physical cue-disable | Hard-cut switch for cue-actuator power | 1 | $5–12 | — |
| Independent heater protection | Normally closed thermal cutoff sized for the heater | 1 | $2–8 | — |
| Marker control | Handler-confirmed marker button on the remote | 1 | included | — |
| Automated aversive modules | **Not part of this design** — no e-collar integration, spray, ultrasonic, relay, or transmitter modification | — | — | — |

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
| Buttons/LEDs/case | Cue-enable, cue-disable/stop, marker, mode; + tiny LiPo + printed case | lot | $10–15 | — |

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
| **Electronics core** | Core, sensing, audio, rattle actuation, scent, remote, and basic rail safety | **≈ $190–290** |
| **+ Industrial design** (Phase 3 casting/paint) | adds silicone/mold/paint/filament | **+ $150–230** |
| **Full Phase 0–3 cue-and-reward build** | everything above | **≈ $340–520** |
| Lean path (cheap servo, skip radar/PTC/SD) | — | **≈ $190–290** before industrial design |

Final battery, converter, wiring, and protection selections follow the measured peak-load test; do not purchase them solely from nominal load ratings.

---

# Critical path & sequencing cheat-sheet

1. **Day 0, parallel, no hardware:** start recall/"to-my-side" pre-training (§0.6); place BOM order (§0.3); start FTO homework (§0.1).
2. **While parts ship:** dev environment (§0.7), scent stock (§0.4), rattle stock (§0.5), state-machine skeleton (§1.1).
3. **Parts arrive:** build the Phase 1 breadboards — sensing, audio, rattle, and scent are independent; **response/safety (§1.6) is the gate** for live cueing.
4. **Bench-integrate (§1.7)** with the dog proxy and peak-load tests; no automated aversive hardware is present.
5. **Phase 2:** integrate, tune, then **re-verify fail-safes (§2.4)** and run the **live cue-and-reward validation with Macc (§2.6)**.
6. **Phase 3:** make it look like a snake.
7. **Only then:** Phase 4 supervised cue-and-reward use, trainer present.

# Consolidated safety checklist (must all be true before the first live cue-and-reward session with Macc)
- [ ] Qualified trainer has reviewed the cue, marker, reward, and stop conditions.
- [ ] No automated aversive output exists in the schematic, firmware, remote, or BOM.
- [ ] Physical cue-disable stops actuators even with firmware hung.
- [ ] Reset, brownout, invalid/stale sensor data, and sensor disagreement all leave cues off and create a log entry.
- [ ] Heater independent cutoff, rail protection, LiPo/BMS limits, and measured peak-load margins are documented.
- [ ] Cue latency and target/lighting behavior have been validated with the dog proxy.
- [ ] Short supervised cue-and-reward sessions with Macc look correctly timed to the trainer.
- [ ] Active indicator, timeout, and local disable control work without BLE.

# Open decisions to resolve as you go
- **Radar keep/cut:** decide after §1.2 step 5 whether the LD2410C earns its place for a dog-height target.
- **Servo vs linear actuator** for tail raise: cheap MG90S to prove kinematics; upgrade to Actuonix only if motion realism matters for Macc.
- **Real vs printed rattle as default:** driven by your §1.4 acoustic characterization and how fast real keratin fatigues in your drive test.
- **Battery vs wall power:** placement realism vs simplicity (your plan already leans battery so the device sits in the open).
- **Flash vs microSD** for the audio library: 8 MB Feather may be enough; add SD only if your library outgrows it.

## Legal

Nope Snek © 2026 by Harold Martin is licensed under CC BY-NC-SA 4.0. To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/
