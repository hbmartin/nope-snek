# Nope Snek: Electronic Rattlesnake Aversion Training Device
## Development Plan (v1)

**One-line concept:** Nope Snek is an indoor, life-size coiled rattlesnake that presents isolatable and combinable cues — real-source **scent**, a **physically shaking rattle** (raised tail tip) backed by a speaker, and a lifelike **coiled visual** — senses an approaching dog by distance, escalates cues by zone, and (only when armed by the handler) fires a **single static correction through a paired commercial e-collar** at the strike zone, then locks out. The dog is simultaneously **rewarded for retreating to the handler's side**, installing a trained escape response rather than just avoidance.

---

## 1. Locked design decisions

| Dimension | Decision |
|---|---|
| Training philosophy | Aversive, **handler-supervised** |
| Aversive channel | **Triggers a paired commercial e-collar** (recommended). Fallbacks: citronella/air-blast spray, ultrasonic burst |
| Senses | **All three** — scent + sound + sight, each independently isolatable |
| Scent source | **Real sources primary** (shed skin / musk on a substrate) |
| Movement | Body **static**; **tail tip raises vertical and the rattle oscillates** (rest of snake still) |
| Sound | Physical oscillating rattle (real or 3D-printed) **+** onboard speaker for **varied patterns**, proximity-scaled |
| Activation | **Proximity** (simple), with handler arm/disarm in the loop |
| Environment | **Indoor only**, no weatherproofing |
| Ruggedness | **Not bite-resistant** (dog is corrected before contact by design) |
| Power | Simplest practical — internal rechargeable Li-ion + USB-C (wall-powered is even simpler if placement allows) |

---

## 2. Why this shape works (grounding)

Credible aversion programs train **the three senses independently**, because a real encounter usually presents only one cue at a time — a snake upwind gives no scent, a startled one strikes with no rattle, a concealed one gives no sight. The device is therefore built around **cue isolation modes** (scent-only / sound-only / sight-only / combined), not just a combined "snake."

The single biggest documented failure mode of aversion training is **mis-association** — the dog blames the *handler, the room, the collar, or a random nearby scent* instead of the snake. Every design choice below is bent toward making the **snake cues themselves** the salient predictor of the correction: isolate cues, vary the setting between reps, keep the handler neutral and away from the correction moment, and fire on the *cue*, not on the object.

---

## 3. System architecture

Eight subsystems on a shared base ("rock/brush" hide) with the coiled snake shell on top concealing the outlets and sensor apertures.

### 3.1 Visual shell
- Life-size **Western Diamondback (*Crotalus atrox*)** as the v1 default — the most common bite species in the US; other species become alternate skins later.
- Silicone skin cast over a rigid ABS/PLA core; airbrushed, species-accurate pattern; **matte finish** to kill plastic sheen. Raised head optional.
- Shell conceals: scent outlet louver, speaker port, ToF/radar apertures, status LED.

### 3.2 Scent subsystem
- **Primary path (v1): real biological source.** A **replaceable cartridge** holds a shed-skin fragment or musk-swabbed substrate. 
- Delivery: small **brushless fan** pulls air across the cartridge (headspace diffusion); optional **low-temp PTC heater (<40 °C)** to raise volatile release without cooking the scent.
- **Servo-actuated louver** seals the outlet when idle, so the room doesn't saturate between reps and cartridge life is preserved.
- **Sourcing (this is now a Phase 0 procurement task, not an R&D task):** shed skins are legally and readily obtainable from reptile breeders/suppliers; musk/gland-derived material is stronger but carries handling and possible shipping/regulatory constraints. Build a **curated, labeled stock** of source material so reps are consistent between sessions (real material varies — see risks).
- The cartridge slot is dimensioned to **also accept a synthetic cartridge later** with zero mechanical change — so Phase 2 drops in without redesign.

### 3.3 Sound subsystem
- Two coordinated sources: the **physical oscillating rattle** (§3.8) and an **onboard speaker**. When a **real dried rattle** is mounted, the physical rattle is the primary, authentic acoustic source; the speaker supplements. When a **3D-printed rattle** is mounted (weaker/less-authentic acoustics), the speaker is the primary audio and the printed rattle provides the visual buzz.
- Speaker chain: small full-range speaker + Class-D amp + I2S DAC, driven from a **library of real rattle recordings** (multiple individuals, tempos, durations).
- Patterns vary: intermittent → sustained → escalating tempo. **Amplitude and tempo scale with proximity zone** (quiet/slow at detection, loud/fast at strike), and the DSP **drives the rattle oscillator in sync** (§3.8) so mechanical and speaker output track together. Realistic SPL (~60–80 dB @ 1 m).

### 3.4 Sensing subsystem (proximity)
- Primary: **Time-of-Flight ranging** (e.g., ST VL53L5CX, multi-zone, ~4 m) for distance + approach direction, robust to fur color and lighting.
- Optional: **24 GHz mmWave presence radar** as a second modality for robustness.
- **PIR** as a cheap wake trigger to save power.
- Defines three tunable zones: **Detection ~2–3 m**, **Warning ~1–1.5 m**, **Strike ~0.3–0.6 m**.

### 3.5 Aversive subsystem
- **Triggers a certified commercial e-collar.** Implementation: an optocoupler/relay module keys the "fire" line of a spare OEM remote (or RF emulation if the protocol is known). **Correction level is set on the OEM collar/remote; the device only fires the pre-set level.** No home-brew stim circuit — this keeps current-limiting, certification, and liability inside a proven consumer device.
- **Hard safety interlocks (all mandatory):**
  - Handler **arm** required before any correction is possible.
  - **Single-fire per approach + lockout** (20–30 s) — physically cannot repeat-shock a dog that lingers.
  - Global **max-level cap**.
  - **Manual override** + physical **E-stop / disarm** button.
  - Unmistakable **"ARMED" indicator** (LED + tone).
  - **Auto-disarm** after inactivity timeout.
- **Documented fallbacks:** citronella/air-blast spray or ultrasonic burst (self-contained, humane, lower efficacy) — swappable module if you decide against the e-collar path.

### 3.6 Control subsystem
- MCU: **ESP32-S3** (BLE + Wi-Fi, enough compute for audio + state machine).
- **Dedicated RF remote** (2.4 GHz or sub-GHz for low latency): arm/disarm, manual-fire, cue-mode select, level.
- **BLE app:** zone tuning, cue-isolation mode selection, and **session logging** (timestamped approaches, cues presented, fire events). You don't need to *prove* effectiveness, but the log makes running a clean multi-session protocol far easier.

### 3.7 Power & enclosure
- Internal **Li-ion pack (LiPo or single 18650) + simple BMS + USB-C charging + fuel gauge**, so the device sits out in the open (a wall-tethered box the dog approaches is unrealistic). Wall-powered USB-C is the fallback if simplicity trumps placement.
- Base is a low **hide** housing all electronics; **indoor, no IP rating, no bite resistance.**

### 3.8 Tail & rattle actuation
The body stays completely static; **only the tail tip and rattle move.** Two decoupled motions:

- **Tail raise (slow, one-shot).** On activation the tail tip lifts from the coil to near-vertical — the natural rattling posture — driven by a **micro servo or small linear actuator** at the tail base. A short kinematic linkage inside a flexible tail sleeve raises just the terminal ~5–8 cm; the rest of the body is a rigid casting and does not move. Returns to rest on disarm/lockout.
- **Rattle oscillation (fast buzz).** A **voice-coil / tactile "bass-shaker" transducer** at the base of the raised tail vibrates the rattle at true rattlesnake rate — roughly **50–90 Hz**, escalating with proximity zone. Driven from the same DSP as the speaker, so frequency/amplitude are software-controlled and stay in sync with the audio (§3.3). A servo can't reach these rates, which is why the buzz uses a transducer, not a geared actuator.

**Swappable rattle mount.** The tail tip terminates in a **standardized quick-release socket** (collet or bayonet) accepting either:
- a **real dried rattlesnake rattle** — maximum acoustic + visual authenticity; or
- a **3D-printed rattle** — durable, repeatable, ethically/legally simpler, printed in semi-rigid nylon/TPU with loose interlocking segments for a buzz.

Mount design notes: **positive retention** (the socket must not shed the rattle under 50–90 Hz drive — set-screw or detent + captive lip), a **compliant coupling** so the transducer excites the rattle without hammering the socket, and **tuned resonance** — bench-match the mount + rattle assembly so its mechanical resonance sits in the target band for a strong, realistic buzz at low drive power. Real keratin rattles are fragile and vary; keep spares and expect to consumable-ize them.

---

## 4. Behavioral state machine (the no-ambiguity core)

```
IDLE / DISARMED
  └─ all cues off, scent louver closed. Cue-isolation demos allowed. No correction possible.

ARMED → STANDBY
  └─ PIR/ToF watching. Scent may be ON or gated by mode.

  DETECTION zone entered
    └─ raise tail; low/slow rattle (physical + speaker) begins; open scent louver (if scent-gated)

  WARNING zone entered
    └─ escalate rattle tempo + volume (oscillator + speaker in sync); scent full

  STRIKE zone entered
    ├─ if ARMED  → fire ONE correction via collar → emit REWARD MARKER tone
    │              → LOCKOUT (N sec, no re-fire), tail lowers → STANDBY
    └─ if DISARMED → emit REWARD MARKER on retreat, log "would-fire" event, NO correction (dry-run / shaping)

  RETREAT (dog turns toward handler, any zone)
    └─ handler marks + rewards at their side (see §5); device can emit the marker tone on cue

OVERRIDES (any state): handler manual-fire, manual-disarm, E-stop
```

**Cue-isolation modes** (selectable from remote/app), mapping directly to the evidence-based protocol:
- **Scent-only** — device concealed, silent, scent open.
- **Sound-only** — rattle only, concealed, no scent.
- **Sight-only** — coiled visual present, silent and scentless.
- **Combined** — full presentation.

---

## 5. The training protocol the device is built to run

This is a **hybrid protocol**: the aversive punishes engaging the snake cues, and **positive reinforcement rewards retreating to the handler's side**. That second half is not decoration — it's the fix for the #1 failure mode. Pure aversion teaches "don't approach," but leaves the dog no trained answer for *what to do instead*, and lets the dog blame the room or the handler. Giving the dog a **positively-reinforced escape response — "snake cue → come to my human"** — installs a clear, rewarded default and makes the handler a source of *safety*, not the source of the correction.

### 5.1 Prerequisite (before any snake work)
Train a rock-solid **recall / "to my side"** with reward, on its own, with no snake present. The dog should reliably come to the handler's side for a marker + high-value reward. This is the behavior the snake cues will later trigger.

### 5.2 The core loop (per rep, once channels are being trained)
1. Dog approaches the cue. Cues escalate by zone (tail up, rattle, scent).
2. At the strike zone, **one correction fires** (armed) — timed to the dog's *engagement with the cue*, handler neutral and physically clear of the correction moment.
3. The **instant the dog turns/retreats toward the handler**, the handler (or the device's marker tone) **marks** it and **rewards at their side** with something high-value.
4. Result the dog learns: *snake cue = unpleasant AND turning to my human = safe + rewarded.*

Over reps the goal is that the **cue alone** (before any correction) drives the dog to peel off and run to the handler — at which point the correction becomes rarely needed. The disarmed **dry-run mode** is where you confirm this: cues on, no correction, reward every retreat, and watch the avoidance hold on its own.

### 5.3 Isolation & generalization (unchanged fundamentals)
5. Train **each channel separately** (scent, sound, sight) so the dog avoids any one cue alone — rewarding retreat in every mode.
6. **Multiple short sessions**, and **rearrange the room/props between reps** so the dog cues on the snake, not the location.
7. Combine channels only after each is independently reliable.
8. **Generalization caveat:** an indoor device teaches indoor cues. Plan eventual outdoor/field sessions with real shed skins so both the avoidance *and the retreat-to-handler response* transfer to where snakes actually are.

### 5.4 Device support for the reward half
The device doesn't dispense treats (handler does, at their own body, on purpose). But the control layer supports the timing: a **marker-tone output** the handler can trigger (or that auto-fires on correction/retreat) gives a crisp, consistent bridge between the retreat and the reward, and the **session log** captures correction vs. retreat events so you can see the retreat response strengthening across sessions.

---

## 6. Development phases

**Phase 0 — Decisions & de-risking**
- FTO / patent search (note: **DREDR / DogProtect has a pending patent** on an app-controlled aversion snake) — route to Gunderson Dettmer.
- Procure: commercial e-collar for integration, MCU + sensors, **real scent stock** (shed skins / musk substrate — curated + labeled), and **real dried rattles + 3D-printed rattle prints** for the mount.
- Confirm the aversive path (e-collar vs spray/ultrasonic).
- Pre-train the recall / "to my side" reward behavior with the dog (§5.1) — this can run in parallel with all hardware work.

**Phase 1 — Subsystem breadboards (independent)**
- Sensing → zone logic with a moving "dog proxy."
- Audio: library + amp + proximity scaling.
- **Rattle mechanism:** bench the tail-raise linkage and the voice-coil oscillator; tune mount resonance for 50–90 Hz buzz; verify retention and quick-swap for both real and printed rattles.
- Scent: bench-test diffusion rate, louver sealing, cartridge life **with real source material**.
- Aversive: e-collar trigger via optocoupler + **exhaustive interlock testing**; wire the **reward-marker tone** output.
- Validate the full state machine on the bench.

**Phase 2 — Integrated alpha**

- Rough enclosure, all subsystems together. Tune zones + latency. **Re-verify every safety interlock end-to-end** (single-fire lockout is safety-critical).

**Phase 3 — Industrial design**
- Cast silicone skin, species-accurate paint, hide base. Integrate the raised-tail sleeve so only the tip articulates. Finalize the scent cartridge and the swappable rattle mount. Polish app + logging.

**Phase 4 — Controlled first live use**
- Supervised first sessions with Macc under a professional aversion trainer. Framed as **controlled first-use for safety**, not a study — iterate cue realism and correction timing.

**Phase 5 — (optional) Productization** if this becomes a sellable device.

---

## 7. Indicative BOM

ESP32-S3 · VL53L5CX ToF (+ optional 24 GHz radar) · PIR · I2S DAC + Class-D amp + speaker · **voice-coil / tactile transducer (rattle oscillator, 50–90 Hz)** · **micro servo or linear actuator (tail raise)** · **standardized quick-release rattle mount** · **real dried rattle + 3D-printed rattle (interchangeable)** · brushless micro-fan + PTC heater + servo louver · scent cartridge (real-source) · Li-ion pack + BMS + USB-C + fuel gauge · RF remote module · optocoupler/relay e-collar trigger · **paired commercial e-collar** · **reward-marker tone output** · status LED + buzzer · silicone skin + ABS core + articulated tail sleeve + hide base.

---

## 8. Key risks & mitigations

| Risk | Mitigation |
|---|---|
| **Mis-association** (dog blames room/handler/object, not "snake-ness") — the #1 failure mode | Isolate cues; vary setting between reps; fire on the *cue* not the object; handler neutral at the correction moment; **and give a positively-reinforced retreat-to-handler response (§5) so the dog has a rewarded default and the handler reads as safety** |
| Over-correction / welfare | Single-fire lockout, level cap, handler-supervised, certified collar |
| False fires from sensor error (mistimed shock destroys training) | Require armed + confirmed zone dwell; **disarmed dry-run mode** to validate detection before ever arming |
| **Real-scent inconsistency** (biological material varies rep-to-rep, degrades, sourcing/legality of musk) | Curated + labeled scent stock; controlled cartridge dosing; |
| **Rattle retention & wear** (real keratin rattle is fragile; must survive 50–90 Hz drive without shedding) | Positive-retention socket (detent/set-screw + captive lip); compliant coupling; treat real rattles as consumables with spares; printed rattle as durable alternative |
| Indoor→outdoor generalization gap | Plan field sessions with real shed skins post-device |

## Legal

Nope Snek © 2026 by Harold Martin is licensed under CC BY-NC-SA 4.0. To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/
