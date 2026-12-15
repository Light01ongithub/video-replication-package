# Master 3D Video Style Replication & Prompt Engineering Guide

> **Repository edition.** Part V records a local production experiment. Paths beginning with `beavers` identify files from that workspace. The measurements and instructions are included here. The renders, project code, review players and raw frame logs remain local. See the [README](README.md) for a new project setup.

**For the next Short** — Start with the premise in Part II, use the production prompt in Part III, and follow Part IV through export. [Part V](#part-v-lessons-from-three-production-passes) records the V1–V3 findings and fixes. Use them when planning the first animatic. The earlier channel study covers many Shorts. Part V compares one reference with three versions of one original story.

> **Purpose:** This master document serves two roles:
> 1. **Universal Style-to-3D-Code Meta-Framework (Part I):** A repeatable protocol and meta-prompt to reverse-engineer *any* reference video style into deterministic 3D code (`three@0.186.0` + WebGL/WebGPU + FFmpeg render pipeline).
> 2. **1:1 Replica Blueprint & Production Spec for the Reference Style (Parts II–IV):** A unified, empirically grounded specification combining our frame-by-frame analysis of 4 reference Shorts (`7dGWuCeZ8Ic`, `NpRAk-5VKlo`, `uvpU0esVoKc`, `fRiuArwaa5E`), an **813-framing / 31-short empirical study** of `@RicksClips3000` (plus 35 copycat shorts), and a **quantitative animation & camera math spec** (*The Cartoon Shorts System*).

---

## PART I — Universal Style-to-3D-Code Meta-Framework

Use this protocol whenever you want to reverse-engineer **any** video style and recreate it 1:1 in pure 3D code.

### 1. Seven-Layer Forensic Extraction Checklist

| Layer | What to Measure & Record | Output Artifact |
| :--- | :--- | :--- |
| **1. Concept & Premise Gate** | Topic eligibility (true event vs fiction), opening line syntax, title formula, what separates hits from flops | Premise Acceptance Gate |
| **2. Delivery & Clocks** | Aspect ratio (`9:16` vs `16:9`), FPS (`30`/`24`), runtime window, speech start (`0.00s`), WPM/WPS, framing changes/min, audio LUFS/LRA/dBTP | Technical Render Spec |
| **3. Script Engine** | Hook (0–3s word budget), doubt/mockery beat, `"You see..."` pivots, escalation, mechanism reveal, payoff closer | Beat-Locked Script Template |
| **4. Character & Rig Physics** | 2D camera-facing cutouts vs 3D bean capsules, outline thickness (`~3px` at 1080p), facial rig, moving-hold idle layer, 2s mouth chatter, distance-driven walk gait | Procedural Rig + Motion Spec |
| **5. World, Lighting & Palette** | Setting count (`5–13`), act-based light arcs, shadow color (never pure black), volumetric rays, fog = horizon color, HSV brightness/saturation ranges | Modular Set & Material Palette |
| **6. Camera & Transitions** | Continuous `C1/C2` velocity (`fw/s` speed & accel caps), spline vs critically damped spring, land-and-hold timing, shot-size share, cut/dissolve/wipe/doorway rules | Deterministic Camera + Timeline |
| **7. Captions, Audio & QA Gate** | Caption placement/chunking, VO/music LUFS separation, `freezedetect`, optical-flow smoothness check, 64px thumbnail silhouette test | Automated Pre-Render QA Gate |

### 2. Universal Style-Extraction Meta-Prompt (For Any Reference Style)

```markdown
You are a Lead Technical Director, Cinematographer, and Three.js r186 Graphics Engineer.
Analyze every sampled frame, scene transition, audio/caption timing, and script beat of the provided reference video(s).
Produce a 1:1 executable 3D-code replication specification covering:
1. **Concept & Premise Gate:** Document what story types, title structures, and opening hooks succeed vs fail in the reference corpus.
2. **Clocks & Telemetry:** Exact aspect ratio, FPS, runtime bounds, speech-start offset, words/sec, framing changes/min, HSV brightness/saturation bounds, and master LUFS / LRA / true peak targets.
3. **Beat-Locked Script Engine:** Timestamped narrative formula with word budgets, mandatory pivots, and closing gap before end-of-video.
4. **Procedural Rig & Animation Math:** Exact geometry/card construction, ink outline method, moving-hold idle layers (incommensurate sines, blinks, breathing), `C1/C2` easing (`smootherstep`), anticipation/overlap/settle frame budgets, 2s mouth chatter, and distance-driven walk phases (no foot slip).
5. **World, Materials & Lighting (`three@0.186.0`):** Texture density rules, act-by-act light palette transitions, shadow color rules, fog-to-horizon matching, `ACESFilmicToneMapping`, and `EffectComposer` chain (`ShaderPass` + `UnrealBloomPass` + `SMAAPass` + `OutputPass`).
6. **Camera Grammar & Speed Limits:** Exact shot-size targets, `fw/s` speed & acceleration ceilings, critically damped spring / spline chaining, land-before-beat rules, and transition rules (action cuts, texture doorways, wipes, or N-frame dissolves).
7. **Deterministic Render & QA Gate:** Single-source `renderAtTime(t)` harness + automated checks (`freezedetect`, motion velocity/jerk/dead-still check, and audio loudness normalization).
```

---

## PART II — Empirical Forensic Spec of the Reference Style (Ricks Clips)

> **Core Empirical Finding (31-Short + 35-Copycat Study):** *"Production is the floor; the premise decides the ceiling."* Re-uploads/remakes of existing Ricks Clips stories get ~0–1,922 views, whereas **original true stories built in this exact look and story shape** reach 6.3M–10.2M+ views.

### 1. Premise & Title Gate (Run Before Writing Any Code)

Reject any concept that fails these 5 checks:
1. `true_event = yes` — A documented real event, law, invention, scam, or experiment (non-fiction median **9.9M** vs fiction/hypothetical **3.9M**; `"real invention or trick"` median **13.8M**, every one ≥ 9.2M). Avoid `"what if"`, made-up worlds, and textbook body/biology explainers (`0.15M–0.33M` flops).
2. `act` — One concrete physical action by a named or unnamed person with a specific object, sayable in `≤ 20 words` (e.g., *"He put a bronze ball in a dragon's mouth..."*, *"He dumped a whole wagon of salt in front of six hundred cows."*).
3. `mechanism` — One hidden physical, legal, or behavioral reason explainable in `≤ 2` plain sentences without jargon.
4. `payoff_image` — One single visual where the hidden reason pays off (wave hitting pirates, ball dropping, steel tube revealed).
5. `not_done_by_reference = yes` — Never clone an existing story from the reference channel.

**Title Rules (`4–7 words`, Title Case, no question mark, no emoji):**
- **Pattern A (median 10.8M):** `"The [Object] That [Verb] [Thing]"` (e.g., *The Ancient Jar That Warned an Empire*).
- **Pattern B (median 9.9M):** `"Why [Group] [Past-tense verb] [Odd Object]"` (e.g., *Why Sailors Carried Storm Oil*).
- **Banned:** `"Science Behind..."`, `"Actually Work"`, `"Hates You"`, `"Every ..."`, `"Would You..."`.

---

### 2. Verified Telemetry & Audio Master Spec

| Metric | Reference Target (Measured Median) | Allowed Range (IQR) |
| :--- | :---: | :---: |
| **Canvas / Frame Rate** | `1080×1920` (9:16), `30 fps` (animation math at 24/30 fps) | `30 fps` delivery |
| **Runtime** | `59.6 s` | `55 – 66 s` (`≤47s` & `>66s` underperform) |
| **Word Count & Pace** | `221` words (`3.71 words/s` ≈ `222 WPM`) | `200 – 245` words (`3.60 – 3.81 w/s`) |
| **Speech Start & Pauses** | **`0.00 s` speech start** (no intro silence) | Total internal pauses `>0.25s` under `1.0 s` |
| **First 3s Word Budget** | `12` words in first `3.0 s` | `11 – 13` words |
| **End Gap (Post-Payoff)** | `0.64 s` of picture after final payoff word | `0.50 – 0.95 s` (no outro, no CTA, no loop) |
| **Framing Cadence** | `24.3` framing changes/min (`25–30` per 60s) | `21.6 – 26.7` / min; median `2.1 s` (`1.75s` in 813-shot log), max hold `≤ 6.0 s` |
| **Distinct Settings** | `5 – 13` story-specific lit environments per 60s | `≥ 6` distinct locations (`≥ 2–3` lighting palettes) |
| **Brightness & Saturation** | HSV `V = 152 / 255`, `S = 109 / 255`, Colourfulness `66` | `V: 130 – 170`, `S: 95 – 130`; **no pixel `<5%` luma outside ink lines** |
| **Master Loudness** | **`-14.1 LUFS`** integrated (YouTube playback normalizes to ~`-17 dB`) | `-15.0` to `-14.0 LUFS`, `LRA ≤ 3` (`2.3 LU`), true peak `-2.1 dBTP` |
| **Voice vs Music Mix** | Dry calm narrator at **`-14 LUFS`**; music bed around **`-31 LUFS`** | Music swells subtly at turn/reveal; crisp foley SFX on exact action words |

---

### 3. The 7-Beat Script Architecture (`55–66 s`, `200–245 words`)

| Runtime % | Beat | Exact Structural Rule |
| :---: | :--- | :--- |
| **`0 – 5%`** | **1. Hook Act** | `≤ 20` words, **third-person past tense** (`"He/They/A man..."`, median 9.8M) or flat surprising `"If you..."`/fact claim; never a `"How do...?"` or `"You just..."` second-person question (`0.24M` flops). States concrete act + object (+ optional ticking threat). **Speech starts at `0.00 s`.** |
| **`5 – 12%`** | **2. Doubt / Mockery** | Immediate skepticism or bystanders laughing (*"The whole court burst out laughing."*). |
| **`12 – 30%`** | **3. Stakes (`"You see,"`)** | Pivot on **`"You see,"`** (`3–15%` of words) to give the rule/stakes in 1–2 short sentences with `1–5` concrete numbers (e.g., `20 ft`, `600 cows`, `20 years`). |
| **`30 – 60%`** | **4. Escalation** | The rival/authority tests it or time passes (*"Weeks later..."*); the trick seems to fail or provoke outrage. |
| **`60 – 70%`** | **5. The Turn** | Crisis point or inspection test (gunshot, raid, alarm, crowd protest). |
| **`70 – 92%`** | **6. Mechanism Reveal** | Often preceded by a second **`"You see,"`** (`64–90%` of words). Spatial cutaway, exploded view, or internal POV shows the 1-sentence hidden mechanism. |
| **`92 – 99%`** | **7. Payoff Line** | Final word is the payoff noun/verb (`"...right underneath them."`), followed by **`0.64 s`** of the payoff visual happening, then hard stop. |

> **Frame 0 Thumbnail Rule:** Never open on black, an empty room, or half-typed text. Frame `0` must show the **main character mid-act**, the **key object large**, the **threat/setting readable**, and the **first caption word visible**.

---

### 4. Camera Rules & Motion Math (From 813 Framings + Motion Checker)

#### A. Shot Size Distribution & Spatial Patterns
- **Shot size where framings end:** `WS` (full bodies) **35%**, `MS` (waist up) **30%**, `INSERT` (readable prop/2D clock/letter/gauge) **16%**, `MCU` (chest up) **8%**, `EWS` (aerial) **6%**, `CU` (face) **3%**, `TEX` (frame-filling texture) **2%**.
- **99% VO-Visual Lock:** Every sentence has something concrete to look at; the viewer always sees what the VO is currently naming.
- **Character Scale:** Subject fills **`25 – 50%` of frame height** (`"characters big in frame"`), camera lens height at **`~0.8×` character height** (slightly low/eye level), wide lens (`35–46°` horizontal / `42–52°` vertical FOV).
- **Depth of Field & Fog:** Background blur on ~1/3 of shots (close & medium); wide shots sharp; distance fog always matches the sky/horizon color.

#### B. How Framings Start & Transition Rules
Empirical breakdown from 813 framings:
- **Continuous move from last subject (`39%`)** — One sweeping spline across multiple beats (pull-out → travel → push-in) rather than chopping into cuts.
- **Dissolve (`27%`)** — Short **`6–8 frame` (`0.20–0.27 s`)** cross-dissolves on place/time changes. *(Note: Strict single-pass renderers may ban crossfades in favor of clean action cuts + `1–2f` texture doorways to avoid optical-flow diff plateaus; choose **either** 6–8f dissolves matching Rick's empirical edit **or** strict action cuts/texture-doorways when running optical-flow `motion_check`.)*
- **Cut on an action (`26%`)** — Hard cut landed on physical movement or shock impact.
- **Push-through texture doorway (`4%`)** — Push into a rock wall, pupil, window, screen, or photo so texture fills the frame for **only `1–2 frames`**, and come straight out onto the next subject/place. Never end a content beat on a texture.
- **Foreground wipe (`2%`)** — A character's head, car edge, or foreground pillar crosses the lens to reveal the new place/time behind it.
- **Signature Spatial Reveals:**
  - *Time change in a held frame:* Camera stays locked while light grades `day → sunset → night → day`, clouds/moon move, and cobwebs/nests grow (`1.5 s`).
  - *Out-and-back reveal:* Pull/crane up off the subject to show the whole scale (10,000 soldiers / entire street cutaway) on the big noun, hold, then push back in.
  - *Cutaway & Exploded Views:* Side-slice geological/architectural cutaway (`fov ~34–38°`) or vertically separating exploded parts.

#### C. Continuous Camera Velocity (`C1/C2`) & Speed Limits (`fw/s` = Frame Widths/Sec)
- **Zero Velocity Steps:** Camera position and rotation must be **C1 continuous** (prefer C2). Never butt two eased moves together at zero velocity (the "stop-start hitch"). Instead:
  1. Build **one spline** (`CatmullRomCurve3`) through all waypoints with an eased arc-length timeline, **or**
  2. Overlap moves by `25–50%`, **or**
  3. Drive camera position with **Holden's critically damped spring**:
     - Follow cams: `halflife = 0.25 – 0.50 s` (lead moving targets by `v * halflife`).
     - Slow drifts: `halflife = 0.60 – 1.00 s`.
- **Speed & Acceleration Ceilings:**
  - **Drifts & Moving Holds:** `0.02 – 0.08 fw/s` (Rick median **`0.065 fw/s`**; holds creep `0.01–0.03 fw/s` or `0.15–0.35%` per frame so the frame is **never frozen > 12 frames**, *except* readable diagrams which hold completely still).
  - **Normal Moves:** `≤ 0.30 fw/s`, yaw `≤ 0.3 × hFOV/s` (`≤ 12°/s` at 40° hFOV), zoom `≤ 8%/s`, per-frame velocity delta `≤ 0.05 fw/s` (`accel ≤ 1.2 fw/s²`).
  - **Fast Swoops:** `≤ 0.60 fw/s` peak (Rick `0.44 fw/s`), zoom `≤ 25%/s`, per-frame delta `≤ 0.25 fw/s`, **motion blur enabled** (frames are sharp otherwise; 0% smeared transitions).
  - **Whips (`> 1.0 fw/s`):** Motion-blurred only, max 1 per scene, landing on a beat, never as a transition.
- **Land and Hold:** Camera lands **`6 – 12 frames` before** the stressed word or payoff, easing out over **`≥ 12 frames`** (never drop from `>0.15 fw/s` to `0` in 1–2 frames = "landing jerk"), and holds **≥ `1.0 s`** before the next move. **Camera never moves during a gag payoff or reaction hold.**
- **Camera Noise:** If handheld drift is added, period **`≥ 1.5 s`** (`≥ 36 frames`), amplitude **`≤ 0.3%`** of frame. Never per-frame `Math.random()`.

---

### 5. Character Rig, World Shading & Animation Math (24–30 fps Numbers)

#### A. Character Architecture (2D Camera-Facing Cutouts vs 3D Bean Capsules)
- **Two Valid 1:1 Rig Modes in Three.js:**
  1. **True Cutout Paper-Doll Rig (Closest to Rick's 31-Short Core):** Rigid flat/thin-extruded 2D parts (`PlaneGeometry` / `ExtrudeGeometry`) mounted on hierarchical joint pivots (feet origin → body → neck → head → hat/props) that **always face the camera (`yaw`-locked)**, take real scene lighting & cast real `PCFShadowMap` shadows, and turn via a **`1–2 frame` anticipation squash card-swap** rather than rotating edge-on.
  2. **3D Bean-Capsule Rig (Best for Full Camera Orbits/Reflections):** `SphereGeometry` white head (`#F4F1EA`, `roughness: 0.95`) + `CapsuleGeometry` torso + `CylinderGeometry` stick limbs (`radius ~0.025`, `#161616`), wrapped in an **Inverted-Hull `BackSide` ink outline** (`#101010`, `~3px` contour at 1080p).
- **Character Design Rules:** `2–5` named characters per short; **one identifying accessory each** (chef hat, striped cap, bowler, aviator sunglasses, headlamp); **flat-lit unshaded white face** (`#F4F1EA`); **never twin limbs** (left/right arms and legs must be asymmetric with a C or S line of action).

#### B. World Textures, Lighting & Color Rules
- **No Flat Untextured Sets:** Every ground, wall, road, wood plank, brick, and soil cutaway uses rich painted/procedural or PBR textures (`CanvasTexture` / Poly Haven) plus subtle **black ink edge accents** on hero geometry. Add background buildings, clouds, haze, and background crowd figures.
- **One Key + Coloured Ambient:** One crisp `DirectionalLight` (sun/moon casting `PCFShadowMap` hard shadows) + softer `HemisphereLight` sky/ground fill.
- **Act Lighting Arc:** Change lighting across acts — **Act 1:** bright day or warm interior → **Act 2:** backlit sunset with violet shadows or storm → **Act 3:** moonlit blue night or warm lamp interior.
- **Shadow Color Rule:** Dark scenes stay **violet or deep blue (`#1B2848`)**, never muddy brown or neutral grey, and **no pixel `<5%` luma outside ink lines**.
- **Diegetic World Text & 2D Inserts:** Story labels are painted on world objects (`"FL 1"`, `"CABLE SPEED: LOCKED"`, `"STORM OIL"`, `"DAYS SINCE LAST CRASH"`), never floating UI. Clocks, stopwatches, cheques, and letters appear as crisp **2D prop inserts** in close-up.

#### C. Quantitative Animation & Acting Principles (Numbers at 24–30 fps)
1. **No Jerky Keys (3 Root Causes Eliminated):**
   - Never use `LINEAR` or `CONSTANT` interpolation (unless explicitly tagged `snap`). Use **`smootherstep(t) = t*t*t*(t*(6*t - 15) + 10)`**, giving `25–40%` ease-in and ease-out (`≥ 6 frames` for limbs, `≥ 12 frames` for camera). No key gap `< 3 frames` (except `1–2f` snap take accents).
   - Never use per-frame random jitter; smooth baked data with a Gaussian kernel (`sigma 1.5–3f` limbs, `3–6f` camera).
   - Never leave dead frames (`≥ 5 frames` completely frozen).
2. **Global Moving-Hold Layer (Every Visible Character, Full Shot):**
   - Body drift: `0.5–1.5%` height over `24–48f` using **sum of 2 incommensurate sines** (`periods 2.7s and 4.1s`, unique phase per character).
   - Breathing: `1–2%` volume scale over `2–4 s` (`sx = 1/sqrt(sy)`, **origin at feet** so characters never float!).
   - Blinks: `4–6f` (`2f` close, `0–1f` shut, `2–3f` open) randomized every **`2–5 s`**, never synced across characters.
   - Eye darts: `1–2f` shifts every `1–3 s`; head drift `1–3°` over `1–2 s`.
   - At least **1 secondary motion channel (`≤ 30%` of primary amplitude)** active at all times.
3. **Overlap, Anticipation, Arcs & Settle:**
   - **Anticipation:** `4–16f` (`10–30%` amplitude in opposite direction, held `2–4f`) before any major gesture/jump/take.
   - **Chain Overlap:** `body (0f) → head (+2f) → hat/ears (+4f) → tail/tassel (+6f)`, overshooting `5–15%` and settling over `6–12f`.
   - **Arcs:** Rotate around joint pivots (neck, shoulder, hip); head turns dip `3–8%` of head height at mid-turn; hand gestures curve `≥ 10%` chord sagitta.
   - **Squash & Stretch:** `10–25%` squash for `2–4f` on impact/take → `5%` stretch over `4–6f` (never `> 30%` except 1f gag).
4. **Comedy Acting & Gag Timing:**
   - **Pose-to-pose:** 1 key pose per VO idea landing **`2–4f` before the stressed word**, held as a moving hold **`≥ 12f` (`0.5s`)**, transitioning in `6–12f` (`≤ 3` pose changes/sec).
   - **Takes:** Basic (`4f` squash antic → `7f` huge-eyes stretch accent → `7f` settle); Punchy (`6f` antic → `1f` snap pop → `7f` settle). Hold the **reaction moving-hold for `18–36f` (`0.75–1.5s`)**.
   - **Gags:** Setup **`≥ 1.0–2.0 s`** → comedy stillness beat **`6–12f`** → fast payoff **`4–10f`** → reaction **`18–36f`**. *"Slow gags read, payoffs fast."*
5. **Speaking characters only.** For dialogue, animate on twos. Change mouth index every **`2 frames`** during speech (`≥ 4` mouth changes per `0.5s` voiced window; vowels `3–6f`, closed `M/B/P ≥ 2f`), and **always closed between lines** (never frozen open).
6. **Distance-Driven Walk Gait (Zero Ice-Skating):**
   - `gaitPhase = (distanceTraveled / strideLength) % 1.0` (never `frame / cycleLen` during easing!). Body bobs `2×` per stride cycle, head lags `+2f`, planted foot moves `< 1 cm` in world space.
7. **Diagrams & Pop-In Rules:**
   - Diagrams: `≤ 5` elements, built one at a time (`8–12f` each), labels `≥ 5%` of frame height, camera still for `1.0s + 0.3s * wordCount`.
   - **Zero Prop Pops (`0 → 1` visibility):** Props must exist from shot start, slide in from off-frame/behind cover, or scale `0 → 115%` in `4–6f` then settle `100%` over `4–6f` with squash.

---

### 6. Captions & Automated QA Gate

- **Captions:** `1–2` words (rarely 3), centered at **`(50%, 70–71%)`**, bold white sans-serif with thick black rounded outline (`~18%` of font size) + drop shadow, **hard swap on exact word onset** (or `≤ 60ms` pop).
- **Mandatory Pre-Publish QA Checks:**
  1. Run the Part III freeze check. Inspect intervals flagged at 0.2 s or longer and fix unintended freezes. Brief hitches and a static subject behind animated captions can escape this check.
  2. Review continuous shots for acceleration spikes, hard stops, reversals and dead holds. Inspect camera position, aim and velocity separately from image motion. Exclude deliberate cuts when checking camera continuity. The Part V tracker measures combined image movement and cannot certify acceleration or direction.
  3. Audio `ebur128` → `-15.0` to `-14.0 LUFS` integrated, `LRA ≤ 3 LU`, true peak `≤ -1.0 dBTP`.
  4. Color check → HSV brightness `130–170/255`, saturation `95–130/255`.
  5. 64px thumbnail silhouette test on Frame 0 and payoff frame.

---

## PART III — Copy-Pasteable 1:1 Master Prompt & Verified `three@0.186.0` Modules

### 1. Drop-In 1:1 Style Replication Prompt

```markdown
Build an original, deterministic 1080×1920 (9:16 vertical, 30 fps) procedural 3D Short in Three.js r186 using the visual and storytelling patterns of the supplied reference. Choose either the composer below or the depth-based lens pass in Part V. Record the checks actually run and any remaining differences.

### TOPIC / PREMISE GATE
[INSERT TRUE HISTORICAL/SCIENTIFIC/LEGAL EVENT — must pass: true_event=yes, physical act ≤20w, 1-sentence mechanism, single payoff_image, not already done by reference]
Title: 4–7 words, Title Case ("The [Object] That [Verb] [Thing]" or "Why [Group] [Verb] [Odd Object]"), no "?" or emoji.

### 1. VOICE-FIRST SCRIPT (55–66 s, 200–245 words at ~3.7 words/s)
- Use the channel duration above as a starting point. If the story or brief calls for another runtime, scale the beat sheet to the recorded narration. Preserve the hook, reveal and final reaction.
- Start speech immediately. Generate VO and word timestamps first. Apply the same trim offset to audio, captions, gestures and sound cues. Settle the camera 6–12 frames before a key word and land the pose 2–4 frames before it.
- **0–5% (Hook, ~12 words in first 3s):** Third-person past tense physical act + specific object. Frame 0 = character mid-act, key object large, threat readable, first caption word visible.
- **5–12% (Doubt/Mockery):** Bystanders laugh or doubt.
- **12–30% (Stakes):** Begin with `"You see,"` + rule + 1–5 concrete numbers.
- **30–60% (Escalation)** -> **60–70% (Turn)** -> **70–92% (Mechanism Reveal after `"You see,"` via 3D cutaway/exploded view/interior POV)** -> **92–99% (Payoff noun/verb last word + 0.64 s picture hold, no CTA)**.

### 2. VISUALS, CHARACTERS & LIGHTING (`three@0.186.0`)
- **Characters:** 2–5 named rigs, 25–50% frame height. Flat-lit off-white head (`#F4F1EA`, `roughness: 0.95`), thick `#101010` inverted-hull ink outline (`~3px` at 1080p), painted unique accessory/hat, asymmetric poses, dynamic 512×512 `CanvasTexture` expressions and dialogue on twos for speaking roles. Use intentional expressions during narration.
- **Animation Math (Zero Dead Frames):** Global moving-hold on every character (`2.7s` + `4.1s` incommensurate-sine drift, `2–4s` breathing with foot-pivot volume preservation `sx = 1/sqrt(sy)`, randomized `2–5s` blinks). `smootherstep` easing (`≥6f` limbs, `≥12f` camera), `4–16f` anticipation, `2–4f` chain overlap, distance-driven walk phase (`dist / stride`), no 1-frame prop pops (scale `0 → 1.15 → 1.0` over `≥8f`).
- **World & Light Arc:** 5–13 story-specific textured settings with painted/diegetic signage (no floating labels). `≥2–3` lighting states across acts (Day/Warm Interior → Sunset/Storm with violet shadows → Night Blue/Warm Lamp). Fog = horizon color, no pure black (`<5%` luma) outside ink lines.
- **Composer option.** `ACESFilmicToneMapping` (`1.05`), `PCFShadowMap` (`2048×2048`), `UnrealBloomPass` (`threshold: 1.15` so white faces stay crisp while emissive lights glow) → `SMAAPass` → `OutputPass`.

### 3. CAMERA, TRANSITIONS & AUDIO MASTER
- **Camera:** `C1/C2` continuous velocity (Catmull-Rom spline or Holden critically damped spring). Drifts `0.02–0.08 fw/s`, normal moves `≤0.30 fw/s`, fast swoops `≤0.60 fw/s`. Land `6–12f` before key word (`≥12f` ease-out); never move during gag payoff or readable diagram (`≤5` elements, `1s + 0.3s/word`).
- **Transitions:** ~24 framings/min (`1.5–3s` each, up to `6s` per framing, multiple framings may share a take). Use continuous sweeping splines (39%), `6–8f` cross-dissolves on place/time shifts (27%), clean action cuts (26%), `1–2f` texture doorways (4%), or foreground wipes (2%).
- **Captions & Audio:** 1–2 word white bold sans-serif captions with heavy black stroke at `(50%, 70%)`, hard-swapped per word. Master audio via FFmpeg `loudnorm=I=-14.1:TP=-2.0:LRA=2.3` (VO `-14 LUFS`, music `-31 LUFS`, word-locked SFX).

### 4. APPLY THE PRODUCTION FINDINGS BEFORE FULL RENDER
- For each beat, specify the stressed word and time, visible cause and effect, gaze, contact point, camera start and destination, lighting cue and reaction hold. Connect related beats in the same space with a continuous move. Count changes of framing separately from cuts.
- Give the hero prop material-specific detail at close range. Build foreground, middle distance and horizon for parallax. Keep faces and mechanisms readable in the darkest lighting state. Draw captions after lens effects.
- Animate gaze, anticipation, contact, follow-through and settling. Attach the hand to the moving grip until release. Stagger witnesses’ reactions. Lip-sync only characters actually speaking.
- Preview at phone size with captions. Inspect frame zero, fastest travel, contact, cutaway and payoff in motion. Compare the final encode with the reference using the same measurements. Keep previous versions for synchronized review.
```

---

### 2. Verified `three@0.186.0` Core Math & Pipeline Helpers

These battle-tested helpers encode every rule above without common Three.js pitfalls:

```javascript
import * as THREE from "three";
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";
import { SMAAPass } from "three/addons/postprocessing/SMAAPass.js";
import { OutputPass } from "three/addons/postprocessing/OutputPass.js";

// 1. Smootherstep easing (zero velocity AND zero acceleration at endpoints)
export function smootherstep(t) {
  const x = Math.min(Math.max(t, 0), 1);
  return x * x * x * (x * (6 * x - 15) + 10);
}

// 2. Holden's Critically Damped Spring (C1/C2 camera tracking & smooth drifts)
// halflife: 0.25-0.5s for follow cams, 0.6-1.0s for slow drifts
export function dampSpring(x, v, goal, halflife, dt = 1 / 30) {
  const y = (2 * Math.LN2) / Math.max(halflife, 1e-5);
  const j0 = x - goal;
  const j1 = v + j0 * y;
  const e = Math.exp(-y * dt);
  return [e * (j0 + j1 * dt) + goal, e * (v - j1 * y * dt)];
}

// 3. Moving-Hold Idle Layer (never frozen; volume-preserving foot-pivot squash)
export function applyMovingHold(root, t, phaseOffset = 0) {
  const drift =
    0.008 * Math.sin((2 * Math.PI * t) / 2.7 + phaseOffset) +
    0.005 * Math.sin((2 * Math.PI * t) / 4.1 + phaseOffset * 1.7);
  const breathY = 1.0 + 0.015 * Math.sin((2 * Math.PI * t) / 3.0 + phaseOffset);
  const breathXZ = 1.0 / Math.sqrt(breathY); // volume preservation
  root.scale.set(breathXZ, breathY, breathXZ);
  root.rotation.z = drift * 1.5;
}

// 4. Distance-Driven Walk Gait (zero foot slip during ease-in/out)
export function gaitPhase(distanceTraveled, strideLength = 0.9) {
  return (distanceTraveled / strideLength) % 1.0;
}

// 5. Inverted-Hull Black Ink Outline (3px-equivalent crisp contour)
export function addInkOutline(mesh, thickness = 0.075, color = 0x101010) {
  const outline = new THREE.Mesh(
    mesh.geometry,
    new THREE.MeshBasicMaterial({ color, side: THREE.BackSide })
  );
  outline.scale.setScalar(1 + thickness);
  outline.castShadow = false;
  outline.receiveShadow = false;
  mesh.add(outline);
  return outline;
}

// 6. Two-Scene Linear Cross-Dissolve Composer
// IMPORTANT: Assign rtA.texture / rtB.texture AFTER constructing ShaderPass,
// because UniformsUtils.clone() cannot clone WebGLRenderTarget textures!
export const CrossDissolveMixShader = {
  uniforms: {
    tDiffuse: { value: null },
    tSceneA: { value: null },
    tSceneB: { value: null },
    mixRatio: { value: 0.0 },
  },
  vertexShader: /* glsl */ `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: /* glsl */ `
    uniform sampler2D tSceneA;
    uniform sampler2D tSceneB;
    uniform float mixRatio;
    varying vec2 vUv;
    void main() {
      vec4 a = texture2D(tSceneA, vUv);
      vec4 b = texture2D(tSceneB, vUv);
      gl_FragColor = mix(a, b, smoothstep(0.0, 1.0, mixRatio));
    }
  `,
};

export function createPipeline(renderer, width = 1080, height = 1920) {
  const rtA = new THREE.WebGLRenderTarget(width, height, { type: THREE.HalfFloatType });
  const rtB = new THREE.WebGLRenderTarget(width, height, { type: THREE.HalfFloatType });

  const composer = new EffectComposer(
    renderer,
    new THREE.WebGLRenderTarget(width, height, { type: THREE.HalfFloatType })
  );
  composer.setSize(width, height);

  const mixPass = new ShaderPass(CrossDissolveMixShader);
  mixPass.uniforms.tSceneA.value = rtA.texture; // assign post-clone!
  mixPass.uniforms.tSceneB.value = rtB.texture;

  // Threshold 1.15 ensures white cartoon faces never bloom while emissive lamps/stars glow
  const bloomPass = new UnrealBloomPass(new THREE.Vector2(width, height), 0.28, 0.4, 1.15);
  const smaaPass = new SMAAPass();
  const outputPass = new OutputPass();

  composer.addPass(mixPass);
  composer.addPass(bloomPass);
  composer.addPass(smaaPass);
  composer.addPass(outputPass);
  return { composer, mixPass, bloomPass, rtA, rtB };
}
```

### 3. Production & QA Commands

```bash
# 1. Encode a 30 fps 1080x1920 MP4 targeting -14.1 LUFS
ffmpeg -framerate 30 -i frames/frame_%05d.png -i audio/master_mix.wav \
  -c:v libx264 -pix_fmt yuv420p -crf 18 -preset slow \
  -af "loudnorm=I=-14.1:TP=-2.0:LRA=2.3" -c:a aac -b:a 192k \
  output_1080x1920_30fps.mp4

# 2. Inspect near-still intervals, then measure the exported streams and audio
ffmpeg -i output_1080x1920_30fps.mp4 -vf "freezedetect=n=0.001:d=0.2" -f null -
ffprobe -v error -show_entries stream=codec_name,width,height,avg_frame_rate,duration,nb_frames -of compact output_1080x1920_30fps.mp4
ffmpeg -hide_banner -i output_1080x1920_30fps.mp4 -vn -af "ebur128=peak=true" -f null -
```

---

## PART IV — Eight-Step Production Pipeline (Check-Gated)

1. **Story (Premise Gate):** Pick an original true event passing all 5 checks in Part II.1 and the title formula.
2. **Voice and beat sheet.** Lock the narration, trim offset and word timestamps. Use the Part V planning row for each beat. Allow 6–12 frames of lead for camera landings and 2–4 for poses.
3. **Sets (`5–13` lit locations):** Build textured 3D sets (Poly Haven / painted `CanvasTexture`), one key sun/moon casting hard shadows + softer hemisphere fill, fog = horizon color, violet/blue shadows.
4. **Cast and contact.** Give each character a distinct silhouette, gaze target and reaction. Test the hardest prop interaction and foot placement in a moving clip. Animate speech on twos only for speaking roles.
5. **Low-Res Animatic & Motion QA:** Render fast low-res preview and check `freezedetect` + camera `fw/s` smoothness before full render.
6. **Review passes.** Compare the same moments across versions with audio and timing locked. Fix staging and contact before surface detail, then tune lighting and camera rhythm. Repeat the checks after grading.
7. **Sound Master:** Voice at `-14 LUFS`, music bed around `-31 LUFS` swelling on reveals, exact-word foley SFX; master to `-14.1 LUFS` (`LRA ≤ 3`).
8. **Full `1080×1920` Export & Final QA:** Render deterministic 30 fps frames, encode, run `freezedetect` and 64px silhouette checks.

---

## Part V. Lessons from three production passes

### 1. Plan the first animatic

Use the best V3 techniques from the start. Spend the first preview on the hardest action, the widest camera move and the final reaction. If the story is unclear with the sound muted, fix staging before adding texture or effects.

Copy one row per beat. A continuous shot may span several rows.

| VO time and stressed word | What the viewer must see | Gaze, pose and contact | Camera path and landing | Light and focus | Caption and sound | Hold or exit |
| --- | --- | --- | --- | --- | --- | --- |
| 22.8 s, “ground” in the beaver film | Touchdown removes tension | Box settles, lines sag, lid stays closed until release | Follow descent into a low view of the base | Keep the contact shadow and cords visible against grass | “the ground”, short wood impact | Let slack register before the lid opens |
| Next beat | | | | | | |

**Timing.** Convert seconds to frames using the delivery frame rate. At 30 fps, 12 frames take 0.4 s. Apply the voice trim before placing any cues. Keep word timestamps for caption changes, even when grouping words. Group dates and short phrases so a year like “1948” appears as one unit. Check that the caption band clears eyes, hands and the reveal throughout the move.

**Runtime.** The beaver story used 121 timed words over 33.5 s, about 3.61 words/s, with roughly two-thirds of a second after the last word. The channel medians in Part II remain the starting point for a longer story. This experiment measured production quality only. It provides no evidence about retention, views or ideal runtime.

### 2. What changed across the cuts

| First visible problem | Change that helped | Test on the next film |
| --- | --- | --- |
| V1 scenery looked flat and repeated | V2 added irregular mountain layers, branching pines, near grass, water ripples, cabin trim and workshop props | Track sideways. Near objects should move farther across the frame than distant landmarks. Keep the actor’s silhouette clear. |
| V1 gestures repeated or crossed faces | V2 added separate joint pivots, expressions, staggered reactions and a turn toward the crew | Follow the pointing hand through the whole arc. Check both actors’ eyes, hats and screen direction. |
| V2 close-ups exposed generic surfaces | V3 aligned grain with boards, curved it around knots, added relief, fabric weave, fur strokes, panel seams and fasteners | Review the closest shot at export size and the widest shot at phone size. Reduce detail that shimmers or competes with faces. |
| V2 had movement without convincing contact | V3 targeted the moving lid grip, added a brace inside the crate, then a glance, crouch, turn, leap and settle | Step through approach, grip, release, impact and recovery. Inspect the frame before and after each contact. |
| V2 relied on distinct views for related beats | V3 followed one moving subject across changes of scale, with quicker travel between quieter holds | Check the same landmark before and after each framing change. Inspect position, aim, field of view, focus and lighting at joins. |
| The first V3 grade lifted shadows and the camera drifted through quiet beats | Concentrating travel in the middle of moves and using a curved luminance adjustment improved contrast and quiet holds | Compare the encoded versions on identical frames. Protect white faces and sky detail while keeping the subject visible in shadow. |

### 3. Reusable production techniques

**Textures and depth.** Put the most detail where the lens gets closest. Give wood a direction, variation between boards, worn edges and a subtle bump map. Let fabric follow the folds and place metal highlights on joints and hardware. Seed procedural variation once for stable playback. Use sRGB for painted color and linear data for bump, roughness and depth. Check mipmaps and oblique filtering on the actual moving shot. See materials.js (`beavers_v3/materials.js`) and landscape.js (`beavers_v3/landscape.js`).

**Acting and contact.** Block the character’s intention before adding idle motion. Let the eyes find the target, follow with the head and shoulders, then commit the body. Give the other character time to notice. Drive a hand from the prop’s grip transformed into shoulder-local coordinates, check reach and elbow bend, then release into a relaxed pose. Keep feet planted during weight transfer. Show weight with compression, delayed ears or tail, and a visible settle. Reserve mouth changes for dialogue or deliberate expressions. Avoid a blink on frame zero. See acting.js (`beavers_v3/acting.js`) and performance.js (`beavers_v3/performance.js`).

**Lighting and focus.** Set light direction and fill before grading. The V3 sequence moved from daylight to cool dusk, a warm work lamp and a backlit landing. Choose a sequence motivated by the new story. Match fog to the horizon and animate lighting smoothly within a take. Use contact shadows to show weight and water rings to show immersion. Add a local fill during an interior reveal if the subject disappears. Keep the focus distance tied to the subject, reduce blur on wides and draw captions last. Check glow around white faces, thin ropes and outlines. See lens.js (`beavers_v3/lens.js`) and finish.ps1 (`beavers_v3/finish.ps1`). V3 used a depth texture, two-sample render target, restrained highlight glow and an FFmpeg luminance curve. Recalibrate for new material before reusing its settings.

**Camera rhythm.** Keep a stable point of interest through a change of scale. A continuous take may exceed six seconds if it establishes several distinct framings. Use a cut for a change of place, time or narrative purpose. The V3 camera timeline (`beavers_v3/main.js`) combined a broad smootherstep with a faster central movement. For normalized time `u = (t - start) / (end - start)`, its blend was `0.17 × smootherstep((u + 0.09) / 1.18) + 0.83 × smootherstep((u - 0.19) / 0.62)`, using the clamped Part III helper. It starts 9% early and finishes 9% late. Budget the overlap, shorten it near a reaction hold, and inspect speed at the joins. This is one tested option.

| V3 time | Example to study | Transferable move |
| --- | --- | --- |
| 0.00–4.58 s | Plane door to open parachute | Follow the released object while its surroundings recede. |
| 4.58–9.17 s | Flooded yard | Descend from the cause to a water-level reaction. |
| 9.17–13.41 s | Officers, valley and barrier | Pull up for scale, then travel to the obstacle. Clear the lens path before passing the cast. |
| 13.41–18.94 s | Mule trail, then workshop | Track the gait, cut on the change of place, and move toward the hand and hinge. |
| 18.94–27.14 s | Canopy, cutaway, landing and exit | Follow one object for 8.20 s. Separate panels to explain the interior, restore them, then show the real release. Keep explanatory motion distinguishable from physical operation. |
| 27.14–33.50 s | Trial drop, then Geronimo’s return | Reestablish scale, cut to the glance, widen for the approaching crew and settle on the decision. |

### 4. Measured comparison and remaining gaps

Reference film [The Strangest Tree of World War I](https://youtube.com/shorts/uvpU0esVoKc) and original film The Beaver Who Went Back (`beavers_v3/The Beaver Who Went Back V3.mp4`). All four logs use 30 fps. The reference sample was 360×640. The three exports were 1080×1920 with the same narration and timing.

| Metric | Reference | V1 | V2 | V3 |
| --- | ---: | ---: | ---: | ---: |
| Frames | 2000 | 1005 | 1005 | 1005 |
| Mean grayscale brightness | 123.837 | 146.381 | 123.375 | 126.019 |
| Mean within-frame contrast | 63.434 | 43.503 | 51.566 | 56.143 |
| Mean HSV saturation | 96.680 | 100.890 | 108.094 | 100.122 |
| Edge coverage (%) | 12.917 | 9.174 | 16.327 | 15.604 |
| Motion P25 (fw/s) | 0.055 | 0.056 | 0.107 | 0.072 |
| Motion P50 (fw/s) | 0.182 | 0.076 | 0.199 | 0.189 |
| Motion P75 (fw/s) | 0.690 | 0.123 | 0.391 | 0.459 |
| Motion P90 (fw/s) | 1.204 | 0.183 | 0.683 | 0.680 |

**How to interpret the numbers.** V3 brought median motion and saturation close to this reference. V2 was closer in mean brightness. V3 retained more edges, less tonal separation and a narrower range of motion. Its P90 stayed almost unchanged from V2. On the next animatic, try a more decisive scale change where the story calls for one, simplify busy backgrounds, and test a stronger key against cooler fill. Preserve quiet reactions. Avoid speeding up the whole edit to chase one percentile.

**Measurement method.** The OpenCV analyzer (`beavers_v3/compare.py`) reduces every frame to 144×256. Brightness is 8-bit grayscale mean, distinct from HSV V in Part II. Contrast is the average of each frame’s grayscale standard deviation. Saturation is the mean 8-bit HSV S channel. Canny edges use thresholds 60 and 130. Edge and motion measurements exclude rows 168–196 inclusive to suppress captions.

Motion is the median displacement of valid Lucas–Kanade feature tracks for each frame pair, multiplied by 30 and divided by 144. P25, P50, P75 and P90 summarize those per-frame values. The first frame and pairs with fewer than five usable tracks contribute zero. Subject movement, parallax, cuts and tracking failures all affect the results. **These are image statistics. Use Part II’s camera limits on the camera trajectory.** A high frame difference alone does not prove a cut. The reference and original differ in length and subject, so compare broad rhythms by relative runtime and inspect equivalent story beats manually.

### 5. Review and handoff

1. **Preview.** Review the whole animatic at normal speed, then mute it. Check the opening and payoff at 64 px wide. Scrub complex moves every five frames, then step frame by frame around contact, fast travel, occlusions, caption changes and suspected pops.
2. **Compare.** Save each revision separately. Keep audio and duration fixed for visual tests. Use the V1/V2 review (`beavers_v2/Review.html`) and V2/V3 player (`beavers_v3/Review.html`) as examples. Reviewers can compare the same timestamp across versions. The reference appears as measurements in the chart.
3. **Measure.** Use the Part III commands on the final MP4. Check duration, dimensions, frame count, audio, near-still intervals and caption sync. If only visuals changed, compare audio stream hashes. The beaver exports ran 33.5 s at 30 fps. V3 passed the 0.2 s freeze check and retained V2’s audio stream. The original mix measured −14.2 LUFS integrated and 1.8 LU loudness range.
4. **Preserve evidence.** Save the reference URL, source resolution, beat sheet, render settings, review frames and CSVs. The existing analyzer assumes 30 fps and chooses output names from file paths. For a new project, use a fresh output directory and distinct log names per input to avoid overwriting comparisons. Adapt the timing and caption mask if the format changes.

Frame logs — Reference (`beavers_v2/ref.csv`) · V1 (`beavers_v2/v1.csv`) · V2 (`beavers_v2/v2.csv`) · V3 (`beavers_v3/v3.csv`). See the V3 build notes (`beavers_v3/README.md`) for local dependencies and rebuild commands.
