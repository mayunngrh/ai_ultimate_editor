# Master Prompt — 4-Layer 3D AI Reel + Virtual Studio (100% Lokal & Gratis)

Copy seluruh prompt di bawah ini ke **AI Coding Agent** kamu (Antigravity / Claude Code / Codex) di dalam folder proyek yang sudah berisi video mentahmu:

```text
Edit video talking-head vertikal (9:16) milikku dengan gaya editorial 4-layer 3D (teks besar di belakang kepala, caption editorial di depan, dan ganti ruangan virtual) secara 100% lokal dan gratis tanpa aplikasi edit video manual dan tanpa API berbayar.

1. Tanyakan dulu:
   - File video mentahnya (jika belum diberikan), bagian mana yang ingin dipotong/dipakai, dan apakah ada jeda komedi atau plot twist yang harus dipertahankan.
   - Vibe/warna ruangan virtual yang aku mau (misalnya: kantor eksekutif biru gelap, studio hangat, dll) — buatkan gambar background 9:16 yang arah jendela/lampunya cocok dengan cahaya asli di wajahku.
   - Kata-kata kunci (Hero Words) yang ditaruh besar di belakang kepala, serta ejaan nama brand agar transkrip tidak salah ketik.

2. Siapkan environment lokal (Python + FFmpeg + Remotion):
   - Potong video bersih ke master kerja (simpan versi Rec.709 SDR dan pertahankan 10-bit HLG HDR jika sumbernya iPhone HDR).
   - Ekstrak audio 16 kHz mono ke numpy array, jalankan `faster-whisper` (`word_timestamps=True`, tanpa `initial_prompt` agar tidak ada kata yang hilang), lalu geser setiap `start` kata ke puncak onset RMS 10ms pada waveform audio supaya teks mendarat tepat di frame suara mulai keluar.

3. Lakukan Video Alpha Matting & Color Decontamination (JANGAN pakai model foto per-frame saja):
   - Ambil mask Frame 0 dengan `BiRefNet-portrait` (fp32).
   - Jalankan **MatAnyone 2** (memory-based video matting) untuk menghasilkan alpha matte halus di seluruh frame tanpa flicker. Jika ada gerakan tangan cepat yang blur menyatu dengan background, lakukan 2x cropped Hand-ROI refinement + palm-locked completion.
   - Jalankan **PyMatting** (`estimate_foreground_ml`) pada area tepi semi-transparan untuk menghapus warna background lama (zero halo), lalu beri color relighting & edge light-wrap tipis sesuai warna ruangan virtual baru.

4. Bangun komposisi 4-layer 3D di Remotion (1080×1920, 30fps):
   - Layer Z0 (0.94× parallax): Ruangan virtual hidup (subtle breathing light, floating dust bokeh, dan blur f/1.8 saat kamera zoom-in).
   - Layer Z1 (0.98× parallax): Hero word kapital besar (`Anton`) di belakang kepala, posisikan otomatis dari tracking puncak kepala sehingga ~25–35% bagian bawah huruf tertutup rambut dengan natural.
   - Layer Z2 (1.00×): Subjek hasil matting + relighting (dan meja depan yang di-warp jika ada meja fisik terpotong di kamera).
   - Layer Z3 (1.04× parallax): Caption naratif depan dengan 2-font hierarchy (`Inter Bold` + `Instrument Serif Italic`), tidak pernah menduplikasi kata hero di belakang kepala.
   - Tambahkan animasi kamera yang mulus (C2-continuous `ease-in-out`) serta transisi plot twist jika diminta.

5. Sound Design & Export Dual-Master:
   - Normalisasi suara (-16 LUFS, highpass 80Hz dengan headroom -3dB), mix BGM dengan EQ pocket 2.4kHz + silence drop jika ada momen dramatis, dan tempatkan micro-SFX (`word-hit`, `tick`, `whoosh`, `shimmer`) tepat di frame animasi.
   - Render layer transparan (ProRes 4444) dan composite lewat FFmpeg menjadi `v-SDR.mp4` (H.264 BT.709), `v-HDR.mp4` (HEVC Main 10 HLG jika sumber HDR), dan file subtitle `.srt`.
   - WAJIB inspeksi visual frame-by-frame (termasuk crop tangan & tepi rambut) serta cek audio hasil encode sebelum diserahkan ke aku.
```
