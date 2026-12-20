# Tala: Dragonchaser — Complete Task Breakdown

**Inspirasi:** Windwing (Unity WebGL) + Tala character
**Target:** 3D Action RPG Boss Rush, 1 Boss (Dragon), WebGL (Three.js/R3F)
**Estimasi:** 16-20 minggu solo (full scope, no cuts, pelan tapi pasti)

---

## 📋 PHASE 0: FOUNDATION (Week 0-2)

### 0.1 Project Setup
- [ ] Init Vite + React + TypeScript + Three.js + R3F + Drei
- [ ] Configure ESLint, Prettier, Husky
- [ ] Setup Rapier physics (wasm)
- [ ] Setup Zustand/Jotai for state
- [ ] Setup React Three Postprocessing (bloom, FXAA, chromatic aberration)
- [ ] Configure GitHub Actions CI (lint, typecheck, build)
- [ ] Deploy pipeline: Vercel/Netlify/GitHub Pages

### 0.2 Architecture Decisions
- [ ] ECS vs Component pattern (React components + hooks)
- [ ] Input system: keyboard/mouse + gamepad + touch
- [ ] Camera system: third-person lock-on, smooth follow, shake
- [ ] Save system: localStorage (progress, settings)
- [ ] Asset loading strategy: lazy, preload critical, streaming

### 0.3 Core Utilities
- [ ] Math helpers (lerp, slerp, ease, clamp, random)
- [ ] Debug overlay (FPS, entity count, physics stats)
- [ ] Logger (dev/prod modes)
- [ ] Event bus (typed events)

---

## 📋 PHASE 1: CORE SYSTEMS (Week 2-5)

### 1.1 Player Controller (Tala)
- [ ] **Movement**: Walk, sprint, dash/dodge (i-frames), fly/glide
- [ ] **Camera-relative movement** (WASD relative to camera)
- [ ] **Air control**: Double jump, air dash, hover
- [ ] **Lock-on system**: Target nearest enemy, cycle targets, soft lock
- [ ] **Stamina/Resource**: Wind Resonance meter (regen, spend on abilities)
- [ ] **State machine**: Idle → Move → Dash → Attack → Cast → Hurt → Die

### 1.2 Combat System
- [ ] **Ability System**: Base class, cooldowns, charges, combo
- [ ] **Spell Casting**: Charge → Release timing (perfect/good/weak)
- [ ] **Hit Detection**: Raycast (beams), sphere cast (projectiles), overlap (AoE)
- [ ] **Damage Numbers**: Floating text, crit colors, immunity flash
- [ ] **Knockback/Stagger**: Player & enemy, weight-based

### 1.3 Abilities (3 Core + 1 Ultimate)
| Ability | Type | Mechanic |
|---------|------|----------|
| **Wind Slash** | Projectile | Charge = speed/pierce, quick cast |
| **Gale Burst** | AoE melee | Charge = radius/knockback, close range |
| **Tempest Ray** | Beam | Channel, charge = duration/dps, root self |
| **ULT: Dragon's Breath** | Ultimate | Full Wind Resonance, massive AoE, cinematic |

### 1.4 Enemy Base
- [ ] **Base Enemy Class**: HP, states, aggro, patrol, attack patterns
- [ ] **Golem Minions** (3-4 types): Basic, Shield, Bomber, Elite
- [ ] **Wave Spawner**: Configurable waves, difficulty scaling
- [ ] **AI**: Behavior tree or state machine, target prioritization

---

## 📋 PHASE 2: BOSS — THE DRAGON (Week 5-9)

### 2.1 Dragon Entity (Vyrax, the Stormwyrm)
- [ ] **Model**: Meshy.ai → GLB → optimize (gltf-transform, Draco)
- [ ] **Rig/Animations**: Idle, walk, fly, 4-5 attacks, stagger, death
- [ ] **Hitboxes**: Head (crit), body, wings, tail, legs
- [ ] **Phases**: 3 phases (100% → 60% → 25% → 0%)

### 2.2 Phase 1: Grounded Tyrant (100-60% HP)
- [ ] **Stomp**: AoE shockwave, telegraph, dodgeable
- [ ] **Tail Sweep**: 180° horizontal, duck/jump
- [ ] **Fire Breath**: Cone, lingering burn zones
- [ ] **Wing Gust**: Pushback, creates wind current (player can ride)

### 2.3 Phase 2: Aerial Menace (60-25% HP)
- [ ] **Take Flight**: Transitions to air, arena expands vertically
- [ ] **Dive Bomb**: Target marker, high damage, creates crater
- [ ] **Storm Call**: Lightning strikes random zones, wind pushes
- [ ] **Feather Rain**: Projectile spread, each feather = wind resonance pickup

### 2.4 Phase 3: Worldbreaker (25-0% HP)
- [ ] **Enraged**: Speed +30%, damage +50%, new patterns
- [ ] **Meteor Storm**: Multiple impact zones, mini-shockwaves
- [ ] **Final Breath**: Charged beam, arena-wide, must hide behind cover
- [ ] **Desperation**: Melee flurry, invulnerable during, perfect parry window

### 2.5 Boss Mechanics
- [ ] **Weak Points**: Head (2x), wing joints (stagger), tail (severable)
- [ ] **Stagger System**: Break posture → vulnerable window (10s)
- [ ] **Wind Resonance Interaction**: Absorb dragon's wind attacks → charge ULT
- [ ] **Environmental**: Crumbling pillars (cover), updrafts (mobility)

---

## 📋 PHASE 3: WORLD BUILDING (Week 7-11, parallel with Phase 2)

### 3.1 Arena: The Shattered Spire
- [ ] **Layout**: Multi-tiered, verticality, cover spots, updraft zones
- [ ] **Biome**: Ancient dragon roost, crystalline formations, storm clouds
- [ ] **Landmarks**: 
  - Base: Crumbling staircase entry
  - Mid: Crystal garden (reflective, strategic)
  - Top: Dragon's perch (boss arena proper)
  - Sky: Floating islands (Phase 2+)

### 3.2 Environmental Storytelling
- [ ] **Echo Stones** (collectibles): 5-7 lore fragments
  - Dragon's origin (guardian → corrupted)
  - Previous challengers' fate
  - Wind Resonance history
  - Spire's purpose
  - Tala's connection (hinted)
- [ ] **Visual Narrative**: Scorch marks, broken weapons, crystallized victims
- [ ] **Ambient Dialogue**: Dragon speaks (ElevenLabs) at phase transitions

### 3.3 Atmosphere & Effects
- [ ] **Skybox**: Dynamic (calm → storm → apocalyptic)
- [ ] **Weather**: Wind particles, lightning, rain (Phase 2+)
- [ ] **Lighting**: Time-based (dawn → noon → dusk → night)
- [ ] **Post-FX**: Bloom, lens dirt, chromatic aberration on hit, vignette

### 3.4 World State Persistence
- [ ] Destroyed pillars stay destroyed
- [ ] Collected echoes remain
- [ ] Boss damage persists across retries (optional: checkpoint system)

---

## 📋 PHASE 4: UI/UX & POLISH (Week 11-14)

### 4.1 HUD (Diegetic where possible)
- [ ] **Player**: HP bar (on character back), Wind Resonance (staff glow)
- [ ] **Boss**: HP bar (top center, phase segments), stagger bar
- [ ] **Abilities**: Radial menu (gamepad) / 1-4 keys, cooldown rings
- [ ] **Prompts**: Contextual (dodge, absorb, climb, hide)

### 4.2 Menus
- [ ] **Main Menu**: New Game, Continue, Settings, Credits
- [ ] **Pause**: Resume, Restart Fight, Settings, Quit
- [ ] **Settings**: Graphics (quality, resolution), Audio, Controls, Accessibility
- [ ] **Death Screen**: Retry, Main Menu, stats (time, damage, resonance used)

### 4.3 Feedback & Juice
- [ ] **Screen Shake**: Per attack weight, directional
- [ ] **Hit Pause**: 10-50ms on impact (configurable)
- [ ] **Flash**: White/red on hit, gold on crit, blue on perfect dodge
- [ ] **Particles**: Wind trails, embers, crystals, feathers
- [ ] **Sound Design**: Layered (impact + element + weight)

### 4.4 Accessibility
- [ ] Colorblind modes (protan/deutan/tritan)
- [ ] Reduce motion (disable shake, blur, chromatic aberration)
- [ ] Auto-lock strength slider
- [ ] Difficulty options (enemy HP/damage, i-frame window, ULT charge rate)
- [ ] Remappable controls

---

## 📋 PHASE 5: AUDIO (Week 12-15, parallel with Phase 4)

### 5.1 ElevenLabs Integration
- [ ] **Narrator**: Intro, phase transitions, echo stones, ending
- [ ] **Dragon Voice**: Roars, taunts, pain, death (processed)
- [ ] **Tala Voice**: Efforts, ability calls, low HP, victory

### 5.2 SFX System
- [ ] **Combat**: Swing, hit (flesh/stone/crystal), crit, block, dodge
- [ ] **Abilities**: Wind whoosh, fire crackle, lightning crack, beam hum
- [ ] **Environment**: Wind ambience, crystal hum, distant thunder
- [ ] **UI**: Menu navigate, select, slider, toggle, error

### 5.3 Music (Adaptive)
- [ ] **Layered Stems**: Base / Tension / Combat / Climax / Victory
- [ ] **Transitions**: Crossfade, stem mute/unmute based on state
- [ ] **Boss Phases**: Unique motif per phase, blends together

---

## 📋 PHASE 6: CONTENT & PROGRESSION (Week 14-17)

### 6.1 Pre-Boss Content
- [ ] **Tutorial Zone** (2-3 min): Movement, dash, lock-on, abilities
- [ ] **Wave Gauntlet** (3 waves): Teach minion types, resource management
- [ ] **Echo Collection**: Optional, rewards lore + cosmetic

### 6.2 Boss Fight Structure
| Segment | Duration | Purpose |
|---------|----------|---------|
| Approach | 30s | Atmosphere, echo pickup, prep |
| Phase 1 | 90-120s | Learn ground patterns |
| Transition | 15s | Cinematic, dragon takes flight |
| Phase 2 | 90-120s | Aerial combat, verticality |
| Transition | 10s | Enrage, arena shifts |
| Phase 3 | 60-90s | Final test, all mechanics |
| Victory | 30s | Cinematic, reward, stats |

### 6.3 Replayability
- [ ] **Time Attack** mode
- [ ] **No Hit** challenge
- [ ] **Ability Restrictions** (no ult, no dash, etc.)
- [ ] **New Game+**: Boss HP +50%, new pattern, cosmetic reward

---

## 📋 PHASE 7: OPTIMIZATION & SHIP (Week 17-20)

### 7.1 Performance
- [ ] **Bundle Analysis**: Code splitting, lazy load non-critical
- [ ] **GPU**: Instancing (particles, grass), texture atlases, LOD
- [ ] **Physics**: Collision layers, broadphase, sleep static bodies
- [ ] **Memory**: Dispose geometries/materials/textures on unload
- [ ] **Mobile**: 30fps target, reduced particles, simplified shaders

### 7.2 QA Checklist
- [ ] **Desktop**: Chrome, Firefox, Safari, Edge (latest 2 versions)
- [ ] **Mobile**: iOS Safari, Chrome Android (touch controls verified)
- [ ] **Gamepad**: Xbox, PS, Switch Pro, generic
- [ ] **Accessibility**: Screen reader, keyboard-only, colorblind
- [ ] **Edge Cases**: Tab background, resize, orientation, memory pressure

### 7.3 Build & Deploy
- [ ] **Production Build**: Minify, hash, compress (gzip/brotli)
- [ ] **CDN**: Assets on Cloudflare R2 / CloudFront
- [ ] **PWA**: Manifest, service worker (offline play)
- [ ] **Analytics**: Privacy-friendly (Plausible/Umami) — opt-in
- [ ] **Error Tracking**: Sentry (source maps uploaded)

### 7.4 Launch Materials
- [ ] **README**: Controls, credits, tech stack, build instructions
- [ ] **Trailer**: 60s gameplay (OBS capture)
- [ ] **Screenshots**: 5-8 key moments (menu, combat, boss phases, world)
- [ ] **Itch.io / GitHub Pages** page: Description, controls, credits
- [ ] **Patch Notes Template**: Version, added, changed, fixed

---

## 🎯 MILESTONE GATES

| Gate | Criteria | Go/No-Go |
|------|----------|----------|
| **M1: Greybox** | Player moves, camera works, basic enemy, 1 ability | Week 4 end |
| **M2: Vertical Slice** | Full boss Phase 1 playable, all 3 abilities, HUD | Week 9 end |
| **M3: Content Complete** | All 3 phases, world built, audio integrated | Week 15 end |
| **M4: Polish Complete** | Menus, settings, accessibility, no critical bugs | Week 18 end |
| **M5: Ship Ready** | Build passes QA, deploy works, materials ready | Week 20 end |

---

## 📦 ASSET CHECKLIST

### 3D Models (Meshy.ai → GLB → Optimize)
| Asset | Poly Target | Status |
|-------|-------------|--------|
| Tala (base + cloak sim) | 8k | ☐ |
| Tala Staff | 2k | ☐ |
| Vyrax (Dragon) | 25k | ☐ |
| Dragon animations (8) | - | ☐ |
| Golem minions (4 types) | 3k each | ☐ |
| Arena modular pieces | 2k each | ☐ |
| Crystals/Props | 1k each | ☐ |
| Echo Stones | 500 | ☐ |

### Textures
| Map | Resolution | Notes |
|-----|------------|-------|
| Albedo | 2048 | Atlas where possible |
| Normal | 2048 | |
| ORM (AO/Rough/Metal) | 2048 | Packed |
| Emission | 1024 | For glowing bits |

### Audio (ElevenLabs + Custom)
| Category | Count | Est. Duration |
|----------|-------|---------------|
| Narrator lines | 15-20 | 2-3 min |
| Dragon vocalizations | 10-15 | 30s |
| Tala efforts/calls | 20-30 | 1 min |
| Combat SFX | 30-40 | - |
| Ambient loops | 4-5 | 30s each (seamless) |
| Music stems | 5 | 2-3 min each |

---

## 🛠 TECH STACK LOCKED

| Layer | Choice |
|-------|--------|
| **Framework** | Vite + React 18 + TypeScript |
| **3D** | Three.js r160+ + @react-three/fiber + @react-three/drei |
| **Physics** | @react-three/rapier (Rapier WASM) |
| **Post-FX** | @react-three/postprocessing |
| **State** | Zustand (game) + Jotai (atomic UI) |
| **Input** | Custom hook + gamepad API |
| **Audio** | Three.js AudioListener + Howler.js (fallback) |
| **Animation** | drei/Mixer + custom state machine |
| **Build** | Vite (esbuild + Rollup) |
| **Deploy** | GitHub Pages (primary) + Vercel (backup) |

---

## 📝 DAILY STANDUP TEMPLATE

```
Date: 
Target Minggu Ini: 
M1/M2/M3/M4/M5 Target: 
Yesterday: 
Today: 
Blockers: 
Decisions Needed: 
```

---

## 🔗 REFERENCES

- Windwing analysis (video frames): `/home/ubuntu/extracted_frames/`
- Meshy.ai: https://www.meshy.ai
- ElevenLabs: https://elevenlabs.io
- OpenGame sandbox: https://7jf75ndki79k.opengamesandbox.com
- R3F Docs: https://docs.pmnd.rs/react-three-fiber
- Rapier Docs: https://rapier.rs/docs/user_guide/javascript
- Postprocessing: https://github.com/pmndrs/postprocessing

---

**Next Action:** Start Phase 0.1 — Project Setup