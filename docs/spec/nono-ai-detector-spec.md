# Spec: nono-ai detector skill

Status: ready-for-agent · Tanggal: 2026-12-09 · Repo: `nono-ai` (GitHub publik, MIT)
Spec ini hanya untuk **skill detektor**. Skill humanizer akan punya spec sendiri di repo yang sama.

---

## Problem Statement

Saya menulis paper akademik dan butuh tahu seberapa "berbau AI" teks saya sebelum dikirim. Alat komersial (GPTZero, Turnitin, Grammarly) gelap: angkanya berubah tiap kali model mereka dilatih ulang, tidak bisa diaudit, dan salah tuduh tulisan manusia formal masih terjadi. Menilai teks pakai LLM langsung juga terbukti tidak bisa dipercaya (AUROC 0,591 dan salah tuduh 89% tulisan manusia pada kasus untell). Yang saya butuhkan: detektor sendiri yang angkanya deterministik, bisa diuji, jujur soal kelemahannya, dan gratis — dalam bentuk skill yang bisa saya panggil saat menulis paper.

## Solution

Repo open-source `nono-ai` berisi skill detektor berbentuk:

- **Script Python deterministik** yang menilai satu input teks — file utuh, satu paragraf tempelan, atau pipe — dan mengeluarkan JSON (skor, band, bukti, peringatan). Skor SELALU lahir dari script — agent AI hanya menjalankan, membaca, dan menjelaskan.
- **Harness uji + kalibrasi** yang mengukur performa di dataset berlabel, menghitung ambang dari kuantil skor teks manusia, dan membekukannya.
- **Skill markdown** sebagai pembungkus tipis: aturan bagaimana agent memakai script tanpa pernah menaksir skor sendiri.

Penilaian memakai 3 tier: (1) sinyal statistik/stilometri murah, (2) checkpoint detektor pretrained open-source dengan ambang dikalibrasi ulang, (3) metode zero-shot Fast-DetectGPT dengan model conditioning kecil. Semua berjalan di CPU Windows tanpa internet setelah unduhan awal.

## User Stories

1. Sebagai penulis paper, saya ingin menjalankan satu perintah pada file draft saya, sehingga saya dapat skor AI-ness dalam hitungan detik tanpa internet.
2. Sebagai penulis paper, saya ingin hasil dalam bentuk JSON terstruktur, sehingga angkanya bisa saya catat, bandingkan antar revisi, dan audit ulang kapan pun.
3. Sebagai penulis paper, saya ingin skor yang identik setiap kali file yang sama dijalankan ulang, sehingga revisi saya bisa dibandingkan secara adil.
4. Sebagai penulis paper, saya ingin band verdict (human / ragu / ai), sehingga saya tidak mengambil keputusan dari angka mentah yang borderline.
5. Sebagai penulis paper, saya ingin daftar sitasi, daftar pustaka, kode, dan tabel TIDAK ikut dinilai, sehingga gaya sitasi saya tidak memicu salah tuduh.
6. Sebagai penulis paper, saya ingin per-sentence score untuk bagian yang ditandai AI, sehingga saya tahu kalimat mana yang perlu ditulis ulang.
7. Sebagai penulis paper, saya ingin bukti (nilai fitur per sinyal) dalam output, sehingga saya paham kenapa skor itu keluar.
8. Sebagai penulis paper, saya ingin teks < 150 kata otomatis masuk band "ragu", sehingga tidak salah tuduh pada abstrak pendek.
9. Sebagai penulis paper, saya ingin dokumen campuran manusia+AI dilaporkan persentase AI-nya, sehingga saya tahu seberapa banyak bagian yang mencurigakan.
10. Sebagai penulis paper, saya ingin peringatan eksplisit jika ada karakter trik (zero-width, homoglyph) di teks saya, sehingga saya tahu input tidak bersih.
11. Sebagai penulis paper, saya ingin skor tetap sama lintas mesin (toleransi kecil + tanda borderline), sehingga hasil di laptop dan CI bisa dibandingkan.
12. Sebagai agent ZCode, saya ingin SKILL.md yang mewajibkan menjalankan script dan melarang menaksir skor sendiri, sehingga jawaban saya selalu berbasis angka objektif.
13. Sebagai agent ZCode, saya ingin mengirim path file (bukan tempel teks panjang), sehingga tidak ada bagian paper yang terpotong diam-diam di context.
14. Sebagai agent ZCode, saya ingin exit code yang bercabang (human/ragu/ai/error), sehingga saya bisa bertindak otomatis tanpa menebak dari teks JSON.
15. Sebagai agent ZCode, saya ingin field `detector_modes` dan `score_version` di output, sehingga saya bisa melaporkan jalur mana yang menghasilkan skor.
16. Sebagai maintainer solo, saya ingin ambang dikalibrasi dari kuantil skor teks manusia held-out, sehingga FPR terkendali secara terukur, bukan ditebak.
17. Sebagai maintainer solo, saya ingin ambang & versi model dibekukan di satu file calib.json, sehingga skor tidak berubah diam-diam saat dependensi bergeser.
18. Sebagai maintainer solo, saya ingin harness uji yang menghitung FPR beku, TPR@1%, dan FPR per korpus, sehingga saya selalu tahu kondisi nyata detektor.
19. Sebagai maintainer solo, saya ingin audit yang menulis verdict MISCALIBRATED dan mendeteksi detektor mati/terbalik (class inversion), sehingga bug kalibrasi tidak lolos tak terlihat.
20. Sebagai maintainer solo, saya ingin golden-set determinism test di CI, sehingga setiap perubahan kode yang menggeser skor langsung gagal build.
21. Sebagai maintainer solo, saya ingin klaim angka di README diregenerasi dari bench di CI, sehingga tidak ada "angka yang tak diproduksi commit mana pun".
22. Sebagai maintainer solo, saya ingin checkpoint Tier 2 dipilih oleh hasil bench antar kandidat, sehingga keputusan model berbasis bukti di data akademik saya.
23. Sebagai maintainer solo, saya ingin proses unduh data & model dalam satu script dengan pin revisi + checksum, sehingga setup bisa diulang orang lain dengan hasil sama.
24. Sebagai maintainer solo, saya tidak pernah commit bobot model ke git, sehingga repo tetap ringan dan bersih lisensinya.
25. Sebagai pengguna open-source lain, saya ingin lisensi MIT dan dokumentasi limitasi yang jujur, sehingga saya tahu untuk apa alat ini layak dan tidak layak dipakai.
26. Sebagai pengguna open-source lain, saya ingin tier yang gagal dimuat dilaporkan eksplisit (bukan fallback diam-diam), sehingga saya tahu jalur mana yang benar-benar menghasilkan skor.
27. Sebagai pengulas akademik, saya ingin README memuat tabel hasil per gerbang dengan angka terukur, sehingga saya bisa menilai kelayakan alat ini dari bukti.
28. Sebagai penulis paper, saya ingin menilai satu paragraf atau cuplikan lewat `--text` atau pipe stdin tanpa bikin file, sehingga saya bisa mengecek bagian tertentu tulisan saya secara langsung.
29. Sebagai penulis paper, saya ingin skor paragraf dikelompokkan di output, sehingga saya tahu paragraf mana dari draft saya yang paling "berbau AI".

## Implementation Decisions

### Struktur file (repo `nono-ai`)

| File | Isi |
|---|---|
| `detect.py` | CLI penilai: `python detect.py <file.txt> [--json] [--sentences] [--profile academic]`; menerima juga `--text "<cuplikan>"` atau pipe stdin untuk paragraf tunggal. Exit code: 0 human, 1 ragu, 2 ai, 3 error. |
| `bench.py` | Harness: `python bench.py <folder-data> --mode calibrate|evaluate|audit`. Menghitung FPR/TPR@1%/per-korpus, refit ambang (mode calibrate), verdict audit. |
| `download_data.py` | Unduh dataset + model dengan pin revisi HF + checksum; simpan ke `data/` (gitignored). |
| `calib.json` | Ambang beku (kuantil skor manusia), bobot agregasi tier, versi torch/transformers, hash revisi model, `score_version`. |
| `SKILL.md` | Aturan agent: hanya jalankan script; parse JSON; jangan taksir skor; kirim path file; kutip `tier` & `detector_modes`; band ragu → sarankan revisi, bukan vonis. |
| `README.md` | Cara pakai + tabel hasil 6 gerbang + batasan jujur. Angka diregenerasi CI. |
| `fixtures/` | Golden set ±20 file teks + output JSON beku. |
| `.github/workflows/ci.yml` | Golden determinism test + bench smoke + pemeriksaan klaim README. |

### Pipeline `detect.py` (7 langkah)

1. **Normalisasi**: Unicode NFC, line ending, whitespace, pemetaan homoglyph, hapus karakter tak terlihat (menetralkan serangan RAID homoglyph/zero-width).
2. **Tandai trik**: hitung karakter trik yang dibersihkan → masuk `warnings`.
3. **Segmen**: pecah kalimat; tandai & keluarkan dari penilaian: daftar pustaka, blok sitasi, kode, tabel, list (profil `academic`).
4. **Skor tier** per window 512 token / stride 256 (tanpa truncation diam-diam; coverage dilaporkan):
   - Tier 1: GPT-2 kecil → perplexity & burstiness; stilometri (variasi panjang kalimat, em dash, hedge, kosakata khas LLM, keragaman leksikal).
   - Tier 2: checkpoint pretrained kandidat (lihat bawah), skor per window.
   - Tier 3: Fast-DetectGPT-style — model conditioning kecil, n perturbasi tetap, seed tetap.
5. **Agregasi**: rumus beku dari calib.json (bobot + ambang per tier) → `p_ai` 0–1.
6. **Verdict**: band human (<0,2) / ragu (0,2–0,6) / ai (>0,6) — awal, dikalibrasi ulang; teks < 150 kata dipaksa minimal "ragu".
7. **Keluar JSON** (kunci terurut, angka dibulatkan 4 desimal).

### Input — apa yang dinilai, sampai seberapa halus

- **Tiga cara masuk** (semua menghasilkan kontrak JSON yang sama):
  1. **Path file** — utama, untuk draft/bab utuh: `python detect.py paper.txt --json`.
  2. **`--text "<cuplikan>"`** — satu paragraf atau beberapa kalimat tanpa bikin file.
  3. **Pipe stdin** — `pbpaste`/pemilihan editor di-pipe: `cat paragraf.txt | python detect.py --json` atau pipe langsung dari aplikasi lain.
- **Granularitas**: pipeline selalu sama (normalisasi → segmen kalimat → window 512/256 → skor). Output `sentences[]` memberi skor **per kalimat**; **per paragraf** = baca subkelompok kalimat milik paragraf itu (deteksi segmen paragraf memakai pemisah baris kosong, dilaporkan sebagai grup di `sentences[]`).
- **Skor mengikuti input**: kirim satu paragraf → skornya skor paragraf itu, bukan seluruh paper. File utuh → satu skor dokumen + rincian per kalimat.
- **Teks pendek**: ≥1 kalimat tetap dinilai; < 150 kata dipaksa minimal band "ragu" (pipeline langkah 6); < 50 kata = out of scope.
- **Batch multi-folder tidak ada di v1** — cukup loop shell (`for f in *.txt; do python detect.py $f; done`).

### Kontrak output JSON (dari desain percakapan)

```json
{
  "score_version": "2026.12-a",
  "input_sha256": "…",
  "words_scored": 4210,
  "coverage": {"windows": 9, "tokens_scored": 4310, "tokens_total": 4310},
  "p_ai": 0.93,
  "band": "ai",
  "ai_percent": 88.1,
  "mixed": true,
  "tiers": {"t1": {"p": 0.90, "ran": true}, "t2": {"p": 0.95, "ran": true}, "t3": {"p": 0.88, "ran": true}},
  "detector_modes": ["t1-gpt2-perplexity", "t2-hello-simpleai-roberta", "t3-fdg-small"],
  "failed_detectors": [],
  "sentences": [{"i": 12, "p_ai": 0.97}, {"i": 13, "p_ai": 0.04}],
  "evidence": [{"signal": "burstiness", "value": 0.21, "ref": 0.55}],
  "warnings": ["zero_width_chars: 6"]
}
```

### Keputusan tier

- **Tier 2 kandidat** (bench memilih pemenang, keputusan dikunci di calib.json): `Hello-SimpleAI/chatgpt-detector-roberta` dan `openai-community/roberta-base-openai-detector`. Bench wajib cek arah skor (class inversion terdokumentasi pada detektor lama lawan generator modern).
- **Tier 3**: Fast-DetectGPT-style dengan conditioning model GPT-Neo-2.7B (fallback GPT-2-large jika RAM kurang). Sampling perturbasi memakai seed tetap dari calib.json → deterministik.
- **Agregasi beku**: calib.json menyimpan ambang sebagai kuantil skor teks manusia held-out (pola MELD), bukan 0,5.

### Kontrak determinisme

- fp32, CPU, batch=1, jumlah thread tetap, `torch.use_deterministic_algorithms(True)`, semua seed tetap.
- Pin versi torch/transformers + hash revisi checkpoint di calib.json; model diunduh on-first-run (tidak pernah di-commit).
- Tanpa fallback diam-diam: tier gagal dimuat → `failed_detectors` terisi dan `detector_modes` mencatat jalur yang benar-benar jalan (pelajaran 11,5× FPR untell).
- Jaminan: byte-identik di mesin & versi sama; lintas mesin toleransi ≤0,01 dengan tanda `borderline` bila dekat ambang.

### Penanganan kegagalan (dari riset titik gagal)

| Risiko | Mitigasi yang dibangun |
|---|---|
| Ambang salah walau AUROC bagus | Kalibrasi kuantil-FPR dari teks manusia held-out; audit verdict `MISCALIBRATED` |
| Salah tuduh prosa formal / edited / non-native | Korpus formal + hasil-editing + ELL-style masuk set kalibrasi & uji sebagai hard negative |
| Non-determinisme (batch/thread/fp16/BLAS) | fp32, batch=1, thread tetap, deterministic algorithms, pin versi+hash, golden test |
| Overfit satu generator | Bench wajib laporan terpisah generator seen vs unseen; data uji ≥6 keluarga generator |
| Truncation diam di token 512 | Windowed scoring 512/256 + field `coverage` di JSON |
| Fallback diam-diam antar jalur | `detector_modes` + `failed_detectors`; tidak ada jalur implisit |
| Data pasangan bocor (train/test) | Split per source-ID dokumen; audit duplikat saat `download_data.py` |
| Fitur jalan pintas (format, bukan authorship) | Normalisasi unicode sebelum skor; data latih Tier 1 ternormalisasi; probe parafrase di bench |
| Angka README basi | CI meregenerasi tabel klaim dari output bench |
| Agent menaksir skor sendiri | SKILL.md melarang eksplisit; script satu-satunya sumber skor |

### Data yang diunduh (`download_data.py`)

| Dataset | Pakan | Peran |
|---|---|---|
| RAID — subset human domain akademik (arxiv, wikipedia) | HF `liamdugan/raid` | teks manusia uji + kalibrasi |
| Ghostbuster — student essays & creative | HF/repo VA Verma | teks manusia uji |
| Abstrak arXiv ≤ 2021 (sample) | HF dataset | teks manusia akademik formal + hasil-editing style |
| HC3 (English) | HF `Hello-SimpleAI/HC3` | sisi AI (ChatGPT) + manusia |
| M4 (English subset) | HF `liamdugan/m4` | sisi AI multi-generator |
| RAID — sisi AI + subset attack (paraphrase, homoglyph, zero-width) | HF `liamdugan/raid` | uji robustness |
| GEDE (opsional) | HF | kelas humanized & level kontribusi |

Protokol split: latih/kalibrasi/uji = 60/20/20, **group split per dokumen sumber** (pasangan human/AI tidak boleh melintasi partisi); ≥300 teks manusia di kalibrasi + ≥300 di uji; generator "unseen" disisihkan dari semua pengembangan ambang.

### SKILL.md (aturan inti agent)

- Selalu `python detect.py <path> --json` untuk dokumen utuh; untuk cuplikan/paragraf tunggal pakai `--text` atau pipe stdin — jangan pernah menilai teks sendiri.
- Kirim path file (atau teks cuplikan lewat flag/pipe), bukan tempel teks panjang ke dalam percakapan.
- Baca `band`, `tiers`, `detector_modes`, `warnings`; kutip dalam jawaban.
- Band `ragu` → jelaskan bukti & sarankan revisi; jangan vonis.
- Teks < 150 kata atau coverage < 100% → sebutkan batasnya.

## Testing Decisions

- **Uji yang baik menguji perilaku luar, bukan isi implementasi**: input file + versi terkunci → JSON beku persis (byte-identik).
- **Golden set** (fixtures/): ±20 kasus — manusia, AI mentah, AI humanized, campuran, < 150 kata, ada sitasi/daftar pustaka, ada homoglyph/zero-width, dokumen panjang multi-window. CI membandingkan output dengan file beku.
- **bench.py** menghitung: FPR pada ambang beku; TPR@1% (mentah & humanized); FPR per korpus (≥3 korpus, pelajaran "FPR adalah artefak korpus"); akurasi generator seen vs unseen; galat %AI pada dokumen campuran; probe unicode (harus tertular normalisasi, bukan menggeser skor).
- **audit (bench --mode audit)**: cek detektor mati/terbalik (arah skor), cek MISCALIBRATED, cetak FPR di samping AUROC selalu.
- **CI**: golden determinism + bench smoke (sampel kecil) + verifikasi klaim README terhadap output bench terbaru. Prior art pola: untell-audit (klaim DERIVABLE dihitung ulang, MEASURED wajib provenance).

## Definition of Done — 6 gerbang lulus

1. **Salah tuduh**: FPR ≤ 1% pada ≥ 300 teks manusia held-out (termasuk formal & edited), pada ambang beku.
2. **Tangkap**: TPR@1% ≥ 95% teks AI mentah, ≥ 6 keluarga generator, termasuk ≥ 2 generator tak dipakai saat kalibrasi.
3. **Tahan serang**: TPR@1% ≥ 80% pada set humanized/parafrase; serangan unicode tidak menggeser skor > 0,01.
4. **Campuran**: galat %AI ≤ 10 poin pada dokumen campuran; flag `mixed` benar.
5. **Deterministik**: output byte-identik dua kali di mesin sama; lintas mesin beda ≤ 0,01 (non-borderline) dengan tanda `borderline`.
6. **Berhadapan**: head-to-head ≥ 150 dokumen yang sama vs GPTZero/Turnitin/Grammarly, hasil dicatat di README.

Tambahan wajib: CI hijau; README punya bagian batasan jujur (English-only v1, teks pendek = ragu, tanpa klaim anti-humanizer); tabel 6 gerbang diisi angka nyata dari bench.

## Out of Scope

- Skill humanizer (spec terpisah, repo sama — memakai skor detektor ini sebagai kompas).
- Bahasa Indonesia / multibahasa (fase 2).
- Melatih / fine-tune model apa pun (Tier 2 murni pretrained + kalibrasi ambang).
- Binoculars (butuh RAM ~30 GB+, tidak praktis CPU Windows).
- Deteksi watermark, integrasi LMS/institusi, jaminan anti-evasi, deteksi teks < 50 kata (pakai band ragu).
- Pembaruan model berkala; pelayanan skor publik.

## Further Notes

- Urutan bangun disarankan: P0 `download_data.py` + skeleton `bench.py` → P1 Tier 1 + kalibrasi → P2 integrasi Tier 2 (pilih pemenang) → P3 Tier 3 → P4 kejar 6 gerbang + isi README.
- Riset fondasi: `research/ai-detection-humanizer-review.md` (workspace) + riset titik gagal (subagent, 2026-12-09) — 10 risiko teratas sudah dipetakan ke tabel mitigasi di atas.
- Prinsip acuan: angka dari vendor (GPTZero/Turnitin/Grammarly) adalah bar pembanding; kejujuran soal kelemahan adalah bagian dari "selesai", bukan kelemahan dokumen.
