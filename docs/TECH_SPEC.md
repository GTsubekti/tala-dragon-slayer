# Tala: Dragonchaser — Technical Specification

**Version:** 0.1
**Stack:** Vite + React 18 + TypeScript + Three.js (R3F) + Rapier + Zustand

---

## 🏗 ARCHITECTURE OVERVIEW

```
src/
├── core/                 # Engine-agnostic game logic
│   ├── ecs/              # Minimal ECS (Entity, Component, System)
│   ├── state/            # Zustand stores (game, player, boss, world)
│   ├── input/            # InputManager (keyboard, mouse, gamepad, touch)
│   ├── camera/           # CameraController (third-person, lock-on, shake)
│   ├── physics/          # PhysicsWorld wrapper (Rapier)
│   ├── audio/            # AudioManager (Three.js + Howler fallback)
│   ├── animation/        # AnimationStateMachine
│   ├── utils/            # Math, debug, logger, event bus
│   └── config/           # GameConfig (difficulty, constants, balance)
├── gameplay/             # Gameplay-specific systems
│   ├── player/           # PlayerController, abilities, movement
│   ├── boss/             # DragonController, phases, attacks
│   ├── enemies/          # Minion AI, wave spawner
│   ├── combat/           # Damage, stagger, hit detection, resonance
│   ├── progression/      # Save/load, unlocks, NG+, stats
│   └── tutorial/         # Tutorial triggers, hints
├── world/                # Level & environment
│   ├── arena/            # SpireArena (tiers, hazards, cover)
│   ├── atmosphere/       # Skybox, weather, lighting, time
│   ├── collectibles/     # EchoStone system
│   └── narrative/        # Echo logs, dragon dialogue, narrator
├── ui/                   # All UI (React components, not R3F)
│   ├── hud/              # Diegetic HUD (HP, resonance, abilities)
│   ├── menus/            # Main, pause, settings, death, credits
│   ├── prompts/          # Contextual prompts (absorb, parry, hide)
│   ├── accessibility/    # Colorblind, reduce motion, text scaling
│   └── style/            # Theme, CSS variables, design tokens
├── audio/                # Audio system
│   ├── music/            # AdaptiveMusicManager (5 stems)
│   ├── voice/            # VoiceLineManager (ElevenLabs integration)
│   ├── sfx/              # SFXPool, spatial audio
│   └── config/           # AudioConfig (volumes, ducking, priority)
├── assets/               # Asset loading & management
│   ├── loader/           # AssetLoader (GLTF, textures, audio, lazy)
│   ├── models/           # Model configs (LOD, animations, hitboxes)
│   ├── shaders/          # Custom shaders (wind, crystal, void)
│   └── pipeline/         # gltf-transform pipeline config
└── main.tsx              # Entry point, providers, canvas
```

---

## 🎮 CORE SYSTEMS SPEC

### ECS (Minimal — ~200 lines)
```typescript
// Entity = number (ID)
// Component = plain object + type tag
// System = function(world, dt) querying components

interface World {
  entities: Map<number, Set<string>>;  // entityId -> componentTypes
  components: Map<string, Map<number, any>>;  // componentType -> entityId -> data
  systems: System[];
  nextEntityId: number;
}

type System = (world: World, dt: number) => void;
```

**Why not bitecs/ecsx?** Zero deps, full control, TypeScript-native, easy to debug.

---

### State Management (Zustand)

```typescript
// stores/gameStore.ts
interface GameState {
  // Phase
  phase: 'menu' | 'tutorial' | 'gauntlet' | 'boss' | 'victory' | 'defeat';
  difficulty: Difficulty;
  
  // Progress
  currentWave: number;
  bossPhase: 1 | 2 | 3;
  bossHP: number;
  bossMaxHP: number;
  echoesFound: number[];
  
  // Session
  startTime: number;
  deathCount: number;
  damageDealt: number;
  damageTaken: number;
  resonanceUsed: number;
  
  // Actions
  setPhase: (phase) => void;
  damageBoss: (amount) => void;
  findEcho: (id) => void;
  // ...
}
```

**Separation:** Game state (Zustand) ≠ Frame state (ECS components). Sync at fixed timestep.

---

### Input System

```typescript
// core/input/InputManager.ts
interface InputState {
  // Movement
  move: Vec2;           // WASD / L-Stick (-1 to 1)
  look: Vec2;           // Mouse / R-Stick
  
  // Actions (pressed this frame)
  jump: boolean;
  dash: boolean;
  interact: boolean;
  ability1: boolean;    // Wind Slash
  ability2: boolean;    // Gale Burst
  ability3: boolean;    // Tempest Ray
  abilityUlt: boolean;  // Dragon's Breath
  
  // Held
  ability1Held: boolean;
  ability2Held: boolean;
  ability3Held: boolean;
  
  // Meta
  pause: boolean;
  screenshot: boolean;
}

// Supports: Keyboard+Mouse, Gamepad (standard mapping), Touch (virtual sticks)
```

**Gamepad Mapping (Standard):**
| Action | Button |
|--------|--------|
| Move | L-Stick |
| Look | R-Stick |
| Jump | A / Cross |
| Dash | B / Circle |
| Interact | X / Square |
| Wind Slash | LB / L1 |
| Gale Burst | RB / R1 |
| Tempest Ray | LT / L2 (hold) |
| Dragon's Breath | LT+RT / L2+R2 |

---

### Camera Controller

```typescript
// core/camera/CameraController.ts
interface CameraConfig {
  // Third-person
  distance: 8;              // Base distance
  height: 2.5;              // Height above player
  pitch: -0.3;              // Default pitch (rad)
  yawSpeed: 3.0;            // Mouse sensitivity
  pitchClamp: [-0.8, 0.5];  // Min/max pitch
  
  // Lock-on
  lockOnRange: 25;
  lockOnFOV: 60;            // Degrees
  lockOnSmooth: 0.15;       // Lerp factor
  lockOnOffset: Vec3;       // Target offset (head height)
  
  // Shake
  shakeTrauma: 0;           // 0-1, decays exponentially
  shakeFrequency: 25;
  shakeAmplitude: 0.5;
  
  // Collision
  collisionRadius: 0.3;
  collisionDamping: 0.1;
}
```

**Features:**
- Smooth follow with spring-damper
- Lock-on: soft (camera bias) + hard (player rotation assist)
- Shake: trauma-based (perlin noise, decays)
- Occlusion: raycast, dolly in on collision
- Phase transitions: cinematic pull-back/push-in

---

### Physics (Rapier)

```typescript
// core/physics/PhysicsWorld.ts
// Collision Groups (bitmask)
const Groups = {
  PLAYER: 0x1,
  PLAYER_ATTACK: 0x2,
  ENEMY: 0x4,
  ENEMY_ATTACK: 0x8,
  ENVIRONMENT: 0x10,
  HAZARD: 0x20,
  COLLECTIBLE: 0x40,
  TRIGGER: 0x80,
};

// Collision Matrix
// PLAYER hits: ENEMY, ENVIRONMENT, HAZARD, COLLECTIBLE, TRIGGER
// PLAYER_ATTACK hits: ENEMY, ENEMY_ATTACK (parry)
// ENEMY hits: PLAYER, ENVIRONMENT
// ENEMY_ATTACK hits: PLAYER, PLAYER_ATTACK (parry)

// RigidBody Types
// Player: KinematicPositionBased (CCD enabled)
// Dragon: KinematicPositionBased (animated, manual sync)
// Minions: Dynamic (ragdoll on death)
// Projectiles: Kinematic (raycast/sphereCast per frame)
// Hazards: Static (sensor)
```

**Sync Strategy:** Fixed timestep (1/60s), interpolate render. Rapier step → update ECS transform components.

---

### Animation State Machine

```typescript
// core/animation/AnimationStateMachine.ts
// Player States
type PlayerAnimState = 
  | 'idle' 
  | 'walk' 
  | 'run' 
  | 'dash_start' | 'dash_end'
  | 'jump_start' | 'jump_air' | 'jump_land'
  | 'dash_air'
  | 'ability1_charge' | 'ability1_release'
  | 'ability2_charge' | 'ability2_release'
  | 'ability3_charge' | 'ability3_channel' | 'ability3_end'
  | 'ult_start' | 'ult_charge' | 'ult_release' | 'ult_end'
  | 'hurt' | 'death'
  | 'glide' | 'updraft_ride';

// Transitions: Defined in config, blended (crossfade 0.1-0.2s)
// Events: onEnter, onExit, onComplete → trigger gameplay (hitboxes, FX, audio)
```

**Dragon Animations (8 required):**
| Anim | Duration | Loop | Events |
|------|----------|------|--------|
| idle | 4s | ✓ | breath particles |
| walk | 1.2s | ✓ | footstep sync |
| takeoff | 2.5s | ✗ | wing gust FX |
| fly_idle | 3s | ✓ | wing flap |
| stomp | 1.8s | ✗ | shockwave @ 0.8s |
| tail_sweep | 1.5s | ✗ | hitbox @ 0.4-1.0s |
| fire_breath | 2.5s | ✗ | flame @ 1.0-2.0s |
| dive_bomb | 3.0s | ✗ | impact @ 2.2s |
| stagger_fall | 1.0s | ✗ | vulnerable start |
| stagger_rise | 1.5s | ✗ | vulnerable end |
| death | 4.0s | ✗ | crystal shatter, purge FX |

---

### Combat System

```typescript
// gameplay/combat/CombatSystem.ts

interface DamageEvent {
  source: EntityId;
  target: EntityId;
  amount: number;
  type: 'physical' | 'fire' | 'wind' | 'void' | 'true';
  knockback: Vec3;
  stagger: number;
  crit: boolean;
  position: Vec3;
  direction: Vec3;
}

// Damage Pipeline
// 1. Calculate base (ability config + charge level)
// 2. Apply modifiers (crit, vulnerability, resistance)
// 3. Apply knockback (mass-based)
// 4. Apply stagger (posture damage)
// 5. Trigger hit pause (10-50ms based on weight)
// 6. Spawn FX (numbers, particles, screen flash)
// 7. Audio (impact type + material)
// 7. Update state (HP, posture, resonance gain)

// Parry Window
// Gale Burst (perfect) = 0.3s active parry frame
// On parry: zero damage, stagger attacker, full resonance, time dilation 0.3x for 0.2s

// Wind Resonance Gain
// Perfect dodge (dash through attack): +15
// Ability hit (enemy): +5
// Perfect charge release: +10
// Absorb dragon wind attack: +20-25
// Feather pickup: +5
```

---

### Dragon Boss Controller

```typescript
// gameplay/boss/DragonController.ts

interface DragonState {
  phase: 1 | 2 | 3;
  hp: number;
  maxHP: number;
  posture: number;
  maxPosture: 1000;
  staggerUntil: number;  // timestamp
  
  // Attack scheduling
  nextAttackTime: number;
  attackHistory: AttackType[];
  comboCount: number;
  
  // Phase 2
  isAirborne: boolean;
  currentIsland: EntityId | null;
  
  // Phase 3
  enraged: boolean;
  meteorCount: number;
  breathCharging: boolean;
}

type AttackType = 
  // Phase 1
  | 'stomp' | 'tail_sweep' | 'fire_breath' | 'wing_gust'
  // Phase 2
  | 'dive_bomb' | 'storm_call' | 'feather_rain' | 'updraft_surge'
  // Phase 3
  | 'meteor_storm' | 'final_breath' | 'desperation_flurry' | 'void_nova';

// Attack Selection (weighted random with constraints)
// - No same attack twice in a row
// - Combo breaker after 3 attacks
// - Phase-specific pools
// - Enraged: +30% speed, new attacks unlocked
```

---

### Asset Pipeline (gltf-transform)

```json
// assets/pipeline/gltf-transform.json
{
  "pipeline": [
    { "name": "dedup", "options": {} },
    { "name": "flatten", "options": {} },
    { "name": "prune", "options": { "unusedMaterials": true } },
    { "name": "compress", "options": { "method": "draco", "level": 7 } },
    { "name": "textureResize", "options": { "maxDimension": 2048 } },
    { "name": "textureCompress", "options": { "format": "webp", "quality": 85 } },
    { "name": "generateLODs", "options": { "levels": [0.5, 0.25], "suffix": "_lod" } },
    { "name": "weld", "options": { "tolerance": 0.0001 } },
    { "name": "quantize", "options": { "position": 14, "normal": 10, "texcoord": 12 } }
  ]
}
```

**Target Sizes (compressed):**
| Asset | Original | Target (Draco + WebP) |
|-------|----------|----------------------|
| Tala | 15 MB | 2.5 MB |
| Dragon | 45 MB | 8 MB |
| Arena | 30 MB | 5 MB |
| Minions (4) | 20 MB | 3 MB |
| **Total** | **110 MB** | **~18.5 MB** |

---

### Shader Requirements

| Shader | Purpose | Key Features |
|--------|---------|--------------|
| **WindTrail** | Player dash, dragon gust | Ribbon geometry, flow noise, distortion |
| **CrystalGlow** | Arena crystals, echo stones | Pulsing emission, fresnel, refraction fake |
| **VoidCorruption** | Dragon Phase 3, shard | Dissolve, noise displacement, purple glow |
| **WaterReflect** | Crystal garden pools | Planar reflection, ripple normal |
| **SkyAtmosphere** | Dynamic skybox | Rayleigh/Mie scattering, time-based |
| **PostFX** | Bloom, chromatic aberration, vignette | Custom passes |

---

## 📦 BUILD CONFIG

```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  build: {
    target: 'es2022',
    minify: 'esbuild',
    cssCodeSplit: true,
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor-three': ['three', '@react-three/fiber', '@react-three/drei'],
          'vendor-rapier': ['@dimforge/rapier3d'],
          'vendor-post': ['postprocessing', '@react-three/postprocessing'],
          'vendor-state': ['zustand', 'jotai'],
          'vendor-ui': ['framer-motion', 'lucide-react'],
        },
      },
    },
    chunkSizeWarningLimit: 500,
  },
  optimizeDeps: {
    include: ['three', '@react-three/fiber', '@react-three/drei', '@dimforge/rapier3d'],
  },
});
```

**Budget Targets:**
| Metric | Target |
|--------|--------|
| Initial JS (gz) | < 150 KB |
| Total JS (gz) | < 500 KB |
| WASM (Rapier) | ~1.2 MB (streaming) |
| Assets (initial) | < 10 MB |
| Assets (total) | < 50 MB |
| Load Time (4G) | < 8s |
| Load Time (Fiber) | < 3s |

---

## 🧪 TESTING STRATEGY

| Layer | Tool | Coverage Target |
|-------|------|-----------------|
| Unit (pure logic) | Vitest | 80% (combat, resonance, progression) |
| Integration (systems) | Vitest + Test Utils | 60% (player+boss interaction) |
| Visual Regression | Playwright + pixelmatch | Key screens (menu, HUD, boss phases) |
| Performance | Custom (FPS monitor) | 60fps desktop, 30fps mobile |
| Accessibility | axe-core + manual | WCAG 2.1 AA |

---

## 🚀 DEPLOYMENT

```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run lint && npm run typecheck
      - run: npm run test
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with: { name: dist, path: dist }
  
  deploy-pages:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: dist, path: dist }
      - uses: peaceiris/actions-gh-pages@v3
        with: { github_token: ${{ secrets.GITHUB_TOKEN }}, publish_dir: dist }
  
  deploy-vercel:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: dist, path: dist }
      - uses: amondnet/vercel-action@v25
        with: { vercel-token: ${{ secrets.VERCEL_TOKEN }}, vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}, vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}, vercel-args: '--prod' }
```

---

## 📋 DEVELOPMENT COMMANDS

```json
// package.json scripts
{
  "dev": "vite",
  "build": "tsc && vite build",
  "preview": "vite preview",
  "lint": "eslint src --ext ts,tsx",
  "typecheck": "tsc --noEmit",
  "test": "vitest run",
  "test:watch": "vitest",
  "test:ui": "vitest --ui",
  "analyze": "vite-bundle-analyzer",
  "format": "prettier --write src",
  "prepare": "husky install"
}
```

---

*End of Technical Spec v0.1 — Ready for implementation*