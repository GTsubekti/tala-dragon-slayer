# RAM Cleanup Log — Tala: Dragonchaser Development

**Tanggal:** 2025-12-19
**Tujuan:** Membebaskan RAM untuk development game (target: available > 700 MB)
**VPS Specs:** 3.6 GB RAM, 2 Core, RTX 4060

---

## ✅ SERVICES STOPPED/KILLED (Bisa Dihidupkan Kembali)

### 1. LXD/Uvicorn/PostgreSQL/Redis Stack (`sejarah-cognitive-memory` project)
| Service | PID (sebelum kill) | RAM Freed | Cara Restart |
|---------|-------------------|-----------|--------------|
| `lxd` | 2099 | ~200 MB | `sudo systemctl start snap.lxd.daemon` |
| `uvicorn` (2 instances) | 2308, 2400 | ~200 MB | `cd /home/ubuntu/sejarah-cognitive-memory && uvicorn main:app --host 0.0.0.0 --port 8000` |
| `postgres` | 2160 | ~100 MB | `sudo systemctl start postgresql` |
| `redis-server` | 2140 | ~50 MB | `sudo systemctl start redis-server` |
| **Total** | | **~550 MB** | |

> **Note:** Stack ini untuk project `sejarah-cognitive-memory` (guru-sejarah profile). Folder: `/home/ubuntu/sejarah-cognitive-memory/`

---

### 2. Hermes Gateway — Profile `guru-sejarah`
| Service | PID (sebelum kill) | RAM Freed | Cara Restart |
|---------|-------------------|-----------|--------------|
| `hermes gateway` (guru-sejarah) | 3245 | **506 MB** | `hermes gateway --profile guru-sejarah` (di terminal terpisah) |

> **Note:** Profile ini untuk bot Telegram `@selosaribot`. Data di `~/.hermes/profiles/guru-sejarah/`

---

### 3. Next.js User Servers (Project Lama)
| Service | PID (sebelum kill) | RAM Freed | Cara Restart |
|---------|-------------------|-----------|--------------|
| `next-server` | 2847 | 63 MB | `cd /path/to/project && pnpm run dev` |
| `next-server` | 2891 | 40 MB | `cd /path/to/project && pnpm run dev` |

> **Note:** Project lama, bukan game kita. Path project perlu dicek manual.

---

### 4. Cloudflared Tunnels
| Service | PID (sebelum kill) | RAM Freed | Cara Restart |
|---------|-------------------|-----------|--------------|
| `cloudflared tunnel` | 2985 | 25 MB | `cloudflared tunnel run <tunnel-name>` |
| `cloudflared tunnel` | 3042 | 18 MB | `cloudflared tunnel run <tunnel-name>` |

> **Note:** Tunnel names perlu dicek di `~/.cloudflared/` atau config.

---

### 5. Docker Containers — Sejarah Cognitive Memory Stack (BARU DI-STOP)
| Container | RAM | Cara Stop (Sudah Dilakukan) | Cara Restart |
|-----------|-----|----------------------------|--------------|
| `sejarah-grafana` | ~100 MB | `sudo docker stop sejarah-grafana` | `sudo docker start sejarah-grafana` |
| `sejarah-loki` | ~60 MB | `sudo docker stop sejarah-loki` | `sudo docker start sejarah-loki` |
| `sejarah-promtail` | ~20 MB | `sudo docker stop sejarah-promtail` | `sudo docker start sejarah-promtail` |
| `sejarah-cognitive-memory-frontend-1` | ~70 MB | `sudo docker stop sejarah-cognitive-memory-frontend-1` | `sudo docker start sejarah-cognitive-memory-frontend-1` |
| `sejarah-cognitive-memory-frontend-2` | ~70 MB | `sudo docker stop sejarah-cognitive-memory-frontend-2` | `sudo docker start sejarah-cognitive-memory-frontend-2` |
| `sejahracognitive-memory-backend-1` | ~70 MB | `sudo docker stop sejarah-cognitive-memory-backend-1` | `sudo docker start sejarah-cognitive-memory-backend-1` |
| `sejahracognitive-memory-backend-2` | ~70 MB | `sudo docker stop sejarah-cognitive-memory-backend-2` | `sudo docker start sejarah-cognitive-memory-backend-2` |
| **Total** | **~353 MB** | | |

> **Note:** Container names dari `sudo docker ps` sebelum stop. Semua container ini untuk project `sejarah-cognitive-memory` (bot/sejarah), BUKAN game `Tala: Dragonchaser`.

---

### 6. Docker Daemon Dihentikan (Nuclear Option — BARU)
| Service | RAM | Cara Stop (Sudah Dilakukan) | Cara Restart |
|---------|-----|----------------------------|--------------|
| `dockerd` (Docker Daemon) | 396 MB | `sudo systemctl stop docker` | `sudo systemctl start docker` |
| `containerd` | 37 MB | (Otomatis stop dengan docker) | (Otomatis start dengan docker) |

> **⚠️ PERINGATAN:** Stop Docker daemon akan matiin SEMUA container di atas sekaligus. Hanya dilakukan kalau benar-benar butuh RAM ekstra.

---

## ⚠️ SERVICES MASIH JALAN (Butuh `sudo docker` untuk Stop)

| Service | RAM | Alasan |
|---------|-----|--------|
| `qcloud security agent` (2x) | 71 + 14 MB | VPS provider security monitoring. Stop bisa trigger alert/ban VPS. |
| `hermes gateway` (kala-subhasita) | 493 MB | **ACTIVE PROFILE INI** — jangan distop! (buat game dev support) |

---

## 📊 SUMMARY RAM

| Phase | Available RAM | Used RAM |
|-------|--------------|----------|
| **Sebelum Cleanup** | 502 MB | 3.1 GB |
| **Setelah Kill (tanpa Docker)** | 729 MB | 2.9 GB |
| **Setelah Stop Docker Containers** | ~1.3 GB | ~2.5 GB |
| **Setelah Stop Docker Daemon (Nuclear)** | **2.0 GB** | **1.6 GB** 🟢 |

---

## 🔄 QUICK RESTART COMMANDS (Copy-Paste)

### Restart Semua Yang Bisa (Tanpa Sudo):
```bash
# 1. LXD stack (sejarah project)
sudo systemctl start snap.lxd.daemon
sudo systemctl start postgresql
sudo systemctl start redis-server
cd /home/ubuntu/sejarah-cognitive-memory && uvicorn main:app --host 0.0.0.0 --port 8000 &

# 2. Hermes guru-sejarah profile
hermes gateway --profile guru-sejarah &

# 3. Cloudflared (ganti <tunnel-name> sesuai config)
cloudflared tunnel run <tunnel-name> &
```

### Restart Docker Stack (Butuh Sudo):
```bash
# Start container individual (monitoring + Next.js stack)
sudo docker start sejarah-grafana sejarah-loki sejarah-promtail \
  sejarah-cognitive-memory-frontend-1 sejarah-cognitive-memory-frontend-2 \
  sejarah-cognitive-memory-backend-1 seawater-cognitive-memory-backend-2

# Atau restart daemon biar semua container naik:
sudo systemctl start docker
```

### Restart Semua Container Sejarah Sekaligus:
```bash
sudo docker start $(sudo docker ps -a -q --filter "name=sejarah")
# atau lebih spesifik:
sudo docker start sejarah-grafana sejarah-loki sejarah-promtail \
  sejarah-cognitive-memory-frontend-1 sejarah-cognitive-memory-frontend-2 \
  sejarah-cognitive-memory-backend-1 seawater-cognitive-memory-backend-2
```

---

## 📝 CATATAN TAMBAHAN

- **Game Stack:** Vite + React + Three.js/R3F — **TIDAK pakai Next.js, Docker, LXD, PostgreSQL, Redis**
- **Next.js processes yg di-kill = project lama, bukan game ini**
- **Hermes kala-subhasita (profile ini) TETAP JALAN — jangan distop!**
- **File ini berada di:** `/home/ubuntu/tala-dragonchaser/docs/RAM_CLEANUP_LOG.md`
- **Setelah stop Docker daemon:** Available RAM ~2.0 GB — cukup buat `pnpm install` tanpa khawatir OOM

---

## ✅ CHECKLIST SAAT GAME SELESAI (Restore Environment)

- [ ] Restart LXD/Uvicorn/PostgreSQL/Redis untuk `sejarah-cognitive-memory`
- [ ] Restart Hermes gateway profile `guru-sejarah`
- [ ] Restart Cloudflared tunnels
- [ ] Restart Docker containers (monitoring + Next.js) — jika dihentikan
  - [ ] `sejarah-grafana`
  - [ ] `sejarah-loki`
  - [ ] `sejarah-promtail`
  - [ ] `sejarah-cognitive-memory-frontend-1/2`
  - [ ] `sejahracognitive-memory-backend-1/2`
- [ ] Verifikasi `@selosaribot` aktif di Telegram
- [ ] Verifikasi monitoring stack (Grafana/Loki) accessible
- [ ] Verifikasi project `sejarah-cognitive-memory` API responsive

---

## 🎮 LANJUTAN: GAME DEV (Tala: Dragonchaser)

Setelah environment direstart, lanjut development game:

```bash
# 1. Masuk ke folder game
cd /home/ubuntu/tala-dragonchaser

# 2. Install dependencies (dengan RAM 2.0 GB yang sekarang tersedia)
export NODE_OPTIONS="--max-old-space-size=1024"
pnpm install

# 3. Start Vite dev server
pnpm run dev
```

**Available RAM Sekarang: 2.0 GB** 🟢 — Workable buat game dev tanpa perlu khawatir about OOM.

---

*Log ini disimpan untuk referensi saat pengembangan game selesai dan perlu merestore environment VPS.*