# PSP 2000 CFW Guide (OFW / Legacy CFW → ARK-4)

![Device](https://img.shields.io/badge/Device-PSP%202000-blue)
![CFW](https://img.shields.io/badge/CFW-ARK--4-green)
![Firmware](https://img.shields.io/badge/Firmware-6.60%20%2F%206.61-lightgrey)
![Method](https://img.shields.io/badge/Transfer-Card%20Reader-orange)

**Language:** [English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

---

## English

A universal guide to install ARK-4 CFW on the PSP 2000, whether starting from a **clean OFW** or an **existing legacy CFW** (ME, PRO, older ARK-4, etc). Done via card reader (no PSP USB data cable required).

### Table of Contents

- [Requirements](#requirements)
- [Step 0 — Check Current State](#step-0--check-current-state)
- [Step 1 — Remove Old CFW](#step-1--remove-old-cfw)
- [Step 2 — Install ARK-4](#step-2--install-ark-4)
- [Switching from Another CFW to ARK-4](#switching-from-another-cfw-to-ark-4)
- [Safety Notes](#safety-notes)

### Requirements

Prepare the following on your Memory Stick / card reader — upload `ARK_01234`, `ARK_Loader`, and `ChronoSwitch` as folders to your repo; the OFW firmware is too large to host directly, so link to it instead:

```
CFW/
├── EBOOT.PBP        → download from the link below, place in PSP/GAME/UPDATE/
├── ARK_01234/       → place in PSP/SAVEDATA/
├── ARK_Loader/       → place in PSP/GAME/
└── ChronoSwitch/       → place in PSP/GAME/
```

| Folder / File | Purpose |
|---|---|
| `ChronoSwitch` | Removes permanent legacy CFW, restores clean OFW |
| Official OFW firmware | Download [6.61 for 1000/2000/3000/Street](https://archive.org/download/psp_ofw_firmwares/PSP/661.PBP), rename to `EBOOT.PBP` |
| `ARK_01234` + `ARK_Loader` | ARK-4 installation package |

A Memory Stick Pro Duo card reader (or microSD + M2 adapter) is used to transfer files from PC to Memory Stick.

### Step 0 — Check Current State

Turn on the PSP → `Settings` → `System Settings` → `System Information` → check the **System Software** line.

| State | Action |
|---|---|
| Plain version, e.g. `6.60` / `6.61` | PSP is on **clean OFW** → skip to [Step 2](#step-2--install-ark-4) |
| Has a suffix, e.g. `ME-1.8`, `PRO-C2`, `ARK 4.xx` | PSP **already has a CFW** (usually permanent) → do [Step 1](#step-1--remove-old-cfw) first |

### Step 1 — Remove Old CFW

> Skip this step if the PSP is already on clean OFW.

A permanently installed CFW will always boot first and cause new CFW installs to fail or get overwritten. Remove it first using Chronoswitch:

1. Extract **ChronoSwitch** onto the Memory Stick — this creates the folder `PSP/GAME/Chronoswitch/EBOOT.PBP`.
2. Download the **OFW firmware file** from the link above, rename it to `EBOOT.PBP`.
3. Place that file in `PSP/GAME/UPDATE/` on the Memory Stick.
4. Insert the Memory Stick into the PSP, run **Chronoswitch** from the Game menu, confirm with X.
5. The PSP restarts into the official Sony update installer screen (blue background) — follow it through to completion. **Do not** remove the Memory Stick or power off the PSP during this process.
6. Check System Information again — it should show a plain OFW version with no CFW suffix.

### Step 2 — Install ARK-4

1. Copy the following folders to the Memory Stick:
   - `ARK_01234` → `PSP/SAVEDATA/`
   - `ARK_Loader` → `PSP/GAME/`
   - `ARK_cIPL` (if present, usually inside the `PSP/GAME/` folder in the ARK4 zip) → `PSP/GAME/` as well, used later to make it permanent.
2. Insert the Memory Stick into the PSP, run **ARK Loader** from `Game` → `Memory Stick`. The PSP restarts into ARK-4 (temporary/live).
3. Check System Information → should read `ARK 4.xx.xx Live`.
4. Run **ARK cIPL** → press X to install, making it permanent.
5. Restart the PSP without running anything — check System Information again; if it still shows ARK-4, the permanent install succeeded.

### Switching from Another CFW to ARK-4

Since CFW is usually installed permanently, the process to **switch any CFW to ARK-4** is always the same:

```
Old CFW active → Step 1 (Chronoswitch, restore clean OFW) → Step 2 (install ARK-4)
```

### Safety Notes

- Always back up save data/games before flashing firmware.
- Make sure the PSP battery is sufficiently charged (>50%) before running Chronoswitch or a CFW install — don't let it die mid-process.
- Always safely eject the card reader ("Safely Remove Hardware") before disconnecting from the PC.

---

## Bahasa Indonesia

Panduan universal instalasi CFW ARK-4 untuk PSP 2000, berlaku baik posisi awal masih **OFW polos** maupun sudah ada **CFW lama** (ME, PRO, ARK-4 versi lama, dll). Dilakukan lewat card reader (tanpa kabel data USB PSP).

### Daftar Isi

- [Alat & Bahan](#alat--bahan)
- [Langkah 0 — Cek Posisi Awal](#langkah-0--cek-posisi-awal)
- [Langkah 1 — Bersihkan CFW Lama](#langkah-1--bersihkan-cfw-lama)
- [Langkah 2 — Instal ARK-4](#langkah-2--instal-ark-4)
- [Beralih dari CFW Lain ke ARK-4](#beralih-dari-cfw-lain-ke-ark-4)
- [Catatan Keamanan](#catatan-keamanan)

### Alat & Bahan

Siapkan berikut di Memory Stick / card reader — upload folder `ARK_01234`, `ARK_Loader`, dan `ChronoSwitch` ke repo; khusus firmware OFW ukurannya terlalu besar buat di-host langsung, jadi pakai link download aja:

```
CFW/
├── EBOOT.PBP        → download dari link di bawah, taruh di PSP/GAME/UPDATE/
├── ARK_01234/       → taruh di PSP/SAVEDATA/
├── ARK_Loader/       → taruh di PSP/GAME/
└── ChronoSwitch/       → taruh di PSP/GAME/
```

| Folder / File | Fungsi |
|---|---|
| `ChronoSwitch` | Hapus CFW permanen lama, balik ke OFW bersih |
| Firmware OFW resmi | Download [6.61 untuk 1000/2000/3000/Street](https://archive.org/download/psp_ofw_firmwares/PSP/661.PBP), rename jadi `EBOOT.PBP` |
| `ARK_01234` + `ARK_Loader` | Paket instalasi ARK-4 |

Card reader Memory Stick Pro Duo (atau microSD + adapter M2) dipakai untuk transfer file dari PC ke Memory Stick.

### Langkah 0 — Cek Posisi Awal

Nyalakan PSP → `Settings` → `System Settings` → `System Information` → lihat baris **System Software**.

| Kondisi | Tindakan |
|---|---|
| Tertulis polos, mis. `6.60` / `6.61` | PSP **OFW bersih** → lompat ke [Langkah 2](#langkah-2--instal-ark-4) |
| Tertulis embel-embel, mis. `ME-1.8`, `PRO-C2`, `ARK 4.xx` | PSP **sudah ada CFW** (biasanya permanen) → lewat [Langkah 1](#langkah-1--bersihkan-cfw-lama) dulu |

### Langkah 1 — Bersihkan CFW Lama

> Skip langkah ini kalau PSP sudah OFW bersih.

CFW yang terpasang permanen akan selalu boot duluan dan bikin instalasi CFW baru gagal/ketimpa balik. Solusinya, hapus dulu pakai Chronoswitch:

1. Extract **ChronoSwitch**, taruh di Memory Stick — hasilnya jadi folder `PSP/GAME/Chronoswitch/EBOOT.PBP`.
2. Download **firmware OFW** dari link di atas, rename jadi `EBOOT.PBP`.
3. Taruh file itu di folder `PSP/GAME/UPDATE/` pada Memory Stick.
4. Pasang Memory Stick ke PSP, jalankan **Chronoswitch** dari menu Game, konfirmasi dengan X.
5. PSP restart masuk layar instalasi update resmi Sony (background biru) — ikuti sampai selesai. **Jangan** cabut Memory Stick/matikan PSP di tengah proses.
6. Cek lagi System Information — harus tertulis versi OFW polos, tanpa embel-embel CFW.

### Langkah 2 — Instal ARK-4

1. Salin folder ke Memory Stick:
   - `ARK_01234` → `PSP/SAVEDATA/`
   - `ARK_Loader` → `PSP/GAME/`
   - `ARK_cIPL` (kalau ada, biasanya di dalam folder `PSP/GAME/` pada zip ARK4) → `PSP/GAME/` juga, dipakai nanti untuk permanen.
2. Pasang Memory Stick ke PSP, jalankan **ARK Loader** dari menu `Game` → `Memory Stick`. PSP restart, masuk ARK-4 (temporary/live).
3. Cek System Information → harus tertulis `ARK 4.xx.xx Live`.
4. Jalankan **ARK cIPL** → tekan X untuk instal, supaya permanen.
5. Restart PSP tanpa menjalankan apa pun, cek ulang System Information — kalau masih ARK-4, instalasi permanen berhasil.

### Beralih dari CFW Lain ke ARK-4

Karena CFW biasanya dipasang permanen, urutan untuk **ganti CFW apa pun ke ARK-4** selalu sama:

```
CFW lama aktif → Langkah 1 (Chronoswitch, balik ke OFW bersih) → Langkah 2 (instal ARK-4)
```

### Catatan Keamanan

- Selalu backup save data/game sebelum proses flashing firmware.
- Pastikan baterai PSP terisi cukup (>50%) sebelum menjalankan Chronoswitch atau instalasi CFW — jangan sampai mati di tengah proses.
- Selalu eject card reader dengan aman ("Safely Remove Hardware") sebelum cabut dari PC.
