# Art Bible: NOVA SQUAD

*Created: 2026-04-20*
*Status: In Progress*
*AD-ART-BIBLE Sign-Off: Pending (Lean mode — gate skipped)*

---

## Section 1: Visual Identity Statement

### One-Line Visual Rule

> **When two designs are equally good, choose the one that makes the next enemy move readable in under half a second.**

### Supporting Visual Principles

#### 1. Pixel Blood, Painted World
Every gameplay element — mecas, projectiles, hitboxes, status indicators — lives in crisp, high-contrast pixel art. Every environmental and atmospheric element — biome backdrops, boss arenas, UI frames — lives in loose, warm hand-painted brushwork. The seam between the two layers is a deliberate aesthetic contract, not a production shortcut.

*Design Test*: If the player must react to it, render it in pixel art with a hard silhouette edge. If it exists to make the world breathe, paint it.

*Pillar served*: Mundo que Respira

#### 2. Silhouette Tells the Role
Each of the three mecas (Attack / Defense / Support) must be instantly identifiable by outline alone at 48×48 px. Aggressive forward mass for Attack, wide lateral spread for Defense, trailing support geometry for Support. A mid-combat swap registers as a tactical statement before the animation completes.

*Design Test*: Place at 48×48 on a mid-gray background. Can you name the role from silhouette alone in under one second? If not, redesign before shipping.

*Pillar served*: Lectura antes de Reacción

#### 3. Enemy Tells Before It Kills
Every enemy attack sequence must telegraph its next action through a visible, color-coded wind-up state in the pixel-art layer. Enough frame time that a player who reads it correctly can execute a parry or swap before damage resolves. Drama is earned, not delivered by surprise.

*Design Test*: Can a first-time player watching the attack for the second time identify the correct counter-action (parry, swap, dodge) from the wind-up animation alone? If not, the wind-up is not finished yet.

*Pillar served*: Muerte con Dignidad

---

## Section 2: Mood & Atmosphere

### COMBAT STATES

#### COMBAT — DESIERTO

**Primary Emotion**: Relentless endurance. The player feels the weight of surviving something that wants to cook them alive — grinding, sweating resolve. Reference: a soldier on hour three of a desert march, still moving.

**Lighting Character**
- Color temperature: 4200K — harsh late-afternoon sun bleeding into amber
- Contrast: HIGH. Deep cast shadows with hard edges; ground reads as a second light source bouncing warm orange upward, creating a subtle rim on the underside of mecas
- Time-of-day: Sun at 15–20° above horizon, slightly behind camera — everything the player faces is partially backlit, silhouettes stay crisp

**Atmospheric Descriptors**: Parched / Suffocating / Relentless / Baked / Dust-choked

**Energy Level**: Medium-high. Sustained aggression, not frantic panic.

**Unique Visual Signature**: The only biome where the background actively competes in warmth — enemies use cool accent colors (electric blue charge lines, pale violet shields) to remain readable against ochre field. Subtle pixel-offset heat shimmer along horizon layer only. Sand particles drift laterally at constant speed, as if the world is being slowly erased.

---

#### COMBAT — HIELO

**Primary Emotion**: Precise dread. Every step feels considered and potentially final. Reference: walking across ice of unknown thickness — threat invisible until fatal, which makes the player hyper-attentive.

**Lighting Character**
- Color temperature: 8500K — overcast arctic white with deep cerulean shadows
- Contrast: LOW-TO-MEDIUM. Diffuse overcast light; depth communicated through atmospheric haze (farther elements desaturate to pale blue-white). Absence of shadow is itself the threat cue — nothing hides here
- Time-of-day: Flat zenith, near-zero shadow. The sky is the light source

**Atmospheric Descriptors**: Crystalline / Hushed / Brittle / Exposed / Sterile

**Energy Level**: Low-medium. Quietest combat biome. Enemy telegraphs register louder against this baseline.

**Unique Visual Signature**: Built on negative space as a threat cue. Large near-white expanses are undecorated by design — emptiness signals danger. Ice crystal formations are hand-painted with visible individual brushstrokes (Moebius linework quality) in monochrome. Player meca emits a faint breath-condensation pulse every 4–5 seconds: white mist cloud dissipating upward — the only warmth in the frame.

---

#### COMBAT — VOLCÁNICO

**Primary Emotion**: Controlled panic. One wrong move from being overwhelmed. Reference: defusing something while the room fills with smoke. Urgency is structural, not cosmetic.

**Lighting Character**
- Color temperature: Dual-source conflict — 2000K magma pools lighting from below, 3200K ember scatter from all directions. No dominant source. Everything lit from below or sides simultaneously
- Contrast: EXTREME. Most surfaces are near-black or near-overexposed orange. Mid-tone range almost absent — visually destabilizing by design
- Time-of-day: No sky. Ceiling of volcanic rock — the only biome with no sky layer. Vertical space closes down

**Atmospheric Descriptors**: Suffocating / Volatile / Violent / Molten / Claustrophobic

**Energy Level**: HIGH. Fastest combat biome. Enemy wind-up telegraphs use ICE BLUE specifically here to cut through red-orange noise.

**Unique Visual Signature**: Lava floor tiles pulse between safe (dark rock) and lethal (orange-white glow) on a readable timer — the environment kills independently of enemies. Black silhouette smoke columns rise from mid-ground to foreground, occasionally obscuring the play field for 1–2 seconds. The only biome where the environment is an active participant.

---

#### COMBAT — ESPACIO

**Primary Emotion**: Sublime isolation. Genuinely small but not helpless — aware of scale in a way that elevates every decision. Reference: astronaut outside the airlock, tethered, methodical, acutely alive.

**Lighting Character**
- Color temperature: Near-black void base with highly localized point lights: deep violet nebula glow (11000K), star field blue-white specular, warm 3500K engine glow from player meca — the only "human" warmth in frame
- Contrast: MAXIMUM. Deepest blacks in the game. Star field is the only mid-tone. Everything else is absolute dark or a light source
- Time-of-day: No sun, no horizon. Omnidirectional cosmic radiation — every surface has subtle specular, no consistent shadow direction. Mecas carry their own light

**Atmospheric Descriptors**: Vast / Reverent / Weightless / Ancient / Crystalline-silent

**Energy Level**: Variable — low in standard rooms, cosmically hostile in elite encounters. Silence amplifies both registers.

**Unique Visual Signature**: The only biome where the background is painted at higher apparent quality than gameplay layer — nebula clouds at twice resolution then downscaled, creating a deliberate quality tension between "painted universe" and "pixel characters." 5 parallax layers (vs. 2 in other biomes). Enemy ships look like creatures the universe grew, not machines humans built.

---

### BOSS ENCOUNTER

**Primary Emotion**: Earned confrontation. This moment was promised from the first room and has now arrived. Reference: a trial where you already know the verdict will be difficult but fair.

**Lighting**: Inherits biome temperature, then shifts 15–20% toward opposite to signal transition. Background simplifies — detail removed so 100% visual attention goes to boss silhouette and telegraphs.

**Atmospheric Descriptors**: Monumental / Inevitable / Focused / Charged / Still-before-impact

**Energy Level**: Starts LOW (2-second world freeze on entry — all ambient animation stops) → escalates in discrete phase jumps → MAXIMUM at final phase. Phase shifts signaled by 3-frame palette inversion flash.

**Unique Visual Signature**: The world freezes for 2 seconds during boss entry. In a game where the background always breathes, stillness is the most alarming signal possible. Boss health bar uses hand-painted brushstroke style — a different visual register confirming this is a different type of encounter.

---

### VICTORY / RUN COMPLETE

**Primary Emotion**: Exhaled triumph. Not euphoria — relief with weight behind it. Reference: sitting down after completing something you weren't certain you could.

**Lighting**: 5800K golden-hour warmth regardless of ending biome — first time lighting normalizes to something human and familiar. Golden warmth bleeds in from the right as if the ship has turned toward a sun.

**Atmospheric Descriptors**: Golden / Exhaled / Still / Luminous / Earned

**Energy Level**: LOW, falling. Particle FX shift from combat (sharp, angular, fast) to ambient (slow, rounded, drifting). Engine glow transitions from combat white-blue to warm amber idle.

**Unique Visual Signature**: Only screen where hand-painted brushwork bleeds INTO the pixel layer — background soft edges slightly overlap meca sprites. Stars/dust/snow drift in foreground, passing in front of mecas. Score UI fades in at 40% opacity without animation — present but not demanding. The player chooses when to engage.

---

### DEATH / RUN FAILED

**Primary Emotion**: Dignified failure. Zero humiliation. Reference: a mentor shaking your hand after a loss and telling you exactly what happened and why. The player is already formulating their next run.

**Lighting**: Desaturation to near-monochrome — biome colors drain to 6500K cool grey-white. Single warm point light (3200K) remains at position of fallen meca — the only warmth left is where the player was.

**Atmospheric Descriptors**: Still / Clear / Honest / Weighted / Unashamed

**Energy Level**: ZERO. No ambient animation. The world stops completely.

**Unique Visual Signature**: The meca does NOT explode — it pixelates outward in slow dissolution, individual pixels drifting radially from the core over 2 seconds. What killed the player remains fully visible on screen for the entire death sequence — the game requires you to look at it. Run stats appear in handwritten-style pixel font: someone recorded this. The run mattered enough to be written down.

---

### MAIN MENU / SHIP SELECTION

**Primary Emotion**: Strategic desire. Deliberate, slightly ritualistic, pleasurably purposeful. Reference: laying out equipment before a mission. Each ship prompts a tactical thought, not just aesthetic reaction.

**Lighting**: 4800K neutral studio warmth. Three-point lighting per meca: key from upper-left, fill from lower-right, rim from directly behind. Each meca looks considered, presented, worthy of examination.

**Atmospheric Descriptors**: Deliberate / Warm-functional / Anticipated / Assembled / Alive-with-potential

**Energy Level**: LOW-MEDIUM. Meca idle animations are slow and weight-bearing — they shift stance, check a weapon, look in a direction. Waiting, not dormant.

**Unique Visual Signature**: Hand-painted background takes compositional priority — hangar/viewport environment at full painted quality, pixel mecas lit to integrate into it. New gacha acquisitions appear via a hand-painted brushstroke reveal animation. Locked mecas shown as silhouettes filled with animated biome texture (sand drift, ice crystal, lava flow, star field) — tactical role readable from silhouette before the unit is earned.

---

### BETWEEN-ROOM TRANSITION

**Primary Emotion**: Tactical breath. Structured decompression that simultaneously advances thinking. Reference: fighter between rounds — rest that is also preparation.

**Lighting**: Fluidly blends from completed room's biome temperature toward next room's temperature during the 3-second transit. Brief motion-blur directionality toward direction of travel, then snaps to focus.

**Atmospheric Descriptors**: Transitional / Suspended / Focused-calm / Forward-leaning / Momentary

**Energy Level**: Shallow V curve — releases previous room tension, bottoms out at 1.5s, ramps up before new room loads.

**Unique Visual Signature**: The only moment UI completely disappears. Player meca shown in unique transition idle: forward lean, engines burning, holding own velocity. Biome map node advances with a hand-drawn brushstroke connecting completed room to next — literally drawing the path forward.

---

### CROSS-STATE COHERENCE

**Telegraph Color Reserved Palette (inviolable across all states):**

| Signal | Color | Hex | Rule |
|---|---|---|---|
| Attack incoming | Saturated red-orange | `#FF4D1A` | Visible against every biome |
| Shield / Block | Electric cyan | `#00FFDD` | Reserved exclusively for defensive tells |
| Charge / Super | Deep violet pulse | `#9B30FF` | Boss phase shifts and ultimate abilities only |
| Safe zone | Desaturated green | `#7ABF72` | Environmental safe tiles in Volcánico only |

**Energy Level Scale:**

| Level | Definition |
|---|---|
| ZERO | No ambient animation, frozen world |
| LOW | Slow drift, idle breath, 0.5× particle rate |
| LOW-MEDIUM | Ambient active, no urgency |
| MEDIUM | Standard biome motion, full particle rate |
| MEDIUM-HIGH | Accelerated ambient, combat-ready tension |
| HIGH | All systems active, near-maximum visual density |
| MAXIMUM | Peak particles, screen-edge vignette active, chromatic aberration on hit |

---

## Section 3: Shape Language

### Character Silhouette Philosophy

Every playable meca and every enemy class must read as a distinct closed silhouette at 48×48px as a black cutout. If two classes can be confused at that size, one is redesigned.

**The Three Silhouette Primitives:**
- **Attack — Triangle.** Acute angles forward, mass at top, silhouette narrows toward base. Shoulders slope inward-down. No rounding. Always points at the enemy.
- **Defense — Square/Hexagon.** Wide stance, equal mass top and bottom, rectangular slab limbs. Pauldrons extend horizontally past torso. Head is squat cylinder or truncated hexagonal dome.
- **Support — Circle/Oval.** Rounded shoulder caps, elliptical chest cavity, limbs taper outward at joints creating lozenge shapes. Arms extended and curved, never tucked.

**Exaggerated distinguishing trait per archetype (survives thumbnail compression):**
- Attack: weapon arm 20–30% longer and thicker than off-arm
- Defense: pauldron width ≥ 1.5× hip width
- Support: one arm terminates in a 3-circle emitter fan — reads as a distinctive bush shape at 48px

### Enemy Mech Design Grammar

All enemy mecas share the triangle-as-aggressor anchor. Biome affiliation is encoded through surface texture vocabulary and secondary shape modifiers.

**Desierto:** Irregular polygons with eroded edges. Elongated vertically, segmented plates with visible gaps. Flat trapezoidal visor head. Weapon arms end in wide flat surfaces (clubs, hammers), not points. *Reads as: assembled from scrap rhomboids.*

**Hielo:** Bilateral symmetry — everything mirrored. Obtuse angles, wide shallow diamond silhouettes. Smooth tapered cylinders. Spherical joint nodes. Elongated featureless oval heads. *Reads as: grown, not built.*

**Volcánico:** Organic blobs constrained by armored ribs. Circles interrupted by hard fissure cuts. Asymmetric (one limb fused/heavier). Domed heads with cracked surface detail. *Reads as: cooled lava given a chassis.*

**Espacio:** Geometric perfection — circles, equilateral triangles, regular hexagons. No erosion, no asymmetry, no organic intrusion. Thin limbs, large geometric heads. Aggressive negative space (triangular voids through chest, circular holes through shoulders). *Reads as: a diagram, too perfect.*

**Ability-shape encoding** (readable in silhouette alone):
- Slam/AoE: disproportionately massive lower body, short stubby arm-cubes
- Ranged: single oversized barrel arm, opposite arm vestigial — extreme asymmetry
- Summoner: hollow circular negative space cut through torso
- Shield: torso IS the shield — dome shape, arms retracted behind it
- Berserker: arms terminate in boulder-fists 2× head size — no visible weapon

### Environment Geometry

Each biome has one dominant geometry type applied to architecture, terrain, and props.

| Biome | Dominant Geometry | Cultural Reference | Signature Motif |
|---|---|---|---|
| Desierto | Irregular trapezoids and rhomboids, off-angle stacking, nothing orthogonal | Pre-Columbian stepped architecture, sandblasted | The broken staircase — ascending platforms at different angles |
| Hielo | Regular hexagons and equilateral triangles. Lattice geometry. Hexagonal tile floors | Arctic research station internalized through crystallography | The lattice bridge — interlocking hexagonal frames, see-through |
| Volcánico | Concentric circles and organic blobs interrupted by sharp radial cracks. Lava-tube based | Geological formation + brutalist industrial retrofitting | The pressure ring — circular bulkhead frame, cracked partially open |
| Espacio | Perfect Euclidean solids. Hard edges, no surface noise. Cubes, rectangular prisms, perfect circles as portals | Moebius hard-SF: the city as a machine of unknown purpose | The monolith — featureless 3:1:1 rectangular prism, always slightly misaligned |

### UI Shape Grammar

The HUD is a **clinical instrument overlay** — a distinct visual layer from the world. It is not a thematic extension of the biome.

- All interactive containers: **rounded rectangles** with consistent 4px corner radius. This single radius is the HUD identity marker.
- Separators: single-pixel horizontal lines. No decorative borders.
- Status bars (health, charge, cooldown): **horizontal bar fills**, left-justified, drain right-to-left. No circular rings — horizontal bars scan faster on 9:16 vertical screens.
- Cooldowns: **rectangular top-to-bottom wipe** — matches the game's downward threat-reading direction.
- Minimum touch target: **44×44px** — the rounded rectangle container itself IS the touch target. No invisible tap zones.
- Skill buttons: **56×56px rounded rectangles** in a 3-button horizontal cluster at screen bottom.

**World boundary:** A 1px line in `#1A1A2E` separates gameplay viewport from HUD zone. This line never appears inside the game world.

**Exception — telegraph overlays:** The one moment HUD geometry enters the world. AoE markers and range indicators use the same rounded rectangle language as the HUD, scaled up, filled with the inviolable telegraph palette. The shape continuity creates a learned association: *rounded rectangles in the world = read this now.*

### Hero vs. Supporting Shapes

**Active meca:**
- 1.15× scale relative to inactive two
- 2px sprite outline at full opacity in player faction color
- Weapon arm **breaks the bounding box** — the only element on screen with visual overflow
- Idle animation: slow **outward** pulse (2px breathing expansion) — pulses toward the player

**Inactive mecas:**
- 1.0× scale
- 1px sprite outline at 60% opacity, desaturated
- Positioned to flank the active meca, pushed toward screen edges
- Idle animation: **inward** compression — visually recede

**Shape hierarchy (three tiers):**
1. Active meca + enemy telegraph overlays — maximum contrast, outward visual motion
2. Inactive mecas + interactive environment geometry — medium contrast, static
3. Background painting + decorative props — soft contrast, no outlines, recessive

### Projectile Shape Vocabulary

**Master rule: Player projectiles and enemy projectiles are never the same shape.**

| Source | Base Form | Biome Variations |
|---|---|---|
| **Player — Attack** | Elongated diamond, acute (3×7px) with trailing pixel-streak | Same across biomes |
| **Player — Defense** | Wide flat hexagon (clipped-tip diamond) — reads as heavy | Same across biomes |
| **Player — Support** | Circle with diamond core visible — the outer circle softens threat reading | Same across biomes |
| **Enemy — Desierto** | Irregular jagged circle with 4–5px notch fragments | Explosive read |
| **Enemy — Hielo** | Ring — thin outer circle + concentric inner circle, no fill | Cold, penetrating |
| **Enemy — Volcánico** | Filled oval with 2px "drip" extensions at trailing edge | Liquid mass in flight |
| **Enemy — Espacio** | Perfect circle bisected by a single horizontal line | Targeting reticle — unsettling |

**Parry-ability signal:** Parriable projectiles carry a **1px white inner outline** (`#FFFFFF` at 70% opacity) forming a smaller diamond/circle within the projectile body — the visual "catch point" that cues the timing window. Non-parriable projectiles have no inner outline.

**Telegraph-to-projectile shape continuity:** The AoE circle shown in the wind-up IS the same shape as the incoming projectile. The shape shown = the shape arriving. This rule is never broken.

---

## Section 4: Color System

### Primary Palette

| Color | Hex | Semantic Meaning |
|---|---|---|
| Void Base | `#1A1A2E` | The world before you act — underlies all biomes and all UI |
| Nova Gold | `#E8C547` | Your agency — mission markers, active selection, loot drops |
| Neutral Ash | `#D4D4D4` | Not relevant now — inactive UI, inert terrain |
| Squad Blue | `#2C4A7C` | Us, at rest — player faction chassis unpowered |
| Action Amber | `#FF8C42` | Something is happening right now — animations in motion, ticking cooldowns |
| Arctic White | `#FFFFFF` | This number will change your decision — critical text, critical hits |
| Earth Bark | `#3D2B1F` | Ground truth — pixel art outlines, shadow anchors, gives sprites weight |

### Class Color Coding

| Class | Color | Hex | Reasoning |
|---|---|---|---|
| **Attack** | Crimson Resolve | `#E84855` | Cooler and darker than telegraph red `#FF4D1A` — aggressive but never triggers the "incoming attack" read. The color of commitment. |
| **Defense** | Bulwark Teal | `#4A90A4` | 40% saturation — calm and structural. Never conflicts with shield telegraph `#00FFDD` (100% saturated cyan). The color of stable perimeter. |
| **Support** | Resonance Gold | `#F5C842` | Adjacent to Nova Gold, warmer. Avoids green (conflicts with HP bars and safe zone telegraph). The color of amplification. |

### Per-Biome Palette

**Universal carryover colors** (appear in every biome): `#1A1A2E` Void Base / `#E8C547` Nova Gold / `#D4D4D4` Neutral Ash / all four telegraph colors

| Biome | Dominant Colors | Biome-Exclusive Color | Rule |
|---|---|---|---|
| **Desierto** | Scorch Ochre `#C8893A`, Bone Pale `#EAD5A5`, Mesa Shadow `#7A4F2B` | Desierto Rust `#B54F2A` | Rust = things the desert has already claimed. Never used outside this biome. |
| **Hielo** | Glacier Blue `#A8D8EA`, Arctic White `#F0F8FF`*, Crevasse Teal `#3A7CA5` | Frost Exclusive `#B8D4E8` | Frost = this surface will break. Signals fragile terrain tiles. |
| **Volcánico** | Magma Core `#FF5500`, Obsidian `#1C0F0A`, Ember Orange `#FF8C00` | Sulfur Pale `#D4B483` + Safe Zone `#7ABF72` | Sulfur = safe standing ground. Safe zone green is the rarest color in the biome — its rarity is its legibility. |
| **Espacio** | Deep Void `#090914`, Star White `#E8EEFF`, Ion Blue `#4466CC` | Nebula Violet `#7B5EA7` | Violet = the color of the unknown. Darker/more muted than charge telegraph `#9B30FF` — never confused in context. |

*`#F0F8FF` is slightly warmer than UI white `#FFFFFF` to prevent world/UI confusion.*

### UI Palette (Never Appear in Gameplay Layer)

| Color | Hex | Role |
|---|---|---|
| Panel Dark | `#0F0F1E` | HUD background — darker than Void Base, creates clear plane separation |
| Panel Border | `#2A2A4A` | Frame borders for all HUD elements |
| HP Green | `#4CAF72` | Health bar fill (more saturated than safe zone green — bar context prevents confusion) |
| HP Critical | `#FF6B35` | Health below 25% — orange, not red (keeps red reserved for incoming attacks) |
| Energy Blue | `#5B8EE0` | Resource/energy bar fill |
| Confirm Green | `#52C77A` | Action confirmation UI — never appears in any biome |
| Cancel Red | `#CC3333` | Navigation back only — darker/more muted than all other reds |
| Tooltip BG | `#1A1A3A` | Slightly warmer than Panel Dark for tooltip hierarchy |

**Sunlight rule:** All UI text uses `#FFFFFF` on Panel Dark achieving 15:1+ contrast ratio — functional under direct sunlight at 10,000 lux.

### Enemy Color Grammar

1. **Chassis base color = biome affiliation** — drawn from that biome's dominant palette
2. **Eye/core light = attack state:**
   - Dim → idle/repositioning
   - `#FF4D1A` → attack incoming (≤0.5s to impact)
   - `#9B30FF` → charging heavy attack (1.5–2s wind-up)
   - Chassis pulse → passive ability activating
3. **Outline = threat tier:**
   - Standard: 1px in `#3D2B1F` or biome shadow
   - Elite: 2px double-outline
   - Boss: no outline — high-contrast fill separates it from background at all times

### Colorblind Safety

| Risk | Pair | Failure Mode | Backup Cues |
|---|---|---|---|
| **CRITICAL** | `#FF4D1A` vs `#7ABF72` | Deuteranopia/Protanopia — both collapse to amber-brown | Shape (sharp angular vs. soft hexagon) + Animation (6Hz pulse vs. 0.8Hz breath) + Sound (percussive vs. ambient tone) |
| **HIGH** | `#9B30FF` vs `#4466CC` | Tritanopia — Espacio env vs charge telegraph | Telegraph always attached to enemy sprite (spatial anchor) + Ring contraction animation vs static/directional flow |
| **MEDIUM** | `#4CAF72` vs `#7ABF72` | Deuteranopia | HP bar = persistent HUD band + numerical readout; Safe zone = world-space area overlay. Physical location separates them. |
| **MEDIUM** | `#E84855` vs `#FF4D1A` | Both reds under bright sunlight | Class color = static frame element; Telegraph = always animated. Motion is the differentiator. |

**High Contrast Mode:** When enabled, telegraph colors gain superimposed glyphs: `#FF4D1A` → "!" / `#00FFDD` → shield glyph / `#9B30FF` → spiral / `#7ABF72` → checkmark. Shape becomes primary; color becomes redundant confirmation.

### Color Hierarchy on Screen (Maximum Density)

| Tier | Colors | Why |
|---|---|---|
| 1 — Inviolable | Telegraph palette (`#FF4D1A`, `#00FFDD`, `#9B30FF`, `#7ABF72`) | Exclusivity IS the priority mechanism. Scarcity creates certainty. |
| 2 — Immediate | Arctic White `#FFFFFF` | Highest luminance — pops against every biome. Irreversible information. |
| 3 — Player Agency | Nova Gold `#E8C547` | Active unit locator. 4.8:1 contrast against Void Base. |
| 4 — Context | Class colors + enemy chassis | Who is who. Biome-derived enemy colors. |
| 5 — Ground Truth | Biome dominants | Background contrast for tiers 1–4. |
| 6 — Silence | Neutral Ash `#D4D4D4` | Not your problem right now. |

**Governing principle:** Priority is achieved through color exclusivity, not brightness. When `#FF4D1A` appears, no other color is `#FF4D1A`. The player's visual system learns the grammar in the first two hours and responds in under 50ms from that point forward.

---

## Section 5: Character Design Direction

[To be authored]

---

## Section 6: Environment Design Language

[To be authored]

---

## Section 7: UI/HUD Visual Direction

[To be authored]

---

## Section 8: Asset Standards

[To be authored]

---

## Section 9: Reference Direction

[To be authored]
