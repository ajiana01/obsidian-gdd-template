---
type: dashboard
project: "[Nama Game]"
status: pre-production
tags:
  - gdd/moc
---

# Game Design Document — [Nama Game]

> [!info] Cara Menggunakan Vault Ini di Obsidian
> 1. Buka `00 - Dashboard` sebagai titik awal navigasi seluruh GDD.
> 2. Untuk menambah dokumen baru (Mechanic, Character, Level, dll.), buat note baru di folder terkait lalu tekan `Ctrl/Cmd + P` → **Templates: Insert template** → pilih dari `_Templates/`.
> 3. Folder `_Assets/` otomatis menjadi tempat penyimpanan gambar, sketsa, dan diagram.
> 4. Gunakan tag `#gdd/*` dan properti YAML (`status`, `pillar`) untuk memfilter dokumen lewat Search, Graph View, atau plugin seperti Dataview/Bases.

---

## Peta Dokumen (Table of Contents)

### 01 — Core Concept
- [[01.1 - High Concept & Vision]] — Elevator pitch, genre, hook utama, dan emotional target.
- [[01.2 - Design Pillars]] — 3–5 prinsip utama penentu keputusan desain.
- [[01.3 - Target Audience & Platform]] — Profil pemain, platform target, dan aksesibilitas.

### 02 — Gameplay & Mechanics
- [[02.1 - Core Gameplay Loop]] — Loop mikro, meso, dan makro beserta diagram alurnya.
- [[02.2 - Controls & Camera]] — Skema kontrol, perspektif kamera, dan game feel.
- **Systems:** Simpan detail mekanik di `02 - Gameplay & Mechanics/Systems/` memakai `[[TPL - Mechanic]]`.

### 03 — World & Narrative
- [[03.1 - Story & Themes]] — Premis, tema sentral, dan struktur naratif.
- [[03.2 - World & Setting]] — Aturan dunia, atmosfer, dan lore dasar.
- **Characters:** `03 - World & Narrative/Characters/` (`[[TPL - Character]]`)
- **Locations:** `03 - World & Narrative/Locations/` (`[[TPL - Location]]`)
- **Items:** `03 - World & Narrative/Items/` (`[[TPL - Item]]`)

### 04 — Levels & Progression
- [[04.1 - Progression & Pacing]] — Kurva kesulitan, pacing emosi, dan struktur chapter.
- **Levels:** `04 - Levels & Progression/Levels/` (`[[TPL - Level]]`)

### 05 — Art, Audio & UI
- [[05.1 - Art Direction]] — Gaya visual, palet warna, lighting, dan moodboard.
- [[05.2 - Audio & Sound Design]] — Musik adaptif, SFX, ambience, dan keheningan.
- [[05.3 - UI & UX Flow]] — Arsitektur menu, HUD, dan diegetic cues.
- **UI Screens:** `05 - Art, Audio & UI/UI Screens/` (`[[TPL - UI Screen]]`)

### 06 — Technical & Production
- [[06.1 - Tech Stack & Architecture]] — Engine, sistem inti, dan pipeline aset.
- [[06.2 - Scope & Milestones]] — MVP/Vertical Slice, batasan scope, dan target rilis.
- [[06.3 - Playtesting & Feedback Log]] — Panduan playtest & indeks sesi di `Playtests/`.

### 07 — References & Brainstorming
- [[07.1 - Inspiration & Competitors]] — Referensi game, film, buku, atau pengalaman nyata.
- [[07.2 - Idea Backlog]] — Tempat menampung ide mentah sebelum masuk ke GDD resmi.

---

## Ringkasan Cepat Proyek
| Field | Nilai |
| :--- | :--- |
| **Judul Kerja** | *[Nama Game]* |
| **Genre** | *Isi genre (mis. Psychological Narrative / Survival / Puzzle)* |
| **Platform Target** | *PC / Web / Mobile / Console* |
| **Engine** | *Godot / Unity / Unreal / Lainnya* |
| **Fase Saat Ini** | Concept & Pre-Production |

## Daftar Template (`_Templates/`)
- [[TPL - GDD Page]] — Halaman GDD umum
- [[TPL - Mechanic]] — Spesifikasi mekanik & balancing
- [[TPL - Character]] — Profil & arc karakter
- [[TPL - Level]] — Layout, pacing beat, dan checklist level
- [[TPL - Location]] — Deskripsi lingkungan & soundscape
- [[TPL - Item]] — Fungsi & lore item
- [[TPL - UI Screen]] — Wireframe & navigasi layar UI
- [[TPL - Playtest Log]] — Catatan hasil uji coba
- [[TPL - Devlog]] — Catatan harian & keputusan desain
