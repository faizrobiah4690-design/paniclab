# PanicLab — Open-Source Bilingual Panic Attack & Panic Disorder Playbook (EN / MS)

An evidence-based, privacy-first interactive Progressive Web App ([paniclab.pages.dev](https://paniclab.pages.dev)) designed for patients, families, and clinicians — combining an instant `?sos=1` panic relief toolkit (breathing pacers, 60-second coping cards, 5-4-3-2-1 grounding, 999 cardiac red-flag triage, and clinician summary export) with 8 interactive chapters aligned with **DSM-5-TR**, **WHO ICD-11 (`6B01`)**, **NICE CG113**, **WFSBP v3**, and **Barlow & Craske** protocols.

- **Live Demo:** https://paniclab.pages.dev
- **Architecture:** Zero-dependency vanilla JS/HTML/CSS PWA, offline-ready, 100% client-side local storage with zero telemetry
- **License:** [MIT](./LICENSE)

---
# PanicLab — Panduan Pintar, Visual & Bantuan Serangan Panik (Panic Attack & Panic Disorder Playbook)

Aplikasi web playbook interaktif dwibahasa (**Bahasa Melayu Semula Jadi & English**) dengan **3 Lensa Paparan (`🫂 Saya` | `👨‍👩‍👧 Keluarga` | `🩺 Klinikal`)** dan sokongan **PWA (`manifest.json` + pintasan terus `?sos=1`)** untuk membantu pesakit, pasangan/ahli keluarga, rakan sekerja, dan pengamal kesihatan menguruskan serangan panik secara tenang, selamat, dan berasaskan bukti perubatan terkini.

## Modul & Naik Taraf Utama
1. **Modal SOS Pertolongan Pantas (`🆘 Sedang Kena Panic Attack?`)**
   - **4 Pilihan Rentak Nafas**: `😮‍💨 6-4-2 Hembus Dulu` (kosongkan dada), `🌿 3-4 Lembut (Tanpa Tahan)` (mesra sesak nafas/ibu hamil/asma), `🌊 4-2-6 Klasik`, dan `🔲 4-4-4-4 Kotak` lengkap dengan getaran haptik & nada lembut.
   - **8+1 Coping Card 60 Saat**: 8 senario harian (Jem Jalan Raya, Lebuhraya/Jambatan, Pasar Raya, Saf Masjid/Solat, Lif/LRT, Kapal Terbang, Mesyuarat/Exam, Terjaga 3 Pagi) + **pembina `✍️ Kad Saya`** peribadi dengan pengawal had baca maksimum 2 kali.
   - **Grounding 5-4-3-2-1 Interaktif & Pemasa 20s Pek Sejuk (*Dive Reflex*)** dengan bar kemajuan visual & nota keselamatan.
   - **Saringan Kecemasan Jantung 999 (30 Saat)** & butang dail terus 1-klik (`999`, `HEAL 15555`, `Befrienders 24j`).
   - **Penjana Ringkasan Doktor / Klinik Kesihatan (RM1) / MENTARI** dengan suis bahasa bebas (`🇲🇾 Nota BM` | `🇬🇧 English Untuk Doktor`).
2. **Bab 1: Perbezaan Jelas & Simulator Langsung Badan-Otak** — Membezakan *Panic Attack* (~13%) lwn *Panic Disorder* (1–4%, ICD-11 `6B01`) lwn *Agoraphobia*, simulasi langsung gelombang adrenalin/CO₂ & peta 6 organ interaktif (auto-henti apabila di luar skrin untuk jimat bateri).
3. **Bab 2: Saringan 13 Simptom DSM-5-TR (Kriteria A–D) & Jadual Panik lwn Keresahan lwn Jantung (ACS)** — Lengkap dengan reka bentuk kad bertindih mesra skrin telefon kecil.
4. **Bab 3: Kalkulator Kafein Tulen, Pencetus Bukan Kafein & 4 Soalan Paling Kerap Di Klinik Malaysia** — Mengira beban kafein harian (Klevebrant & Frick, 2022), ubat selesema/vape/inhaler, 4 perangkap *Safety Behaviors*, serta laci khusus **Gastrik/GERD ('Angin Naik Dada')**, **Adrenaline Hangover (lembik selepas serangan)**, **Terjaga 3 Pagi**, dan **Hormon Haid/PMDD, Zat Besi Rendah & POTS**.
5. **Bab 4: Pelan Dua Fasa (*Coping Card* Semasa Puncak lwn *Thought Record* Selepas Reda)** — 4 salah anggap biasa, Kalkulator Kadar Ralat Sejarah, dan Borang *Thought Record* 10 Langkah boleh lipat.
6. **Bab 5: Makmal 9 Latihan *Interoceptive Exposure* & Tangga Ketakutan Berperingkat (Barlow & Craske / Michelle Craske)** — Pantang larang kesihatan lengkap, peraturan sifar *Safety Behavior*, cabaran +15s, dan rekod skor SUDS sebenar selepas latihan (`🎓 Lulus ≤20`).
7. **Bab 6: Panduan Ubat Berperingkat & 4 Kumpulan Khas** — SSRI/SNRI barisan pertama, had jambatan singkat Benzodiazepin, serta penjagaan Kanak-Kanak/Remaja, **Ibu Hamil & Menyusu**, Warga Emas (had dos QTc & risiko jatuh), dan Pemulihan Kerjaya/Pemanduan.
8. **Bab 7 & 8: 3 Tonggak Sokongan Keluarga, 3 Analogi Harian, Kuiz 7 Situasi Sebenar & Laluan Klinik Kesihatan KKM → MENTARI**.

## Menjalankan Secara Lokal & Deployment
- Buka `index.html` terus menggunakan mana-mana pelayar web moden di komputer atau telefon pintar.
- Disambungkan secara automatik melalui **Cloudflare Pages CI/CD** (`faizrobiah4690-design/paniclab`, cawangan `main`, `https://paniclab.pages.dev`).

## Rujukan & Penafian Perubatan
Diselaraskan mengikut **DSM-5-TR (APA, 2022)**, **WHO ICD-11 (`MB23.H` / `6B01`)**, **Barlow & Craske (*MAP-5 / PCT*)**, **Michelle Craske (*Inhibitory Learning*)**, **David M. Clark (1986)**, **NICE CG113**, **WFSBP v3 (Bandelow et al., 2023)**, **Cochrane NMA (Guaiana et al., 2023)**, **Papola et al. (2022/2023)**, **BMJ Review (2026)**, **Eide et al. B4DT (2025)**, **Klevebrant & Frick (2022)**, serta saluran rasmi **KKM (`999`, `HEAL 15555`, Klinik Kesihatan & MENTARI)**.

> **Penafian Undang-Undang & Perubatan:** Aplikasi ini disediakan khusus untuk pendidikan kesihatan awam, bantuan penenang kendiri, dan persediaan temu janji klinik. Semua nota peribadi hanya disimpan di dalam pelayar peranti anda sendiri. Ia **bukan** alat diagnosis rasmi, tidak menggantikan pemeriksaan ECG/darah doktor, dan bukan preskripsi ubat. Hubungi **999** segera bagi sebarang tanda kecemasan perubatan.
