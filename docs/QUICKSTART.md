# Quick Start Guide — Tala: Dragonchaser

**For developers joining the project. Get running in 5 minutes.**

---

## 🖥 Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| **Node.js** | 20.x LTS | `fnm install 20` / `nvm install 20` / [nodejs.org](https://nodejs.org) |
| **pnpm** | 9.x | `corepack enable && corepack prepare pnpm@latest --activate` |
| **Git** | 2.40+ | [git-scm.com](https://git-scm.com) |
| **VS Code** | Latest | [code.visualstudio.com](https://code.visualstudio.com) |

**Recommended VS Code Extensions:**
- ESLint, Prettier, TypeScript Hero
- Three.js Snippets, GLTF Viewer
- Error Lens, GitLens

---

## 🚀 First Time Setup

```bash
# 1. Clone repo
git clone https://github.com/<your-org>/tala-dragonchaser.git
cd tala-dragonchaser

# 2. Install dependencies
pnpm install

# 3. Verify install
pnpm run typecheck  # Should pass with 0 errors
pnpm run lint       # Should pass with 0 warnings

# 4. Start dev server
pnpm run dev
# → Opens http://localhost:5173
```

---

## 🎮 Dev Server Controls

| Key | Action |
|-----|--------|
| `WASD` / Arrows | Move camera (in dev, before player exists) |
| `Mouse` | Orbit camera |
| `Scroll` | Zoom |
| `F1` | Toggle debug overlay (FPS, entity count) |
| `F2` | Toggle physics debug (colliders, contacts) |
| `F3` | Reload shaders |
| `F5` | Hard refresh (clears cache) |

---

## 📝 Available Scripts

```bash
# Development
pnpm run dev          # Start dev server (HMR)
pnpm run dev -- --host  # Expose on network (mobile testing)

# Code Quality
pnpm run lint         # ESLint (fix: pnpm run lint -- --fix)
pnpm run typecheck    # TypeScript compile check
pnpm run format       # Prettier write

# Testing
pnpm run test         # Vitest run (CI mode)
pnpm run test:watch   # Vitest watch mode
pnpm run test:ui      # Vitest UI dashboard

# Build
pnpm run build        # Production build → dist/
pnpm run preview      # Preview production build locally

# Analysis
pnpm run analyze      # Bundle analyzer (vite-bundle-analyzer)

# Git
pnpm run prepare      # Husky install (run once after clone)
```

---

## 🏗 Project Structure (src/)

```
src/
├── core/                 # Engine-agnostic systems
│   ├── ecs/              # Entity-Component-System
│   ├── state/            # Zustand stores
│   ├── input/            # InputManager
│   ├── camera/           # CameraController
│   ├── physics/          # Rapier wrapper
│   ├── audio/            # AudioManager
│   ├── animation/        # AnimationStateMachine
│   ├── utils/            # Math, debug, logger, events
│   └── config/           # GameConfig constants
├── gameplay/             # Gameplay systems
│   ├── player/           # Tala controller, abilities
│   ├── boss/             # Dragon controller, phases
│   ├── enemies/          # Minions, wave spawner
│   ├── combat/           # Damage, stagger, resonance
│   ├── progression/      # Save, unlocks, NG+
│   └── tutorial/         # Tutorial triggers
├── world/                # Level & environment
│   ├── arena/            # SpireArena tiers, hazards
│   ├── atmosphere/       # Skybox, weather, lighting
│   ├── collectibles/     # EchoStone system
│   └── narrative/        # Echo logs, dialogue
├── ui/                   # React UI (overlay, not R3F)
│   ├── hud/              # Diegetic HUD
│   ├── menus/            # Main, pause, settings, death
│   ├── prompts/          # Contextual prompts
│   ├── accessibility/    # Colorblind, reduce motion
│   └── style/            # Theme, CSS variables
├── audio/                # Audio system
│   ├── music/            # AdaptiveMusicManager
│   ├── voice/            # VoiceLineManager (ElevenLabs)
│   ├── sfx/              # SFXPool, spatial audio
│   └── config/           # AudioConfig
├── assets/               # Asset management
│   ├── loader/           # AssetLoader (GLTF, textures, audio)
│   ├── models/           # Model configs (LOD, anims, hitboxes)
│   ├── shaders/          # Custom shaders (wind, crystal, void)
│   └── pipeline/         # gltf-transform config
└── main.tsx              # Entry point
```

---

## ⚙️ Configuration Files

| File | Purpose |
|------|---------|
| `vite.config.ts` | Build config, chunk splitting, aliases |
| `tsconfig.json` | TypeScript strict mode, path aliases |
| `eslint.config.js` | ESLint flat config (React, TS, Prettier) |
| `prettier.config.js` | Prettier options |
| `vitest.config.ts` | Test config (jsdom, globals) |
| `.github/workflows/` | CI/CD (lint, test, build, deploy) |

---

## 🔧 Environment Variables

Create `.env.local` (gitignored):

```bash
# ElevenLabs API (for voice generation)
VITE_ELEVENLABS_API_KEY=your_key_here

# Analytics (opt-in, privacy-friendly)
VITE_PLAUSIBLE_DOMAIN=your-domain.com

# Sentry (error tracking)
VITE_SENTRY_DSN=https://xxx@sentry.io/xxx
```

---

## 🧪 Testing Workflow

```bash
# Run tests in watch mode during development
pnpm run test:watch

# Run specific test file
pnpm run test -- src/core/combat/CombatSystem.test.ts

# Update snapshots (visual regression)
pnpm run test -- --update

# Coverage report
pnpm run test -- --coverage
```

---

## 📱 Mobile Testing

```bash
# 1. Start dev server on network
pnpm run dev -- --host

# 2. Find your machine IP
# macOS/Linux: ifconfig | grep inet
# Windows: ipconfig

# 3. Open http://<YOUR_IP>:5173 on mobile browser
# 4. Chrome DevTools → Device Toolbar → inspect mobile
```

**Touch Controls** (when implemented):
- Left virtual stick: Movement
- Right screen area: Camera look
- Buttons: Jump, Dash, Abilities

---

## 🐛 Debugging Tips

### Three.js / R3F
```tsx
// In component - inspect Three.js objects
useFrame(({ scene, camera, gl }) => {
  // scene.traverse(obj => console.log(obj.type, obj.name))
  // gl.info.render (draw calls, triangles, memory)
})
```

### Rapier Physics
```tsx
// Enable debug render
<Physics debug={true} />
// Or in code:
world.debugRender()
```

### Zustand State
```tsx
// In React DevTools → Components → select store → see state
// Or console:
useGameStore.getState()  // current state
useGameStore.subscribe(console.log)  // log changes
```

### Performance
```bash
# Bundle analysis
pnpm run analyze

# Chrome DevTools → Performance tab → Record
# Look for: long tasks, GC spikes, draw calls > 100
```

---

## 🚢 Deployment

### GitHub Pages (Primary)
```bash
# Push to main → auto-deploy via GitHub Actions
git push origin main
# → https://<username>.github.io/tala-dragonchaser/
```

### Vercel (Backup)
```bash
# Connect repo to Vercel → auto-deploy on push
# → https://tala-dragonchaser.vercel.app/
```

### Local Production Preview
```bash
pnpm run build
pnpm run preview
# → http://localhost:4173
```

---

## 📚 Key Documentation

| File | Read When |
|------|-----------|
| `docs/TASKS.md` | Starting new task, checking dependencies |
| `docs/GDD.md` | Understanding gameplay, boss mechanics, world |
| `docs/TECH_SPEC.md` | Implementing systems, architecture decisions |
| `docs/PROJECT_STATUS.md` | Current progress, blockers, daily updates |

---

## ❓ Common Issues

| Problem | Solution |
|---------|----------|
| `pnpm install` fails | Delete `pnpm-lock.yaml`, `node_modules`, retry |
| TypeScript errors in Three.js types | `pnpm add -D @types/three` (if missing) |
| Rapier WASM not loading | Check `public/` has `rapier3d.wasm` (copied by vite plugin) |
| HMR not working | Restart dev server, check `vite.config.ts` `server.hmr` |
| Mobile touch not working | Ensure `touch-action: none` on canvas, test on real device |

---

## 🤝 Contributing

1. **Branch:** `feat/<task-id>-<short-desc>` or `fix/<issue>`
2. **Commit:** Conventional commits (`feat: add player dash`, `fix: camera jitter`)
3. **PR:** Target `main`, require: lint ✅, typecheck ✅, test ✅
4. **Review:** 1 approval minimum, resolve all conversations

---

## 🆘 Help

- **Docs:** Check `docs/` first
- **Discord:** [Project Discord] (TBD)
- **Issues:** GitHub Issues for bugs/tasks
- **Architecture Questions:** Check `TECH_SPEC.md`, then ask

---

*Welcome to the team. Let's build something legendary.* 🐉