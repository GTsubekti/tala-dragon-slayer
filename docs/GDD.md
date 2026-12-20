# Tala: Dragonchaser — Game Design Document

**Version:** 0.1 (Pre-production)
**Core Vision:** *3D Action RPG Boss Rush — One girl, one dragon, a shattered spire.*

---

## 🎯 CORE PILLARS

| Pillar | Description |
|--------|-------------|
| **Kinetic Combat** | Weighty, responsive, readable — every hit feels impactful |
| **Wind Mastery** | Tala's identity: absorb, redirect, unleash the dragon's own power |
| **Boss as Level** | The dragon *is* the level — phases transform the arena |
| **Mythic Intimacy** | Small world, deep lore — every stone tells a story |

---

## 👤 TALA — PROTAGONIST

### Identity
- **Name:** Tala (from "tala" — star/light in Tagalog)
- **Role:** Windchaser — last of the Order of the Zephyr
- **Motivation:** Reclaim the Spire's heart, free the dragon from corruption
- **Visual:** Cloak billowing (wind sim), staff with resonating crystal, practical armor

### Abilities (Core 3 + Ult)

| Ability | Input | Charge Mechanic | Wind Cost | Description |
|---------|-------|-----------------|-----------|-------------|
| **Wind Slash** | Tap [1] / LB | Hold → Release<br>Perfect: 3 projectiles, pierce<br>Good: 2 projectiles<br>Weak: 1 projectile | 15 | Ranged, fast, builds resonance on hit |
| **Gale Burst** | Tap [2] / RB | Hold → Release<br>Perfect: 6m radius, launch + stun<br>Good: 4m radius, knockback<br>Weak: 3m radius, push | 25 | Close-range AoE, defensive tool |
| **Tempest Ray** | Hold [3] / LT | Channel (max 3s)<br>Perfect: 3s, 120 DPS, slow<br>Good: 2s, 90 DPS<br>Weak: 1s, 60 DPS | 20/s | Beam, roots Tala, melts shields |
| **ULT: Dragon's Breath** | [4] / LT+RT | Full Wind Resonance (100) | 100 | Cinematic: Tala inhales dragon's storm, exhales map-wide devastation. 5s channel, invulnerable. |

### Movement Kit
| Action | Input | Mechanics |
|--------|-------|-----------|
| Walk/Run | L-Stick / WASD | Analog speed, camera-relative |
| Dash/Dodge | [Space] / A | 12m, 12 i-frames (0.2s), 1.2s CD, 2 charges |
| Double Jump | Jump (air) | +6m height, resets on dash |
| Glide | Hold Jump (falling) | Slow descent, steerable, consumes stamina |
| Updraft Ride | Enter wind column | Auto-launch to height, free aerial reposition |

### Resources
- **HP:** 100 (3 hits = death on normal)
- **Wind Resonance:** 0-100 (passive regen 5/s, +10 on perfect dodge, +5 on ability hit)
- **Stamina:** 100 (dash 20, glide 10/s, air dash 15)

---

## 🐉 VYRAX — THE STORMWYRM (BOSS)

### Lore
Ancient guardian of the Spire, corrupted by the **Void Shard** embedded in its chest. Once maintained the world's winds; now creates chaotic storms. Tala's resonance can purge the corruption.

### Visual Design
- **Scale:** 15m long, 4m tall at widest, 20m wingspan
- **Palette:** Storm-grey scales, bioluminescent veins (corruption = purple, purified = gold)
- **Eyes:** 4 eyes (2 main, 2 vestigial), glow intensity = phase
- **Wings:** Membrane torn in places, crystalline growths at joints

### Phase Breakdown

#### PHASE 1: GROUNDED TYRANT (100% → 60% HP)
*Arena: Lower Spire — crumbling courtyard, 3 crystalline pillars for cover*

| Attack | Telegraph | Avoidance | Wind Interaction |
|--------|-----------|-----------|------------------|
| **Stomp** | Rear up (0.8s) | Dash sideways / behind pillar | Shockwave = absorbable (15 resonance) |
| **Tail Sweep** | Tail raise + glow (0.6s) | Jump / dash through legs | Gust = absorbable (10 resonance) |
| **Fire Breath** | Mouth glow + inhale (1.2s) | Hide behind pillar / dash perpendicular | Embers = NO (pure fire) |
| **Wing Gust** | Wings spread wide (1.0s) | Dash into it → ride updraft | Strong wind = absorbable (20 resonance) |

**Phase Transition (60%):** Dragon roars, Void Shard pulses, takes flight — camera pulls back, arena reveals upper tiers.

---

#### PHASE 2: AERIAL MENACE (60% → 25% HP)
*Arena: Full Spire height + floating islands, vertical combat*

| Attack | Telegraph | Avoidance | Wind Interaction |
|--------|-----------|-----------|------------------|
| **Dive Bomb** | Circle overhead → lock target (1.5s) | Dash at last moment / hide in crater | Impact wind = absorbable (25 resonance) |
| **Storm Call** | Wings channel lightning (2.0s) | Move between strike zones | Lightning = NO, but wind between = absorbable |
| **Feather Rain** | Shake wings (0.8s) | Weave through gaps | Feathers = resonance pickups (5 each) |
| **Updraft Surge** | Body glow blue (1.0s) | Ride intentionally | Massive vertical wind = full resonance |

**New Mechanics:**
- **Verticality:** Tala can glide between floating islands
- **Crater Cover:** Dive bomb craters become temporary safe zones
- **Lightning Warning:** Ground markers 1.5s before strike

**Phase Transition (25%):** Dragon crashes to apex, Void Shard cracks, corruption spreads — enrage.

---

#### PHASE 3: WORLD BREAKER (25% → 0% HP)
*Arena: Summit — reduced space, environmental hazards active*

| Attack | Telegraph | Avoidance | Notes |
|--------|-----------|-----------|-------|
| **Meteor Storm** | Sky darkens, multiple markers (2.0s) | Constant movement, use craters | 5-7 impacts, each = mini shockwave |
| **Final Breath** | Full body charge (3.0s) | **Must hide behind last crystal pillar** | One-shot if caught, pillar survives 1 hit |
| **Desperation Flurry** | Eyes flash gold (0.5s) | **Perfect parry window** (Gale Burst) | 5-hit combo, invulnerable except parry |
| **Void Nova** | Shard pulses black (1.5s) | Absorb with Tempest Ray (beam clash) | Success = massive stagger window |

**Enrage Modifiers:** +30% speed, +50% damage, attack intervals -20%, new combo chains.

---

### Weak Point System
| Location | Multiplier | Effect on Break |
|----------|------------|-----------------|
| **Head (Eye cluster)** | 2.0x | Stagger 8s, Phase 3: exposes Shard |
| **Wing Joints (2)** | 1.5x | Grounds dragon 10s (Phase 2 only) |
| **Tail Base** | 1.5x | Severable — removes Tail Sweep |
| **Chest (Void Shard)** | 3.0x (Phase 3 only) | True damage, purifies corruption |

### Stagger System
- **Posture Bar:** 1000 (hidden), recovers 50/s out of combat
- **Heavy Hits:** Wind Slash (perfect) = 50, Gale Burst (perfect) = 100, Tempest Ray = 30/s
- **Stagger State:** Dragon falls, exposed for 10s, all weak points 2x, cannot attack

---

## 🏰 THE SHATTERED SPIRE — WORLD

### Vertical Layout (Bottom → Top)

| Tier | Name | Gameplay Purpose | Visual Identity |
|------|------|------------------|-----------------|
| **0** | **Forgotten Approach** | Tutorial, lore intro, first echoes | Overgrown stairs, ancient statues, calm |
| **1** | **Courtyard of Winds** | Phase 1 arena, wave gauntlet | Crystalline pillars, wind veins in ground |
| **2** | **Crystal Garden** | Vertical traversal, Phase 2 entry | Reflective crystals, floating platforms |
| **3** | **Storm Ascension** | Phase 2 aerial combat | Lightning arcs, wind tunnels, islands |
| **4** | **Wyrm's Apex** | Phase 3 arena, final confrontation | Shattered throne, Void Shard visible |

### Echo Stones (Collectibles — 7 Total)
| # | Location | Lore Fragment | Reward |
|---|----------|---------------|--------|
| 1 | Approach | "The Spire was not built. It *grew*." | Cosmetic: Cloak pattern |
| 2 | Courtyard | "Vyrax chose this post. We did not chain him." | Concept art unlock |
| 3 | Crystal Garden | "Wind remembers. Stone forgets." | Music track |
| 4 | Mid-Ascent | "The Void Shard fell from a star that wept." | Tala voice line |
| 5 | Storm Tier | "Previous challengers became the crystals." | Dragon skin variant |
| 6 | Apex Approach | "Tala... you carry the same resonance." | Alternate ending hint |
| 7 | Post-Victory | "The wind is free. So am I." | True ending unlock |

### Environmental Hazards (Phase-Dependent)
| Hazard | Phase | Mechanics |
|--------|-------|-----------|
| **Sky Shear** | 1-3 | Horizontal wind blades, telegraphed by particle lines |
| **Lightning Strikes** | 2-3 | Marked zones, 1.5s warning, instant kill on Normal+ |
| **Crystallizing Wind** | 3 | Slow petrify buildup, cleanse in updrafts |
| **Void Puddles** | 3 | Purple pools, drain resonance, damage over time |

---

## ⚔️ COMBAT DESIGN PRINCIPLES

### Readability First
- **Telegraphs:** Consistent color coding (Red = dodge, Blue = absorb, Yellow = parry, Purple = hide)
- **Audio Cues:** Unique sound per major attack (dragon inhale, wing flex, crystal charge)
- **Visual Hierarchy:** Boss > Projectiles > Player > Environment

### Player Agency
- **Multiple Solutions:** Every attack has 2+ valid responses (dodge, absorb, hide, parry)
- **Resource Management:** Wind Resonance = offensive + defensive fuel
- **No "Simon Says":** Patterns have variance, not fixed sequences

### Difficulty Scaling
| Setting | Enemy HP | Enemy DMG | i-frames | Resonance Regen | ULT Charge |
|---------|----------|-----------|----------|-----------------|------------|
| **Story** | 70% | 50% | 0.3s | 8/s | 80 |
| **Normal** | 100% | 100% | 0.2s | 5/s | 100 |
| **Hard** | 130% | 150% | 0.15s | 3/s | 120 |
| **Master** | 160% | 200% | 0.1s | 2/s | 150 |

---

## 🎵 AUDIO DESIGN

### Adaptive Music System (5 Stems)
| Stem | When Active | Description |
|------|-------------|-------------|
| **Base** | Always | Ambient wind, distant crystal hum, subtle melody |
| **Tension** | Boss aware, pre-combat | Rising strings, low percussion, heartbeat |
| **Combat** | Phase 1 | Driving rhythm, brass motifs, wind instruments |
| **Climax** | Phase 2-3 | Full orchestra, choir, dragon roar samples |
| **Victory** | Post-boss | Resolution, major key, Tala's theme |

**Transitions:** Crossfade 2-4s, stem volume automated by game state (HP%, phase, player HP)

### Voice Lines (ElevenLabs)
| Character | Lines | Trigger |
|-----------|-------|---------|
| **Narrator** | 8 | Intro, each echo, phase transitions, endings |
| **Vyrax** | 12 | Phase starts, low HP, stagger, death, taunts |
| **Tala** | 15 | Ability calls, efforts, low HP, resonance full, victory |

---

## 🎮 PROGRESSION & REPLAYABILITY

### First Run (90-120 min)
1. Tutorial (5 min) → 2. Approach + Echoes (10 min) → 3. Wave Gauntlet (15 min) → 4. Boss Fight (25-40 min) → 5. Ending (5 min)

### Unlocks
| Condition | Reward |
|-----------|--------|
| Complete Normal | Hard mode, Time Attack |
| Complete Hard | Master mode, Tala skin "Zephyr" |
| No Hit (any) | Dragon companion cosmetic |
| All Echoes | True ending, concept art gallery |
| Time Attack < 20 min | Golden cloak variant |

### New Game+
- Boss HP +50%, new attack in each phase
- Echoes replaced with "Corrupted Echoes" (harder to reach)
- Tala starts with all abilities + 1 bonus: **Storm Step** (dash leaves damaging trail)

---

## ♿ ACCESSIBILITY TARGETS

| Feature | Implementation |
|---------|----------------|
| **Colorblind** | 3 modes + custom UI color picker |
| **Reduce Motion** | Disable: screen shake, chromatic aberration, motion blur, camera sway |
| **Auto-Lock** | Strength slider (0-100%), sticky vs snap |
| **Difficulty** | Independent sliders: Enemy HP, Enemy DMG, i-frame window, Resonance regen |
| **Remapping** | Full keyboard/mouse/gamepad rebind |
| **Text** | Scalable UI (100-200%), dyslexic font option |
| **Audio** | Separate sliders: Master, Music, SFX, Voice, Subtitles (on/off, size, bg) |

---

## 📦 SCOPE BOUNDARY (What's NOT in v1.0)

| Out of Scope | Reason |
|--------------|--------|
| Multiplayer/Co-op | Core loop is single-player boss rush |
| Open World | Vertical spire is the world |
| Crafting/Inventory | Abilities are fixed, no loot |
| Skill Tree | Progression via mastery, not points |
| Multiple Bosses | One dragon, deep fight |
| Dialogue Choices | Narrative is environmental + fixed |
| Photo Mode | Post-launch if demanded |

---

## 🎯 SUCCESS METRICS

| Metric | Target |
|--------|--------|
| **First Completion Rate** | > 60% (Normal) |
| **Average First Kill Time** | 25-40 min |
| **Retry Count (Boss)** | 3-8 average |
| **Echo Collection Rate** | > 40% get 5+ |
| **True Ending Unlock** | > 15% |
| **Performance** | 60fps desktop / 30fps mobile (mid-tier) |
| **Bundle Size** | < 50MB initial, < 100MB total |

---

*End of GDD v0.1 — Ready for Phase 0 implementation*