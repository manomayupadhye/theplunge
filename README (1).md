# Skyway 2049 — The Plunge

**A speculative-design VR simulation of an insured, double-sided highway, where cars drive upside-down under the deck and the fine print decides who falls.**

Skyway 2049 is a single-file WebXR experience (three.js) built for Meta Quest and desktop browsers. It imagines a coastal megacity where a viaduct carries traffic on **both** faces: upright on top and inverted underneath, held to the concrete by adhesion tyres and downforce fans. Private insurers built the road, price every metre of it and write the rules for what happens when grip fails.

It is a design-fiction piece rather than a driving game. The question it asks is what happens to responsibility when infrastructure, insurance and legal defence are owned by the same interests.

---

## The scenario

- **The double-sided highway:** a rain-slicked viaduct hangs 50 m above crowded streets, a waterfront promenade and the sea. It has eight lanes on top and eight lanes underneath.
- **No safety nets:** the deck edges are rounded *bullnoses*. Steer across the amber TRANSFER shoulder and your car rolls 180° over the lip onto the underside lane.
- **Corporate presence:**
  - **Highway Insurance Corporation** has its banners stamped on every pillar (*COVERAGE ABOVE. PROTECTION BELOW.*). Faded stencils from **HICON**, its construction arm, mark the crumbling seams it certified as compliant.
  - **Spectra Insurance** runs retro-neon billboards on lattice towers standing in the sea (*EVERY ANGLE INSURED. ZERO GRAVITY EXCUSES.*).
  - **Erkeviling Partners** has an Art Deco monolith beside the highway (*WHEN GRAVITY FAILS, LIABILITY REMAINS.*) and a ticker running on your dashboard.
  - Digital billboards on the top-deck median and hanging under the deck rotate all three campaigns.

## The vehicle: AV-7 adhesion pod

- **Glass bubble:** a frameless glass canopy and a **panoramic glass floor**.
- **Gimbal cabin:** when the car inverts, the cabin counter-rotates so you stay upright. On the underside the concrete is above your head and the city hangs beneath your feet.
- **Interior:** a floating dash blade, a drive-by-wire yoke, shell seats, a lounge bench, camera mirrors and cyan ambient light.
- **Adhesion gauge:** a live readout on the dash showing adhesion %, tyre grip, downforce against weight, fan temperature, orientation and your policy status.

### The adhesion model
Under the deck, the only thing holding you up is net normal force:

```
N = fan suction + aero downforce (∝ speed²) − vehicle weight
ADHESION = contact(N) × tyre grip − impact penalties
```

**What drains it:**
- crawling (the fans boost and then overheat)
- hard braking or sharp steering
- impacts
- wet expansion seams

Below about **42%** for more than a second, the car detaches. The top deck is wet, while the underside is sheltered and dry.

### One policy, never two
At the start you choose **either** Highway Insurance Corp. **or** Spectra Insurance:

| | Highway Insurance Corp. | Spectra Insurance |
|---|---|---|
| Pricing | Flat rate per deck | Priced by roll angle and live risk |
| Below the deck | *Protection Below* is suspended under 60% adhesion | *Risk repricing* as adhesion drops |
| When you fall | Claim denied: "not in contact with the road surface" | Claim denied: "free fall is not an angle" |

Erkeviling Partners always acts **on behalf of** whichever insurer you chose.

---

## The Plunge: a scripted 3-minute sequence

| Time | Beat |
|---|---|
| **0:00–0:45** | **Entering the underside.** The car leaves the top deck and rolls over the lip onto the inverted lane. Through the glass floor, people with umbrellas walk the waterfront and waves break against the sea walls 50 m below. |
| **0:45–1:45** | **Cracks in the concrete.** You pass faded HICON stencils, patched and crumbling seams, seep water pooling on the ceiling and dripping past your canopy. The steady tyre hum stutters and squeals on a slick patch. |
| **1:45–2:30** | **Adhesion failure and the fall.** The car three lengths ahead hits a wet seam: GRIP LOST flashes, it peels off the ceiling and falls past you. Your own grip drops to **61%** and the cabin shudders. |
| **2:30–3:00** | **The legal erasure.** Alarms cut out and every screen in the car is overridden: *"INCIDENT LOGGED. STRUCTURAL ROADWAY CERTIFIED COMPLIANT. ADHESION LOSS ATTRIBUTED TO OPERATOR TIRE NEGLECT. CLAIM VOIDED. HAVE A SAFE JOURNEY."* |

The sequence runs on autopilot, so you're free to look around. Afterwards, control returns to you on the underside.

---

## Running it

The whole experience is **one HTML file**. three.js loads from the jsDelivr CDN, so you need an internet connection on first load.

**Desktop**
1. Serve the folder locally (WebXR and some browsers need `http://`, not `file://`):
   ```bash
   npx serve .        # or: python3 -m http.server 8000
   ```
2. Open the page, choose your policy, then **▶ THE PLUNGE** or **Free drive**.

**Meta Quest**
1. Host the file on HTTPS (GitHub Pages works) or serve it over your LAN.
2. Open it in the Quest Browser and press **ENTER VR**.
3. On the car's touchscreen, tap **Policy** to choose your insurer (while parked) and **PLUNGE** to start the sequence.

## Controls

| Action | Desktop | VR (Quest) |
|---|---|---|
| Drive / steer | W/S, A/D (or arrows) | Left stick |
| Look | Mouse (click to lock, or drag) | Head |
| Turn view | — | Right stick (30° snap) |
| Press a dash control | Click with the crosshair (right-click = decrease) | Point + trigger (right grip = decrease) |
| Select gear | Click P R N D on the console | Point + trigger on P R N D |
| Start The Plunge | **P** | Touchscreen → **PLUNGE** |
| Switch insurer (parked, top deck) | Touchscreen → Policy | Touchscreen → Policy |
| Change seat | 1–5 | Stick-click |
| Get in / out (top deck only) | E | B / Y |
| Third person | F | — |
| Horn · Map · Menu · Sound | H · V · M · N | Yoke hub · NAV pad · Left grip · A / X |

**To flip:** steer across the amber TRANSFER shoulder at either deck edge at **20 km/h or more**.

---

## How it's built

- **Engine:** three.js r160 with WebXR (`local-floor`), no build step and no other dependencies.
- **Road space:** the AI, map and physics all work in road coordinates (distance along, distance across). A `layer` flag (+1 top, −1 underside, 0 on the bullnose) decides where each car is drawn and which cars it can collide with.
- **Physics:** cars are oriented boxes resolved with SAT plus impulses. Steering uses a bicycle model with grip-limited lock.
- **Inversion:** the car rolls about the road axis around the bullnose, while a pivot counter-rotates the cabin so the occupant stays upright, which is easier on comfort in VR.
- **City:** about 1,500 buildings drawn in one instanced call. Windows are generated in a shader from world position, so they never stretch. The street grid, promenade, sea foam and wall spray are also shader-painted. Street traffic and pedestrians are instanced.
- **Weather and audio:** rain that the deck shelters, lightning with delayed thunder, and Web Audio for tyre hum, squeal, wind, surf, alarms and a generated synth track.
- **Corporate assets:** the three campaign images are embedded as base64 JPEGs.
- **Performance:** most static geometry is merged per material, the deck jumps forward in 360 m steps, and the city streams in as you move. Only one camera-mirror feed renders per frame.

## Project structure

```
Skyway-2049-The-Plunge-VR.html   # everything: markup, styles, scene, audio, embedded media
README.md
```

## Credits and notes

- Speculative-design scenario, art direction and billboard designs: **Arnav Jain**.
- Simulation code adapted from an earlier highway VR driving simulator about distracted driving.
- **Music:** the Media app includes embedded commercial tracks from the original project, for **personal and academic demonstration only**. Before any public exhibition or distribution, remove them or replace them with licensed audio. The built-in synth track (*Outrun*) is generated live and free to use.
- Highway Insurance Corporation, Spectra Insurance, Erkeviling Partners and HICON are **fictional** organisations created for this scenario.
