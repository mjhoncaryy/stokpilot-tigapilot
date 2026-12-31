# StokPilot

**Agen AI *back-office* untuk restock warung: satu instruksi, rencana yang bisa ditinjau, eksekusi pesanan hanya setelah Anda setujui.**

Tim **TigaPilot** — Ihsan (ketua), Yaris, Mikel — GDGOC IPB Tech League 2026, cabang Software Development.

- Live app: `[ISI: URL Vercel]` · `/preview` publik (target QR poster)
- Video demonstrasi: `[ISI: URL YouTube Unlisted/Drive]` · Repositori: `[ISI: URL GitHub publik]`

> Semua data adalah **data sintetis** (48 SKU, 8 kategori, 60 hari penjualan, 3 pemasok contoh). Supplier Hub adalah *sandbox partner API* dengan kontrak nyata (HTTP + API key) dan katalog sintetis. Pemasok langganan sendiri bisa ditambah manual di halaman **Pemasok** (mode live).

---

## 1. Fitur Utama

- **Instruksi otonom & rencana kerja** — pemilik menulis satu instruksi + anggaran (Rp100.000–Rp10.000.000); agen menyusun rencana 3–6 langkah yang terlihat di UI sebelum eksekusi.
- **Mesin restock deterministik** — rata-rata harian `μ`, simpangan baku `σ`, `safety_stock = ceil(1,645·σ·√L)`, `ROP = ceil(μ·L + ss)`, target qty dibulatkan ke `pack_size`/MOQ, prioritas Kritis → Waspada, optimasi anggaran (`docs/ANALYTICS.md`).
- **8 tool nyata** (argumen divalidasi Zod, dieksekusi server): `get_inventory_status`, `get_sales_history`, `compute_restock_plan`, `search_supplier_offers`, `create_draft_purchase_orders`, `dispatch_purchase_order`, `update_inventory_pipeline`, `generate_restock_report`.
- **Approval Center (human-in-the-loop)** — kartu per PO draf: pemasok, item, qty, harga satuan, subtotal, alasan, bilah anggaran; **Setujui Semua / Ubah (qty & pemasok) / Tolak (wajib alasan → agen merevisi)**. Tidak ada jalur pengiriman sebelum disetujui: `dispatch_purchase_order` menolak `APPROVAL_REQUIRED` bila status belum `APPROVED` atau `approval_token` tidak cocok.
- **Eksekusi nyata setelah persetujuan** — PO dikirim ke Supplier Hub (nomor konfirmasi, idempoten per `po_id`), email PO via Resend (+ Discord webhook opsional), `on_order` bertambah, laporan **CSV/PDF** dari basis data, audit log `AGENT`/`HUMAN`/`SYSTEM` yang *append-only*.
- **LLM utama Gemini 2.5 Flash** (`@google/genai`, *native function calling*) dengan **fallback otomatis Groq Llama 3.3 70B** setelah 2 kegagalan berturut-turut; **mode deterministik** tanpa LLM untuk pengembangan/eval.
- **UI responsif** 1280×720 & 390×844: `/preview` publik, `/login`, `/dashboard`, `/runs/[id]`, `/history` (filter status + log audit).

## 2. Tech Stack

| Komponen | Versi terpasang | Peran |
| :--- | :--- | :--- |
| Next.js / React / TypeScript | 15.5.31 / 19.3.1 / 5.9.3 | UI + Route Handlers API (App Router) |
| Zod | 3.25.76 | Validasi argumen tool & skema |
| `@google/genai` | 3.12.0 | Gemini native function calling |
| Groq API (Llama 3.3 70B) | — | LLM cadangan (kompatibel OpenAI, via `fetch`) |
| PostgreSQL (Supabase) / `pg` / PGlite | `pg` 8.23.1 / PGlite 0.6.4 | DB produksi + RLS / DB lokal Postgres WASM |
| `pdf-lib` | 1.17.1 | Laporan PDF |
| Fontsource Public Sans & Source Serif 4 | 6.0.1 / 6.0.2 | Tipografi lokal |
| FastAPI / Uvicorn / Pydantic | 0.170.1 / 0.58.0 / 2.14.4 | Layanan `services/supplier-hub` |
| Vitest / esbuild | 5.1.2 / 0.28.2 | Tes & bundel (dev) |
| Bun | 1.4.4 | Package manager & runner skrip (`bun.lock`; menggantikan npm/`package-lock.json` dan `tsx`) |
| Resend, Discord webhook | layanan | Email PO nyata, bukti aksi eksternal opsional |

Tailwind CSS, shadcn/ui, Recharts, dan Lucide **tidak dipakai**; UI memakai CSS kustom (`apps/web/app/style.css`). Daftar lisensi lengkap ada di `docs/proposal/bagian_B_C_D_G.md` (D.4) dan `docs/orisinalitas/draf_orisinalitas.md`.

## 3. Prasyarat

- **Bun 1.4.4** (lockfile `bun.lock` disertakan) + **Node.js 22+** (diuji 22.19; Next.js tetap memakai runtime Node) — panduan menyarankan Node 20+. Perintah `bun run <skrip>` setara `npm run <skrip>`.
- **Python 3.11/3.12** untuk `services/supplier-hub` (Docker memakai `python:3.12-slim`).
- Akun/kunci opsional untuk produksi: Supabase (URL + anon key + service role + `DATABASE_URL`), Gemini dan/atau Groq, Resend + inbox sandbox, Discord webhook, Render (Supplier Hub), Vercel.
- Tanpa kunci apa pun, aplikasi tetap berjalan penuh secara lokal: PGlite + seed otomatis, mode deterministik, katalog tertanam, email simulasi bertanda `sim-email-*`.

## 4. Struktur Repositori

```
stokpilot/
├─ apps/web/                 # Next.js 15 App Router: UI Yaris + API + lib agen/analitik + tes
│  ├─ app/                   # App.tsx, Workflow.tsx, Preview.tsx, style.css, api/**/route.ts
│  ├─ lib/agent/             # loop, prompts (v1.0), schemas (Zod), llm (Gemini/Groq/CipRouter/Harouter), tools, dto
│  ├─ lib/analytics/         # forecast, ROP, rencana restock, pemilihan pemasok, revisi
│  ├─ lib/seed.ts            # data sintetis deterministik (SEED=42)
│  ├─ scripts/               # seed.ts, smoke.mjs
│  └─ tests/                 # Vitest: analitik, guardrail, alur agen, fallback LLM, HTTP Supplier Hub
├─ services/supplier-hub/    # FastAPI + catalog.json + Dockerfile + test_main.py
├─ supabase/migrations/      # 0001_schema.sql (10 tabel + trigger audit), 0002_rls.sql (RLS)
├─ data/seed/                # products.json, sales.csv, suppliers.json (dihasilkan bun run seed)
├─ design/                   # poster & tangkapan layar Yaris
├─ docs/                     # proposal B/C/D/G + referensi, orisinalitas, naskah video, pitch deck,
│                            # STATUS.md, DECISIONS.md, ANALYTICS.md
├─ .env.example  LICENSE  README.md
```

## 5. Environment Variables

Salin `.env.example` → `apps/web/.env.local` (jangan pernah commit `.env`/`.env.local`).

| Variabel | Wajib? | Kegunaan |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Produksi | Supabase Auth (verifikasi login dari server) |
| `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL` | Produksi | Koneksi `pg` ke Postgres Supabase; seed akun demo admin. Bila `DATABASE_URL` kosong → PGlite lokal `.data/pglite` |
| `AUTH_SECRET` | Produksi | Kunci HMAC cookie sesi (wajib di produksi) |
| `DEMO_EMAIL`, `DEMO_PASSWORD` | ya (default lokal) | Akun demo tombol **Masuk sebagai Akun Demo** (default `demo@stokpilot.local` / `demo1234`) |
| `AGENT_MODE` | tidak | `auto` (default; LLM bila ada API key) \| `llm` \| `deterministic` |
| `GEMINI_API_KEY`, `GROQ_API_KEY` | untuk LLM | Gemini 2.5 Flash utama, Groq cadangan (`GEMINI_MODEL`, `GROQ_MODEL` opsional) |
| `CIPROUTER_API_KEY`, `CIPROUTER_BASE_URL`, `CIPROUTER_MODEL`, `CIPROUTER_FALLBACK_MODEL` | opsional | Gateway CipRouter (default `https://ciprouter.com/v1`), provider `ciprouter` + `ciprouter-fallback` |
| `HAROUTER_API_KEY`, `HAROUTER_BASE_URL`, `HAROUTER_MODELS` | opsional | Gateway Harouter (default `https://api.harouter.my.id/v1`); tiap model di `HAROUTER_MODELS` (dipisah koma; default 22 model aktif) jadi provider terpisah `harouter:<model>` |
| `SUPPLIER_HUB_URL`, `SUPPLIER_HUB_API_KEY` | produksi | Layanan Supplier Hub; bila URL kosong → katalog tertanam `services/supplier-hub/catalog.json` |
| `RESEND_API_KEY`, `PO_FROM_EMAIL`, `PO_SANDBOX_INBOX` | untuk email nyata | Email PO via Resend; bila kosong → simulasi `sim-email-*` |
| `DISCORD_WEBHOOK_URL` | opsional | Notifikasi dispatch tambahan |
| `NEXT_PUBLIC_STOK_MODE` | ya | `live` = UI memakai API tim (`.env.local` repo ini sudah `live`); nilai lain = mode simulasi lokal bawaan Yaris |
| `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_REPO_URL`, `NEXT_PUBLIC_VIDEO_URL` | produksi | Tautan publik & `/preview` |

## 6. Menjalankan Proyek

### Aplikasi web (lokal, tanpa layanan eksternal)

```bash
cd apps/web
cp ../../.env.example .env.local        # isi NEXT_PUBLIC_STOK_MODE=live; kunci lain opsional
bun install
bun run seed -- --reset                 # data/seed/*, services/supplier-hub/catalog.json, DB PGlite lokal
bun run check                           # tsc --noEmit
bun run test                            # 50 tes Vitest
bun run dev                             # http://localhost:3000
```

Buka `http://localhost:3000/preview` → **Coba Demo** → login otomatis sebagai akun demo → dashboard.
Produksi lokal: `bun run build && bun run start -- -p 3187`, lalu di terminal lain `node scripts/smoke.mjs` (smoke test HTTP end-to-end).

### Netlify + Neon (produksi)

- Site: **https://stokpilot-tigapilot.netlify.app** (`stokpilot-tigapilot`). `apps/web/netlify.toml` memakai `bun run build`, `NODE_VERSION=22`, `BUN_VERSION=1.4.4`; Netlify mendeteksi `bun.lock` lalu menjalankan `bun install`.
- Database: Postgres **Supabase** (proyek `stokpilot`, ref `hyvzohwenvkyftfueemx`, region `ap-southeast-1`) lewat env `DATABASE_URL` di Netlify; migrasi `supabase/migrations/0001_schema.sql` + `0002_rls.sql` sudah diterapkan (9 tabel, RLS aktif semua). Isi data: `NEXT_PUBLIC_SUPABASE_URL=… SUPABASE_SERVICE_ROLE_KEY=… DATABASE_URL=… bun run seed` (`seed.ts` membuat akun demo via Admin API Supabase + seed 48 SKU). `AUTH_SECRET` + `NEXT_PUBLIC_SUPABASE_*` dipakai untuk verifikasi login (Auth Supabase).
- Env produksi: `AGENT_MODE=llm`, `HAROUTER_API_KEY` + `HAROUTER_MODELS` (dimulai dari `Mercury-3`), `RESEND_API_KEY`, `PO_SANDBOX_INBOX`, `AUTH_SECRET`, `DATABASE_URL`, `STOKPILOT_AUTOSEED=0`, `NEXT_PUBLIC_STOK_MODE=live`, `SUPPLIER_HUB_URL` publik. Kunci tidak pernah di-commit.
- Batas Netlify: fungsi sinkron maks **30 detik** → `lib/agent/llm.ts` memakai timeout 10–12 dtk per panggilan, anggaran fallback 25 dtk, dan `HAROUTER_MODELS` diurutkan dari model tercepat (Mercury-3, sensenova-6.8-flash, beam-1.0-contributor, solar-mini-4.5). Di Netlify, `CIPROUTER_API_KEY` tidak diset (CipRouter dicoba paling awal dan lebih lambat).
- Supplier Hub **permanen di Netlify Function** (`apps/web/netlify/functions/supplier-hub.mts` + `apps/web/lib/supplier-hub/handler.ts`, port kontrak FastAPI yang sama): `https://stokpilot-tigapilot.netlify.app/supplier-hub` (`/health`, `/v1/offers`, `/v1/orders`, header `X-API-Key` = `SUPPLIER_HUB_API_KEY`). Layanan FastAPI `services/supplier-hub` tetap ada untuk lokal/Docker/Render; Cloudflare quick tunnel tidak dipakai lagi. Deploy ulang: `cd apps/web && netlify deploy --build --prod`.
- LLM di Netlify: `CIPROUTER_MODEL=solar-mini-4-5` → `qwen-3.8-27b` → Harouter `Mercury-3` (CipRouter `gemini-3.8-flash` ditolak 403 upstream dengan key ini; `auto` terlalu lambat). Di serverless CipRouter bisa gagal cepat lalu otomatis fallback ke Harouter (tercatat di `agent_runs.provider`).

### Supabase (produksi)

1. Buat proyek Supabase, jalankan `supabase/migrations/0001_schema.sql` lalu `0002_rls.sql` di SQL Editor.
2. Isi `DATABASE_URL` (connection string Postgres), `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `AUTH_SECRET`, `DEMO_EMAIL`, `DEMO_PASSWORD`.
3. `cd apps/web && bun run seed -- --reset` — membuat akun demo via Admin API + profile + data sintetis.

### Supplier Hub (lokal / Docker / Render)

```bash
cd services/supplier-hub
python -m venv .venv && .venv/Scripts/pip install -r requirements-dev.txt   # Linux/macOS: .venv/bin/pip
.venv/Scripts/python -m pytest -q                                           # 5 tes kontrak
# kunci lokal ada di services/supplier-hub/.env.local (gitignored; harus sama dengan SUPPLIER_HUB_API_KEY di apps/web/.env.local)
.venv/Scripts/python -m uvicorn main:app --reload --port 8001 --env-file .env.local
# uji: curl -H "X-API-Key: <SUPPLIER_HUB_API_KEY>" http://127.0.0.1:8001/v1/offers?sku=BR05 ; GET /health
```
Lalu isi `SUPPLIER_HUB_URL=http://127.0.0.1:8001` dan `SUPPLIER_HUB_API_KEY=<kunci yang sama>` di `apps/web/.env.local`. Di repo lokal ini `.env.local` sudah diarahkan ke `http://127.0.0.1:8001`; jalankan uvicorn dengan `SUPPLIER_HUB_API_KEY` dari `.env.local` agar klaim konfirmasi berawalan `SH-` (bila layanan tidak jalan, run berstatus `FAILED` dengan pesan `SUPPLIER_HUB_UNAVAILABLE`).
Render: deploy folder `services/supplier-hub` (Dockerfile tersedia), set `SUPPLIER_HUB_API_KEY`, catat base URL.

## 7. Contoh Penggunaan

1. Login demo → `/dashboard`: KPI **SKU kritis 6**, nilai stok **Rp10.907.400**, anggaran terakhir, status terakhir.
2. Tulis: *"Siapkan restock minggu ini, anggaran Rp3.000.000, prioritaskan barang kritis."* → **Mulai rencana**.
3. `/runs/[id]`: Rencana Kerja muncul; timeline menampilkan `PLAN`, `get_inventory_status` (48 SKU: 6 Kritis, 2 Waspada, 40 Aman), `get_sales_history` (28 hari), `compute_restock_plan` (8 item, estimasi Rp2.985.300), `search_supplier_offers` (8 SKU × 3 pemasok), `create_draft_purchase_orders` → **Waiting Approval** (5 iterasi).
4. **Approval Center**: 3 PO draf (PT Sumber Makmur, CV Anugerah Grosir, Toko Grosir Jaya), total **Rp2.985.300 / Rp3.000.000**, alasan per item. Coba **Ubah** qty di bawah MOQ atau melebihi anggaran → ditolak dengan pesan jelas; **Tolak** dengan alasan *"Kurangi jumlah beras."* → agen merevisi BR05 13 → 10 pcs; atau **Setujui Semua**.
5. **Selesai**: PO `SENT` + nomor konfirmasi Supplier Hub + message id email, `on_order` bertambah, audit log tercatat, **Unduh CSV / PDF** (`/api/reports/:runId?format=csv|pdf`).
6. Jalankan lagi dengan anggaran sama → semua stok aman → selesai tanpa PO ("Semua stok aman. Tidak ada PO yang perlu dibuat.").

Kontrak API lengkap: `docs/DECISIONS.md` (D13–D15) dan `services/supplier-hub/README.md`. Ringkasan route: `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/dashboard`, `GET /api/history`, `POST /api/agent/runs`, `POST /api/agent/runs/:id/step`, `GET /api/agent/runs/:id`, `POST /api/approvals/:runId`, `GET /api/reports/:runId?format=csv|pdf`.

## 8. Akun Demo

| Email | Kata sandi | Catatan |
| :--- | :--- | :--- |
| `demo@stokpilot.local` (atau `DEMO_EMAIL`) | `demo1234` (atau `DEMO_PASSWORD`) | Tombol **Masuk sebagai Akun Demo** di `/login`; data toko "Warung Kenanga" |

Ubah `DEMO_EMAIL`/`DEMO_PASSWORD` sebelum deploy produksi lalu jalankan `bun run seed -- --reset` agar akun lokal/Supabase mengikuti nilai baru.

## 9. Lisensi & Ucapan Terima Kasih

Kode StokPilot dirilis di bawah **MIT License** (`LICENSE`). Dependensi pihak ketiga: Next.js, React, Zod, pg, pdf-lib, Vitest, esbuild, Bun (MIT); TypeScript, PGlite, `@google/genai` (Apache-2.0); Font Public Sans & Source Serif 4 (SIL OFL 1.1); FastAPI, Pydantic (MIT); Uvicorn (BSD-3-Clause); Supabase (Apache-2.0). Terima kasih kepada Google DeepMind/Google AI (Gemini API), Groq, Supabase, Vercel, Resend, dan GDGOC IPB University.

---

**Status & pembagian kerja:** lihat `docs/STATUS.md` (apa yang selesai, apa yang menunggu Mikel/Yaris) dan `docs/DECISIONS.md`. Draf README ini disusun Ihsan; **Mikel** memfinalisasi bagian deployment, hasil evaluasi (`docs/EVAL_RESULTS.md`), dan tautan publik.
 