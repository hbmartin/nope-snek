# Nope Snek: Rattlesnake Cue-and-Retreat Training Device
## Development Plan (v1)

**One-line concept:** Nope Snek is an indoor, life-size coiled rattlesnake that presents isolatable and combinable cues — real-source **scent**, a **physically shaking rattle** (raised tail tip) backed by a speaker, and a lifelike **coiled visual** — senses an approaching dog by distance, escalates cues by zone, and cues a **rewarded retreat to the handler's side**. The device has no automated aversive output.

---

## 1. Locked design decisions

| Dimension | Decision |
|---|---|
| Training philosophy | Reward-based retreat and cue generalization; professional behavioral guidance required for live use |
| Automated response | Cue escalation + marker tone only; **no e-collar, spray, ultrasonic, or other aversive actuation** |
| Senses | **All three** — scent + sound + sight, each independently isolatable |
| Scent source | **Real sources primary** (shed skin / musk on a substrate) |
| Movement | Body **static**; **tail tip raises vertical and the rattle oscillates** (rest of snake still) |
| Sound | Physical oscillating rattle (real or 3D-printed) **+** onboard speaker for **varied patterns**, proximity-scaled |
| Activation | **Proximity** for cue escalation only, with handler cue-enable/disable in the loop |
| Environment | **Indoor only**, no weatherproofing |
| Ruggedness | **Not bite-resistant**; supervise closely and end sessions before contact |
| Power | Simplest practical — internal rechargeable Li-ion + USB-C (wall-powered is even simpler if placement allows) |

---

## 2. Why this shape works (grounding)

Credible snake-avoidance programs train **the three senses independently**, because a real encounter usually presents only one cue at a time — a snake upwind gives no scent, a startled one strikes with no rattle, a concealed one gives no sight. The device is therefore built around **cue isolation modes** (scent-only / sound-only / sight-only / combined), not just a combined "snake."

The central behavioral risk is **mis-association** — the dog may blame the *handler, room, or a random nearby scent* rather than the snake cues. Isolate cues, vary the setting between reps, and make the desired response unambiguous: *snake cue → retreat to handler → marker + reward*. Any aversive work is outside this device and should only be considered directly with a qualified professional.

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
- Patterns vary: intermittent → sustained → escalating tempo. **Amplitude and tempo scale with proximity zone** (quiet/slow at detection, loud/fast at close approach), and the DSP **drives the rattle oscillator in sync** (§3.8) so mechanical and speaker output track together. Realistic SPL (~60–80 dB @ 1 m).

### 3.4 Sensing subsystem (proximity)
- Primary: **Time-of-Flight ranging** (e.g., ST VL53L5CX, multi-zone, ~4 m) for distance + rough approach direction. The 4×4/8×8 grid and up-to-60 Hz operating rate make it a strong fit, but detection quality still depends on target reflectance, angle, cover-window design, and ambient IR. Validate with dark/light fur and the brightest intended indoor light; direct sun through a nearby window can degrade or saturate readings.
- Optional: **24 GHz mmWave presence radar** (LD2410C) as an experimentally validated second modality. It is designed for human presence, not dog classification; tune and test it at dog height and speed. Use it only when it improves measured false-positive/false-negative behavior rather than assuming a second vote is independent.
- **PIR** as a cheap wake trigger to save power.
- Defines three tunable zones: **Detection ~2–3 m**, **Warning ~1–1.5 m**, **Close approach ~0.3–0.6 m**.

### 3.5 Response and safety subsystem
- **No automated aversive actuation.** The device must not trigger, modify, emulate, or electrically bridge a commercial e-collar transmitter. A commercial product's certification and safety design apply to its original configuration, not to an automated modified system.
- The device's response is limited to cue escalation, a handler-controlled marker tone, and event logging. The handler supplies a high-value reward at their side when the dog retreats.
- Keep a physical power switch, a clearly visible active indicator, an inactivity timeout, and a default-off boot state. A fault, reboot, or sensor disagreement must result in **no action beyond stopping cues and logging the event**.
- Citronella/air, ultrasonic, and other aversive modules are not part of this design. If a qualified trainer recommends an aversive intervention, it remains a separate, manually operated original device under that professional's direct control.

### 3.6 Control subsystem
- MCU: **ESP32-S3** (BLE + Wi-Fi, enough compute for audio + state machine).
- **Dedicated RF remote** (2.4 GHz or sub-GHz for low latency): cue-enable/disable and cue-mode select. It has no harmful-output control.
- **BLE app:** zone tuning, cue-isolation mode selection, and **session logging** (timestamped approaches, cues presented, marker events, retreat). The log makes a clean multi-session protocol far easier.

### 3.7 Power & enclosure
- Internal **Li-ion pack (LiPo or single 18650) + appropriate BMS, USB-C charging, and fuel gauge**, so the device sits out in the open (a wall-tethered box the dog approaches is unrealistic). Wall-powered USB-C is the fallback if simplicity trumps placement.
- Design from a measured simultaneous-load budget: shaker, speaker amp, blower, heater, and servo can all start together. Include LiPo voltage sag, converter efficiency, wiring loss, and margin; test worst-case startup/stall events rather than relying on nominal ratings. Keep high-current/noisy loads off the MCU/sensor rail, provide per-rail current protection, and verify no reset or sensor corruption occurs during peak load.
- The optional PTC heater needs an independent temperature limit and fault-safe shutoff; firmware temperature control alone is insufficient.
- Base is a low **hide** housing all electronics; **indoor, no IP rating, no bite resistance.**

### 3.8 Tail & rattle actuation
The body stays completely static; **only the tail tip and rattle move.** Two decoupled motions:

- **Tail raise (slow, one-shot).** On activation the tail tip lifts from the coil to near-vertical — the natural rattling posture — driven by a **micro servo or small linear actuator** at the tail base. A short kinematic linkage inside a flexible tail sleeve raises just the terminal ~5–8 cm; the rest of the body is a rigid casting and does not move. Returns to rest on cue-disable, timeout, or fault.
- **Rattle oscillation (fast buzz).** A **voice-coil / tactile "bass-shaker" transducer** at the base of the raised tail vibrates the rattle at true rattlesnake rate — roughly **50–90 Hz**, escalating with proximity zone. Driven from the same DSP as the speaker, so frequency/amplitude are software-controlled and stay in sync with the audio (§3.3). A servo can't reach these rates, which is why the buzz uses a transducer, not a geared actuator.

**Swappable rattle mount.** The tail tip terminates in a **standardized quick-release socket** (collet or bayonet) accepting either:
- a **real dried rattlesnake rattle** — maximum acoustic + visual authenticity; or
- a **3D-printed rattle** — durable, repeatable, ethically/legally simpler, printed in semi-rigid nylon/TPU with loose interlocking segments for a buzz.

Mount design notes: **positive retention** (the socket must not shed the rattle under 50–90 Hz drive — set-screw or detent + captive lip), a **compliant coupling** so the transducer excites the rattle without hammering the socket, and **tuned resonance** — bench-match the mount + rattle assembly so its mechanical resonance sits in the target band for a strong, realistic buzz at low drive power. Real keratin rattles are fragile and vary; keep spares and expect to consumable-ize them.

---

## 4. Behavioral state machine (the no-ambiguity core)

```
IDLE / DISABLED
  └─ all cues off, scent louver closed. Cue-isolation demos allowed. No aversive output exists.

READY → STANDBY
  └─ PIR/ToF watching. Scent may be ON or gated by mode.

  DETECTION zone entered
    └─ raise tail; low/slow rattle (physical + speaker) begins; open scent louver (if scent-gated)

  WARNING zone entered
    └─ escalate rattle tempo + volume (oscillator + speaker in sync); scent full

  CLOSE-APPROACH zone entered
    └─ log the event; maintain the selected cue presentation. Marker tone occurs only when the handler signals or confirms retreat.

  RETREAT (dog turns toward handler, any zone)
    └─ handler marks + rewards at their side (see §5); device can emit the marker tone on cue

OVERRIDES (any state): handler cue-disable; fault or sensor disagreement → cues off and log.
```

**Cue-isolation modes** (selectable from remote/app), mapping directly to the evidence-based protocol:
- **Scent-only** — device concealed, silent, scent open.
- **Sound-only** — rattle only, concealed, no scent.
- **Sight-only** — coiled visual present, silent and scentless.
- **Combined** — full presentation.

---

## 5. The training protocol the device is built to run

This is a **reward-based retreat protocol**: the device presents snake cues, while **positive reinforcement rewards retreating to the handler's side**. The desired answer is explicit — **"snake cue → come to my human"** — which makes the handler a source of safety and avoids coupling uncertain automatic sensing to a consequential output.

### 5.1 Prerequisite (before any snake work)
Train a rock-solid **recall / "to my side"** with reward, on its own, with no snake present. The dog should reliably come to the handler's side for a marker + high-value reward. This is the behavior the snake cues will later trigger.

### 5.2 The core loop (per rep, once channels are being trained)
1. Dog approaches the cue. Cues escalate by zone (tail up, rattle, scent).
2. At the closest configured zone, the device records the approach and continues the selected cue pattern; it does not deliver an aversive output.
3. The **instant the dog turns/retreats toward the handler**, the handler **marks** it and **rewards at their side** with something high-value. A handler-confirmed marker tone may provide a consistent bridge.
4. Result the dog learns: *snake cue → turning to my human = safe + rewarded.*

Over reps the goal is that the **cue alone** drives the dog to peel off and run to the handler. Use logged, non-aversive sessions to confirm that cue presentation and retreat behavior are reliable.

### 5.3 Isolation & generalization (unchanged fundamentals)
5. Train **each channel separately** (scent, sound, sight) so the dog avoids any one cue alone — rewarding retreat in every mode.
6. **Multiple short sessions**, and **rearrange the room/props between reps** so the dog cues on the snake, not the location.
7. Combine channels only after each is independently reliable.
8. **Generalization caveat:** an indoor device teaches indoor cues. Plan eventual outdoor/field sessions with real shed skins so both the avoidance *and the retreat-to-handler response* transfer to where snakes actually are.

### 5.4 Device support for the reward half
The device doesn't dispense treats (the handler does, at their own body, on purpose). But the control layer supports timing: a **handler-confirmed marker tone** gives a crisp, consistent bridge between retreat and reward, and the **session log** captures approach, marker, and retreat events so you can see the response strengthen across sessions.

---

## 6. Development phases

**Phase 0 — Decisions & de-risking**
- FTO / patent search (note: **DREDR / DogProtect has a pending patent** on an app-controlled aversion snake) — route to Gunderson Dettmer.
- Procure: MCU + sensors, **real scent stock** (shed skins / musk substrate — curated + labeled), and **real dried rattles + 3D-printed rattle prints** for the mount.
- Confirm the cue/marker and reward workflow with a qualified trainer; do not add an automated aversive path.
- Pre-train the recall / "to my side" reward behavior with the dog (§5.1) — this can run in parallel with all hardware work.

**Phase 1 — Subsystem breadboards (independent)**
- Sensing → zone logic with a moving "dog proxy."
- Audio: library + amp + proximity scaling.
- **Rattle mechanism:** bench the tail-raise linkage and the voice-coil oscillator; tune mount resonance for 50–90 Hz buzz; verify retention and quick-swap for both real and printed rattles.
- Scent: bench-test diffusion rate, louver sealing, cartridge life **with real source material**.
- Response/safety: handler-confirmed reward-marker tone, default-off/fault-safe behavior, and **exhaustive power-fault testing**.
- Validate the full state machine on the bench.

**Phase 2 — Integrated alpha**

- Rough enclosure, all subsystems together. Tune zones + cue latency. **Re-verify default-off, thermal, and brownout behavior end-to-end**.

**Phase 3 — Industrial design**
- Cast silicone skin, species-accurate paint, hide base. Integrate the raised-tail sleeve so only the tip articulates. Finalize the scent cartridge and the swappable rattle mount. Polish app + logging.

**Phase 4 — Controlled first live use**
- Supervised first sessions with Macc under a qualified trainer. Framed as **controlled first-use for safety**, not a study — iterate cue realism, reward timing, and retreat behavior.

**Phase 5 — (optional) Productization** if this becomes a sellable device.

---

## 7. Indicative BOM

ESP32-S3 · VL53L5CX ToF (+ optional 24 GHz radar) · PIR · I2S DAC + Class-D amp + speaker · **voice-coil / tactile transducer (rattle oscillator, 50–90 Hz)** · **micro servo or linear actuator (tail raise)** · **standardized quick-release rattle mount** · **real dried rattle + 3D-printed rattle (interchangeable)** · brushless micro-fan + PTC heater + servo louver · scent cartridge (real-source) · Li-ion pack + BMS + USB-C + fuel gauge · RF remote module · **reward-marker tone output** · status LED + buzzer · per-rail protection and independent heater cutoff · silicone skin + ABS core + articulated tail sleeve + hide base.

---

## 8. Key risks & mitigations

| Risk | Mitigation |
|---|---|
| **Mis-association** (dog blames room/handler/object, not "snake-ness") — the #1 failure mode | Isolate cues; vary setting between reps; **give a positively reinforced retreat-to-handler response (§5)** so the dog has a clear, rewarded default and the handler reads as safety |
| Welfare / unintended aversive activation | No automated aversive subsystem; any professional-directed aversive work remains separate and manually controlled |
| Sensor error | Require dwell/hysteresis, validate target/lighting geometry, log uncertainty, and make faults or sensor disagreement default to cues-off |
| Peak-load brownout, wiring fault, or heat | Measure simultaneous startup/stall current; segregate rails; provide protection; test voltage sag/reset behavior; independent heater temperature cutoff |
| **Real-scent inconsistency** (biological material varies rep-to-rep, degrades, sourcing/legality of musk) | Curated + labeled scent stock; controlled cartridge dosing; |
| **Rattle retention & wear** (real keratin rattle is fragile; must survive 50–90 Hz drive without shedding) | Positive-retention socket (detent/set-screw + captive lip); compliant coupling; treat real rattles as consumables with spares; printed rattle as durable alternative |
| Indoor→outdoor generalization gap | Plan field sessions with real shed skins post-device |

## Legal

Nope Snek © 2026 by Harold Martin is licensed under CC BY-NC-SA 4.0. To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/
