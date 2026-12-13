<div align="center">

# 🎬 AI Ultimate Editor — Behind The Scenes: *"Kantor Baru Claude AI"*

**Cara aku ngedit video 4-layer 3D + ganti ruangan virtual + *plot twist laser peel* — 100% lokal, gratis, dan dibangun sebagai kode.**

[![Live Interactive Breakdown](https://img.shields.io/badge/Live_Interactive_Page-GitHub_Pages-38BDF8?style=for-the-badge&logo=github)](https://mayunngrh.github.io/ai_ultimate_editor/)
[![Stack](https://img.shields.io/badge/Stack-MatAnyone_2_%2B_Remotion_%2B_FFmpeg-0EA5E9?style=for-the-badge)](#tools--kegunaannya)
[![Cost](https://img.shields.io/badge/Biaya_API-100%25_Gratis_%26_Lokal-10B981?style=for-the-badge)](#kenapa-100-lokal--gratis)

<br/>

<img src="assets/preview.gif" width="320" alt="Preview Kantor Baru Claude AI"/>

*Terinspirasi dari breakdown `@viashaan`, di-upgrade total dengan **MatAnyone 2 + PyMatting** (tanpa Beeble berbayar) agar berjalan 100% lokal di Apple Silicon.*

</div>

---

![Before and After](assets/cards/01-before-after.jpg)

Aku cuma merekam **1 take** di kamar tidur (gorden garis-garis, lampu ungu, dan keyboard gaming di pojok meja). **AI yang mengerjakan sisanya**: bikin kantor biru eksekutif yang belum pernah ada, motong tubuhku dari 654 frame, nyamain arah cahaya, nyelipin teks 3D di belakang kepala, menyinkronkan 33 efek suara ke *waveform*, sampai merobek kantor virtualnya balik ke kamar asli pas *"tapi boong!"*.

---

## 🛠️ Tools & Kegunaannya

Semua proses berjalan **100% gratis dan lokal** di Mac (Apple Silicon MPS) tanpa langganan *cloud* video AI:

| Layer / Tahap | Tool yang Dipakai | Kegunaan Spesifik |
|---|---|---|
| **1. AI Director & Orchestrator** | **Google Antigravity** | Merancang *cutlist*, menulis seluruh skrip Python/TypeScript, mengecek frame hasil render secara visual (*QA*), dan menggabungkan *pipeline*. |
| **2. Virtual Room Generator** | **Gemini Image (`Nano Banana`)** | Membuat *plate* kantor eksekutif biru `9:16` yang arah jendela kanan & sudut mejanya disesuaikan persis dengan cahaya asli di wajahku. |
| **3. Video Alpha Matting** | **MatAnyone 2** + **BiRefNet-portrait** | `BiRefNet` bikin *seed mask* Frame 0, lalu **MatAnyone 2** (CVPR 2026) menjaga *alpha matte* 654 frame tetap stabil, halus di rambut, dan bebas *flicker*. |
| **4. Anti-Halo & Relighting** | **PyMatting** + **OpenCV / NumPy** | Membersihkan sisa warna gorden krem di piksel tepi semi-transparan (*Foreground Color Decontamination*), lalu memberi *grade* biru safir + *cyan rim light-wrap*. |
| **5. Speech & Syllable Sync** | **Faster-Whisper (`large-v3-turbo`)** + **SciPy RMS** | Transkripsi kata Bahasa Indonesia, lalu menggeser setiap timestamp ke onset gelombang suara (`10ms RMS`) supaya teks muncul tepat di suku kata pertama. |
| **6. 4-Layer 3D Motion Graphics** | **Remotion (React + TypeScript)** | Merender 2 pass *ProRes 4444 Alpha* (`ClaudeBack` & `ClaudeFront`) dengan 3D *camera parallax*, tipografi 2-font, *DOF blur*, dan *SVG laser peel*. |
| **7. Audio Mix & Dual Export** | **FFmpeg** (`libx264` / `libx265` / `lut3d`) | Normalisasi suara `-16 LUFS`, *EQ ducking* + *silence drop* pada BGM, mixing **33 Micro-SFX**, serta export **Rec.709 SDR** & **10-bit HLG HDR**. |

---

## 📸 Step-by-Step Behind The Scenes

### Step 1 · Virtual Room & Directional Relighting
![Step 1 - Virtual Room & Relighting](assets/cards/02-room.jpg)

Kalau cuma menempel subjek dari kamar hangat ke ruangan biru gelap, hasilnya pasti kelihatan kayak *green-screen* palsu. Jadi ada **3 trik wajib** yang dikerjakan di tahap ini:
1. **Cocokkan arah cahaya sebelum generate ruangan:** Footage asliku punya *rim light* kebiruan di sisi kanan rambut, jadi kantor virtualnya didesain punya **jendela kota senja + LED cove di kanan**.
2. **Warping meja depan (`fg-desk.png`):** Di video asli ada keyboard gaming di kanan bawah yang memotong pinggang. Kita *perspective-warp* meja gelap kantor baru di posisi diagonal yang sama supaya tubuh tetap terlihat duduk natural di balik meja.
3. **Sapphire Relighting + Cyan Light-Wrap:** Warna ungu/magenta berlebih di rambut dinetralkan, midtone didinginkan ke nuansa *sapphire blue*, lalu tepi bahu dan rambut diberi pendaran cahaya dari *blur* ruangan biru (`14px` *screen blend*).

---

### Step 2 · Video Matting (MatAnyone 2 + PyMatting Color Decontamination)
![Step 2 - Cutout](assets/cards/03-cutout.jpg)

Shaan awalnya pakai **BiRefNet** saja. Masalahnya di video dengan gerakan tangan cepat, model foto per-frame seperti BiRefNet gampang bikin **jari bolong saat kena *motion blur*** dan ninggalin **halo putih/krem** di pinggir jas hitam.

Solusinya di proyek ini aku pakai *pipeline* 3 tahap:
1. **BiRefNet-portrait** (`fp32` MPS) dipakai sebagai *seed mask* yang tajam di Frame 0 + `2×` *Hand-ROI refinement* untuk gestur cepat.
2. **MatAnyone 2** memproses seluruh 654 frame dengan *temporal memory* sehingga batas rambut, kacamata, dan bahu jas konsisten dari frame ke frame.
3. **PyMatting (`estimate_foreground_ml`)** menghitung ulang warna asli subjek di zona piksel semi-transparan (`0.01 < alpha < 0.985`), menyapu bersih sisa warna gorden terang sebelum ditempel ke kantor biru.

---

### Step 3 · Syllable-Accurate Timing (Faster-Whisper + 10ms RMS Snap)
![Step 3 - Timing](assets/cards/04-timing.jpg)

Whisper memang pintar menebak kata, tapi timestamp awalnya sering **meleset ~0.08–0.12 detik lebih cepat** sebelum suara benar-benar keluar. Di video 30fps, telat atau kecepatan 3 frame saja langsung terasa "nggak nyambung".

Makanya semua kata hasil **Faster-Whisper `large-v3-turbo`** langsung dicek ulang melawan **energi RMS 10ms pada waveform audio** (`voice-norm.wav`) supaya setiap hero word (`TEKNOLOGI`, `CLAUDE`, `KANTOR BARU`, `LUAR BIASA`, `BOONG!`, `HASIL AI`, `WEBINAR`) meledak tepat di frame suku kata pertama.

---

### Step 4 · The 4-Layer 3D Stack (Remotion + FFmpeg)
![Step 4 - 4-Layer 3D Stack](assets/cards/05-layers.jpg)

Rahasia utama efek *"teks beneran ada di dalam ruangan"* bukan sekadar menaruh teks di belakang kepala, melainkan membagi frame menjadi **4 kedalaman layer dengan kecepatan *parallax* kamera berbeda**:

- **`Z0` · Ruangan (`0.94×`):** Kantor biru hidup dengan *breathing cove light*, 14 partikel *dust bokeh*, dan logo starburst Claude yang di-*blur* tipis (`2.1px`) seolah diambil dengan lensa `f/1.8`.
- **`Z1` · Teks Belakang Kepala (`0.98×`):** Huruf kapital **`Anton`** (atau `Instrument Serif Italic` untuk *"luar biasa."*) diposisikan otomatis memakai data tracking puncak kepala (`medianHeadTopY = 582px`) agar ~30% bagian bawah huruf tertutup rambut.
- **`Z2` · Subjek (`1.00×`):** Video Mayun yang sudah di-matte dan di-*relight*.
- **`Z3` · Caption Depan & Meja (`1.04×`):** Tipografi editorial 2-font (`Inter Bold` + `Instrument Serif Italic`) yang bergerak sedikit lebih cepat dari tubuh, menciptakan ilusi kedalaman ruang 3D nyata.

---

### Step 5 · Sound Design & Silence Drop (33 Micro-SFX)
![Step 5 - Sound Design](assets/cards/06-sound.jpg)

Audio dirakit terprogram di Python (`mix_audio.py`) lewat FFmpeg:
1. **Voice:** 2-Pass EBU R128 `-16 LUFS` + *High-Pass* `80Hz` (dengan *headroom* `-3dB` agar tidak pernah *clipping*).
2. **BGM + Dead Silence Drop:** *Despicable Me Instrumental* dipotong di frekuensi vokal `2.4kHz` (`-4dB`), lalu **dimatikan total (`volume=0`) selama `2.38 detik` (`12.38s–14.76s`)** tepat saat ucapan *"Tapi... tapi boong!"* biar *plot twist*-nya menampar.
3. **33 Micro-SFX Tersinkron:** Kombinasi `sub-impact`, `word-hit`, `tick-wood`, `glow-shimmer` (saat jas dibuka pamer kaos Claude), dan `air-whoosh-fast` (saat laser mengoyak kantor virtual).

---

### Step 6 · Camera Choreography & Diagonal Cyan Laser Peel
![Step 6 - Camera & Twist](assets/cards/07-camera-and-twist.jpg)

- **`00:00.00 – 00:03.02` (Full-Face Close-Up):** Kamera masuk `2.48× → 2.60×` ke ekspresi wajah (dengan *DOF blur* lembut di dinding belakang) untuk *hook* *"Puja Teknologi Masa Kini!"*.
- **`00:03.02 – 00:03.96` (C2-Continuous Ease-In-Ease-Out):** Kamera *zoom out* super mulus menggunakan satu rumus kosinus kontinu tanpa *frame jump* membuka keseluruhan kantor biru tepat saat *"Akhirnya, Claude mensponsori aku!"*.
- **`00:14.07` (`Frame 422–438`, Diagonal Laser Peel):** Sinar laser *electric-cyan* SVG menyapu diagonal dari kiri-atas ke kanan-bawah, mengelupas kantor biru dan *relighting*-nya sekaligus untuk membuka kamar gorden asli secara dramatis.

---

## 📋 Copy Master Prompt-nya

Mau coba bikin versi videomu sendiri pakai **AI Coding Agent**? Buka halaman interaktif [**GitHub Pages**](https://mayunngrh.github.io/ai_ultimate_editor/) untuk tombol **1-Click Copy**, atau ambil langsung dari [prompts/MASTER_PROMPT.md](prompts/MASTER_PROMPT.md).

---

## 📁 Struktur Repo

```text
ai_ultimate_editor/
├── README.md                        # Breakdown visual step-by-step (dokumen ini)
├── docs/
│   └── index.html                   # Halaman web interaktif GitHub Pages (Before/After slider + Copy Prompt)
├── prompts/
│   └── MASTER_PROMPT.md             # Master prompt siap pakai (100% stack lokal & gratis)
└── assets/
    ├── preview.gif                  # Cuplikan animasi hasil akhir
    ├── cards/                       # 7 poster visual behind-the-scenes (1600×1120)
    └── media/                       # Video demo web (720p) & frame Before/After untuk slider
```

---

<div align="center">

Dibuat oleh **Ngurah Mayun** ([@ngurahmayun_code](https://instagram.com/ngurahmayun_code)) untuk **Puja Teknologi Masa Kini** · Opener **Webinar Dunia Coding #147**
<br/>
Inspirasi format breakdown: Shaan Johari ([@viashaan](https://x.com/viashaan))

</div>
