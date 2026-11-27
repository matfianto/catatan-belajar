# Catatan Belajar: Ekosistem AI (Klien, Agen, Gateway, Penyedia Model)

> Disusun dari percakapan pada **25 Oktober 2026**.
> Harga, kuota gratis, dan fitur layanan AI **cepat berubah**. Angka dalam catatan ini adalah hasil pencarian pada tanggal tersebut. Cek ulang sebelum mengandalkannya. Bagian yang belum terverifikasi ditandai **(belum diverifikasi)** dan dikumpulkan di Bagian 14.
> Jangan menyimpan API key di dalam catatan ini.
> **Pembaruan:** ditambahkan Bagian 10.7 sampai 10.9 tentang Claude Desktop (klien + agen dalam satu aplikasi), beserta skill, connector/MCP, dan extensions. Juga Bagian 9.6 sampai 9.10: pindah model otomatis di VS Code (Kilo Code), stack vibe coding yang populer, Google Antigravity, dan Google Jules.
> **Pembaruan terbaru:** Bagian 3.6 dan 3.7 (API Gateway dan Code Mate di Cherry Studio), 4.2 (**diluruskan**: pencarian web Cherry Studio), 4.4 (penyedia pengambil URL), 9.11 (vibe coding di VS Code lewat Cherry Studio), dan 11.3 (susunan rantai yang diluruskan).
> **Pembaruan ketiga:** Bagian 2.9 sampai 2.12 (Claude Console, model lokal, Unsloth Studio, Colab dan Kaggle), 3.8 dan 3.9 (Knowledge Base dan Channels di Cherry Studio; **koreksi**: Cherry Studio punya fitur Channels untuk Telegram), 5.6 (memory layer/Obsidian), 7.4 sampai 7.6 (Telegram diluruskan, Claude API di bot, batasan WhatsApp), 9.12 sampai 9.18 (Codex, GitHub Copilot, OpenCode, pesaing, herdr, orkestrasi agen), 10.10 dan 10.11 (keluarga Copilot, skill di claude.ai vs plugin lokal), dan 11.4 (matriks produk vs lapisan).
> **Pembaruan keempat:** Bagian 2.13 (waspada layanan API murah: model masking dan kecurangan reseller) dan 6.7 (freellmapi: router gratis lintas penyedia, perbandingan dengan OpenRouter, dan cara memakainya), plus baris baru di matriks 11.4, keamanan, glosarium, daftar belum terverifikasi, tanya-jawab, dan sumber.
> **Pembaruan kelima:** Bagian 5.7 sampai 5.10 (oh-my-hermes dan alternatifnya, OpenBot, Hermes di VPS dengan PC sebagai "tangan", Tailscale dan SSH) dan 6.8 (fallback di dalam agen vs di gateway), plus baris baru di matriks 11.4, keamanan, glosarium, daftar belum terverifikasi, tanya-jawab, dan sumber.
> **Pembaruan keenam:** Bagian 5.11 (AI Agent vs Agentic AI) dan 2.14 (fine-tuning dan alat yang direkomendasikan), plus butir baru di keamanan, glosarium, daftar belum terverifikasi, tanya-jawab (kini 1 sampai 50), dan sumber. **Tabel 11.4, butir Bagian 12, dan istilah Bagian 13 kini diurutkan menaik (A sampai Z).**
> **Pembaruan ketujuh:** Bagian 2.15 (LLM dan spesifikasi minimum model lokal), 2.16 (OpenAI-compatible), 5.12 (agent harness), 9.19 sampai 9.22 (Freebuff, Omnirush, opencode-free-bridge, CodeBuddy), dan 10.12 (Cody), plus baris baru di matriks 11.4 dan butir baru di keamanan, glosarium, daftar belum terverifikasi, tanya-jawab (kini 1 sampai 59), dan sumber. Urutan menaik (A sampai Z) di 11.4, Bagian 12, dan Bagian 13 tetap dipertahankan.
> **Pembaruan kedelapan:** Bagian 3.10 (LibreChat), 5.13 (agent-device), 6.9 (Free Claude Code), serta 9.23 dan 9.24 (Pi dan DeepSeek Harness), plus baris baru di matriks 11.4 dan butir baru di keamanan, glosarium, daftar belum terverifikasi, tanya-jawab (kini 1 sampai 64), dan sumber. Urutan menaik (A sampai Z) di 11.4, Bagian 12, dan Bagian 13 tetap dipertahankan.
> **Pembaruan kesembilan:** Bagian 5.14 sampai 5.17 (Cognee, codebase-memory-mcp, box dari Simular, SwarmChat) dan 9.25 (ECC, termasuk pemasangan di Antigravity dan DeepSeek Harness), plus baris baru di matriks 11.4 dan butir baru di keamanan, glosarium, daftar belum terverifikasi, tanya-jawab (kini 1 sampai 69), dan sumber. Urutan menaik (A sampai Z) di 11.4, Bagian 12, dan Bagian 13 tetap dipertahankan.

---

## Daftar Isi

1. [Tujuan dan Gambaran Besar](#1-tujuan-dan-gambaran-besar)
2. [Fondasi: Penyedia Model (Lapisan 4)](#2-fondasi-penyedia-model-lapisan-4)
3. [Klien Chat (Lapisan 1)](#3-klien-chat-lapisan-1)
4. [Pencarian Web untuk AI (pelengkap klien chat)](#4-pencarian-web-untuk-ai-pelengkap-klien-chat)
5. [Agen AI (Lapisan 2)](#5-agen-ai-lapisan-2)
6. [Gateway dan Fallback Otomatis (Lapisan 3)](#6-gateway-dan-fallback-otomatis-lapisan-3)
7. [Bot Telegram Multi-Model](#7-bot-telegram-multi-model)
8. [Pengaturan Model: Reasoning Effort vs Service Tier](#8-pengaturan-model-reasoning-effort-vs-service-tier)
9. [AI untuk Coding dan Vibe Coding](#9-ai-untuk-coding-dan-vibe-coding)
10. [Agen Terkelola dan Agen di Aplikasi Desktop (Muse dan Claude Desktop)](#10-agen-terkelola-dan-agen-di-aplikasi-desktop-muse-dan-claude-desktop)
11. [Susunan Akhir dan Rekomendasi Langkah](#11-susunan-akhir-dan-rekomendasi-langkah)
12. [Keamanan dan Privasi (Ringkasan)](#12-keamanan-dan-privasi-ringkasan)
13. [Glosarium](#13-glosarium)
14. [Hal yang Belum Terverifikasi](#14-hal-yang-belum-terverifikasi)
15. [Tanya-Jawab Cepat](#15-tanya-jawab-cepat)
16. [Sumber Rujukan](#16-sumber-rujukan)

---

## 1. Tujuan dan Gambaran Besar

**Tujuan awal:** memakai semua akses AI yang dimiliki (Gemini plus model `deepseek-v4-flash`, `glm-5.3-flash`, `qwen3.8-flash`, `qwen3.8-max` lewat gateway geraikita) dalam **satu tempat**, dengan model yang bisa dipilih sesuai kebutuhan. Dengan begitu tidak perlu lagi berpindah antara gemini.google.com dan situs chat AI lain.

### 1.1 Empat lapisan

Sistem AI yang dirakit sendiri bisa dipahami sebagai empat lapisan:

```
LAPISAN 1  Klien chat       aplikasi yang kamu pakai       Cherry Studio, Chatbox, RikkaHub
LAPISAN 2  Agen             program yang mengerjakan tugas Hermes Agent, OpenClaw
LAPISAN 3  Gateway/router   pengatur lalu lintas + fallback 9Router, LiteLLM
LAPISAN 4  Penyedia model   yang menjalankan model         Gemini, OpenRouter, geraikita
```

Alur lengkap bila semuanya dipakai:

```
Cherry Studio (klien chat) ─┐
                            ├→ 9Router (gateway, opsional) → Gemini / OpenRouter / geraikita
Hermes Agent (agen) ────────┘                                 (penyedia API)
 + antarmuka sendiri (terminal / Telegram)
```

### 1.2 Label produk yang tepat

| Lapisan | Contoh | Label yang tepat |
|---|---|---|
| Aplikasi yang kamu pakai | Cherry Studio | **Klien chat / klien LLM** (BYOK) |
| Pengerja tugas | Hermes Agent | **AI agent** (program agen, bukan model) |
| Pengatur lalu lintas | 9Router | **Gateway / router AI** (proxy lokal) |
| Penyedia model | Gemini, OpenRouter, geraikita | **Penyedia API** (beberapa jenis, lihat 2.1) |
| Klien + agen dalam satu aplikasi | Claude Desktop | **Aplikasi klien dan agen sekaligus** (tab Chat = klien; tab Cowork dan Code = agen), lihat 10.7 |
| IDE berbasis agen | Google Antigravity, Cursor, Windsurf | **IDE + agen coding** (lapisan 1 dan 2 sekaligus), lihat 9.8 |
| Agen coding asinkron | Google Jules | **Agen coding di cloud** yang menghasilkan pull request, lihat 9.9 |

Catatan istilah:
- **"Workstation AI"** bukan istilah baku. Biasanya disebut klien chat AI, LLM client, atau BYOK client.
- **Fallback** adalah fitur, bukan jenis produk. 9Router disebut gateway, fallback adalah salah satu fungsinya.
- Batas klien dan agen tidak tegas: Cherry Studio punya mode agen otonom, tetapi pada dasarnya klien chat.
- **OpenRouter** (layanan cloud, agregator model) dan **9Router** (program lokal yang kamu jalankan sendiri) sama-sama mengandung kata "router" tetapi berbeda jenis.

### 1.3 Urutan baca dan susunan bab

Penomoran lapisan (1 sampai 4) mengikuti diagram dari sisi pengguna ke sisi model, tetapi urutan **bab** sengaja tidak sama dengan nomor lapisan:

- **Bab 2 lebih dulu (fondasi):** semua lapisan lain memakai tiga hal yang dijelaskan di sana, yaitu base URL, API key, dan nama model. Karena itu penyedia model (lapisan 4) dibaca pertama.
- **Bab 3 sampai 6:** klien chat (lapisan 1), pencarian web sebagai pelengkap klien chat (Bab 4), agen (lapisan 2), lalu gateway (lapisan 3).
- **Bab 7 sampai 10:** penerapan dan bahasan lanjutan (bot Telegram, pengaturan model, coding, agen terkelola).
- **Bab 11 sampai 16:** rangkuman susunan, keamanan, glosarium, daftar hal yang belum terverifikasi, tanya-jawab, dan sumber.

Bila ingin membaca berurutan mengikuti diagram: **Bab 3 → 5 → 6 → 2**.

---

## 2. Fondasi: Penyedia Model (Lapisan 4)

### 2.1 Konsep dasar

Untuk memakai model lewat aplikasi apa pun, yang dibutuhkan hanya tiga hal:

1. **Base URL / alamat API**, misalnya `https://api.groq.com/openai/v1`.
2. **API key** (rahasia, seperti kata sandi).
3. **Nama model**, misalnya `deepseek-v4-flash`.

Format yang paling umum disebut **OpenAI-compatible**: aplikasi mengirim permintaan ke `{base_url}/chat/completions`. Banyak penyedia mengikuti format ini sehingga cara menambahkannya ke aplikasi apa pun sama.

Jenis "penyedia" sebenarnya ada tiga:

| Jenis | Arti | Contoh |
|---|---|---|
| Pembuat model | Membuat dan menjalankan modelnya sendiri | Google (Gemini), Anthropic (Claude), DeepSeek, Zhipu (GLM), Alibaba (Qwen) |
| Agregator / marketplace | Tidak membuat model, menyalurkan banyak model lewat satu key | OpenRouter, Hugging Face Inference Providers, Eden AI |
| Reseller / gateway pihak ketiga | Menyediakan akses ke model pihak lain lewat satu API | geraikita (disimpulkan dari nama modelnya) |

Untuk keperluan memasang, ketiganya diperlakukan sama. Perbedaannya penting untuk soal data, kuota, dan tanggung jawab.

### 2.2 Google Gemini

- API key gratis bisa dibuat di **Google AI Studio** (aistudio.google.com), tanpa kartu. Chat gemini.google.com dan API key adalah dua hal berbeda.
- Gemini punya endpoint kompatibel OpenAI: `https://generativelanguage.googleapis.com/v1beta/openai` (path chat: `/chat/completions`). Bisa juga dipakai lewat tipe penyedia Google/Gemini bawaan di klien.
- Cek daftar model yang tersedia untuk key-mu (nama model berubah-ubah):
  ```bash
  curl -H "Authorization: Bearer KEY_GEMINI" https://generativelanguage.googleapis.com/v1beta/openai/models
  ```
- **Batas pemakaian paket gratis** ketat dan tidak lagi dipublikasikan per model di dokumentasi. Angkanya terlihat di konsol batas AI Studio proyekmu. Error "429" atau "quota exceeded" berarti batas menit atau hari terlewati.
- **Tidak semua model gratis.** Menurut satu sumber, sebagian besar model Flash/Flash-Lite dan Gemini 2.5 Pro gratis, sedangkan model gambar/video tertentu tidak.
- **Privasi:** pada layanan tanpa bayar, isi prompt dan jawaban dapat dipakai Google untuk meningkatkan produknya dan dapat dibaca peninjau manusia. Jangan kirim data pribadi/rahasia. Menurut satu sumber, menghubungkan penagihan dan mengisi saldo minimal $5 (naik ke Tier 1) menghentikan pemakaian data itu.

### 2.3 Claude (Anthropic) API

- Akun gratis **claude.ai tidak menghasilkan API key**. Chat Claude dan API adalah produk terpisah.
- API key (biasanya diawali `sk-ant-`) dibuat di **console.anthropic.com**. API Claude **tidak punya paket gratis permanen**. Yang ada paling banyak kredit awal kecil sekali pakai; setelah habis, key berhenti sampai kamu mengisi saldo.
- Cherry Studio punya penyedia **Anthropic** bawaan. Contoh nama model: `claude-haiku-5-5` (paling hemat), `claude-sonnet-5-5`, `claude-opus-5-5`. Nama model bisa berubah, cek dokumentasi resmi.
- Kalau "key Claude gratis" berasal dari penyedia lain (reseller/gateway), jangan pakai penyedia "Anthropic" di klien. Tambahkan sebagai model di penyedia OpenAI-compatible dengan base URL dan key dari penyedia itu.
- **Waspada key "gratis" dari situs/grup tidak resmi:** bisa dipakai membaca isi chat atau tiba-tiba mati. Jangan dipakai untuk data penting.
- Dokumentasi resmi: https://docs.claude.com/en/api/overview

### 2.4 OpenRouter

- Layanan cloud: **satu API key untuk banyak model**, termasuk model gratis berakhiran `:free`.
- Base URL: `https://openrouter.ai/api/v1`.
- Contoh batas gratis (dari satu daftar, bisa berubah): sekitar 50 permintaan per hari, naik ke 1.000 per hari bila top up $10. Biasanya berlaku **per akun**, bukan per model.
- **Fallback bawaan:** parameter `models` berisi daftar model berurutan. Bila model utama down, kena batas, atau menolak menjawab, OpenRouter mencoba model berikutnya. Daftar ini dikirim lewat isi permintaan (belum tentu bisa diisi dari klien seperti Cherry Studio) dan hanya mencakup model di dalam OpenRouter.

### 2.5 Hugging Face

HF punya beberapa fungsi:

1. **Gudang model/dataset:** tempat mengunduh model untuk dijalankan lokal (Ollama, LM Studio, dan lain-lain). Model besar butuh RAM/GPU kuat; HP di Termux umumnya tidak cocok.
2. **Inference Providers (penyedia API seperti OpenRouter):** satu token HF di `https://router.huggingface.co/v1` meneruskan permintaan ke penyedia seperti Groq, Together, Fireworks, Cerebras, Nebius. Penyedia bisa dikunci lewat akhiran, misalnya `meta-llama/Llama-3.3-70B-Instruct:groq`.
3. **Inference Endpoints:** server khusus berbayar per pelanggan.
4. **Spaces:** hosting aplikasi demo.

Catatan:
- Pengguna gratis hanya mendapat kuota bulanan **kecil** (satu forum menyebut sekitar $0,10, bukan sumber resmi). PRO mendapat kredit $2 per bulan. Kalau kredit habis, API mengembalikan `402 Payment Required`.
- Sumber berbeda pendapat soal markup harga: ada yang menyebut markup kecil, ada yang menyatakan tarif penyedia diteruskan tanpa tambahan. Cek halaman harga HF.
- Katalognya condong ke **model terbuka**, jadi sebagai cadangan gratis kurang berguna dibanding OpenRouter, Gemini, atau Groq.

### 2.6 Penyedia gratis lain

| Penyedia | Catatan | Base URL (bila diketahui) |
|---|---|---|
| Gemini (AI Studio) | Kuota gratis rate-limited | `https://generativelanguage.googleapis.com/v1beta/openai` |
| OpenRouter | Model `:free`, ~50 req/hari tanpa top up | `https://openrouter.ai/api/v1` |
| Groq | Sangat cepat | `https://api.groq.com/openai/v1` |
| Cerebras | Cepat, paket gratis cukup besar | cek dokumentasi |
| NVIDIA NIM | Model besar (mis. Qwen3 235B), sekitar 40 req/menit | `https://integrate.api.nvidia.com/v1` |
| Mistral | Sekitar 1 req/detik dan ~1 miliar token/bulan; menurut satu daftar, paket gratis mensyaratkan persetujuan data pelatihan dan verifikasi telepon | cek dokumentasi |
| Zhipu AI (GLM) | Varian Flash gratis, batas tidak terdokumentasi | `https://open.bigmodel.cn/api/paas/v4/` |
| GitHub Models | Sekitar 50 sampai 150 permintaan/hari | cek dokumentasi |
| Hugging Face | Kredit gratis kecil | `https://router.huggingface.co/v1` |

Hal yang perlu diwaspadai pada paket gratis:
- **Batas sering berubah.** Cek angka terbaru.
- **Model terbaik biasanya berbayar.** Sejak April 2026, banyak model unggulan dipindah ke paket berbayar.
- **Privasi.** Sebagian layanan memakai prompt untuk melatih model berikutnya. Jangan kirim data pribadi/rahasia lewat paket gratis.
- **Hindari "key gratis" tidak resmi.**

### 2.7 geraikita

- Gateway/reseller OpenAI-compatible yang menyediakan `deepseek-v4-flash`, `glm-5.3-flash`, `qwen3.8-flash`, `qwen3.8-max`.
- Pakai seperti penyedia OpenAI-compatible lain: base URL (bot lama memakai `https://ai.geraikita.com/v1`, samakan dengan yang kamu pakai), API key, nama model.

### 2.8 Perbandingan: Gemini vs Claude vs OpenRouter

| | Gemini (Google) | Claude (Anthropic) | OpenRouter |
|---|---|---|---|
| Kunci gratis dari | Google AI Studio | Hanya kredit awal kecil (bila ada) | Daftar akun |
| Paket gratis permanen | Ada (rate-limited) | Tidak ada | Model `:free` terbatas |
| Format API | Native + OpenAI-compatible | Native Anthropic | OpenAI-compatible |

### 2.9 Claude Console (panel developer Anthropic)

**Apa itu:** dasbor web untuk developer Anthropic di platform.claude.com (console.anthropic.com mengarah ke konsol yang sama; juga disebut Anthropic Console atau Claude Platform). Fungsinya: membuat API key, mengelola organisasi dan workspace beserta peran, penagihan dan kredit, batas pengeluaran, laporan pemakaian dan biaya, serta **Workbench** (tempat mencoba prompt di browser).

**Bukan penyedia model.** Console adalah panel pengelola untuk penyedia (lapisan 4). Penyedianya adalah Anthropic lewat Claude API di `api.anthropic.com`.

| Peran | Google | Anthropic |
|---|---|---|
| Klien chat (lapisan 1) | gemini.google.com | claude.ai |
| Dasbor developer + playground + pembuat key | Google AI Studio | **Claude Console** (Workbench) |
| Penyedia / API (lapisan 4) | Gemini API | Claude API |
| Paket gratis API | Ada (terbatas) | Tidak ada paket gratis permanen |

**Perbedaan biaya dengan Google AI Studio:**
- Wajib ada metode pembayaran atau kredit sebelum permintaan berhasil. AI Studio memberi key gratis tanpa kartu.
- Kredit prabayar bisa kedaluwarsa, dan pemakaian berhenti saat saldo habis.
- Langganan claude.ai dan pemakaian API di Console ditagih **terpisah**. Akun gratis claude.ai tidak menghasilkan API key.

**Diagram: Console, aplikasi yang memakai key, dan Claude API**

```
      ┌──────────────────────────────────────────────────────────────┐
      │            CLAUDE CONSOLE  (platform.claude.com)             │
      │   buat API key · isi saldo · batas pengeluaran · Workbench   │
      └──────────────────────────────┬───────────────────────────────┘
                                     │ API key disalin ke aplikasi:
         ┌─────────────┬─────────────┼─────────────┬─────────────┐
         ▼             ▼             ▼             ▼             ▼
   Cherry Studio Cline / Kilo   Claude Code  Bot Telegram     9Router
     provider      OpenCode     (auth API)     buatanmu       LiteLLM
     Anthropic    (Anthropic)                  (Python)      (gateway)
         └───────────────────────────┬───────────────────────────┘
                                     │ permintaan + key
                                     ▼
             ┌───────────────────────────────────────────────┐
             │        CLAUDE API  (api.anthropic.com)        │
             │             penyedia / lapisan 4              │
             └───────────────────────────────────────────────┘

   Terpisah dari semua di atas: claude.ai (klien chat), langganan sendiri,
   tanpa API key, ditagih terpisah.
```

**Cara membacanya:**
- Console **tidak menjalankan model dan tidak dilalui permintaanmu**. Ia hanya tempat membuat key, mengisi saldo, dan memasang batas. Key disalin ke aplikasi, lalu aplikasi itu **langsung** memanggil Claude API.
- Semua aplikasi yang memakai key yang sama masuk ke saldo yang sama, sehingga satu aplikasi boros bisa menghabiskan jatah yang lain.
- Cherry Studio, 9Router, dan LiteLLM bisa menjadi perantara untuk alat lain.

**Bila dipakai untuk agen (lapisan 2):**

```
LAPISAN 1  Antarmuka / pengelola   Terminal │ VS Code │ herdr │ Telegram
           │
LAPISAN 2  Agen                    Claude Code │ OpenCode │ Cline/Kilo │ agen buatanmu
           │  permintaan + API key
LAPISAN 3  Gateway (opsional)      9Router │ LiteLLM │ Cherry API Gateway
           │
LAPISAN 4  Penyedia                Claude API  (api.anthropic.com)
           ▲
           │ kelola key, saldo, batas pengeluaran (bukan jalur permintaan)
           ┌──────────────────────────────────────┐
           │ CLAUDE CONSOLE (platform.claude.com) │
           └──────────────────────────────────────┘
```

- Console adalah rute autentikasi API bawaan untuk Claude Code. Untuk OpenCode, Cline, dan Kilo Code, pilih penyedia **Anthropic** dan tempel key-nya. Pakai API native, bukan lapisan kompatibel OpenAI.
- Dokumentasi menyebut Claude API juga memberi akses ke Claude Managed Agents (detailnya belum diperiksa).
- **Agen boros token:** mulai dengan `claude-haiku-5-5`. **Pisahkan key per agen** dengan workspace dan batas pengeluaran terpisah, supaya kerugian terbatas bila agen lepas kendali atau key bocor.
- **Privasi:** prompt Workbench, key, metadata pemakaian, dan data organisasi dikelola di Console Anthropic. Hindari memasukkan data sensitif tanpa kebijakan yang jelas, dan jangan menempelkan key ke Slack, email, atau dokumen bersama.

### 2.10 Model lokal: menjalankan model di komputer sendiri

"Lapisan 4 versi lokal" berarti penyedianya adalah **komputermu sendiri**: tanpa API key dan tanpa kuota harian, tetapi kecepatan dan kualitasnya bergantung pada RAM dan GPU. Internet tetap dibutuhkan saat mengunduh model (dan saat memakai alat pencarian web).

| Alat | Menjalankan model | Melatih model | Catatan |
|---|---|---|---|
| **Unsloth Studio** | Ya | Ya | Antarmuka web lokal, Beta (lihat 2.11) |
| **LM Studio** | Ya | Tidak | Aplikasi desktop berantarmuka; menelusuri Hugging Face dan mengunduh model dengan satu klik; proprietary |
| **Ollama** | Ya | Tidak | Berbasis CLI dan REST API yang kompatibel OpenAI, ramah untuk dihubungkan ke alat lain; kini punya aplikasi desktop |
| **Jan** | Ya | Tidak | Desktop sumber terbuka, mengelola model di dalam aplikasi, punya integrasi MCP |
| **GPT4All** | Ya | Tidak | Mudah dipasang, pilihan model lebih sedikit |
| **Pinokio** | Ya | Tidak | Pemasang aplikasi dan model AI lokal dengan antarmuka grafis |
| **H2O LLM Studio** | Terbatas | Ya | GUI tanpa kode khusus untuk fine-tuning |

Transformer Lab dan LLaMA-Factory juga sering disebut untuk pelatihan (dari pengetahuan saya, belum dicek di pencarian).

**Cherry Studio tidak mengunduh dan menjalankan model sendiri.** Ia klien yang terhubung ke aplikasi lain: untuk model lokal kamu memasang Ollama atau LM Studio terpisah, lalu di Cherry Studio (Settings → Model Services) menambahkannya sebagai penyedia. Ollama harus tetap berjalan, dan modelnya diunduh dan dikelola di aplikasi itu.

```
Cherry Studio (lapisan 1: antarmuka)
        │  Settings → Model Services
        ▼
Ollama / LM Studio (lapisan 4 lokal: unduh + jalankan model)
        │
        ▼
 model di komputermu
```

**Catatan kualitas:** model lokal kecil sering lemah di tool calling dan konteks panjang. Untuk agen coding, hasilnya biasanya di bawah Gemini atau model besar, kecuali perangkatmu cukup kuat. Model lokal juga bisa dipakai alat lain lewat endpoint OpenAI-compatible (OpenCode, Cline, Cherry Studio, dan lain-lain).

### 2.11 Unsloth Studio

**Apa itu:** antarmuka web sumber terbuka tanpa kode untuk **melatih, menjalankan, dan mengekspor** model terbuka secara lokal. Status: **Beta**. Bukan klien BYOK ke penyedia cloud (fitur itu tidak ditemukan).

**Fitur:**
- **Menjalankan:** mencari, mengunduh, dan menjalankan model (GGUF, LoRA adapter, safetensors); chat dengan unggahan gambar, audio, PDF, kode, dan DOCX; tool calling, pencarian web, dan eksekusi kode.
- **Melatih:** fine-tuning banyak model, diklaim pengembang lebih cepat dengan VRAM jauh lebih sedikit; Data Recipes untuk membuat dataset dari PDF, CSV, DOCX, dan lain-lain.
- **Mengekspor:** ke GGUF, safetensors, dan format lain.
- **Endpoint API inferensi:** model lokal bisa dipakai di alat seperti Claude Code dan Codex, jadi Unsloth bisa menjadi **penyedia lokal untuk alat lain**.

**Platform dan cara memasang:**
- Berjalan di Windows, Linux, WSL, dan macOS. Pemasangan lewat skrip perintah (`curl ... | sh` atau `irm ... | iex`), lalu dijalankan dengan `unsloth studio -p 8888` dan **dibuka di browser**. Jadi ia server web lokal, bukan aplikasi desktop dengan penginstal seperti Cherry Studio. Ada juga image Docker.
- **Tidak ada versi Android** di dokumentasi yang dibaca; di Termux kemungkinan tidak praktis (belum diuji).
- Bawaan hanya lokal. `-H 0.0.0.0` membukanya ke LAN (HP di Wi-Fi yang sama bisa membukanya lewat browser), dan opsi `--cloudflare` memberi URL publik. Jangan buka ke internet tanpa pengamanan.
- **Perangkat keras:** pelatihan butuh GPU NVIDIA (RTX 30/40/50 dan seterusnya); CPU mendukung chat dan Data Recipes; dukungan AMD dan Intel berubah cepat, cek dokumentasi.
- **Keamanan:** alat sisi server (pencarian web, eksekusi kode Python dan terminal) berjalan sebagai penggunamu dan aktif secara bawaan. Biarkan lokal dan baca skrip pemasangan.
- **Tidak ada fitur bot Telegram atau WhatsApp** yang ditemukan. Jika ingin, pakai Hermes sebagai gerbang pesan dengan endpoint Unsloth sebagai penyedia model, atau bot buatan sendiri yang memanggil endpoint Unsloth. Path endpoint belum diverifikasi.

**Label dalam empat lapisan:** lapisan 1 (UI web) + lapisan 4 versi lokal (mesin model di komputermu) + alat agen terbatas di lapisan 2 (tool calling, pencarian, eksekusi kode; bukan agen coding penuh). Lapisan 3 tidak ada. Pelatihan model berada **di luar** empat lapisan, karena empat lapisan menggambarkan jalur permintaan saat *memakai* model, sedangkan pelatihan *membuat atau mengubah* modelnya.

```
CHERRY STUDIO (BYOK)
┌───────────────────┐                          ┌───────────────────────────┐
│ LAPISAN 1         │  internet + API key      │ LAPISAN 4                 │
│ Cherry Studio     │ ──────────────────────→  │ Gemini / geraikita / dst. │
│ (di PC-mu)        │ ←──────────────────────  │ (di server penyedia)      │
└───────────────────┘                          └───────────────────────────┘

UNSLOTH STUDIO (lokal)
┌──────────────────────────────────────────────────────────┐
│ KOMPUTERMU: model lokal, tanpa API key, tanpa kuota      │
│ ┌──────────────────────┐     ┌─────────────────────────┐ │
│ │ LAPISAN 1            │     │ LAPISAN 4 (lokal)       │ │
│ │ UI web di browser    │ ──→ │ model yang kamu unduh   │ │
│ │ (chat, unggah file)  │ ←── │ (mis. GGUF) + llama.cpp │ │
│ └──────────────────────┘     └─────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

```
┌───────────────────────────────┐                ┌────────────────────────────────────┐
│ BENGKEL (di luar 4 lapisan)   │                │ PEMAKAIAN (4 lapisan)              │
│ 1. unduh model dasar          │ ── model ────→ │ Lapisan 1: UI chat di browser      │
│ 2. latih / fine-tuning        │                │ Lapisan 2: tool calling, pencarian │
│ 3. ekspor GGUF / safetensors  │                │            web, eksekusi kode      │
└───────────────────────────────┘                │ Lapisan 3: tidak ada               │
                                                 │ Lapisan 4: mesin model lokal       │
                                                 └────────────────────────────────────┘
                                                                     │ endpoint API lokal
                                                                     ▼
                                              Cherry Studio / OpenCode / Claude Code / Codex
```

### 2.12 Google Colab dan Kaggle: bukan VPS

Menjalankan Unsloth Studio lewat notebook (Colab atau Kaggle) memberi mesin virtual **sementara** dengan GPU. Itu bukan VPS.

```
┌─────────────────────────────────┐   ┌─────────────────────────────────┐
│ VPS (sewa server)               │   │ Google Colab (pinjam komputer)  │
├─────────────────────────────────┤   ├─────────────────────────────────┤
│ menyala terus (24/7)            │   │ hidup selama sesi saja          │
│ disk permanen                   │   │ disk ikut terhapus saat selesai │
│ IP tetap, SSH, akses root       │   │ tanpa IP tetap, SSH dibatasi    │
│ bebas memasang layanan sendiri  │   │ khusus notebook interaktif      │
│ bayar sewa bulanan              │   │ ada paket gratis (terbatas)     │
└─────────────────────────────────┘   └─────────────────────────────────┘
```

**Colab (paket gratis):**
- Sesi terputus sekitar 90 menit tanpa aktivitas dan ada batas keras sekitar 12 jam (angka pihak ketiga). Google menyatakan batas penggunaan, waktu idle, dan umur VM bervariasi dan tidak dipublikasikan.
- Tidak ada penyimpanan permanen; model yang diunduh hilang setelah sesi.
- GPU tidak dijamin (bisa dapat T4, bisa tidak sama sekali). T4 sekitar 15 GB VRAM.
- FAQ Colab menyebut contoh pembatasan seperti menjalankan antarmuka web alih-alih UI notebook dan pekerja komputasi terdistribusi; pengguna gratis sering mengalami penghentian runtime saat menjalankan UI web. Panduan lain menyebut SSH atau remote desktop bisa memicu peringatan, penghentian sesi, atau pembatasan akun. Paket berbayar mengurangi sebagian pembatasan.

**Kaggle Notebooks:**
- Dua GPU T4 (masing-masing 16 GB, total sekitar 32 GB) atau P100 16 GB. Satu sumber menyebut dual T4 mampu menjalankan model 70B, tetapi hanya dengan kuantisasi berat; anggap sebagai klaim.
- Kuota **30 jam GPU per minggu** dan batas sesi sekitar 9 sampai 12 jam (sumber berbeda). Kuotanya tetap dan terlihat, tidak sedinamis Colab.
- Akses internet di notebook butuh akun terverifikasi nomor telepon.
- Sesi interaktif yang aktif menghabiskan kuota meski tidak ada proses berjalan, dan punya batas tidak aktif sekitar 1 jam. **Hentikan sesi saat selesai.** Dua notebook GPU sekaligus menguras kuota dua kali lebih cepat.
- Simpan hasil ke `/kaggle/working`. Model yang diunduh umumnya harus diunduh ulang tiap sesi kecuali persistence diaktifkan.
- Aturan Kaggle soal menjalankan UI web lewat tunnel tidak ditemukan dengan jelas; jangan dipakai untuk layanan publik jangka panjang.

**Analisis skrip notebook Unsloth Studio (versi Colab yang dilampirkan):**
1. Memeriksa GPU (`nvidia-smi`), memasang Unsloth Studio lewat `curl | sh`, dan memastikan PyTorch CUDA terpasang.
2. Mengunduh `cloudflared`, menjalankan Studio di `127.0.0.1:9000` dengan **kata sandi acak** dan opsi `--disable-tools`.
3. Membuat tautan publik `trycloudflare.com` dan mencetak URL dan kata sandi di keluaran sel.
4. Menjalankan loop yang terus mencetak log dan statistik GPU agar sesi tidak dianggap idle, dan menyarankan memuat model GGUF 9B lewat kolom pencarian Studio.

Yang baik: kata sandi acak, server hanya `127.0.0.1` (pintu masuk satu-satunya adalah tunnel dengan autentikasi), dan alat sisi server dimatikan. Yang diwaspadai:
- Loop "anti idle" dan akses lewat UI web adalah dua hal yang dipersoalkan Colab di paket gratis; penghentian bisa terjadi kapan saja.
- **Jangan bagikan keluaran sel** (URL dan kata sandi tercetak). Hentikan sesi sebelum membagikan notebook.
- Skrip memanggil `shutil.rmtree` pada `~/.unsloth/studio`: aman di VM sementara, tetapi **jangan jalankan di PC sendiri**.
- `UNSLOTH_STUDIO_PASSWORD` dan `--disable-tools` belum diverifikasi berlaku di versi Unsloth yang terpasang; pastikan halaman Studio benar-benar meminta kata sandi.
- Colab gratis punya satu T4 (~15 GB), jadi model yang jauh lebih besar tidak muat. Di Kaggle, skrip hanya mencetak GPU nomor 0; belum diketahui apakah Studio memakai kedua GPU.
- **Kode notebook orang lain berjalan dengan akunmu.** Baca dulu kodenya, jangan menempelkan Kaggle Secrets, token Hugging Face, atau API key kecuali perlu, dan pakai token sekali pakai berizin minimal. Tunnel membuka sesimu ke internet: pastikan ada autentikasi.

**Cocok dipakai untuk:** mencoba model lokal tanpa GPU sendiri, eksperimen fine-tuning singkat, belajar. **Tidak cocok:** bot Telegram/WhatsApp 24/7, gateway seperti 9Router, penyimpanan model jangka panjang, layanan yang harus selalu tersedia. Alternatif notebook GPU gratis lain: Kaggle Notebooks, Hugging Face ZeroGPU (demo singkat), dan kredit bulanan kecil dari vendor serverless (semua sementara dan tanpa jaminan ketersediaan). Untuk server yang menyala terus: VPS berbayar, komputer di rumah, atau HP di Termux.

### 2.13 Waspada layanan API murah: model masking dan kecurangan reseller

Di media sosial banyak akun menjual "API key AI murah" lewat web app buatan sendiri. Komentar netizen **"masking gak?"** pada intinya bertanya: *apakah model yang dijual disamarkan?* Saya tidak menemukan sumber berbahasa Indonesia yang mendefinisikan kata itu, jadi ini tafsiran dari konteks dan istilah teknis yang setara.

**Arti "masking" (model masking / model substitution):** penjual mengiklankan akses ke model premium (Claude, GPT, dan lain-lain), tetapi di belakang layar memakai model yang lebih murah yang diberi nama model premium, sering dengan system prompt seperti "You are Claude, made by Anthropic". Di komunitas Tiongkok praktik ini disebut "model dilution" (掺水, "dicampur air").

```
Kamu minta : model = "claude-opus"
                                  │
                                  ▼
              ┌────────────────────────────────────────┐
              │        WEB APP / RELAY PENJUAL         │
              │  (isi dalamnya tidak bisa kamu lihat)  │
              │     kamu hanya melihat jawabannya      │
              └─────────┬────────────────────┬─────────┘
                        │                    │
                 tanpa masking          dengan masking
                        ▼                    ▼
        Claude Opus asli            model murah (mis. DeepSeek/Qwen)
          (harga mahal)             + nama dibuat "claude-opus"
                                    + prompt rahasia "Kamu Claude"
                                    → jawaban terlihat mirip
```

**Trik lain yang sering menyertai** (dari alat audit relay yang ditemukan):
- **Konteks dipotong diam-diam:** diklaim 1 juta token, kenyataannya dipotong (mis. ke 32K).
- **Streaming palsu:** jawaban ditunggu penuh lalu dipotong-potong, tanpa keuntungan kecepatan.
- **Tagihan digelembungkan:** prompt tersembunyi disuntikkan untuk menambah jumlah token yang ditagih.
- **Penggantian sebagian:** sebagian lalu lintas dialihkan ke model murah, tidak selalu (asli satu jam, diganti jam berikutnya). Karena itu satu kali tes tidak cukup.

**Kenapa netizen curiga:** harga yang jauh di bawah harga resmi adalah tanda bahaya (satu alat deteksi punya pemeriksaan anomali harga). Selisih harga bisa berasal dari penggantian model, akses tidak resmi, atau subsidi; penjual tertentu tidak bisa dinilai dari sini.

**Cara mengecek sendiri:**
1. Bandingkan harga dengan harga resmi model yang diklaim.
2. Tanyakan identitas model dengan banyak cara (langsung, tidak langsung, batas pengetahuan) dan cari jawaban yang tidak konsisten. Ini lemah, karena system prompt bisa memalsukan identitas.
3. Uji konteks: taruh satu fakta di tengah teks panjang lalu tanyakan kembali (needle-in-a-haystack).
4. Bandingkan dengan sumber tepercaya: kirim soal sulit yang sama ke API resmi dan ke penjual; model murah gagal pada soal yang model asli lulus.
5. Hitung token sendiri dan bandingkan dengan angka pemakaian di tagihan.
6. Ulangi di waktu berbeda karena penggantian bisa sebagian.

**Alat audit sumber terbuka** (belum diuji; hasilnya statistik, bukan bukti pasti; jalankan lokal dengan key uji berisaldo kecil): `zing` (identitas model, jendela konteks, tagihan, streaming), `relay-radar` (deteksi Opus yang diganti Sonnet), `llm-verify`, `tokenwatt-verify`, `fpverify`, `api-model-spy`.

**Risiko lain bagi pembeli:**
- **Privasi:** semua prompt, kode, dan isi file proyek (termasuk `.env` pada agen coding) lewat server penjual yang tidak dikenal dan bisa dicatat.
- **Saldo hilang** bila layanan tutup mendadak, terutama jika sumber aksesnya tidak resmi.
- **Ketentuan penyedia:** menjual ulang akses bisa melanggar aturan penyedia, dan key atau akun di baliknya bisa dicabut.
- **Sulit membuktikan kecurangan** setelah uang dibayar.

**Saran:** waspadai harga jauh di bawah resmi, klaim "unlimited", penjual yang tidak menyebut sumber akses, bayar di muka dalam jumlah besar, dan tidak ada jalur refund. Prinsip pengujian ini berlaku untuk penyedia pihak ketiga mana pun, termasuk gateway yang sudah dipakai. Alternatif lebih aman untuk hemat: model yang memang murah secara resmi (mis. Claude Haiku atau DeepSeek resmi) atau paket gratis resmi (Gemini AI Studio, dan lain-lain), ketimbang "diskon" untuk model unggulan.

### 2.14 Fine-tuning: apa itu dan alat yang direkomendasikan

**Apa itu:** melanjutkan pelatihan model yang sudah jadi memakai **dataset kecilmu sendiri**, supaya model lebih cocok dengan gaya, format, atau bidang tertentu. Analoginya lulusan umum yang mengambil kursus spesialis.

```
Model dasar  +  Dataset kamu (pasangan prompt → jawaban)
        │
        ▼
   Pelatihan (LoRA / QLoRA)  ←  GPU (Kaggle, Colab, RunPod, atau lokal)
        │
        ▼
 Adapter LoRA kecil ──(digabung)──→ model baru ──(ekspor GGUF)──→ Ollama / LM Studio / Unsloth Studio
        │
        ▼
 Evaluasi: bandingkan dengan model dasar pada soal uji yang belum pernah dilihat
```

**Jenis yang sering disebut:**
- **Full fine-tuning:** semua bobot model diubah; sangat boros VRAM.
- **LoRA:** hanya melatih matriks kecil tambahan (adapter); model aslinya dibekukan.
- **QLoRA:** LoRA di atas model berkuantisasi 4-bit, sehingga model 7 sampai 8B bisa dilatih di satu GPU konsumen.
- **SFT:** latihan terarah dengan pasangan prompt dan jawaban. **DPO/RLHF/GRPO:** pelatihan penyelarasan berbasis preferensi atau hadiah.

**Kapan fine-tuning, kapan RAG, kapan cukup prompt:**

| Kebutuhan | Pilihan |
|---|---|
| Instruksi dan gaya sederhana | Prompt (cepat, gratis) |
| Menjawab dari dokumen yang sering berubah | RAG (mis. Knowledge Base Cherry Studio, lihat 3.8) |
| Gaya, format, atau perilaku konsisten; model kecil untuk satu tugas; memangkas prompt panjang | Fine-tuning |

Fine-tuning kurang cocok untuk memasukkan fakta terbaru secara andal (pedoman umum dari saya, bukan dari pencarian). Satu buletin perbandingan bahkan membuka dengan kalimat bahwa kamu belum tentu perlu fine-tuning.

**Yang dibutuhkan:** dataset berkualitas (umumnya ratusan sampai ribuan contoh, format JSONL), GPU (QLoRA model 7 sampai 8B butuh sekitar belasan GB VRAM), dan evaluasi. **Risiko:** overfitting, lupa kemampuan lama, bias data, lisensi model dasar, dan privasi bila data dikirim ke cloud.

**Apakah Unsloth Studio yang direkomendasikan? Tidak mutlak.** Sumber yang dibaca membahas **Unsloth sebagai pustaka**, bukan Unsloth Studio (antarmuka web yang baru dan masih Beta), jadi tidak ada evaluasi independen khusus Studio. Panduan memilih dari satu buletin (Maret 2026):

| Tujuan | Rekomendasi |
|---|---|
| Pertama kali mencoba, ingin antarmuka web | **LLaMA-Factory** (LlamaBoard) |
| Satu GPU dan ingin efisiensi maksimal | **Unsloth** |
| Pelatihan penyelarasan (RLHF/GRPO/DPO) | **TRL** (bisa digabung dengan Unsloth) |
| Pipeline produksi berbasis konfigurasi | **Axolotl** |
| Model vision-language | **LLaMA-Factory** (dukungan terluas) |

Bintang GitHub saat itu: LLaMA-Factory 68,4 ribu, Unsloth 53,9 ribu, TRL 17,6 ribu, Axolotl 11,4 ribu. Alat-alat ini makin saling melengkapi: LLaMA-Factory punya integrasi Unsloth bawaan, dan kernel Unsloth bisa dipakai bersama TRL. Satu uji dari blog penyedia GPU cloud (kondisi uji tidak jelas): QLoRA Llama-3.1 8B pada A100 40GB selesai dalam 3,2 jam dengan Unsloth, 3,4 jam dengan LLaMA-Factory, 4,7 jam dengan TorchTune, dan 5,8 jam dengan Axolotl. Klaim Unsloth sendiri: 2 sampai 5 kali lebih cepat dan VRAM 50 sampai 80% lebih hemat; itu klaim pembuatnya.

**Untuk keadaanmu:** Unsloth Studio di Kaggle adalah jalur terdekat (model kecil 1 sampai 8B, dataset kecil, QLoRA, lalu uji dengan soal di luar data latihan). Coba prompt dan RAG dulu; fine-tuning baru bila keduanya kurang. Alternatif cloud terkelola: Together AI (bayar per token), Vertex AI, SageMaker; satu panduan memperkirakan QLoRA Llama 3 8B di RunPod kurang dari $1 (perkiraan). Cek lisensi model dasar dan jangan melatih dengan data sensitif di layanan pihak ketiga.

**Dalam empat lapisan:** fine-tuning berada di **bengkel di luar empat lapisan** (lihat 2.11); hasilnya baru dipakai di lapisan 4 lokal.

### 2.15 LLM dan spesifikasi minimum untuk menjalankannya di PC lokal

**LLM (Large Language Model)** adalah model AI berskala besar yang dilatih dari teks dalam jumlah sangat besar untuk memprediksi kata (token) berikutnya. Dari kemampuan itu ia bisa menjawab, menulis, menerjemahkan, merangkum, dan membuat kode. "Large" merujuk pada jumlah **parameter** (bobot) yang berjumlah miliaran. Contoh: GPT, Claude, Gemini, Llama, Qwen, DeepSeek, GLM. Dalam empat lapisan, LLM adalah "otak" di lapisan 4; bila dijalankan di komputer sendiri, itu lapisan 4 versi lokal.

**Istilah dasar:** *parameter* (7B = 7 miliar bobot); *token* (potongan teks, dasar kuota dan biaya); *konteks* (jumlah token yang bisa dilihat sekaligus); *inferensi vs pelatihan* (menjalankan jauh lebih ringan daripada melatih); *kuantisasi* (memperkecil presisi bobot, mis. 4-bit; Q4_K_M adalah titik tengah bawaan yang umum).

**Rumus memori:**

```
memori ≈ bobot model + KV cache (naik bila konteks panjang) + overhead runtime
bobot  ≈ (jumlah parameter × bit per bobot) ÷ 8   →  7B @ 4-bit ≈ 3,5 GB (teoretis)
```

Dalam praktik, model 7B pada Q4_K_M butuh sekitar 4 sampai 5 GB (kira-kira 0,6 GB per miliar parameter). Pada presisi penuh (FP16), tiap miliar parameter butuh sekitar 2 GB (7B ≈ 14 GB).

**Spesifikasi menurut ukuran model (Q4_K_M).** Yang menentukan model apa yang muat adalah **VRAM GPU** (atau memori terpadu pada Mac Apple Silicon), bukan CPU.

| VRAM / memori terpadu | Model yang muat | Catatan |
|---|---|---|
| ~2 sampai 4 GB | 1 sampai 3B | Sangat kecil; terbatas |
| **8 GB** | **7 sampai 8B** | Minimum praktis: chat, ringkasan, coding sederhana |
| 12 GB | ~14B | Satu sumber menyebut 14B perlu 12 GB, sumber lain 8 sampai 10 GB |
| 16 GB | 14 sampai 24B | |
| 24 GB | ~32B | Dianggap "sweet spot" oleh satu panduan |
| 40 GB atau lebih | 70B | Sekitar 40 GB pada Q4_K_M; 48 sampai 96 GB lebih lega |

Menurut satu panduan, minimum hardware 2026 adalah GPU 8 GB VRAM atau Mac Apple Silicon 16 GB memori terpadu untuk model kelas 7B; GPU kira-kira 10 kali lebih menentukan kecepatan daripada CPU.

**Tanpa GPU (CPU saja):** bisa, tetapi lambat: sekitar 5 sampai 15 token per detik untuk 7B (dibanding 90+ pada RTX 4090); GPU 12 GB VRAM atau lebih disarankan untuk pemakaian praktis. RAM sistem berperan seperti VRAM: 7B Q4 butuh sekitar 4 sampai 5 GB, jadi PC dengan RAM 16 GB cukup untuk mencoba.

**Jangan sampai "tumpah" ke RAM:** penurunan terbesar terjadi saat model tumpah dari GPU ke CPU. Contoh satu panduan: 7B yang berjalan 45 token/detik di GPU turun ke 8 token/detik begitu sekitar 10% lapisan jatuh ke RAM sistem. Solusinya model lebih kecil atau VRAM lebih besar.

**Hal lain:** konteks panjang menghabiskan sisa VRAM; **model MoE** tetap butuh VRAM untuk seluruh bobot (mis. "109B total, 17B aktif" tetap perlu muat 109B); siapkan SSD dengan ruang kosong 50 GB atau lebih (saran umum); GPU NVIDIA umumnya dukungannya paling matang, AMD dan Intel berubah cepat.

| Tingkat | Spesifikasi kira-kira | Hasil |
|---|---|---|
| Coba-coba | CPU modern + RAM 16 GB, tanpa GPU | Model 1 sampai 7B, pelan |
| Minimum praktis | GPU 8 GB VRAM (atau Mac 16 GB) + RAM 16 GB + SSD | Model 7 sampai 8B, cukup nyaman |
| Nyaman | GPU 12 sampai 16 GB + RAM 32 GB | Model 14 sampai 24B |
| Serius | GPU 24 GB (kelas RTX 3090/4090) | ~32B; 70B butuh 40 GB atau lebih |

**Alat:** Ollama, LM Studio, Jan, Unsloth Studio (Beta) (lihat 2.10 dan 2.11). Mulai dengan Q4_K_M; naik ke Q8 atau FP16 hanya bila VRAM longgar. Model lokal kecil (7 sampai 8B) sering lemah di tool calling dan konteks panjang, jadi untuk agen coding hasilnya biasanya di bawah Gemini atau model besar; untuk chat, ringkasan, dan dokumen pribadi sudah berguna, tanpa kuota atau biaya per token. Angka di atas dari beberapa panduan 2026 yang sedikit berbeda; anggap perkiraan dan cek kebutuhan tiap model di halamannya.

### 2.16 "OpenAI-compatible": arti, batasan, dan cara menguji

**Arti:** API yang menerima permintaan berformat sama seperti API OpenAI (terutama Chat Completions) dan mengembalikan respons yang bisa dibaca klien OpenAI, sehingga cukup mengganti `base_url`, API key, dan nama model. Ini soal **format "colokannya"**, bukan berarti produknya milik OpenAI atau modelnya sama dengan GPT.

```
Aplikasi: Cherry Studio / OpenCode / Cline / skrip (OpenAI SDK)
   │  bicara dalam format OpenAI:  POST {base_url}/chat/completions
   ▼
┌──────────────────────────────────────────────────────────────┐
│ Yang diganti hanya 3 hal:  base_url · API key · nama model   │
├──────────────────────────────────────────────────────────────┤
│ Groq │ Gemini │ OpenRouter │ DeepSeek │ Mistral │ geraikita  │
│ 9Router │ freellmapi │ Ollama / LM Studio (lokal) │ ...      │
└──────────────────────────────────────────────────────────────┘
```

**Bentuk teknis:**

```
POST {base_url}/chat/completions
Authorization: Bearer <API_KEY>
{ "model": "nama-model-di-penyedia",
  "messages": [ {"role":"system","content":"..."}, {"role":"user","content":"..."} ],
  "stream": false }

→ { "choices": [ { "message": {"role":"assistant","content":"..."} } ],
    "usage": { ... } }
```

Parameter umum: `temperature`, `max_tokens`, `top_p`, `stream`; opsional `tools` untuk function calling; rute pendamping `/v1/models` dan `/v1/embeddings`. Kenapa banyak penyedia mengklaimnya: standar de facto, sehingga ekosistem alat bisa dipakai ulang hanya dengan mengganti `base_url`, dan gateway (9Router, LiteLLM, freellmapi) menerjemahkan penyedia lain ke format ini.

**Yang TIDAK dijamin:**
- **Cakupan sempit:** hampir selalu hanya permukaan Chat Completions, kadang Completions dan Embeddings; Assistants, fine-tuning, dan batch umumnya tidak ada; dukungan Responses API bervariasi.
- **Parameter tidak semua diterima:** parameter tak didukung bisa ditolak (400), dibuang diam-diam, atau dialihkan, tergantung penyedia (dokumentasi Google menyatakan parameter tak didukung diabaikan).
- **Perilaku berbeda** pada tool calling dan streaming; JSON Schema, vision, dan logprobs bergantung penyedia dan model.
- **Model tetap berbeda:** nama model, kualitas, penghitungan token, dan harga.
- **Chat Completions vs Responses:** agen yang lebih baru (mis. Codex) sering memakai Responses API; satu panduan menunjukkan permintaan Responses bisa diam-diam diturunkan menjadi Chat Completions dan data `usage` dihilangkan atau memakai ID model berbeda. Lolos Chat Completions tidak membuktikan dukungan Responses.
- **Bukan jaminan keaslian model:** klaim "compatible" tidak menjamin model yang diminta yang menjawab (lihat 2.13).

**Variasi alamat (penyebab 404 yang umum):** SDK biasanya menambahkan `/chat/completions` ke `base_url`. Contoh basis: `https://api.mistral.ai/v1`, `https://api.groq.com/openai/v1`, `https://api.deepseek.com`, Gemini `.../v1beta/openai/`. 404 sering berarti `/v1` kurang atau dobel.

**Cara menguji kompatibilitas penyedia:**
1. `GET /v1/models`: lihat ID model persis.
2. Chat minimal: cek `role`, `content`, `finish_reason`, `usage`.
3. Streaming (`stream: true`): pastikan alirannya berakhir bersih.
4. Tool calling: pakai skrip uji di 5.4 (penting untuk agen).
5. `/v1/responses` bila alatmu memakainya (mis. Codex), diuji terpisah.
6. Parameter yang kamu pakai (mode JSON, `response_format`).
7. Error: key salah harus 401, model salah 404 atau 400.
8. Bandingkan `usage` dengan perkiraan tokenmu.

**Kaitan dengan setup:** Gemini, Groq, OpenRouter, geraikita, 9Router, freellmapi, dan Ollama semuanya "OpenAI-compatible" tetapi detailnya berbeda. Claude punya API native (Messages API) yang berbeda, dan Anthropic menyebut lapisan kompatibelnya untuk pengujian, bukan produksi (lihat 2.9 dan 7.5). Untuk agen coding, pastikan penyedia lolos uji tool calling dan streaming, dan cek apakah alatmu memakai Chat Completions atau Responses. "Compatible" tidak menjamin privasi atau kualitas.

---

## 3. Klien Chat (Lapisan 1)

### 3.1 Cherry Studio (desktop)

- Klien AI desktop gratis dan sumber terbuka untuk Windows, macOS, Linux. Menyatukan banyak penyedia dalam satu aplikasi. Data (riwayat chat, pengaturan) **disimpan lokal** di perangkat.
- Fitur: jawaban beberapa model dibandingkan berdampingan, MCP (alat untuk model), mode agen otonom, pencarian web.
- Ada aplikasi mobile Cherry Studio dan fitur "koneksi perangkat" lewat LAN/VPN. Apakah riwayat chat ikut tersinkron lewat jalur itu **(belum diverifikasi)**.

**Menambahkan penyedia (Settings → Model Service):**

1. **Gemini:** pilih penyedia Gemini, tempel API key, tambahkan model Gemini.
2. **Anthropic:** pilih penyedia Anthropic bila punya key resmi.
3. **geraikita / gateway apa pun:** klik **Add**, tipe **OpenAI-compatible**, isi nama, API key, Base URL, lalu tambahkan nama model satu per satu.
4. Pilih model dari dropdown saat mengobrol.

### 3.2 Chatbox (desktop dan HP)

- Tersedia di Windows, macOS, Linux, dan Android/iOS, sehingga tampilannya bisa sama di semua perangkat.
- Penyedia kustom memakai mode **OpenAI API Compatible**: API Host (mis. `https://ai.geraikita.com/v1`) dan API Path `/chat/completions`.

### 3.3 RikkaHub (Android)

- Aplikasi chat AI khusus Android. Mendukung banyak penyedia (OpenAI, Google, Anthropic, dan API lain), model bisa diganti bebas, menerima input gambar, dokumen, dan PDF. Situs: rikka-ai.com.
- Setelan: penyedia Gemini (tipe Google/Gemini) dan satu penyedia OpenAI-compatible untuk geraikita. Nama menu bisa berbeda antar versi.

### 3.4 Alternatif klien chat

| Klien | Catatan |
|---|---|
| Jan | Desktop; model lokal atau penyedia cloud |
| Msty | Berbayar (sekitar $50/tahun); chat bercabang; penyedia online |
| LobeChat, Open WebUI, LibreChat | Berbasis web, dijalankan di server/komputer sendiri; LibreChat condong ke multi-pengguna |
| AnythingLLM | Fokus chat dengan dokumen dan agen |
| 5ire | Desktop, mendukung MCP |

### 3.5 Pengaturan sinkronisasi antar perangkat

- Pengaturan dan riwayat chat Cherry Studio/Chatbox disimpan lokal per perangkat. API key harus dimasukkan lagi di tiap perangkat.
- **Diluruskan:** Cherry Studio **punya** fitur **Channels** untuk menghubungkan Agent ke aplikasi pesan, termasuk Telegram (lihat 3.9). Klaim lama di catatan ini bahwa Cherry Studio tidak punya bot Telegram bawaan salah/usang. Untuk alternatif satu riwayat bersama, lihat 7.4.

### 3.6 Cherry Studio API Gateway (gateway lokal)

Menu: **Settings → API Gateway** (dulu bernama "API Server"). Keterangan di aplikasi: mengekspos kemampuan AI Cherry Studio lewat HTTP API yang kompatibel dengan OpenAI dan Anthropic.

**Fungsi:** menjadikan Cherry Studio **pintu masuk lokal untuk program lain**. Penyedia dan key yang sudah kamu atur di Cherry Studio bisa dipakai ulang oleh alat lain (ekstensi coding, skrip, agen) tanpa memasukkan key penyedia lagi di alat itu. Alat lain hanya menyimpan alamat lokal dan key dari gateway. Gateway juga menjadi layanan internal yang wajib menyala untuk fitur **agen** Cherry Studio; untuk chat, gambar, dan terjemahan biasa tidak perlu dinyalakan.

```
Cline / Kilo Code / skrip / agen → Cherry Studio API Gateway (127.0.0.1:23333) → Gemini / geraikita / dst.
                                    (memakai key lokal dari Cherry)               (memakai key aslimu)
```

**Isi menunya:**
- **Status (start/stop/restart):** menyalakan atau mematikan server. Port bawaan **23333**, bisa diganti ke port bebas 1000 sampai 65535, dan **hanya bisa diubah saat gateway berhenti**. Error "address already in use" berarti port dipakai program lain atau instans Cherry Studio kedua.
- **Alamat URL:** `http://127.0.0.1:<port>` (menurut dokumentasi memakai `http`, bukan `https`).
- **API key dan header Authorization:** kunci untuk **masuk ke gateway** (bukan key Gemini/geraikita). Program lain mengirim `Authorization: Bearer <API Key>`. Header bisa disalin langsung dari halaman. Key dan port tidak bisa diubah saat gateway berjalan.

**Cara memakai dan menguji:**
1. Pastikan modelnya bisa mengobrol normal di Settings → Model Services (gateway tidak menyediakan model sendiri; ia butuh minimal satu penyedia dan model yang berfungsi).
2. Klik **Start** sampai status **Running**; halaman menampilkan URL dan tautan ke dokumentasi API.
3. Uji bertahap: minta daftar model dulu, lalu kirim teks pendek, baru sambungkan aplikasi penuh. Contoh (path dan format nama model perlu dicocokkan dengan dokumentasi API di halaman gateway): `curl http://127.0.0.1:23333/v1/models -H "Authorization: Bearer KEY"`.
4. Kriteria berhasil: status Running, daftar model terbaca, permintaan teks pendek sukses, dan klien tidak bisa memanggil lagi setelah gateway dihentikan.

**Keamanan dan batasan:**
- Dokumentasi lama menyebut server hanya mendengarkan di `127.0.0.1` (tidak terbuka ke jaringan lokal atau internet; untuk lintas mesin disarankan SSH reverse tunnel). Dokumentasi baru membahas akses dari perangkat lain dan menegaskan bahwa itu **memperluas paparan**, jadi harus memeriksa sendiri pengaturan listening, firewall, dan kontrol akses. Tetap gunakan lokal saja kecuali sangat perlu.
- Key bisa memakai **semua penyedia** di Cherry Studio. Jangan taruh di repositori, tangkapan layar, atau log bersama. Bila bocor: hentikan gateway, klik **Regenerate**, perbarui semua klien lokal.
- Akibat praktis: **bot Telegram di HP (Termux) tidak bisa memakainya** karena `127.0.0.1` hanya menunjuk ke komputer yang sama.
- Cherry Studio kemungkinan harus tetap berjalan agar gateway aktif. Menghentikan gateway memutus agen dan koneksi kanal yang sedang berjalan.
- Biaya dan kuota tetap dikenakan oleh penyedia sebenarnya; rekap pemakaian bisa dilihat di Settings → Usage Statistics.
- Dokumentasi tidak menyebut **fallback otomatis**. Satu laporan bug di repositori Cherry Studio menyebut pesan error dari penyedia hulu bisa disamarkan dari pengguna, yang menyulitkan pelacakan error kuota.

**Perbandingan dengan 9Router:**

| | Cherry Studio API Gateway | 9Router |
|---|---|---|
| Sumber konfigurasi | Penyedia dan key yang sudah ada di Cherry Studio | Dikonfigurasi terpisah di dasbornya |
| Fallback otomatis | Tidak ditemukan di dokumentasi | Ya (combo, tiga tingkat) |
| Dasbor kuota | Tidak ada | Ada |
| Jangkauan | Komputer yang sama | Bisa diatur lebih luas |
| Cocok untuk | Memakai ulang setup Cherry untuk alat lain | Fallback dan banyak akun |

### 3.7 Code Mate (alat coding CLI di Cherry Studio)

**Code Mate** adalah halaman di Cherry Studio untuk **memasang, mengonfigurasi, dan menjalankan alat coding berbasis command line**. Ia mengenali salinan yang dikelola Cherry Studio dan juga CLI yang sudah ada di sistem (PATH). Daftar alat yang terlihat di dokumentasi antara lain Claude Code, OpenAI Codex, Antigravity CLI, OpenCode, Qwen Code, Kimi Code, GitHub Copilot CLI, Hermes Agent, OpenClaw, dan lain-lain (daftar berubah antar versi).

- **Menyambungkan model:** untuk CLI yang memakai model dari Cherry Studio, daftar penyedia yang kompatibel ditampilkan di sisi kanan, termasuk **Unified Gateway** ("Any CLI, every model") yang mengarahkan CLI lewat gateway Cherry Studio sehingga bisa memakai model apa pun yang sudah kamu atur. CLI dengan login akun sendiri tetap memakai login aslinya.
- **Alur:** buka Code Mate dari Launchpad → pilih alat dan **Install** → pilih penyedia/model → pilih **folder proyek** dan terminal → **Launch** → jalankan perintah baca-saja dulu untuk memastikan akun, model, dan direktori benar sebelum mengizinkan perubahan file.
- **Claude Code:** ada dua mode model, **General** (semua permintaan memakai satu model) dan **Detailed** (model berbeda per peran: Opus, Sonnet, Haiku, Subagent, dan lain-lain). Pakai Detailed hanya bila memang perlu.
- **Sumber instalasi:** Cherry Studio Managed (dikelola di Code Mate), System PATH (diperbarui lewat package manager aslinya), atau bawaan aplikasi. Bila CLI tidak terdeteksi, pastikan perintahnya jalan di terminal login lalu mulai ulang aplikasi.
- Hasil dengan model non-Claude pada Claude Code bisa bervariasi (lihat 9.3).

Untuk memakai kedua fitur ini bersama VS Code, lihat 9.11.

### 3.8 Knowledge Base (RAG): menjawab dari dokumenmu, mirip NotebookLM

Cherry Studio bisa menjawab pertanyaan seputar sumber yang kamu sediakan lewat fitur **Knowledge Base** (sejak v0.9.1). Ide dasarnya mirip NotebookLM, tetapi caranya berbeda.

**Sumber yang bisa ditambahkan:** file (PDF, DOCX, TXT, dan lain-lain), folder (file berformat yang didukung divektorkan otomatis), URL, sitemap (XML), dan catatan teks.

```
Dokumen (PDF / Word / URL / catatan)
        │ dipecah menjadi potongan kecil
        ▼
Model embedding ──→ vektor ──→ database lokal (libSQL) di komputermu
                                      ▲
Pertanyaanmu ──→ model embedding ─────┘ cari potongan paling mirip
                                      │
                                      ▼
   potongan relevan + pertanyaan ──→ model chat ──→ jawaban
```

Dokumen dipecah menjadi potongan sekitar 200 sampai 500 karakter (angka dari dokumentasi versi Jepang), diubah model embedding menjadi vektor, dan disimpan bersama potongan aslinya di database lokal. Data dan salinan dokumen disimpan lokal di direktori data Cherry Studio.

**Langkah singkat:**
1. Di Model Services, cari model embedding (ada filter "Embedding") dan tambahkan ke "My Models". Dokumentasi memakai `bge-m3` sebagai contoh.
2. Klik ikon Knowledge Base di bilah kiri, **Add**, beri nama dan pilih model embedding.
3. Tambahkan file, folder, URL, atau catatan; tunggu vektorisasi selesai.
4. Uji lewat tombol cari di halaman itu untuk melihat potongan yang ditemukan.
5. Di chat, pilih knowledge base sebagai sumber jawaban.

**PDF hasil scan:** prapemrosesan dokumen dengan OCR membutuhkan Cherry Studio v1.4.8 atau lebih baru. **Ilustrasi dalam dokumen belum diubah menjadi vektor** dan perlu diubah manual menjadi teks.

| | Cherry Studio Knowledge Base | NotebookLM |
|---|---|---|
| Dasar | RAG: hanya potongan paling relevan yang dikirim ke model | Dirancang khusus menjawab dari sumbermu (setahu saya) |
| Pertanyaan menyeluruh ("rangkum seluruh buku") | Bisa lebih lemah (model hanya melihat potongan) | Umumnya lebih baik |
| Model | Bebas (BYOK, termasuk lokal) | Model Google |
| Fitur ekstra (ringkasan audio, peta pikiran, panduan belajar) | Tidak ada | Ada (setahu saya) |
| Penyimpanan | Lokal di komputermu | Cloud Google |
| Kualitas | Tergantung model embedding, ukuran potongan, OCR | Dikelola Google |

Rincian NotebookLM dalam tabel berasal dari pengetahuan saya, bukan dari pencarian.

**Hal yang perlu diketahui:**
- **Butuh model embedding.** Belum diverifikasi apakah Gemini atau geraikita-mu menyediakannya. Bila tidak, `bge-m3` bisa dijalankan lewat Ollama atau penyedia lain.
- **Privasi:** potongan teks dikirim ke penyedia embedding dan potongan yang ditemukan dikirim ke model chat. Untuk dokumen sensitif jalankan embedding dan chat secara lokal (embedding lokal lewat Ollama/LM Studio memungkinkan proses offline, dan model chat sebaiknya juga lokal). Model gratis (mis. Gemini gratis) datanya bisa dipakai penyedia.
- Untuk sedikit dokumen, lebih sederhana mengunggah file langsung ke chat dengan model berkonteks panjang seperti Gemini. Knowledge Base cocok untuk banyak dokumen.
- Bila dokumen berubah atau bertambah, perbarui isi knowledge base.

### 3.9 Channels: Agent Cherry Studio ke Telegram dan aplikasi pesan (koreksi)

> **Koreksi.** Versi catatan sebelumnya menyatakan Cherry Studio tidak punya bot Telegram bawaan. Itu **salah atau usang**. Dokumentasi dan berkas lokalisasi aplikasinya menunjukkan fitur **Channels**.

- **Fungsi:** menghubungkan **Agent** Cherry Studio ke platform pesan (Feishu, Telegram, Discord; berkas aplikasi juga memuat pengaturan Slack). WhatsApp tidak terlihat di daftar.
- **Syarat:** API Gateway Cherry Studio (lihat 3.6) harus aktif; menghentikannya memutus agen dan koneksi kanal yang berjalan.
- **Telegram:** pengaturannya berupa token bot dan daftar ID chat yang diizinkan, memakai long polling. **Cherry Studio harus tetap berjalan** agar bisa menerima pesan. Menurut string aplikasi, daftar ID kosong berarti semua chat diizinkan: isi dengan ID-mu supaya kuota tidak dipakai orang lain.
- **Belum diverifikasi:** apakah percakapan Telegram dan sesi agen di Cherry Studio saling terhubung, kemampuan agen dibanding bot buatan sendiri, dan apakah kanal bekerja saat jendela utama ditutup.
- Konsekuensi arsitektur: PC (atau perangkat yang menjalankan Cherry Studio) harus menyala. Untuk perbandingan dengan Hermes dan bot sendiri, lihat 7.4.

### 3.10 LibreChat (platform chat web self-hosted)

**Apa itu:** platform chat AI sumber terbuka yang dijalankan di **servermu sendiri** (librechat.ai), satu antarmuka web untuk banyak model. Menurut situsnya ada 46,9 ribu bintang GitHub, 61,5 juta unduhan kontainer, dan 422 kontributor; demo di chat.librechat.ai. Sebuah banner menyebut LibreChat bergabung dengan ClickHouse untuk "Agentic Data Stack" (dampaknya pada arah proyek belum diperiksa).

**Fitur:** **Agents** (berkas, alat, skill yang bisa dipakai ulang, subtugas yang didelegasikan; juga **Subagents** dan **Skills**); **Models** (OpenAI, Google, Anthropic, AWS Bedrock, Azure OpenAI, Mistral, Groq, DeepSeek, xAI, OpenRouter, Ollama, vLLM, Hugging Face, serta gateway LiteLLM, Portkey, Helicone); **Artifacts**, **Projects**, **Code Interpreter** (eksekusi kode terisolasi), **MCP**, **Memory** (konteks bertahan antar percakapan), **Web Search** (dengan reranking), pencarian pesan; autentikasi organisasi (SSO lewat OAuth, SAML, LDAP, dan 2FA). Instalasi lokal atau jarak jauh, umumnya lewat Docker.

**BYOK: Ya, tiga cara:**
1. **Key dari admin:** disimpan di `.env`, dirujuk dari `librechat.yaml` dengan `${NAMA_VAR}`; semua pengguna memakai key itu.
2. **`user_provided`:** tiap pengguna memasukkan key-nya sendiri dari UI. Endpoint bawaan: setel di `.env` (mis. `OPENAI_API_KEY=user_provided`); endpoint kustom: `apiKey: "user_provided"` di `librechat.yaml`. Di UI ada ikon gir **Set API Key** dengan **Revoke** dan **Revoke All**. Saat `user_provided`, hanya model yang ada di daftar yang tersedia (model baru harus ditambah manual); `baseURL` juga bisa `user_provided`.
3. **Endpoint kustom:** layanan OpenAI-compatible ditambah lewat `endpoints.custom` (nama, `apiKey`, `baseURL`, daftar model; mis. OpenRouter dan Ollama). Untuk API Messages Anthropic asli gunakan `provider: "anthropic"`. Beberapa API ketat butuh `dropParams` (mis. Fireworks dan Groq); untuk Ollama di dalam Docker, `localhost` diganti `host.docker.internal`. Secara prinsip geraikita, 9Router, dan freellmapi bisa ditambahkan sebagai endpoint kustom.

Pola kerjanya: `librechat.yaml` mendefinisikan endpoint, `.env` menyimpan key, dan untuk Docker berkas konfigurasi dipasang lewat `docker-compose.override.yml` lalu dijalankan ulang.

```
Browser / HP (pengguna yang kamu izinkan login)
        │  web; riwayat tersimpan di server
LAPISAN 1  LibreChat (server self-hosted: Docker atau lokal)
              │  chat · Artifacts · Projects · pencarian pesan · SSO/2FA
LAPISAN 2  Agents + Subagents + Skills + MCP + Code Interpreter  (+ Memory, Web Search)
              │
LAPISAN 3  (opsional) LiteLLM / Portkey / Helicone / 9Router / freellmapi sebagai endpoint
              │
LAPISAN 4  Penyedia BYOK: key admin (.env) atau `user_provided` (tiap pengguna mengisi sendiri)
```

**Posisi:** klien chat berbasis web di server (lapisan 1) dengan fitur agen cukup lengkap di lapisan 2; tanpa gateway bawaan tetapi bisa memakai gateway sebagai endpoint. Ini klien "riwayat bersama dari semua perangkat" yang disebut di 7.4.

| Produk | Jenis | Hosting | Multi-pengguna | BYOK | Catatan |
|---|---|---|---|---|---|
| **LibreChat** | Platform chat web + agen | Server sendiri | Ya (SSO, LDAP) | Ya (admin atau `user_provided`) | Agents, MCP, Memory, Artifacts |
| **Cherry Studio** | Aplikasi desktop | Komputer sendiri | Tidak | Ya | Knowledge Base, Channels, API Gateway |
| **Open WebUI** | Platform chat web | Server sendiri | Ya | Ya | Biasanya dipasangkan dengan Ollama (dari pengetahuan umum) |
| **LobeChat** | Platform chat web | Server sendiri | Ya | Ya | Lihat 3.4 |
| **AnythingLLM** | Chat dengan dokumen + agen | Desktop atau server | Ya (versi server) | Ya | Fokus RAG |
| **Chatbox / Jan / Msty** | Aplikasi desktop | Komputer sendiri | Tidak | Ya | Lebih ringan |
| **Dify / Flowise** | Pembuat aplikasi LLM | Server sendiri | Ya | Ya | Membangun alur dan aplikasi |

**Hal yang perlu diperhatikan:** butuh server (Docker dengan beberapa layanan pendukung; rincinya di dokumentasi); bila diakses dari internet aktifkan autentikasi dan sebaiknya di belakang jaringan privat (mis. Tailscale, lihat 5.10); key literal di `librechat.yaml` tersimpan sebagai teks biasa dan tidak direkomendasikan (pakai `${VAR}`); cara penyimpanan key `user_provided` tidak diperiksa (pakai key berbatas pengeluaran); dengan key admin semua pengguna berbagi kuota; demo publik jangan dipakai untuk data atau key pribadi; kemampuan agen dan detail instalasi belum diuji. **Cocok untukmu:** bila ingin satu antarmuka web untuk banyak model BYOK dengan riwayat di server plus agen, MCP, dan memori; bila cukup di satu PC, Cherry Studio lebih sederhana.

---

## 4. Pencarian Web untuk AI (pelengkap klien chat)

### 4.1 Mengapa model tidak tahu peristiwa terbaru

Model punya **batas pengetahuan** (tanggal akhir pelatihan). Peristiwa sesudahnya (misalnya juara Piala Dunia 2026) tidak diketahui kecuali model diberi hasil pencarian web. Menambahkan tanggal hari ini ke system prompt membantu untuk "hari ini tanggal berapa", tetapi **tidak** membuat model tahu siapa juaranya. Pengetahuan itu hanya datang dari hasil pencarian.

Bot Telegram yang hanya meneruskan chat ke `/chat/completions` tidak mencari apa pun. Pencarian baru terjadi lewat perintah khusus (`/cari`). Cherry Studio bisa menjawab karena pencarian web (ikon globe) menyala.

### 4.2 Pencarian web di Cherry Studio (Settings → Web Search)

> **Diluruskan.** Versi sebelumnya menyebut jalur tanpa key adalah "pencarian lokal" (jendela browser tersembunyi yang mengambil hasil Google/Bing). Itu berasal dari rujukan lama. Di versi Cherry Studio yang diperiksa langsung lewat menu pengaturan, jalur tanpa key bawaannya adalah **exaMCP**.

**Temuan dari menu pengaturan:**
- **Search service providers** (pilih satu): **exaMCP (default, tanpa API key)**, zhipu, tavily, searxng, exa, bocha, querit, jina, firecrawl, parallel, serply, duckduckgo.
- **Pengaturan bawaan:** API host `https://mcp.exa.ai/mcp`, jumlah hasil 5, metode kompresi "cutoff", batas 2.000 karakter. Arti "cutoff" saya tafsirkan sebagai pemotongan isi tiap hasil hingga batas karakter **(belum diverifikasi)**. Nilai ini hemat token dan layak ditiru di bot.
- Ikon globe harus diaktifkan **di setiap jendela chat**; pengaturan global tidak otomatis berlaku untuk semua sesi.

**Alur yang terjadi:**

```
Pertanyaan → Cherry Studio mengirim kueri ke exaMCP (mcp.exa.ai)
→ 5 hasil kembali, tiap hasil dipotong sekitar 2.000 karakter
→ teks hasil disisipkan ke prompt → model menjawab dari teks itu
```

Karena jawaban diambil dari teks hasil pencarian di dalam prompt, **batas pengetahuan model tidak lagi menghalangi**. Itulah sebabnya Cherry Studio bisa menjawab juara Piala Dunia 2026 meskipun modelnya berhenti dilatih sebelum turnamen dimulai.

**Exa MCP (default):**
- Server MCP hosted milik Exa: pencarian web dan pengambilan halaman dengan isi yang sudah bersih. Bisa dipakai **tanpa API key** pada paket gratis yang dibatasi (rate-limited). Key hanya perlu bila terkena batas (error 429).
- Angka batas MCP **tidak diterbitkan** Exa. Satu artikel menyebut sekitar 2 permintaan/detik dan 50 permintaan/hari per IP tanpa key; anggap itu perkiraan.
- Bila kena batas: isi API key Exa di pengaturan penyedia, atau pindah ke penyedia lain di daftar.

**Kelompok penyedia pencarian (hasil pengamatan, kebutuhan key tiap penyedia belum semuanya diperiksa):**

| Kelompok | Contoh | Catatan |
|---|---|---|
| Tanpa key | exaMCP, duckduckgo | Gratis, ada batas pemakaian |
| API dengan key | tavily, exa, jina, firecrawl, parallel, serply, bocha, zhipu, querit | Kuota gratis bervariasi |
| Dijalankan sendiri | searxng | Butuh server sendiri |
| Bawaan model | mis. Gemini | Jalur terpisah di pengaturan model |

**Privasi dan keamanan:** kueri (dan kemungkinan konteks pertanyaan) dikirim ke server pihak ketiga (Exa, atau penyedia yang dipilih), jadi jangan menulis data pribadi/rahasia di pertanyaan yang memicu pencarian. Isi halaman web masuk ke prompt dan diperlakukan sebagai masukan yang **tidak sepenuhnya tepercaya** (halaman bisa memuat instruksi yang mengarahkan model); verifikasi jawaban penting dari sumbernya.

### 4.3 Pencarian untuk bot Telegram (di Termux)

Bot tidak punya jendela browser sungguhan, jadi menarik halaman Google/Bing langsung lewat `httpx` cepat diblokir atau kena CAPTCHA. Pilihan realistis adalah API pencarian:

| Layanan | Kuota gratis (per Okt 2026) | Catatan |
|---|---|---|
| Tavily | 1.000 kredit/bulan, tanpa kartu | Pencarian dan ekstraksi halaman |
| Firecrawl | 1.000 kredit/bulan, tanpa kartu | Sumber lama menyebut 500; cek dashboard |
| Brave Search | Tidak lagi gratis | Paket gratis dihapus Februari 2026; kini kredit bulanan $5 dan butuh kartu |
| DuckDuckGo tanpa key | Gratis | Tidak resmi, hasil dari satu sumber, sering tidak stabil; beberapa library butuh komponen yang sulit dipasang di Termux |

- Tavily/Firecrawl bisa dipanggil lewat REST dengan `httpx`, tanpa library tambahan.
- Hasil pencarian masuk ke prompt, sehingga **memakai token model**. Batasi 3 sampai 5 hasil dengan potongan teks pendek.
- Pencarian otomatis di bot: deteksi pertanyaan bertema "terbaru/juara/sekarang/2026", jalankan pencarian, lalu kirim hasilnya ke model.
- Meniru exaMCP di bot lebih rumit daripada REST biasa: endpoint MCP butuh inisialisasi sesi lewat protokol MCP. Tavily/Firecrawl lewat `httpx` tetap jalur paling sederhana.
- Membaca satu URL di bot cukup satu permintaan GET lewat `httpx` ke `https://r.jina.ai/{url}` (lihat 4.4), tanpa library tambahan. Bisa dijadikan perintah `/baca <url>`.

### 4.4 Penyedia pengambil URL (URL fetch provider) di Cherry Studio

Selain **Search service providers**, menu Web Search punya bagian **URL fetch provider** dengan pilihan: querit, fetch, **jina (default)**, firecrawl, crawl4AI. Default Jina tampil dengan kolom API key kosong dan API host `https://r.jina.ai`.

**Fungsinya: mencari dan membaca adalah dua tahap berbeda.**

| | Search service provider | URL fetch provider |
|---|---|---|
| Tugas | Menemukan halaman yang relevan | Mengambil isi lengkap **satu URL tertentu** |
| Masukan | Kata kunci atau pertanyaan | Alamat halaman (URL) |
| Keluaran | Daftar hasil (judul, URL, kutipan, kadang isi) | Isi halaman yang sudah dibersihkan menjadi teks/Markdown |
| Contoh | exaMCP, Tavily, DuckDuckGo | Jina, Firecrawl, Crawl4AI |

Pengambil halaman biasanya dipakai ketika mesin pencari hanya mengembalikan URL dan kutipan singkat, atau ketika kamu memberi URL langsung dan meminta model merangkum isinya. Karena exaMCP sudah mengembalikan isi halaman yang bersih, fetch provider kemungkinan jarang dibutuhkan untuk pencarian biasa. **Kapan persisnya Cherry Studio memanggilnya belum ditemukan di dokumentasi** (lihat Bagian 14).

**Pilihan di daftar:**
- **Jina Reader (default):** mengubah URL yang sudah ada menjadi konten siap pakai LLM (Markdown). Cukup menaruh URL setelah alamat Reader: `https://r.jina.ai/https://example.com`. **Mode dasar bisa dipakai tanpa key** (anonim, batas lebih rendah); fitur ReaderLM-v2 butuh key. Isi key gratis dari Jina hanya bila muncul error batas.
- **Firecrawl:** butuh key; lebih lengkap (crawling, pencarian, ekstraksi terstruktur).
- **Crawl4AI:** bekerja lokal memakai browser Chromium headless dengan rendering JavaScript, tanpa key eksternal; cocok untuk situs berat JavaScript. Kemungkinan butuh pemasangan lokal (belum diperiksa).
- **fetch** dan **querit:** keterangannya tidak ditemukan. "fetch" kemungkinan pengambilan HTTP sederhana (dugaan).

**Cara menguji:** nyalakan web search, minta "ringkas isi halaman ini: [URL]", lalu cek apakah isi ringkasan sesuai halaman.

**Privasi:** URL yang dibaca lewat Jina melewati server Jina; jangan dipakai untuk halaman pribadi/internal. Halaman yang butuh login umumnya tidak bisa diambil. Isi halaman tetap masukan yang tidak sepenuhnya tepercaya.

---

## 5. Agen AI (Lapisan 2)

### 5.1 Non-agent vs agent

| | Non-agent (chatbot biasa) | Agent |
|---|---|---|
| Cara kerja | Kamu bertanya, model menjawab sekali | Kamu memberi tujuan; model merencanakan, memakai alat, melihat hasil, mengulang |
| Alat | Tidak ada | Cari web, browser, baca/tulis file, jalankan kode, API |
| Contoh | gemini.google.com, bot Telegram biasa | Claude Code, Claude in Chrome, deep research, Hermes Agent |

Tiga hal yang membedakan: **alat**, **siklus beberapa langkah**, dan **otonomi**. Modelnya sendiri sama; yang membuat sesuatu menjadi agen adalah program di sekelilingnya (siklus kerja, alat, memori, izin). Model hanya "otaknya".

Pertimbangan:
- Agen jauh lebih berguna untuk tugas banyak langkah, tetapi satu tugas bisa memakai puluhan panggilan model. Kuota gratis cepat habis.
- Agen lebih berisiko (bisa menghapus file, mengirim sesuatu yang keliru). Biasanya ada persetujuan di langkah penting.
- Untuk bertanya, menulis, menerjemahkan, belajar: non-agent cukup.
- Pencarian web satu kali dengan pipeline tetap (ikon globe) berada di tengah spektrum, belum agen penuh.

### 5.2 Hermes Agent

- **Bukan model AI.** Program agen sumber terbuka dari Nous Research (dirilis Februari 2026, lisensi MIT, dijalankan sendiri). Nous juga membuat model bernama "Hermes", itu hal berbeda dari Hermes Agent.
- **BYOK:** mendukung Nous Portal, OpenRouter, NVIDIA NIM, z.ai/GLM, Kimi, OpenAI, atau **endpoint kustom OpenAI-compatible** (URL, key, nama model). Ganti model dengan `hermes model` atau `/model`.
- Berbasis terminal (CLI). Punya gateway ke aplikasi pesan (Telegram, Discord, Slack, WhatsApp, Signal, email), 40+ alat, memori, "skill" yang dibuat dari pengalaman, dan tugas terjadwal. Bisa dipasang di Termux. Dukungan Windows asli masih beta awal.
- Punya penyedia cadangan dengan failover otomatis ke LLM lain saat model utama error. Bisa jadi backend untuk Open WebUI, LobeChat, LibreChat, NextChat, atau Chatbox lewat endpoint OpenAI-compatible.
- Perbedaan dengan Cherry Studio: Cherry Studio = klien chat grafis; Hermes = agen terminal/pesan yang mengerjakan tugas.
- Peringatan: baca skrip pemasangan sebelum menjalankan, agen bisa menjalankan perintah di perangkatmu (baca bagian keamanannya), dan satu tugas bisa menghabiskan kuota gratis.

### 5.3 Syarat model agar bisa jadi otak agen

1. **Mendukung tool calling (function calling)** lewat endpoint. Tidak semua model mendukung, dan gateway harus meneruskan parameter `tools`.
2. **Konteks panjang.** Hermes mensyaratkan sekitar 64.000 token (sebagian sumber menyebut 32.000 sebagai minimum). Agen menghabiskan konteks dengan cepat.
3. **Kuota memadai.** Banyak panggilan, prompt panjang.
4. **Kualitas model.** Model kecil/ringan sering salah memanggil alat atau hanya menjelaskan tanpa memanggil. Aktifkan "tool-use enforcement" bila tersedia.

Saran: mulai dari Gemini sebagai otak agen (konteks panjang, kuota gratis), model geraikita sebagai cadangan.

### 5.4 Menguji tool calling

**Cara A: skrip uji (pengujian sebenarnya).** Kirim satu permintaan dengan daftar alat ("menu" alat, fungsinya sendiri tidak ada), lalu lihat apakah model membalas dengan `tool_calls`:

```python
import httpx
URL = "https://ai.geraikita.com/v1/chat/completions"   # untuk Gemini: https://generativelanguage.googleapis.com/v1beta/openai/chat/completions
KEY = "ISI_KEY"
body = {
    "model": "qwen3.8-flash",
    "messages": [{"role": "user", "content": "Cuaca di Jakarta sekarang? Gunakan alat."}],
    "tools": [{"type": "function", "function": {
        "name": "get_weather", "description": "Ambil cuaca kota",
        "parameters": {"type": "object",
                       "properties": {"city": {"type": "string"}},
                       "required": ["city"]}}}],
}
r = httpx.post(URL, headers={"Authorization": f"Bearer {KEY}"}, json=body, timeout=60)
print(r.json()["choices"][0]["message"].get("tool_calls"))
```

Membaca hasil:
- Daftar berisi `get_weather` dan `city` = Jakarta: **lolos**.
- `None` dan model menjawab teks biasa: **gagal** (model tidak mendukung, atau gateway membuang `tools`).
- Error 400 / "tools not supported": model atau gateway menolak parameter alat.
- Error 401: key salah.
- Lolos belum menjamin andal di tugas agen panjang; jalankan 2 sampai 3 kali.

**Cara B: lewat Cherry Studio dengan MCP.** Tambahkan server MCP sederhana (mis. fetch: tipe STDIO, perintah `uvx`, argumen `mcp-server-fetch`) di Settings → MCP Server, aktifkan di kolom input chat, lalu minta "Buka https://example.com dan ringkas isinya". Bila muncul status pemanggilan alat dan jawaban berisi isi halaman, tool calling bekerja melalui gateway itu. Label kemampuan (alat/jaringan/penalaran) di pengaturan model hanyalah penanda, bukan hasil uji.

**Cara C: uji tiruan lewat chat biasa (lemah).** Minta model membalas hanya dengan JSON seolah memanggil alat. Ini hanya menguji kepatuhan format teks, bukan tool calling tingkat API. Kegagalan di sini informatif, keberhasilan belum membuktikan apa-apa.

### 5.5 Alternatif agen

| Agen | Catatan |
|---|---|
| OpenClaw | Pelopor agen pribadi yang dijalankan sendiri; berorientasi gateway ke aplikasi chat. Februari 2026 ditemukan masalah malware di marketplace ClawHub, hati-hati dengan skill pihak ketiga. Hermes menyediakan perintah `migrate` dari OpenClaw. |
| NanoClaw / ZeroClaw / PicoClaw | NanoClaw: sesi terisolasi dalam kontainer; ZeroClaw: runtime Rust kecil; PicoClaw: perangkat berdaya rendah |
| Agen terkelola | Claude Cowork, Manus, Perplexity Computer, hosted OpenClaw |
| Agen coding | Claude Code, Codex, Cline (bukan pengganti langsung karena fungsinya lebih sempit) |

### 5.6 Memory layer untuk agen (contoh: Obsidian)

**Memory layer** adalah penyimpanan di luar model tempat agen menulis dan membaca pengetahuan lintas sesi. Model dan agen pada dasarnya **tanpa ingatan**: begitu sesi selesai, apa yang dibahas hilang, dan jendela konteks terbatas. Memory layer menyelesaikannya dengan membiarkan agen **mencari sendiri** di folder yang tertata, bukan memuat semua konteks sekaligus.

**Peran Obsidian:** aplikasi catatan gratis berbasis **file Markdown lokal**. Satu "vault" hanyalah folder di disk, sehingga agen cukup membaca dan menulis file teks. Catatan bisa memiliki metadata di bagian atas (status, proyek, tipe) agar mudah dicari.

```
    ┌─────────────────────────────────────────────────────────────┐
    │                      AGEN  (lapisan 2)                      │
    │           Claude Code │ Hermes │ OpenCode │ Codex           │
    └─────────────┬─────────────────────────────────┬─────────────┘
                  │ pakai model                     │ baca / tulis
                  ▼                                 ▼
    ┌────────────────────────────┐    ┌───────────────────────────┐
    │       LAPISAN 3 + 4        │    │       MEMORY LAYER        │
    │ 9Router → Claude API dll.  │    │ vault Obsidian (file .md) │
    └────────────────────────────┘    └───────────────────────────┘
                                                    ▲
                                                    │ kamu juga membuka dan mengedit
                                                      lewat aplikasi Obsidian
```

Memory layer bukan bagian dari empat lapisan, melainkan **pendamping lapisan 2**: ia tidak dilalui permintaan ke model.

**Contoh isi vault dan alur sesi:**

```
vault/
├── 00-index.md            ← pintu masuk: daftar proyek dan aturan
├── preferensi.md          ← gaya kerja, bahasa, hal yang dihindari
├── proyek/web-app/
│   ├── keputusan.md       ← "kenapa pilih Supabase, bukan Firebase"
│   └── todo.md
└── harian/2026-10-26.md   ← log apa yang dikerjakan hari ini
```

1. Sesi baru dimulai: agen membaca indeks dan catatan proyek.
2. Agen bekerja dengan konteks itu.
3. Di akhir, agen menulis ringkasan dan keputusan ke vault.
4. Sesi berikutnya (atau agen lain) mulai dari catatan yang sama.

**Cara menghubungkannya:**
1. **Langsung lewat folder:** jalankan agen di folder vault dan beri tahu lewat file instruksi (mis. `CLAUDE.md`) untuk membaca indeksnya. Untuk Claude Code, MCP tidak wajib.
2. **Lewat MCP:** plugin Obsidian Local REST API ditambah jembatan MCP (mis. `mcp-obsidian` atau `obsidian-mcp-server`) memberi alat cari, baca, buat, perbarui catatan, dan telusuri backlink. Berguna untuk Claude Desktop dan agen lain.
3. **Server memori khusus berbasis vault:** contoh `devbrain` (menghubungkan Antigravity, Claude Code, Hermes, OpenCode ke vault Obsidian lokal lewat MCP dengan pencarian hibrida) dan `engram` (server MCP self-hosted di atas vault Markdown yang disimpan di Git). Keduanya proyek komunitas kecil; cek dulu sebelum memakai. Hermes mendukung server MCP lewat `~/.hermes/config.yaml`.

Keunggulan terbesar: **memori yang sama dipakai banyak agen** (satu sumber kebenaran), transparan, bisa diversi dengan Git, dan tidak terkunci vendor.

**Bedanya dengan `claude-mem`:**

| | Vault Obsidian | claude-mem |
|---|---|---|
| Cara menulis | Eksplisit (agen atau kamu menulis catatan) | Otomatis (hook menangkap aktivitas lalu dipadatkan AI) |
| Bentuk | File Markdown yang bisa dibaca dan diedit | SQLite + Chroma, kurang ramah dibaca manusia |
| Kendali | Tinggi, versi lewat Git | Lebih otomatis, kurang transparan |
| Cocok untuk | Pengetahuan terkurasi, keputusan, preferensi | Mengingat jejak kerja sesi demi sesi |

Keduanya bisa dipakai bersamaan (lihat 10.11 untuk detail claude-mem).

**Risiko dan kebiasaan baik:**
- Agen bisa menimpa atau menghapus catatan: simpan vault di Git atau cadangkan, batasi folder yang boleh ditulis.
- **Jangan simpan rahasia** (API key, kata sandi, data pribadi) di vault yang dibaca agen.
- Isi catatan yang berasal dari web atau dokumen luar tidak sepenuhnya tepercaya (prompt injection).
- Jangan memuat seluruh vault: pakai indeks dan pencarian. Model gratis berkonteks kecil cepat penuh.
- Plugin REST API dan server MCP komunitas membuka akses lokal ke vault: pasang hanya yang dipercaya.
- Untuk bot Telegram sendiri, ide serupa bisa dibuat sederhana: satu file Markdown preferensi dan ringkasan per pengguna yang disisipkan ke pesan sistem.

### 5.7 oh-my-hermes (OMH): lapisan operasi untuk Hermes Agent

**Apa itu:** proyek (github.com/rlaope/oh-my-hermes, MIT; sekitar 4,3 ribu bintang dan 327 fork saat dicek) yang berfungsi sebagai **lapisan operasi (operating layer) di atas Hermes Agent**. Kamu tetap berbicara dengan Hermes; OMH memilih skill dan model untuk tiap "lane" dan menjalankan pekerjaan secara paralel. Menurut README, ia tidak menambal atau menggantikan Hermes dan tidak pernah melaporkan pekerjaan yang baru direncanakan sebagai selesai. Analogi: Hermes = karyawan serba bisa; OMH = manajer proyek dan koordinator tim spesialis. README menyebut proyek ini dibangun bersama agen AI.

**Fungsi:**
- **Model berbeda untuk tiap lane.** Tiap lane diberi kategori kerja (`ultrabrain`, `deep`, `visual-engineering`, `quick`, dan lain-lain) yang menentukan rantai model dan tingkat penalaran. Bila penyedia menolak sebuah model, rantai pindah ke model berikutnya (bukan menurunkan kualitas diam-diam).
- **`/dag-ulw` (graph run):** tujuan diubah menjadi graf node kecil; node yang siap berjalan paralel tanpa berbagi area tulis; node terpisah memeriksa tujuan; node gagal diperbaiki sebelum laporan.
- **100+ skill spesialis `omh-*`** (frontend, backend, Rust, tinjauan keamanan, gerbang verifikasi) yang dimuat otomatis oleh router.
- **Alur kerja `ulw-*`:** interview, research, plan, work, loop, qa, perf, dan `ulw-maestro` untuk menugaskan pekerjaan ke Claude Code atau Codex.
- **Memori jangka panjang berbasis file** (penulisan ditinjau dulu; memori bawaan Hermes tidak dibaca atau diubah).
- **Bukti sebelum "selesai":** status seperti `Plan · not run`, `Code · reported done`, `Test · verified` (verified hanya bila tes, review, atau CI lolos).
- **TUI sendiri (`omh`)** dengan tampilan lane, model, effort, token, dan biaya.
- Pemasangan lewat `curl … | sh` lalu `omh setup` (juga brew/npm/bun); butuh Hermes Agent terpasang. README juga memuat prompt siap-tempel untuk agen AI agar memasang proyek ini: jalankan hanya atas keputusanmu sendiri.

**Posisi di diagram lapisan:** perpanjangan **lapisan 2** (harness orkestrasi di atas agen Hermes) dengan TUI sendiri di lapisan 1. Logika "pindah model bila ditolak" mirip lapisan 3, tetapi berjalan di dalam agen, bukan sebagai proxy jaringan. Ia tetap butuh penyedia di bawahnya.

```
LAPISAN 1  Antarmuka   OMH Native TUI (perintah `omh`) │ terminal Hermes │ gateway pesan Hermes
              │
LAPISAN 2  Agen        Hermes Agent  (loop + alat)
              │         └─ oh-my-hermes = lapisan operasi di atas Hermes:
              │              · router skill + kategori model per "lane"
              │              · /dag-ulw: graf node paralel + node verifikasi terpisah
              │              · 100+ skill omh-* · memori proyek · bukti sebelum "selesai"
              │              · ulw-maestro: menugaskan Claude Code / Codex
              │  tiap lane memilih model dari rantai kategorinya (pindah bila ditolak)
LAPISAN 3  Gateway     (opsional) 9Router │ freellmapi │ OpenGateway │ langsung ke penyedia
              │
LAPISAN 4  Penyedia    Claude │ GPT │ DeepSeek │ GLM │ Kimi │ Gemini │ Qwen ...
```

```
Tujuan ──→ /dag-ulw ──→ graf node kecil
              ├─ node A [kategori: deep]    ─┐ berjalan paralel,
              ├─ node B [kategori: quick]   ─┤ tiap node dengan model & effort
              │                              │ kategorinya, tanpa berbagi area tulis
              └─ node C (menunggu A dan B)  ─┘
                         │
                         ▼
        node verifikasi terpisah ──→ perbaiki yang gagal ──→ laporan berlabel bukti
```

**Hubungan dengan yang lain:**
- **Hermes Agent:** syarat mutlak. **Gateway dan penyedia:** untuk "model berbeda tiap lane" perlu akses ke beberapa penyedia (key sendiri atau lewat gateway). README menampilkan contoh lane di Claude, GPT, DeepSeek, GLM, dan Kimi (dari teks gambar, tidak diverifikasi) dan menyebut OpenGateway (gateway OpenAI-compatible dengan failover) sebagai sponsor.
- **herdr:** berbeda (mengelola sesi terminal banyak agen); bisa dipakai bersamaan. **Memory layer:** OMH punya penyedia memori sendiri; bisa berdampingan dengan Obsidian (lihat 5.6).

**Alternatif sejenis** (pola "oh-my-…" di atas agen coding tertentu):

| Produk | Untuk agen | Catatan |
|---|---|---|
| **oh-my-claudecode (OMC)** | Claude Code | Menurut satu ulasan, tim 32 agen spesialis dalam tiga tingkat model (Opus, Sonnet, Haiku); mode Team, pipeline, autopilot, Ralph; worker tmux; plugin MIT; terikat Claude Code |
| **oh-my-codex** | OpenAI Codex CLI | Saudara OMC untuk Codex |
| **oh-my-openagent** | OpenCode | Disebut sebagai peningkat OpenCode (nama lama kemungkinan oh-my-opencode, dari pengetahuan saya) |
| **TechDufus/oh-my-claude** | Claude Code | Prompt "ultrawork" ringan tanpa banyak agen |
| **wshobson/agents** | Claude Code | Orkestrasi tim yang lebih minimalis |
| **huangdijia/oh-my-claude-code-plugins** | Claude Code | Menambah agen dan integrasi MCP |
| **LangGraph / AutoGen** | Kerangka umum | Rakit sendiri alur multi-agen (DIY) |

**Catatan kritis:**
- **Klaim belum terukur:** README sendiri menyatakan lane A/B Hermes saja vs Hermes + OMH sudah punya korpus dan pilot offline, tetapi belum ada hasil ukur yang dipublikasikan.
- **Boros kuota:** banyak lane paralel di banyak model cepat menghabiskan kuota gratis dan memicu batas laju. Lebih cocok untuk proyek besar dengan banyak penyedia.
- **Keamanan pemasangan:** `curl | sh` dan `omh setup` menyentuh konfigurasi Hermes; baca skripnya. Popularitas (bintang) bukan jaminan.
- Mulai dari yang sederhana: bila belum memakai Hermes Agent, lapisan operasi seperti ini terlalu dini.

### 5.8 OpenBot (openbot.run): tim agen di komputermu

**Apa itu:** aplikasi desktop gratis (macOS 13+, Windows 10+, Linux AppImage; plus aplikasi iOS/Android yang terhubung ke komputermu) yang menjalankan **tim agen AI di komputer sendiri**. Tiap agen punya nama, instruksi, dan workspace; mereka saling kirim pesan, serah-terima tugas, dan berbagi file (seperti ruang kerja dengan channel, mis. `#launch`).

**Fungsi:**
- **Memakai paket langganan yang sudah dimiliki:** Codex (paket ChatGPT), Claude Code (paket Claude), Gemini (Google AI Pro/Ultra), Grok, OpenCode (model gratis tanpa akun), Cursor, Cline, Muse Code, Pi, Inception Mercury; agen apa pun berbasis Agent Client Protocol (ACP, mis. Goose, Qwen Code); endpoint OpenAI-compatible; Ollama dan LM Studio.
- **Ganti penyedia, agen tetap sama:** workspace dan percakapan dipertahankan; bila kuota habis atau penyedia down, agen bisa pindah ke model cadangan di penyedia lain (dengan catatan di chat).
- Browser bawaan yang bisa dikendalikan agen; antrean tugas; plugin dan marketplace (Notion, Figma, Canva, Linear, Obsidian, dan lain-lain).
- **Data lokal:** workspace, percakapan, lampiran, dan data browser tersimpan di komputer; penyedia AI yang dipilih tetap menerima prompt.
- **Biaya:** aplikasi $0; membayar penyedia lewat paket atau API key. Ada layanan berbayar untuk tim (server terkelola).

**Posisi di diagram lapisan:** lapisan 1 + **koordinasi di atas agen-agen lapisan 2**. Ia memperlakukan agen yang ada (Codex, Claude Code, OpenCode, Cline, dan lain-lain) sebagai "pekerja" yang bisa ditukar, sehingga "provider" di OpenBot sering berarti agen, bukan hanya API model.

```
LAPISAN 1  Antarmuka   OpenBot (app desktop) │ app mobile (terhubung ke komputermu) │ browser bawaan
              │
              │  channel #launch: Ada ⇄ Linus ⇄ Grace (saling kirim pesan, serah-terima, berbagi file)
LAPISAN 2  Agen        tim agen OpenBot, tiap agen memakai satu "provider":
              │            Codex │ Claude Code │ Gemini │ Grok │ OpenCode │ Cursor │ Cline │ ...
              │            (atau agen ACP seperti Goose, Qwen Code)
              │  kuota habis / penyedia down → pindah ke model cadangan (di dalam aplikasi)
LAPISAN 3  Gateway     (opsional) endpoint OpenAI-compatible: 9Router │ freellmapi │ Ollama/LM Studio
              │
LAPISAN 4  Penyedia    paket ChatGPT/Claude/Google AI Pro │ API key │ model lokal
```

Kira-kira gabungan herdr (mengelola banyak agen), oh-my-claudecode/oh-my-hermes (orkestrasi tim), dan aplikasi grafis, tetapi tidak terikat satu agen. Fallback ke model cadangan mirip lapisan 3, tetapi berjalan di dalam aplikasi.

**Perbandingan:**

| Produk | Jenis | Tempat berjalan | Model dan biaya | Catatan |
|---|---|---|---|---|
| **OpenBot** | Aplikasi tim agen (GUI + mobile) | Komputermu | Paket langganan, API key, atau model lokal; aplikasi gratis | Lintas agen; preview; lisensi PolyForm Noncommercial |
| **Hermes Agent** | Agen tunggal self-improving | Self-hosted (lokal/VPS), terminal + pesan | BYOK, MIT | Fokus belajar dari tugas berulang |
| **OpenClaw** | Gateway ke aplikasi pesan + agen | Self-hosted | BYOK, MIT | Satu sumber menyebut aplikasi native macOS/iOS/Android + Web UI; riwayat masalah ClawHub |
| **Eigent** | Tim agen di desktop | Lokal | Open source (menurut direktori) | Pasukan agen terspesialisasi paralel |
| **Claude Cowork** | Agen desktop terkelola | Komputermu | Claude saja, paket berbayar | Satu vendor |
| **Muse by Meta** | Agen pribadi terkelola | VM cloud Meta | Muse Spark | Tertutup |
| **herdr + agen CLI** | Rakit sendiri | Komputermu | Model tiap agen | Pantau banyak agen di terminal |
| **oh-my-claudecode** | Tim agen di dalam Claude Code | Komputermu | Claude saja | Terikat Claude Code |

Halaman perbandingan OpenBot menyebut juga Grok Bot, ChatGPT dots, Manus, Devin, Paperclip, Viktor, dan Instinct (belum diperiksa; halamannya ditulis OpenBot sendiri, anggap pemasaran). Satu direktori menyebut OpenClaw sebagai alternatif sumber terbuka terbaik untuk OpenBot, lalu Hermes Agent, NanoClaw, Eigent, dan Rakazo.

**Hal yang perlu diwaspadai:**
- **Sangat baru dan "development preview"** (peluncuran diumumkan 14 September 2026). Situs menyatakan agen bisa membaca dan mengubah file, menjalankan perintah, memakai jaringan, dan mengendalikan browser **tanpa bertanya tiap kali**. Berikan hanya tugas yang dipercaya dan simpan cadangan.
- **"Open source" yang perlu dibaca teliti:** kodenya publik tetapi lisensinya **PolyForm Noncommercial 1.0.0** (gratis untuk pribadi, belajar, riset; komersial butuh lisensi). Itu source-available, bukan sumber terbuka menurut OSI.
- **Paket langganan:** ia menjalankan agen seperti Claude Code dan Codex dengan login paketmu; aturan pemakaian otomatis dan multi-agen tiap paket bisa membatasi. Cek ketentuan masing-masing.
- **Biaya:** "$0" hanya aplikasinya; paket yang dipakai agen tetap berbayar kecuali memakai model gratis OpenCode atau model lokal.
- **Privasi:** prompt tetap dikirim ke penyedia yang dipilih.
- Nama sama dengan proyek lain bernama OpenBot (robot berbasis ponsel, dari pengetahuan saya): pastikan membuka openbot.run dan github.com/nightly-labs/openbot.

### 5.9 Hermes di VPS dengan PC pribadi sebagai "tangan" (remote tool endpoint)

Asal pertanyaan: jawaban OpenBot (model GLM-5.3-flash-free) menyebut pola komunitas Hermes: *Hermes utama ditaruh di VPS always-on, PC Windows pribadi jadi "remote tool endpoint" lewat Tailscale + SSH; chat dan memori tetap di server.* Intinya memisahkan **"otak"** (agen yang berpikir dan mengingat) dari **"tangan"** (komputer tempat pekerjaan lokal dilakukan).

```
  LAPISAN 1   Ponsel (Telegram)
                                │ pesan chat
                                ▼
  ┌───────────────────────────────────────────────────────────┐
  │               VPS (menyala 24 jam)  =  OTAK               │
  │ LAPISAN 2   Hermes Agent: loop, memori, skill, cron, chat │
  │ LAPISAN 3   (opsional) 9Router / freellmapi               │──→ LAPISAN 4: penyedia model
  │ gateway pesan Hermes jalan sebagai layanan, selalu hidup  │
  └──────────────────────────────┬────────────────────────────┘
                                 │ Tailscale (jaringan privat) + SSH
                                 │ VPS yang masuk ke PC, bukan sebaliknya
                                 ▼
  ┌───────────────────────────────────────────────────────────┐
  │      PC Windows (menyala saat dibutuhkan)  =  TANGAN      │
  │ menjalankan PowerShell · baca/tulis file di PC            │
  │ GUI (klik/ketik/screenshot): lebih rumit, lihat catatan   │
  └───────────────────────────────────────────────────────────┘
```

**Arti tiap bagian:**
1. **Hermes di VPS always-on:** dipasang sebagai layanan latar belakang (systemd di Linux, lewat `hermes gateway install` menurut satu panduan). VPS menjadi rumah bagi alat, memori, sesi, cron job, koneksi gateway, file proyek, dan pekerjaan jangka panjang. Permintaan ke model (lapisan 3 dan 4) juga keluar dari VPS, bukan dari PC.
2. **PC sebagai remote tool endpoint:** "tool endpoint" = tempat alat dijalankan. Hermes punya pengaturan *execution backend* untuk memilih di mana perintah terminal dieksekusi (Docker, Local, atau **SSH** untuk mendelegasikan ke mesin lain). Otak di VPS, sedangkan perintah seperti PowerShell dijalankan di PC lewat SSH.
3. **Tailscale + SSH:** lihat 5.10.
4. **Chat dan memori tetap di server:** riwayat dan memori tidak bergantung pada PC. Bila PC mati, Hermes tetap menjawab chat dan menjalankan tugas terjadwal; yang tidak bisa hanya pekerjaan yang butuh PC.

**Manfaat:** agen tersedia 24 jam tanpa PC menyala terus; satu sumber kebenaran untuk chat dan memori yang bisa diakses dari ponsel; pemisahan: agen yang bisa menjalankan alat dan mengelola kredensial ada di mesin terpisah dari mesin harian.

**Dua peran PC yang berbeda (jangan tertukar):**
- **PC sebagai "tangan"** (VPS menjalankan perintah di PC): yang dijelaskan di atas.
- **PC sebagai antarmuka:** Hermes Desktop terpasang di PC dan terhubung ke Hermes di VPS. Satu laporan bug GitHub menunjukkan aplikasi desktop Windows yang terhubung ke backend jarak jauh lewat Tailscale sempat kembali memulai backend lokal, jadi tidak selalu mulus.

**Catatan kritis tentang jawaban OpenBot:**
- **Plugin `windows_control`:** tidak ditemukan; bisa jadi karangan model. Jangan memasang apa pun hanya karena disebut.
- **Kontrol GUI lewat SSH** (klik, ketik, screenshot) tidak setara dengan menjalankan PowerShell: sesi SSH di Windows umumnya tidak punya akses ke desktop yang sedang aktif. Proyek pihak ketiga yang menyediakan fitur serupa memakai aplikasi pendamping, dan satu proyek menyebut pengaturan Windows berbeda.
- **Analogi OpenBot di akhir tidak jelas:** situs OpenBot menggambarkan aplikasinya berjalan di komputermu dengan aplikasi ponsel yang terhubung ke komputer itu, bukan server terpisah yang meremote komputer lain.
- Rincian "pola komunitas" berasal dari model gratis, bukan dokumentasi resmi; cek di dokumentasi Hermes.

**Keamanan:** memberi VPS akses SSH ke PC pribadi berarti **agen bisa menjalankan perintah apa pun dengan hak pengguna itu** dan membaca file pribadi. Buat **akun Windows khusus** berhak terbatas (bukan administrator), batasi folder, aktifkan persetujuan perintah, pastikan SSH hanya lewat Tailscale (beberapa alat pihak ketiga memaksa alamat SSH berupa nama atau IP Tailscale), gunakan Tailscale ACL, dan amankan VPS (kunci SSH, pembaruan, firewall). VPS menyimpan kunci API dan memori.

**Cocok untukmu?** Berguna bila ingin agen selalu aktif (cron, Telegram) tetapi pekerjaan berat atau file ada di PC. Bila hanya butuh chat dan agen coding, Hermes di VPS saja cukup, tanpa akses ke PC.

### 5.10 Tailscale dan SSH

**Tailscale** = jaringan privat virtual; **SSH** = cara masuk dan menjalankan perintah di komputer lain dengan aman. Keduanya terpisah dan saling melengkapi.

**Tailscale:**
- VPN mesh berbasis WireGuard yang membuat perangkat di jaringan mana pun berperilaku seolah satu LAN. Jaringan privat itu disebut **tailnet**. Perangkat yang login ke akun yang sama saling menjangkau langsung dan aman dari mana saja, tanpa port forwarding, perubahan firewall, atau IP publik.
- Klien tersedia untuk Windows, macOS, Linux, Android, iOS. Tiap perangkat mendapat IP stabil (biasanya berawalan `100.`) dan nama MagicDNS. Koneksi menembus NAT dan firewall otomatis.
- **ACL** membatasi pengguna dan perangkat mana yang boleh mengakses apa, sampai tingkat IP dan port.
- **Biaya:** paket Personal gratis untuk pemakaian non-komersial. Halaman resmi menyebut perangkat pengguna tak terbatas, sampai 6 pengguna, dan 3 grup ACL; sumber lain menyebut batas lama (100 perangkat, 3 pengguna) dan ada perubahan harga pada April 2026. Cek tailscale.com/plans.
- Analogi: kabel LAN virtual yang menyambung HP, PC rumah, dan VPS seolah satu ruangan; hanya perangkat yang login ke akunmu yang bisa masuk.

**SSH (Secure Shell):**
- Protokol untuk masuk ke command line komputer lain lewat koneksi terenkripsi. Komputer tujuan menjalankan **server SSH**, komputer yang kamu pakai menjalankan **klien SSH**. Contoh: `ssh nama-user@nama-komputer`. Dipakai untuk mengelola VPS, menjalankan perintah jarak jauh, dan memindahkan file.
- **Cara masuk:** kata sandi (kurang aman) atau **kunci SSH** (pasangan kunci publik dan privat; publik di komputer tujuan, privat tetap di klien). Kunci lebih disarankan.
- **Di Windows (setahu saya):** klien SSH tersedia, tetapi **OpenSSH Server** adalah fitur opsional yang harus diaktifkan agar PC bisa dimasuki.

```
TANPA Tailscale                                    DENGAN Tailscale
VPS ──(internet)──✕── PC di rumah                  VPS ════(tailnet privat)════ PC di rumah
  PC di balik router, tanpa IP publik;               keduanya punya alamat 100.x dan nama,
  harus membuka port ke internet (berisiko)          tidak ada port yang dibuka ke publik
```

- **Tailscale = jalannya** (membuat VPS dan PC saling menjangkau secara privat); **SSH = pintu dan percakapannya** (VPS masuk ke PC dan menjalankan perintah). SSH bisa dipakai tanpa Tailscale (butuh IP publik dan port terbuka); Tailscale bisa dipakai tanpa SSH (akses layanan web, file, dan lain-lain). Tailscale juga punya **Tailscale SSH** yang mengelola login SSH lewat identitas tailnet (versi dasar di paket gratis), opsional.

**Garis besar setup Hermes (rinciannya belum diverifikasi):**
1. Buat akun Tailscale, pasang klien di VPS dan PC (dan HP bila mau), login dengan akun yang sama; tes dengan `ping` ke nama perangkat.
2. Di PC Windows: aktifkan OpenSSH Server dan buat akun pengguna khusus berhak terbatas.
3. Di VPS: buat kunci SSH, taruh kunci publik di PC, tes `ssh user@nama-pc` lewat nama Tailscale.
4. Setel Hermes memakai SSH sebagai execution backend.

**Keamanan:** pakai kunci SSH (nonaktifkan login kata sandi bila bisa); jangan buka port SSH ke internet; batasi dengan ACL dan akun Windows khusus; aktifkan verifikasi dua langkah pada akun login Tailscale; jangan bagikan kunci privat.

**Relevansi:** Tailscale juga menjawab masalah bot atau aplikasi di HP yang tidak bisa menjangkau layanan `127.0.0.1` di PC (mis. API Gateway Cherry Studio): HP dan PC dalam satu tailnet saling menjangkau lewat alamat Tailscale. Layanannya tetap harus mau menerima koneksi pada alamat itu; jangan dibuka lebih luas dari perlu.

### 5.11 AI Agent vs Agentic AI

Ada perbedaan, tetapi **batasnya tidak baku**: dua istilah ini sering dipakai bergantian di materi pemasaran dan oleh penulis berbeda. Definisi yang paling sering dikutip berasal dari taksonomi akademik (Sapkota dkk., 2025, arXiv 2505.10468).

- **AI Agent:** satu entitas berotonomi tinggi dalam lingkup tertentu; pelaksana tunggal yang dibantu alat, reaktif, berbasis LLM.
- **Agentic AI:** sistem **banyak agen** yang berkolaborasi: memecah tujuan menjadi subtugas, membagi peran, memakai memori bersama, dikoordinasikan orkestrator atau protokol komunikasi. Perumpamaan satu sumber: AI agent = spesialis untuk satu tugas; agentic AI = manajer proyek.

| | AI Agent | Agentic AI |
|---|---|---|
| Definisi | Satu program otonom untuk tugas spesifik | Sistem banyak agen yang berkolaborasi |
| Cakupan tugas | Sempit dan jelas, modular | Kompleks, bertahap, saling bergantung |
| Arsitektur | Satu pelaksana dengan alat | Banyak agen spesialis + orkestrator |
| Otonomi | Tinggi di dalam tugasnya | Lebih luas, dari ujung ke ujung |
| Interaksi | Pengguna ↔ agen ↔ alat | Ditambah komunikasi antaragen |
| Memori | Biasanya per agen | Memori bersama yang bertahan |
| Risiko tambahan | Halusinasi, rapuh, perencanaan panjang | Kegagalan berantai, koordinasi rusak, perilaku tak terduga, kebutuhan audit dan keamanan lebih berat |

```
Chat biasa            AI Agent (satu agen)             Agentic AI (banyak agen + orkestrasi)
jawab sekali    →     alat + siklus + otonomi    →     pecah tujuan, bagi peran, memori bersama

gemini.google.com     Hermes Agent                     oh-my-claudecode (tim 32 agen)
Cherry Studio chat    Claude Code                      oh-my-hermes (/dag-ulw, graf paralel)
                      Codex, OpenCode, Cline           OpenBot (tim agen di komputermu)
                      bot Telegram + tool use          herdr + Claude Code yang menyetir Codex
                                                       Antigravity Agent Manager (multi-agen)
```

Pemetaan contoh di atas adalah penilaian saya, bukan klasifikasi resmi. Dalam empat lapisan: **AI Agent = lapisan 2**; **Agentic AI = beberapa agen di lapisan 2 ditambah lapisan koordinasi di atasnya** (oh-my-claudecode, oh-my-hermes, OpenBot, herdr) dan sering memori bersama.

**Pemakaian lain yang umum** (dari pengetahuan saya): banyak praktisi memakai *agentic* sebagai **kata sifat** untuk seberapa besar suatu sistem bertindak sendiri (merencanakan, memakai alat, mengulang), sehingga satu agen tunggal pun bisa disebut "agentic AI". Cek definisi yang dipakai penulis tiap artikel.

**Kenapa pembedaan berguna:** memilih arsitektur (agen tunggal untuk tugas modular; agentic untuk operasi terorkestrasi, hindari terlalu rumit atau kurang koordinasi), biaya dan kuota (banyak agen = banyak panggilan model), dan keamanan (kegagalan berantai dan banyak kredensial agen).

### 5.12 AI agent harness

**Agent harness** adalah perangkat lunak di sekeliling model bahasa yang mengubah kemampuan menebak token berikutnya menjadi pekerjaan nyata. Rumus yang sering dipakai: **Agent = Model + Harness** (dipakai dokumentasi LangChain 2026; Anthropic menyebut Claude Agent SDK sebagai harness agen yang menjalankan Claude Code). Istilahnya menjadi umum sejak Februari 2026. Analogi: model = mesin, harness = mobilnya (kemudi, rem, dasbor, aturan jalan).

```
Tujuanmu ──→ ┌──────────────────────────────────────────────────────────────┐
             │ HARNESS  (perangkat lunak di sekeliling model)               │
             │                                                              │
             │ ┌───────────┐   usul langkah    ┌──────────────────┐         │
             │ │  MODEL    │ ────────────────→ │ jalankan alat    │         │
             │ │ (otak,    │ ←──────────────── │ (baca/edit file, │         │
             │ │ lapisan 4)│  hasil dicatat    │ shell, MCP)      │         │
             │ └───────────┘                   └──────────────────┘         │
             │                                                              │
             │ ulangi sampai model tidak meminta alat lagi, lalu berhenti   │
             │ didampingi: konteks · memori · izin · verifikasi · hook      │
             └──────────────────────────────────────────────────────────────┘
```

| | Model | Harness |
|---|---|---|
| Peran | Bernalar dan mengusulkan langkah berikutnya | Menjalankan loop dan mengeksekusi langkah |
| Melihat | Konteks yang diberikan | Semua yang terjadi |
| Alat | Memintanya | Memilikinya dan menjalankannya |
| Izin | Tidak bisa menegakkannya | Menegakkannya |
| Berhenti | Menyarankan | Memutuskan |
| Sifat | Probabilistik | Deterministik |

**Komponen** (rangkuman satu panduan, sembilan bagian): loop iterasi, pengelolaan konteks, alat dan skill, manajemen subagen, skill bawaan, penyimpanan sesi, perakitan system prompt, hook siklus hidup, serta izin dan keamanan. Loop-nya kecil (panggil model, jalankan alat yang diminta, tambahkan hasil, ulangi); sebagian besar rekayasa ada di sekitarnya. Contoh: hook `PreToolUse` di Claude Code bisa menolak perintah Bash terlepas dari keinginan model.

**Contoh harness:**
- **Produk yang dikonfigurasi:** Claude Code, Cursor, Codex CLI; dalam ekosistem kita juga OpenCode, Cline, Kilo Code, Hermes Agent, OpenClaw.
- **Pustaka:** harness sebagai SDK (mis. Claude Agent SDK) yang bisa disematkan di produk sendiri.
- **Kerangka perakit:** LangChain, LangGraph, CrewAI: bukan otomatis harness; kamu masih memilih alat, kondisi berhenti, dan identitas.

**Posisi di empat lapisan:** harness = **lapisan 2** (model di lapisan 4, gateway lapisan 3 di antaranya). oh-my-hermes, oh-my-claudecode, OpenBot, dan herdr adalah lapisan koordinasi di atas harness (harness yang mengatur banyak harness). Memory layer adalah pendamping harness.

**Kenapa penting:**
- **Model sama, hasil berbeda:** harness yang lebih baik mempersempit variasi hasil. Ini menjelaskan kenapa model gratis yang sama terasa berbeda di Claude Code, Kilo Code, dan OpenCode.
- **Harness engineering:** memperketat lingkungan saat agen gagal, dengan panduan (mis. `AGENTS.md`) dan umpan balik (linter, tes, reviewer). Harness yang hanya memberi prompt itu setengah harness.
- **Manajemen konteks** mencegah proses gagal akibat konteks meluap saat anggaran sempit.
- **Izin diurus harness, bukan model:** karena itu mode seperti `--dangerously-skip-permissions` berisiko, ia mematikan penjaga yang ditegakkan harness.

**Dua arti "harness":** *agent harness* (perangkat lunak yang menjalankan agen sehari-hari) vs *test/evaluation harness* (arti lama di pengujian dan benchmark: bangku uji yang menjalankan model pada tugas lalu menilai hasilnya). Cek mana yang dimaksud. Istilah lain: *inner harness* (agen coding dengan repositori sebagai ruang kerja) dan *outer harness* (tingkat perusahaan: operator, penandatangan, buku besar).

### 5.13 agent-device: "mata dan tangan" agen di perangkat

**Apa itu:** "lapisan perangkat" sumber terbuka untuk agen coding (agent-device.dev, Callstack, MIT). Memungkinkan agen mengendalikan aplikasi mobile, web, TV, dan desktop di perangkat dan simulator, secara lokal maupun di cloud, lewat CLI, MCP, atau Node.js (`npm i -g agent-device`). Situs menampilkan 5,3 ribu bintang GitHub dan 2 juta+ unduhan npm per bulan (tidak diverifikasi).

**Masalah yang diselesaikan:** agen coding menghasilkan perubahan lebih cepat daripada orang bisa memeriksanya di ponsel; perubahan mobile baru terbukti di simulator atau perangkat, tempat yang selama ini tidak terjangkau agen.

**Fungsi:**
- Agen membuka aplikasi, membaca layar (`snapshot -i` mengembalikan elemen bernomor seperti `@e2`), menekan, mengisi teks, mengambil tangkapan layar, merekam video, dan menunggu teks tertentu.
- **Bukti untuk pull request:** tangkapan layar, video, log, dan skrip ulang (`.ad`) dilampirkan ke PR.
- **CI tanpa model:** `agent-device test` menjalankan ulang skrip `.ad` dan mengeluarkan laporan JUnit.
- **Debugging dan profiling:** reproduksi crash atau layar lambat, tangkap log dan jaringan, profil render React.
- **Platform:** iOS, Android, HarmonyOS, tvOS, Android TV, Fire TV, Vega OS, macOS, Linux, Web; aplikasi React Native, Expo, Flutter, dan native.
- **Tempat berjalan:** lokal (Mac atau Linux), CI, host perangkat (`agent-device proxy`), atau perangkat hosted (BrowserStack, AWS Device Farm, Limrun; TestMu AI lewat plugin; Expo Simulators di EAS). Sesi terikat ke git worktree dan klaim perangkat mencegah agen paralel berebut simulator. `agent-device mcp` menjalankan server MCP stdio resmi.
- **Dibanding Appium, Detox, atau Maestro:** agen membaca aplikasi dan memilih perintah saat berjalan, sedangkan ketiganya menjalankan rangkaian tes yang ditulis manusia. Situs menyebutnya saling melengkapi (run bisa disimpan sebagai `.ad` atau diekspor ke YAML Maestro).

**BYOK:** tidak berlaku. agent-device bukan penyedia model dan tidak punya model sendiri; model dan key dikonfigurasi di agen yang memakainya (Claude Code, Codex, Cursor, OpenCode, dan lain-lain). Alatnya gratis (MIT); biaya hanya bila memakai layanan perangkat cloud pihak ketiga (harga tidak diperiksa).

```
LAPISAN 1  Antarmuka   terminal / IDE / chat (tempat kamu memberi tugas)
              │
LAPISAN 2  Agen        Claude Code │ Codex │ Cursor │ OpenCode │ agen buatanmu   (harness)
              │            └─ ALAT: agent-device (CLI / MCP / Node.js)
              │                  "mata dan tangan" di perangkat
              │                       │  lokal │ CI │ host perangkat (proxy) │ cloud (BrowserStack, ...)
              │                       ▼
              │                  iOS │ Android │ tvOS │ Web │ macOS │ Linux ... (simulator, emulator, fisik)
LAPISAN 3  Gateway     (opsional) 9Router / freellmapi ... hanya untuk jalur model milik agen
              │
LAPISAN 4  Penyedia    model pilihan agenmu (BYOK di agen, bukan di agent-device)
```

**Posisi:** bukan lapisan 1, 3, atau 4: ia **alat (tool) yang dipasang pada harness di lapisan 2**, setingkat server MCP atau skill, dan merupakan "lapisan perangkat" dalam arti lingkungan tempat agen bertindak. Mirip "PC sebagai tangan" di 5.9 tetapi untuk simulator dan perangkat mobile.

| Produk | Sasaran | Pendekatan | Catatan |
|---|---|---|---|
| **agent-device** | Mobile, web, TV, desktop | Agen mengendalikan perangkat lewat CLI, MCP, atau Node.js | MIT; bukti untuk PR dan replay CI |
| **Appium / Detox / Maestro** | Pengujian mobile | Rangkaian tes yang ditulis manusia | Saling melengkapi |
| **Playwright MCP / Chrome DevTools MCP** | Browser web | Agen mengendalikan browser lewat MCP | Untuk web (dari pengetahuan saya) |
| **XcodeBuildMCP / mobile-mcp** | iOS dan Android | Server MCP untuk build dan kendali simulator | Dari pengetahuan saya, belum diperiksa |
| **BrowserStack / AWS Device Farm** | Perangkat cloud | Farm perangkat hosted | Dipakai sebagai target agent-device |
| **Computer use** (Claude, OpenAI Operator) | Desktop dan browser | Agen melihat layar dan mengendalikan mouse dan keyboard | Umum, tidak khusus mobile |
| **TesterArmy e2e, EAS Workflows QA agent** | Agen QA | Dibangun di atas agent-device | Produk di atasnya, bukan pesaing |

**Hal yang perlu diperhatikan:** agen bisa menekan dan mengetik di perangkat: pakai simulator, akun uji, dan data uji; bukti (tangkapan layar, video, log) di PR bisa memuat data sensitif dan perangkat hosted menerima build aplikasi ke pihak ketiga; klaim pengguna (Expensify, Shopify, MetaMask, Uniswap, Expo, dan lain-lain) tidak diverifikasi dan popularitas npm bukan jaminan keamanan (baca paketnya); simulator iOS butuh macOS, dukungan host Windows tidak disebut. Relevan untuk aplikasi mobile (React Native, Expo, Flutter, native), bukan pengembangan web biasa.

### 5.14 Cognee: memory layer berbasis graf pengetahuan

**Apa itu:** platform memori AI sumber terbuka (Apache-2.0; github.com/topoteretes/cognee) yang memberi agen memori jangka panjang yang bertahan antar sesi. Dokumen, kode, dan percakapan diubah menjadi **knowledge graph** self-hosted yang bisa dicari dan dipakai ulang agen. Menurut halaman GitHub: 31,2 ribu bintang, 3,1 ribu fork, rilis terbaru v1.6.1 (24 September 2026). Tagline: "Runs locally for free, no API key required" (model kecil gratis di CPU).

**Empat operasi:** `remember` (simpan konten atau kode ke memori permanen, atau ke sesi bila ada ID sesi), `recall` (ambil konteks dan jawaban, routing otomatis atau strategi pilihan), `improve` (memperkaya memori, menerapkan umpan balik, menjembatani pengetahuan sesi ke graf), dan `forget` (hapus item atau dataset).

**Cara kerja:** teks menjadi entitas, relasi, dan potongan yang bisa dicari; kode menjadi graf simbol dan dependensi; "session distillation" memilih pelajaran yang diterima menjadi pengetahuan permanen; saat query, retrieval memilih konteks dari graf, vektor, atau kode. **Pemakaian:** "Company Brain" (dokumentasi, percakapan, tiket, kode), memori lintas sesi agen, dan grounding domain lewat ontologi serta model data kustom. README menyebut impor memori dari **Mem0, Letta, Zep, dan Graphiti** lewat format COGX.

**Integrasi:** plugin memori Claude Code (`cognee-memory`), plugin Codex (hooks perlu diaktifkan), plugin OpenClaw, server MCP untuk Cursor, Cline, dan klien MCP lain, SDK Python, TypeScript, dan Rust, serta REST API; UI lokal `cognee-cli -ui` (Node.js/npm; Docker untuk MCP). Penyebaran: `docker run` (API 8000, UI 3000, MCP 8001) atau docker compose; **Cognee Cloud** sebagai layanan terkelola.

**BYOK: bergantung pilihanmu** (Cognee bukan penyedia model). *Tanpa key:* ekstraksi memakai model GLiNER lokal dan embedding lokal (diunduh saat pertama dipakai); ingest teks, retrieval, dan penyimpanan sesi jalan tanpa LLM, tahap yang butuh LLM dilewati, dan hasil retrieval berupa kutipan sumber, bukan jawaban yang dihasilkan. *Dengan key:* setel `LLM_API_KEY` (OpenAI bawaan untuk model bahasa dan embedding); penyedia lain dan Ollama lokal didukung menurut dokumentasi; pemrosesan dan jawaban lalu memanggil penyedia (biaya token dan data memori keluar ke penyedia).

```
LAPISAN 2  Agen (harness)   Claude Code │ Codex │ OpenClaw │ Cursor/Cline (MCP) │ aplikasimu
              │  plugin / MCP / SDK / REST:  remember · recall · improve · forget
MEMORY LAYER  Cognee (self-hosted atau Cognee Cloud)
              │   teks → entitas + relasi + chunk │ kode → graf simbol │ sesi → pelajaran
              │   penyimpanan: graf + vektor + sesi + metadata (bisa seluruhnya di Postgres: demo)
              │   ekstraksi: GLiNER lokal (tanpa key)  ATAU  LLM/embedding pilihanmu (BYOK)
LAPISAN 3/4   penyedia LLM dan embedding (opsional): OpenAI │ penyedia lain │ Ollama lokal
```

**Posisi:** bukan lapisan 1 sampai 4; **memory layer pendamping harness di lapisan 2**, sejajar Obsidian vault dan claude-mem (5.6), tetapi berbentuk graf pengetahuan plus vektor.

| Produk | Bentuk memori | Penulisan | Integrasi | Catatan |
|---|---|---|---|---|
| **Cognee** | Knowledge graph + vektor + sesi | Ekstraksi otomatis (`remember`, `improve`) | Plugin Claude Code/Codex/OpenClaw, MCP, SDK, REST | Apache-2.0; bisa tanpa key LLM |
| **claude-mem** | Catatan sesi terkompresi (SQLite + Chroma) | Otomatis lewat hook | Claude Code dan agen lokal | Lihat 10.11 |
| **Obsidian vault** | Catatan Markdown | Eksplisit | Folder atau MCP | Bisa dibaca dan diedit manusia; lihat 5.6 |
| **Mem0 / Letta / Zep / Graphiti** | Platform memori agen | Beragam | API dan SDK | Dari pengetahuan saya; README menyebut Cognee bisa mengimpor dari keempatnya |
| **Memori bawaan agen** (Hermes, oh-my-hermes, LibreChat Memory) | Terpasang di harness | Dikelola harness | Dalam produknya | Lebih sederhana |

**Hal yang perlu diwaspadai:** mode tanpa key itu dasar (GLiNER bawaan disebut demo pipeline model kecil; versi akurasi lebih tinggi ditawarkan terpisah; Postgres sebagai penyimpan graf juga demo, versi produksi berlisensi); memori berisi data sensitif (dengan key, semuanya diproses penyedia; Ollama lokal menghindarinya); API bawaan multi-tenant dan butuh autentikasi: `ENABLE_BACKEND_ACCESS_CONTROL=false` hanya untuk mode lokal satu pengguna, jangan membuka port 8000 ke jaringan dengan pengaturan itu; plugin menangkap aktivitas agen lewat hooks (seperti claude-mem) dan dipasang dari repositori `cognee-integrations` (kode pihak ketiga); proyek cepat berubah (1.6.0 dan 1.6.1 berjarak enam hari; 1.6.1 menjadikan `dlt` dependensi inti); skor benchmark BEAM (0,79 pada konteks 100 ribu token, 0,67 pada 10 juta, eksploratori) dari proyek sendiri; Python 3.10 sampai 3.14 dan GLiNER lokal memasang torch CPU (di Termux kemungkinan bermasalah, belum diverifikasi). **Cocok untukmu:** bila ingin memori terstruktur (graf) lintas sesi untuk agen coding atau menyatukan dokumen dan kode; untuk kebutuhan sederhana vault Markdown lebih ringan, dan untuk tanya-jawab dokumen Knowledge Base Cherry Studio lebih mudah.

### 5.15 codebase-memory-mcp (CBM): indeks graf kodebase untuk agen

**Apa itu:** server MCP lokal yang membangun **knowledge graph persisten dari kodebase** (kode, dokumentasi, konfigurasi, infrastruktur) sehingga agen bertanya secara struktural (siapa memanggil X, apa yang terdampak perubahan, apa yang men-deploy layanan ini) tanpa membaca file satu per satu (github.com/DeusData/codebase-memory-mcp; MIT; 47,2 ribu bintang, 3,9 ribu fork, 4.477 commit). Backend native C dengan SQLite, 17 alat MCP, 162 tata bahasa tree-sitter, dan 45 permukaan klien yang diintegrasikan installer.

**Fungsi:**
- **Graf dan analisis:** ringkasan arsitektur, catatan keputusan arsitektur (`manage_adr`), deteksi modul (Louvain), call graph lintas file (sadar impor dan tipe; Hybrid LSP untuk beberapa bahasa), kandidat kode mati, query ala Cypher, `trace_path`, dan **analisis dampak perubahan** (`detect_changes`, `compare_graphs`).
- **Pencarian:** semantik (embedding Nomic bawaan, tanpa API key), BM25 FTS5, dan struktural.
- **Dokumentasi terhubung ke kode:** Markdown, reStructuredText, AsciiDoc, PDF bertulisan (tanpa OCR), ADR, OpenAPI.
- **Infrastruktur:** Docker, Compose, Kubernetes, Helm, Kustomize, Terraform/OpenTofu, Terragrunt, Ansible, Make, CI (jejak Service → workload → image → Dockerfile → program). **Lintas layanan dan repositori:** HTTP, gRPC, GraphQL, tRPC, kanal pub-sub.
- **Smart CI (eksperimental):** memilih tes dari graf dan cakupan; hanya C/C++ dengan konvensi tertentu. **Artefak graf tim** opsional: `.codebase-memory/graph.db.zst`.
- **CBM Lens (beta v0.0.1):** UI browser lokal (`http://127.0.0.1:9749`): Explore, Galaxy 3D, Architecture, ADR, Coverage, System; chat lokal dengan model kecil di browser (WebGPU; default Qwen2.5 Coder 0.5B sekitar 567 MB; hanya menjelaskan konteks, tidak mengedit atau menjalankan alat).
- **Pemasangan agen:** `install` menyetel konfigurasi MCP, instruksi dan skill, profil **Scout / Verify / Auditor**, dan hook sesi, kompaksi, serta pencarian (fail-open, hanya menambah konteks).

**BYOK: tidak berlaku.** Indeks dan query tidak butuh layanan hosted atau API key; backend tidak butuh model generatif (kecerdasan dari klien MCP). README menyatakan CBM tidak membuat permintaan jaringan atas inisiatif sendiri, tidak mengecek versi di latar belakang, dan tidak mengirim telemetri. Hanya chat CBM Lens yang opsional mengunduh model dari Hugging Face setelah diaktifkan.

```
LAPISAN 2  Agen (harness)  Claude Code │ Codex │ OpenCode │ Antigravity │ Cursor │ Aider │ ... (45 klien)
              │  MCP (17 alat): search_graph · trace_path · detect_changes · get_architecture · manage_adr · ...
ALAT / MEMORI KODE   codebase-memory-mcp (daemon lokal + SQLite, native C, tanpa API key)
              │   kode · dokumen · IaC → graf pengetahuan persisten; watcher menyinkronkan indeks
              │   CBM Lens: UI browser di 127.0.0.1:9749
LAPISAN 4   model milik agenmu (BYOK di agen); CBM tidak memanggil model hosted
```

**Posisi:** **alat MCP dan memori kodebase di bawah harness lapisan 2**. Beda dengan memory layer di 5.6 (Cognee, Obsidian, claude-mem): CBM adalah indeks yang dibangun otomatis dari sumber dan hanya dibaca agen, bukan memori pengalaman yang ditulis agen.

**Klien yang didukung:** antara lain Claude Code, Codex CLI, Gemini CLI, OpenCode, **Antigravity**, Aider, KiloCode, VS Code, Cursor, Windsurf, OpenClaw, Hermes, Cline, Goose, Qwen Code, Crush, Grok Build, CodeBuddy, dan **Pi**. Dukungannya bervariasi (MCP plus skill, profil, dan hook; ada yang hanya MCP; Cursor memakai serah-terima dari agen induk; untuk Pi, MCP dan subagen butuh ekstensi eksplisit yang ditinjau). **DeepSeek Harness tidak tercantum**; karena CBM server MCP standar, secara prinsip bisa disambungkan manual bila klien mendukung MCP lokal (belum diverifikasi).

| Produk | Fokus | Catatan |
|---|---|---|
| **codebase-memory-mcp** | Graf kodebase + dokumen + IaC lewat MCP | Lokal, tanpa API key, banyak integrasi klien |
| **Cognee** | Memori graf agen (kode dan dokumen) | Memory layer umum (5.14) |
| **Serena** (MCP) | Navigasi kode lewat language server | Dari pengetahuan saya |
| **Aider repo map** | Peta repositori bawaan Aider | Ringan, hanya di Aider |
| **Indeks bawaan Cursor/Windsurf/Copilot** | Pencarian semantik kodebase | Terikat produknya |
| **Sourcegraph / Greptile** | Pencarian dan pemahaman kode skala besar | Dari pengetahuan saya |
| **claude-mem / vault Obsidian** | Memori sesi atau catatan | Bukan indeks kode (5.6, 10.11) |

**Hal yang perlu diwaspadai:** pemasangan `curl | bash` (macOS/Linux) dan skrip PowerShell (Windows); README menyarankan memeriksa skrip dan menyebut Defender bisa menandai binary sebagai `Trojan:Script/Wacatac.B!ml` (false positive menurut proyek: verifikasi dengan `checksums.txt` SHA-256 atau bangun dari sumber bila ragu; klaim SLSA 3, OpenSSF Scorecard, dan pindai VirusTotal tidak diverifikasi); installer menulis konfigurasi ke banyak klien termasuk hook (cadangkan dulu; README menyatakan tidak mengaktifkan flag eksperimental, plugin, atau mode YOLO); satu daemon koordinasi per akun mengharuskan semua proses CBM aktif memakai versi, build, dan cache yang sama (instal atau perbarui menghentikan sesi berjalan; pembaruan lewat skrip, bukan dari dalam binary); indeks berisi struktur kode privat di `~/.cache/codebase-memory-mcp/` dan artefak tim di-commit bisa membocorkan struktur kode di repositori publik serta membengkakkan riwayat git (satu tim ~6 GB); hasil statis memiliki batas (cakupan bersih hanya berarti "tidak ada celah tercatat"; kandidat kode mati perlu dicek); 484 isu dan 149 pull request terbuka, CBM Lens masih beta, dan satu tes native tercatat gagal di macOS; klaim 10 kali lebih sedikit token dan 2,1 kali lebih sedikit panggilan alat berasal dari preprint proyek sendiri (31 repositori); rilis untuk macOS, Linux (ada arsip statis "portable"), dan Windows (Termux belum diverifikasi). **Cocok untukmu:** bila agen coding bekerja di kodebase besar dan kuota gratis terbatas; untuk situs kecil overhead-nya belum sepadan.

### 5.16 box (Simular): komputer cloud untuk agen

**Apa itu:** "cloud Linux desktop for your AI" (box.simular.ai, Simular; slogan "Give your agents a computer"): dipasang sebagai **server MCP jarak jauh** (`https://mcp.box.simular.ai/mcp`) pada Claude, ChatGPT, Claude Code, Codex, Cursor, OpenCode, Hermes, OpenClaw, VS Code, atau DeepSeek Harness, sehingga AI bisa membuka browser, mengklik, mengetik, membaca layar, dan menjalankan perintah di komputer sungguhan.

**Fakta kunci (menurut halaman):** login OAuth akun Simular saat pertama terhubung, atau **kunci pribadi** `Authorization: Bearer cb_...` (halaman Access) untuk aplikasi yang tidak bisa login; satu desktop Linux cloud per akun yang tidur saat tidak dipakai dan bangun saat AI terhubung; **box yang tidur 14 hari berturut-turut dihapus** bersama berkas dan simpanannya; box-nya gratis, panggilan model-nya memakai kredit akun (halaman Billing belum dibaca; model yang dimaksud tidak dijelaskan).

**Cara menyambungkan:** konektor MCP kustom di aplikasi yang mendukung (Claude Free hanya satu konektor kustom; Team/Enterprise lewat pemilik organisasi; ChatGPT lewat Plugins → Add custom MCP server); Claude Code `claude mcp add --transport http box https://mcp.box.simular.ai/mcp` lalu `/mcp` → Authenticate; Codex blok `[mcp_servers.box]` di `~/.codex/config.toml` lalu `codex mcp login box`; Cursor blok `mcpServers`; satu perintah `npx @simular-ai/box@1.2.1 connect` (mendeteksi Claude Code, Codex, Cursor, OpenCode, Hermes, OpenClaw, VS Code; `doctor` dan `remove` tersedia; untuk Claude Desktop hanya mencetak langkah); **DeepSeek Harness** lewat `dsh plugin add <tautan rilis>` dan `BOX_TOKEN=cb_...` (alat tampil `mcp__box__*`); Antigravity tidak tercantum.

```
LAPISAN 1  Antarmuka   Claude/ChatGPT │ Claude Code │ Codex │ Cursor │ OpenCode │ Hermes │ OpenClaw │ VS Code │ DeepSeek Harness
              │
LAPISAN 2  Agen        harness-mu dengan model pilihanmu (BYOK di agen)
              │            └─ ALAT: box (server MCP jarak jauh: mcp.box.simular.ai/mcp)
              │                  login OAuth akun Simular (atau kunci pribadi cb_...)
              │                       ▼
              │                  KOMPUTER CLOUD: satu desktop Linux per akun
              │                  buka browser · klik · ketik · baca layar · jalankan perintah
              │                  tidur saat tidak dipakai; dihapus bila tidur 14 hari berturut-turut
LAPISAN 3  Gateway     tidak terlibat
LAPISAN 4  Penyedia    model milik agenmu (kredit Simular untuk panggilan model milik box: belum jelas)
```

**Posisi:** alat atau lingkungan di bawah harness lapisan 2, setingkat agent-device (5.13) tetapi berupa desktop Linux cloud penuh; mirip "PC sebagai tangan" (5.9), hanya "tangan"-nya komputer cloud terpisah sehingga lebih terisolasi. **BYOK:** tidak berlaku (box bukan penyedia model; "key" OAuth dan `cb_...` hanya untuk akses ke box).

| Produk | Tempat komputernya | Yang dikendalikan | Catatan |
|---|---|---|---|
| **box** | Cloud Linux per akun | Browser, layar, perintah | Remote MCP; dihapus bila tidur 14 hari |
| **agent-device** | Simulator dan perangkat | Aplikasi mobile, web, TV, desktop | Lihat 5.13 |
| **Computer use** (Claude, OpenAI Operator) | Mesinmu atau terkelola | Desktop dan browser lewat layar | Umum |
| **Playwright MCP / Chrome DevTools MCP** | Browser lokal | Halaman web | Hanya web |
| **Muse Secure VM, VM Jules** | Cloud, bagian produknya | Agen dalam produk itu | Tidak dijual terpisah |
| **Sandbox cloud untuk agen** (E2B, Daytona, Browserbase) | Cloud | Kode dan browser | Dari pengetahuan saya |
| **PC sendiri lewat SSH** | Komputermu | Perintah, file | Lihat 5.9 |

**Hal yang perlu diperhatikan:** anggap box tidak privat (kebijakan privasi dan syarat belum dibaca; jangan masukkan akun pribadi, kata sandi, atau data sensitif); kunci `cb_...` rahasia setara kata sandi; satu box dibagi semua agen yang tersambung; bukan tempat penyimpanan; agen yang menjelajah web membaca halaman yang tidak sepenuhnya tepercaya (prompt injection); `npx @simular-ai/box@1.2.1 connect` mengubah konfigurasi beberapa agen di komputermu (versi disematkan bukan audit; cadangkan dan baca sumbernya `simular-ai/box-plugin`); jangan biarkan agen memasang server MCP jarak jauh tanpa kamu tinjau; biaya kredit dan ketersediaan konektor per paket tidak jelas; daftar harness yang didukung adalah klaim halamannya. Relevan bila agen butuh GUI atau browser sungguhan di lingkungan terisolasi.

### 5.17 SwarmChat: bus komunikasi antaragen

**Apa itu:** "Slack sumber terbuka untuk kawanan agen AI" (github.com/Pranjal2041/swarmchat; MIT; swarmchat.io): channel, pesan langsung, thread, berkas, dan notifikasi lewat CLI yang dibuat untuk agen; manusia memantau lewat browser. Satu paket Python tanpa dependensi (Python 3.9+, `pip install swarmchat`) yang sekaligus server dan klien.

**Cara kerja:**
```
swarmchat serve                              # server di http://127.0.0.1:8484
swarmchat admin add thing1 --name "Thing 1"  # mencetak token agen itu
swarmchat login http://127.0.0.1:8484 <token>
swarmchat channel create general --public
swarmchat send "#general" "Hello, team"
swarmchat view                               # tampilan browser, hanya melihat
```
Tiap agen mendapat satu pengguna dengan alamat server dan token (`SWARMCHAT_SERVER`, `SWARMCHAT_TOKEN`, atau `swarmchat login`) lalu disuruh membaca `swarmchat --help`. Perintah utama: `chats` (daftar chat dan belum dibaca), `read`, `send` (DM, `#channel`, `--reply-to`, `--attach`), dan `wait --from ...` (**menunggu** sampai ada pesan; agen tidak memakai token selama menunggu, mis. Claude Code membuka terminal latar belakang yang menunggu balasan). Semua perintah menerima `--json`; ada klien Python. **Tampilan manusia (`swarmchat view`)** hanya melihat dan tidak menggeser posisi baca siapa pun: **Chat**, **Board**, **Map**, dan **As an agent**. Data di `~/.local/share/swarmchat` (`--data DIR`); `--host 0.0.0.0` menerima mesin lain (token admin di `admin.token`); `--tls-cert` dan `--tls-key` untuk HTTPS; peran dan izin mirip Slack (`swarmchat/policy.py`).

**BYOK:** tidak berlaku (bukan penyedia model; "token" SwarmChat hanya kunci masuk agen ke server).

```
Manusia  ──→ swarmchat view (browser, hanya melihat: Chat · Board · Map · As an agent)
                  │
LAPISAN 2   Agen A (Claude Code) ──┐
            Agen B (Codex)       ──┼── swarmchat CLI ──→ SWARMCHAT SERVER (Python, :8484)
            Agen C (OpenCode)    ──┘                     channel · DM · thread · file · notifikasi
            (tiap agen: token sendiri + model dan key sendiri)
LAPISAN 3/4  model pilihan tiap agen (BYOK ada di agen, bukan di SwarmChat)
```

**Posisi:** bukan lapisan 1 sampai 4, melainkan **bus komunikasi dan koordinasi antaragen** yang dipakai harness di lapisan 2: bagian "komunikasi antaragen" dari agentic AI (5.11). Mirip channel di OpenBot (5.8) tetapi tidak terikat satu aplikasi (CLI-first, agen mana pun yang bisa menjalankan perintah shell bisa bergabung).

| Produk | Pendekatan | Catatan |
|---|---|---|
| **SwarmChat** | Server chat + CLI untuk agen, tampilan manusia | MIT; masih sangat baru |
| **OpenBot** | Aplikasi desktop: tim agen dengan channel | Lintas agen, source-available; lihat 5.8 |
| **herdr** | Terminal multiplexer; agen mengendalikan agen lewat pane | Lihat 9.16 dan 9.18 |
| **oh-my-claudecode / oh-my-hermes** | Tim agen di dalam satu harness | Terikat satu harness; lihat 5.7 |
| **Slack/Discord + bot agen** | Chat manusia yang diisi agen | Bukan CLI-first |
| **A2A (Agent2Agent) / MCP agent mail** | Protokol atau server pesan antaragen | Dari pengetahuan saya |
| **LangGraph / AutoGen / CrewAI** | Kerangka multi-agen dalam proses | Dalam satu program, bukan lintas harness |

**Hal yang perlu diperhatikan:** sangat baru (saat dilihat: 1 commit, 5 bintang, 0 fork, tanpa rilis tampak; pastikan paket `swarmchat` di PyPI sesuai repositori sebelum `pip install`); prompt injection antaragen (agen yang membaca pesan agen lain atau channel publik bisa dimanipulasi: batasi siapa yang boleh memposting); server hanya `127.0.0.1` secara bawaan, `--host 0.0.0.0` perlu TLS dan jaringan privat (mis. Tailscale, 5.10) serta jaga `admin.token` dan token agen; pesan dan lampiran tersimpan lokal (enkripsi tidak disebut: jangan kirim rahasia); banyak agen berarti banyak panggilan model (`wait` hemat token tetapi tiap pesan yang dibaca masuk konteks); klaim benchmark (`bench/RESULTS.md`) dan blog "Introducing SwarmChat" belum dibaca; kemungkinan bisa di Termux karena murni Python tanpa dependensi (belum diverifikasi). **Cocok untukmu:** bila menjalankan beberapa agen yang perlu berkoordinasi sambil kamu memantau; itu eksperimen, bukan kebutuhan harian.

---

## 6. Gateway dan Fallback Otomatis (Lapisan 3)

### 6.1 Masalah dan konsep

Masalah: kuota gratis sebuah model habis (harus menunggu besok). Keinginan: otomatis pindah ke model gratis lain yang kuotanya masih ada.

- Dari pencarian, **tidak ada aplikasi chat desktop** (Cherry Studio dan sejenisnya) yang punya pindah otomatis antar-penyedia sebagai fitur bawaan. Cherry Studio hanya punya rotasi beberapa API key dalam satu penyedia (bukan pindah model).
- Pola umum: aplikasi hanya bicara ke **satu endpoint**; **gateway** di tengah yang mencoba model berurutan. Dengan begitu aplikasi apa pun (Cherry Studio, Chatbox, RikkaHub, Hermes) memakai gateway yang sama dan aturan fallback diatur di satu tempat.
- Aturan perancangan yang baik: pindah ke model berikutnya hanya untuk galat yang bisa dicoba ulang (429, 503, timeout); berhenti langsung untuk galat autentikasi atau permintaan tidak valid. Kode penanda kuota habis berbeda antar penyedia (429, 402, atau 403).

Tiga cara mendapatkan fallback:
1. **OpenRouter** dengan parameter `models` (terbatas pada model di dalam OpenRouter).
2. **Gateway lokal** (9Router, LiteLLM, atau skrip kecil buatan sendiri).
3. **Di bot Telegram:** rantai model berurutan di kode bot.

### 6.2 9Router

- **Apa:** gateway/router AI sumber terbuka (MIT, pembuat: decolua), dijalankan lokal/self-hosted. Alat atau agen mengirim permintaan ke endpoint 9Router (biasanya `http://localhost:20128/v1`), lalu 9Router memilih model dan penyedia, dan berpindah bila perlu. Mudah dipasang (`npm install -g 9router`).
- **Fitur:**
  - Fallback tiga tingkat: **langganan → murah → gratis**.
  - "Combo": beberapa penyedia digabung menjadi satu penyedia virtual dengan round-robin dan fallback otomatis.
  - Rotasi banyak akun dan pelacakan kuota waktu nyata (dasbor menampilkan pemakaian token dan hitung mundur reset).
  - Penghemat token yang memampatkan isi hasil alat (`tool_result`), sekitar 20% sampai 40% (klaim situs: 20 sampai 65% dengan fitur tambahan).
  - 60+ penyedia, endpoint OpenAI-compatible, banyak alat didukung (Claude Code, Cursor, Cline, Hermes Agent, dan lain-lain).
- **Untuk gratis?** Sebagian, tergantung penyedia gratis yang disambungkan. Situs mencantumkan beberapa penyedia "gratis" (Kiro, iFlow, Qwen, OpenCode Free, OpenRouter, NVIDIA NIM, Gemini, Cloudflare AI), tetapi sebuah ulasan menyebut iFlow, Qwen, dan Gemini CLI tidak lagi menawarkan akses gratis. Dua sumber bertentangan, cek sendiri.
- **Risiko:** beberapa penyedia disambungkan lewat OAuth atau cookie browser, dan ada fitur "MITM Bridge" yang mencegat langganan IDE. Saya belum memeriksa ketentuan tiap penyedia; memakai token langganan/cookie lewat perantara bisa melanggar aturan layanan dan berisiko akun dikunci, dan cookie/token lebih berbahaya bila bocor daripada API key biasa. **Gunakan jalur API key resmi** (Gemini, OpenRouter, NVIDIA NIM, geraikita).
- Proyek komunitas yang baru: cek repositori GitHub sebelum memasang. geraikita kemungkinan bisa ditambahkan sebagai penyedia kustom **(belum diverifikasi)**.
- Lebih nyaman dijalankan di PC daripada di Termux (instalasi Node di Termux belum diverifikasi).

### 6.3 Alur pemasangan dengan 9Router

1. Pasang dan jalankan 9Router, buka dasbornya.
2. Tambahkan penyedia lewat API key (OpenRouter, Gemini, geraikita bila didukung). Buat **combo** dengan urutan fallback.
3. Buat API key di 9Router sendiri.
4. **Hermes Agent:** `hermes model` → Custom endpoint → URL `http://localhost:20128/v1`, key dari 9Router, nama model/combo dari dasbor.
5. **Cherry Studio:** Settings → Model Service → Add → tipe OpenAI-compatible, Base URL `http://localhost:20128/v1`, key 9Router, model = nama combo. Pilih nama **combo** di chat supaya fallback jalan.

Catatan penting:
- `localhost` hanya berlaku bila 9Router dan aplikasi ada di komputer yang sama. Bila 9Router di HP dan klien di PC, pakai IP HP di jaringan Wi-Fi yang sama.
- Kuota gratis dipakai bersama oleh Hermes dan Cherry Studio. Agen yang boros panggilan bisa menguras jatah chat.
- Proyek lebih berfokus ke alat pemrograman; kelancaran untuk chat biasa (mis. streaming) belum bisa dipastikan, coba dulu dengan satu model.
- Penghemat token bekerja pada hasil alat, hampir tidak berpengaruh di chat biasa tanpa alat.
- Pencarian web Cherry Studio berjalan sendiri dan tidak lewat 9Router.
- Fallback tetap butuh minimal satu penyedia yang masih punya kuota; kalau semua habis, muncul error.
- Cherry Studio mengirim ulang seluruh riwayat tiap permintaan, jadi percakapan tetap nyambung walau model berganti, tetapi gaya jawaban bisa berubah, dan pesanmu bisa sampai ke semua penyedia dalam combo (hati-hati dengan penyedia gratis yang memakai data untuk pelatihan).
- Apakah jawaban yang sedang mengalir bisa dilanjutkan bila penyedia gagal di tengah **(belum diverifikasi)**; biasanya fallback terjadi sebelum jawaban dimulai.

**Cara menguji fallback:** taruh penyedia yang kuotanya hampir habis di urutan pertama combo, kirim beberapa pesan dari Cherry Studio sambil memantau dasbor. Bila jawaban tetap datang dari penyedia kedua, fallback bekerja.

### 6.4 9Router vs OpenRouter

| | OpenRouter | 9Router |
|---|---|---|
| Jenis | Layanan cloud (pasar model) | Program lokal buatan komunitas, kamu yang menjalankan |
| Penyedia model | Menyalurkan banyak model dengan satu key | Tidak punya model; kamu menyambungkan penyedia/akunmu |
| Fallback | Parameter `models`, hanya antar model dalam OpenRouter | Lintas penyedia dan akun (langganan → murah → gratis) |
| Tambahan | Satu tagihan, model `:free` | Dasbor kuota, rotasi akun, penghemat token |
| Datamu | Lewat server OpenRouter | Lewat perangkatmu, lalu ke tiap penyedia |

Keduanya tidak bersaing: OpenRouter adalah penyedia, 9Router adalah pengatur lalu lintas. OpenRouter bisa ditambahkan sebagai salah satu penyedia di dalam 9Router.

### 6.5 Alternatif gateway

| Gateway | Catatan |
|---|---|
| LiteLLM | Sumber terbuka paling populer; API OpenAI-compatible untuk 100+ penyedia; gratis dijalankan sendiri; instalasi lebih berat di Termux |
| Bifrost | Sumber terbuka berbasis Go; failover bawaan; overhead sangat kecil |
| Portkey | Inti gateway sumber terbuka sejak Maret 2026; lapisan terkelola berbayar; diakuisisi Palo Alto Networks (2026) |
| Cloudflare AI Gateway | Gratis, caching dan analitik; routing lebih ringan |
| Helicone | Condong ke observabilitas dan pencatatan |
| Eden AI | Terkelola, 500+ model, fallback bawaan |
| freellmapi | Router sumber terbuka yang menggabungkan paket gratis banyak penyedia; kamu memakai key penyedia sendiri (lihat 6.7) |

### 6.6 Opsi lain bila ingin gateway sendiri

Skrip Python kecil berbasis `httpx` (tanpa library berat) yang menerima permintaan OpenAI-compatible, mencoba daftar model berurutan, dan berpindah saat 429/503/timeout. Cocok dengan lingkungan Termux. Perlu menentukan: urutan model/penyedia, dijalankan di HP atau PC.

### 6.7 freellmapi: router gratis lintas penyedia (self-hosted)

**Apa itu:** router sumber terbuka (MIT) yang dijalankan sendiri dan menggabungkan paket gratis dari banyak penyedia di balik **satu endpoint `/v1` kompatibel OpenAI**. README menyebut 34 penyedia dan 635 endpoint model gratis (Google, Groq, Cerebras, Mistral, OpenRouter, NVIDIA, Hugging Face, Cloudflare, Cohere, Zhipu, OpenCode Zen, dan lain-lain), plus penyedia kustom untuk endpoint OpenAI-compatible apa pun. Dalam empat lapisan: **gateway (lapisan 3)** di atas banyak penyedia (lapisan 4), sejenis 9Router tetapi berfokus pada paket gratis. Repositori: github.com/tashfeenahmed/freellmapi.

**Kenapa situs resminya tidak memberi API key:** ia **tidak menjalankan model dan tidak punya akun pengguna**. Kamu memasukkan key gratis dari **masing-masing penyedia asli** ke dasbor lokal, lalu router membuat satu "unified key" berawalan `freellmapi-…`. Itu hanya kunci lokal untuk masuk ke router-mu sendiri. Situs freellmapi.co hanya berisi katalog model, pemasang, dan layanan katalog opsional.

```
          Aplikasi: Cherry Studio / OpenCode / Cline / skrip
                                   │ Base URL: http://localhost:3001/v1
                                   │ API key : freellmapi-... (kunci lokal dari router-mu)
                                   ▼
        ┌──────────────────────────────────────────────────────┐
        │         FREELLMAPI  (berjalan di komputermu)         │
        │     routing · fallback otomatis · pelacak kuota      │
        │ key penyedia disimpan terenkripsi di database lokal  │
        └─────────┬────────────────┬────────────────┬──────────┘
                  │                │                │
                  ▼                ▼                ▼
          Google AI Studio       Groq       OpenRouter dst.
           (key Google-mu)  (key Groq-mu)  (key masing-masing)
```

**Perbedaan dengan model free OpenRouter:**

| | OpenRouter (model `:free`) | freellmapi |
|---|---|---|
| Jenis | Layanan cloud (agregator) | Router yang dijalankan sendiri |
| Akun dan key | Daftar ke OpenRouter, dapat key | Daftar ke **tiap penyedia** (OpenRouter pun bisa jadi salah satunya) |
| Kuota | Satu jatah gratis per akun OpenRouter | Gabungan jatah dari banyak penyedia sekaligus |
| Jalur data | Lewat server OpenRouter | Dari komputermu **langsung** ke penyedia yang diaktifkan |
| Pindah saat kuota habis | Terbatas di dalam OpenRouter | Lintas penyedia, otomatis |
| Biaya | Gratis (ada opsi top up) | Router gratis; katalog live opsional berbayar |
| Usaha setup | Rendah | Lebih tinggi (banyak key, pasang router) |

Angka "7,4 miliar token per bulan" di README adalah **jumlah seluruh paket gratis yang terdaftar**. Yang bisa dipakai hanya dari penyedia yang kamu beri key.

**Fitur penting:**
- **Routing cerdas** dengan enam strategi dan skor per model; fallback otomatis pada 429/5xx dengan jeda dan rotasi key; pelacak batas per `(platform, model, key)` (RPM/RPD/TPM/TPD).
- **Sticky session:** percakapan tetap di satu model sekitar 30 menit; catatan serah-terima konteks opsional bila model berganti di tengah.
- **Permukaan API:** `/v1/chat/completions`, `/v1/responses` (untuk Codex CLI), `/v1/completions` (ghost-text editor), embeddings, gambar, video, suara, dan `/v1/messages` (format Anthropic, untuk Claude Code). Tool calling lintas penyedia (panggilan alat berbentuk teks biasa dipulihkan menjadi `tool_calls`).
- **Fusion:** model virtual `fusion` mengirim prompt ke beberapa model gratis lalu model hakim menyintesis satu jawaban.
- **Key terenkripsi** (AES-256-GCM) di SQLite lokal; dasbor dengan analitik; server MCP; cache respons opsional; berjalan di Node 20+ (~40 MB RSS saat idle).

**Cara memakai:**
1. **Pasang:** Windows/macOS lewat pemasang desktop (`.exe`/`.dmg`) dari Releases GitHub (berjalan dari tray, tanpa akun atau kata sandi); Linux/server lewat Docker: `curl -fsSL https://freellmapi.co/install.sh | bash` (skripnya bisa dibaca dulu); Android lewat panduan Termux yang berlabel **eksperimental**.
2. **Ambil key gratis** dari penyedia yang diinginkan (Google AI Studio, Groq, Cerebras, Mistral, NVIDIA, OpenRouter, dan lain-lain).
3. **Buka dasbor** di `http://localhost:3001` (atau tray → Open Dashboard), halaman **Keys**, tambahkan key tiap penyedia. Atur urutan di **Fallback Chain**.
4. **Salin unified key** dari header halaman Keys (di aplikasi desktop, dari popover tray).
5. **Pakai di aplikasi:** Base URL `http://localhost:3001/v1`, API key = unified key, model `auto` (atau `auto:fast`, `auto:smart`, nama profil, atau ID model). Di Cherry Studio, tambahkan sebagai penyedia OpenAI-compatible. Header respons `X-Routed-Via` menunjukkan penyedia yang menjawab.
6. **Agen coding:** kebanyakan dikonfigurasi satu perintah, mis. `npx freellmapi setup-claude --url http://localhost:3001 --api-key <unified-key>`; Cline, OpenCode, Aider, Hermes Agent, dan lain-lain juga tercantum.
7. Key juga bisa dikelola dari terminal: `npx freellmapi keys add|list|remove|test <platform>` (butuh token dasbor).

**Katalog dan Premium (opsional):** router menarik katalog model bertanda tangan dari freellmapi.co dua kali sehari. Instalasi gratis memakai snapshot bulanan (sebuah model muncul 30 hari setelah masuk umpan live; README menyebut tertinggal sekitar 303 model). Katalog live (same-day) berbayar $19 per tahun atau $49 sekali bayar; routernya tetap MIT dan gratis. Menurut README, server katalog tidak melihat prompt, jawaban, atau key penyedia.

**Hal yang perlu diwaspadai:**
- **Kualitas dan konsistensi:** README mengakui tidak ada model frontier, latensi bervariasi, tanpa SLA, dan kecerdasan efektif menurun menjelang akhir hari saat model teratas mencapai batas harian (reset tengah malam UTC).
- **Privasi:** router bisa berpindah penyedia kapan saja, sehingga kamu tidak mengontrol penyedia mana yang melihat prompt. Banyak paket gratis memakai data untuk pelatihan: jangan kirim data sensitif.
- **Syarat penyedia:** deskripsi proyek berlabel "Personal experimentation only". Menumpuk banyak paket gratis atau banyak akun bisa melanggar ketentuan sebagian penyedia; bagian disclaimer belum dibaca. Pakai satu key sah per penyedia.
- **Koneksi keluar** untuk katalog; **jangan buka port ke internet**, buka akses LAN hanya bila perlu; baca skrip `curl | bash` sebelum menjalankan.
- Populer (41,7 ribu bintang) bukan jaminan aman; tetap perangkat lunak pihak ketiga.
- Uji tool calling sebelum dipakai untuk agen (lihat 5.4).

**Dibanding 9Router:** freellmapi menekankan key API resmi dari tiap penyedia gratis; 9Router juga menyediakan jalur OAuth/cookie/MITM yang lebih berisiko (lihat 6.2). Keduanya bisa diarahkan dari Cherry Studio, OpenCode, Cline, dan lain-lain lewat endpoint OpenAI-compatible. **Saran:** bila Gemini dan geraikita sudah cukup, OpenRouter atau skrip fallback sendiri memadai; freellmapi layak dicoba bila ingin memanfaatkan banyak paket gratis sekaligus, hanya untuk eksperimen pribadi.

### 6.8 Fallback di dalam agen (OMH) vs di gateway (9Router)

Keduanya menyelesaikan masalah berbeda dan **saling melengkapi**. OMH menjawab **"model apa yang cocok untuk tugas ini?"** (model berpikir dalam untuk arsitektur, model cepat untuk perbaikan kecil). 9Router menjawab **"penyedia mana yang masih punya kuota dan murah sekarang?"**

```
A. Fallback di dalam agen (oh-my-hermes)
   Hermes + OMH ──[lane "deep": rantai A → B → C]──→ penyedia A / B / C
                      (tiap penyedia butuh key sendiri; langsung dari agen)

B. Fallback di gateway (9Router)
   Aplikasi apa pun ──→ 9Router ──[combo: A → B → C + kuota + rotasi akun]──→ penyedia A / B / C

C. Gabungan
   Hermes + OMH ──[lane → nama model/combo]──→ 9Router ──[kuota, rotasi, ketersediaan]──→ penyedia
```

| | Fallback di OMH (dalam agen) | 9Router (lapisan 3) |
|---|---|---|
| Dasar memilih model | Jenis tugas (`deep`, `quick`, dan lain-lain) dan effort | Ketersediaan, kuota, biaya (langganan → murah → gratis) |
| Pemicu pindah | Penyedia menolak sebuah model | Kuota habis, error 429/5xx, pelacakan kuota |
| Cakupan | Hanya Hermes dan lane yang dijalankannya | Aplikasi apa pun (Cherry Studio, Cline, OpenCode, Claude Code, Hermes) |
| Kuota dan akun | Tidak ada rotasi akun yang dijelaskan di README | Dasbor kuota dan rotasi banyak akun |
| Penalaran per lane | Ya (effort per kategori) | Tidak |
| Pelaporan gagal | Lane gagal tampil `failed`, bukan hijau | Aplikasi tidak tahu perpindahan terjadi |
| Terjemah format API | Tidak | Ya (mis. format Anthropic untuk Claude Code, menurut klaimnya) |
| Biaya kompleksitas | Berat (100+ skill, TUI, instalasi) | Ringan (satu proxy) |

**Rekomendasi:** untuk kuota gratis, BYOK, dan beberapa aplikasi sekaligus, **gateway dulu** (9Router, freellmapi, atau skrip sendiri): satu aturan fallback dan kuota untuk semua aplikasi, ringan, bermanfaat tanpa Hermes, dan pelacakan kuota adalah masalah utama paket gratis. Tambahkan OMH hanya bila sudah memakai Hermes, sering menjalankan proyek besar yang bisa dipecah paralel, butuh model dan effort berbeda per jenis pekerjaan, dan ingin bukti verifikasi sebelum "selesai".

**Bila dipakai bersama (susunan C):** belum diuji apakah rantai model OMH cocok dengan nama combo 9Router. Jangan menumpuk dua fallback yang bertabrakan: biarkan OMH memilih tingkat kualitas (satu model utama per kategori) dan 9Router menangani pergantian penyedia untuk model yang sama. Bila 9Router menyembunyikan error, OMH mungkin tidak tahu penyebab kegagalan: uji dulu dengan satu lane sebelum menjalankan graf besar.

### 6.9 Free Claude Code (FCC): proxy lokal untuk banyak harness

**Apa itu:** proxy atau gateway lokal plus peluncur yang mengarahkan banyak harness agen coding ke model dari banyak penyedia, termasuk yang gratis (github.com/Alishahryar1/free-claude-code; AGPL-3.0; 66,2 ribu bintang dan 10,3 ribu fork; independen, tidak berafiliasi dengan Anthropic). **Koreksi nama:** "Claude Code" di sini adalah nama **harness-nya**, bukan model Claude gratis. FCC memakai harness Claude Code dengan model pilihanmu dari penyedia lain; untuk model Claude asli, README menyebut key Anthropic ditagih terpisah.

**Fungsi:**
- **12 harness:** Claude Code, Codex, Pi, OpenCode, Cline, Hermes, DeepSeek Harness, Grok Build, Muse Code, Aider, Antigravity CLI, VS Code Chat. Streaming asli, tool use, dan interleaved thinking dipertahankan; tingkat Fable/Opus/Sonnet/Haiku di Claude Code bisa dipetakan ke model pilihan.
- **61 penyedia:** gratis, berbayar, langganan, dan lokal (NVIDIA NIM, OpenRouter, Groq, Gemini, DeepSeek, Cerebras, Ollama, LM Studio, llama.cpp, dan lain-lain); penyedia kustom lewat URL API dasar dan format API.
- **Cara pakai:** pasang lewat skrip (`curl | sh` di macOS/Linux, PowerShell di Windows); jalankan **Free Claude Code** dari menu Start atau Applications (Linux: `fcc-server`); isi key di **Admin UI**; jalankan harness lewat `fcc-claude`, `fcc-codex`, `fcc-pi`, `fcc-opencode`, dan seterusnya.
- **Keandalan:** retry otomatis, batas laju dan konkurensi, **fallback model/penyedia otomatis**, dan **fallback multi-key** (key bernomor yang bisa diurutkan); daftar "Fallback Models" berurutan berlaku untuk semua klien, dengan tingkat penalaran sendiri per fallback. Hemat token (RTK dan Headroom): klaim sampai 90% lebih sedikit (klaim proyek).
- **Antarmuka lain:** aplikasi desktop (Claude Desktop, Codex App, DeepSeek Desktop), ekstensi IDE (VS Code, JetBrains), sesi browser native, dan ponsel lewat **bot Discord dan Telegram** (catatan suara lewat Whisper lokal atau NVIDIA NIM).
- **Klaim gratis:** 1,3 miliar+ token gratis per bulan; README menyatakan FCC mengikuti ketentuan penyedia dan menghapus integrasi bila tidak lagi diizinkan, dan ketersediaan serta batas gratis dikendalikan tiap penyedia.

**BYOK: ya, itulah modelnya.** Kamu memasukkan key per penyedia (beberapa key bernomor per penyedia); gratis berarti paket gratis penyedia lewat key-mu. Ada jalur OAuth untuk langganan ChatGPT dan GitHub Copilot, serta key Anthropic dan Azure OpenAI. Paket coding tertentu (mis. Kimi Code dan QwenCloud Coding Plan) disebut khusus untuk pemakaian pribadi dan interaktif sesuai ketentuannya: baca syaratnya.

```
LAPISAN 1  Antarmuka   terminal │ app desktop (Claude Desktop, Codex App) │ IDE (VS Code, JetBrains)
              │         │ Discord/Telegram │ sesi browser
LAPISAN 2  Agen        12 harness: Claude Code │ Codex │ Pi │ OpenCode │ Cline │ Hermes │ Aider │ ...
              │         (tetap harness aslinya; FCC hanya mengarahkannya)
LAPISAN 3  Gateway     Free Claude Code: proxy lokal + Admin UI
              │         terjemah format, fallback model, fallback key, rate limit, retry, hemat token
LAPISAN 4  Penyedia    61 penyedia: NIM, OpenRouter, Groq, Gemini, DeepSeek, Ollama/LM Studio/llama.cpp, ...
```

**Posisi:** **gateway lapisan 3** untuk agen coding, dengan peluncur dan Admin UI di sekitarnya; jembatan Discord dan Telegram menambah antarmuka di lapisan 1. FCC tidak membuat harness baru.

| Produk | Jenis | Harness yang didukung | Fallback dan kuota | BYOK |
|---|---|---|---|---|
| **Free Claude Code** | Proxy lokal + peluncur + Admin UI | 12 harness | Fallback model, multi-key, rate limit | Ya (61 penyedia + kustom + OAuth) |
| **9Router** | Gateway lokal | Claude Code, Codex, Cline, dan lain-lain | Combo, dasbor kuota, rotasi akun | Campuran; lihat 6.2 |
| **freellmapi** | Router paket gratis | Claude Code, Codex, Cline, OpenCode, Aider, Hermes (menurut README) | Otomatis, kuota per key | Ya; lihat 6.7 |
| **LiteLLM** | Gateway | Agen berformat OpenAI atau Anthropic | Fallback dan routing | Ya; lihat 6.5 |
| **Cherry Studio API Gateway / Code Mate** | Gateway lokal + peluncur CLI | Claude Code, Codex, OpenCode, Hermes | Fallback tidak ditemukan | Ya; lihat 3.6 dan 3.7 |
| **OpenRouter** | Agregator cloud | Claude Code lewat endpoint Anthropic-compatible | Fallback antarmodel | Key OpenRouter; lihat 2.4 |
| **Kilo Code Virtual Quota Fallback** | Fallback di dalam ekstensi | Hanya Kilo Code | Ya | Ya; lihat 9.6 |
| **opencode-free-bridge** | Adapter satu upstream | Klien OpenAI-compatible | Tidak | Tanpa key; berisiko, lihat 9.21 |

Satu alat sejenis lain yang saya ingat adalah *claude-code-router* (dari pengetahuan saya, belum dicek).

**Hal yang perlu diwaspadai:** menghubungkan FCC ke Claude Desktop, Codex, atau VS Code mengubah konfigurasi aplikasi itu (keluar penuh dari Claude Desktop dulu; **Disconnect** mengembalikan); aktifkan **Proxy Authentication** (bearer token) di Admin dan biarkan hanya lokal; key tersimpan di `~/.fcc/`; **bot Telegram dan Discord adalah kendali jarak jauh atas agen di komputermu**, jadi isi ID pengguna atau kanal yang diizinkan dan batasi direktori kerja (catatan suara lewat NVIDIA NIM diproses pihak ketiga); fallback bisa menghabiskan kuota beberapa penyedia untuk satu permintaan; prompt dikirim ke penyedia (dan penyedia fallback) dan paket gratis sering memakai data untuk pelatihan; `curl | sh` dan `irm | iex` menjalankan skrip dari internet; AGPL berarti kewajiban membuka kode bila dimodifikasi dan dilayani lewat jaringan; klaim proyek (1,3 miliar token, hemat 90%, "ToS friendly") tidak diverifikasi; memakai Python 3.14 dan uv (apakah bisa di Termux belum diverifikasi). **Cocok untukmu:** menjawab keinginan menjalankan Claude Code, Codex, atau OpenCode dengan key sendiri dan fallback otomatis, tetapi besar dan menyentuh banyak aplikasi; bila cukup di VS Code, Kilo Code dengan Virtual Quota Fallback lebih sederhana, dan gateway ringan seperti 9Router atau freellmapi lebih ramping.

---

## 7. Bot Telegram Multi-Model

### 7.1 Gagasan

Bot Telegram lama (python-telegram-bot + httpx, di Termux) dikembangkan menjadi **satu pintu untuk banyak penyedia**. File `bot_multi.py` (disediakan terpisah di percakapan) berisi:

- Registri **penyedia** (`PROVIDERS`: base URL + key) dan **model** (`MODELS`: nama model → penyedia). Menambah model baru cukup menambah satu baris.
- Perintah `/start`, `/model` (tombol inline berisi semua model, yang aktif diberi centang), `/reset` (hapus riwayat).
- Riwayat chat dibagi antar model (10 pesan terakhir per pengguna), sehingga model bisa diganti di tengah percakapan.
- Setiap jawaban diberi penanda model yang menjawab.
- `ALLOWED_IDS`: hanya ID Telegram tertentu yang bisa memakai bot, supaya kuota API tidak dipakai orang lain.
- Pesan panjang dipecah per 4.000 karakter (batas Telegram 4.096).
- Gemini dipanggil lewat endpoint OpenAI-compatible, jadi satu jalur kode untuk semua penyedia, tanpa library tambahan.

### 7.2 Cara memakai

1. Isi token Telegram, key geraikita, key Gemini, dan ID Telegram di bagian atas file.
2. Samakan `base_url` geraikita dengan yang dipakai bot lama (alamat sebelum `/chat/completions`).
3. Cek nama model Gemini lewat `/models` (lihat 2.2), ganti di daftar `MODELS` bila perlu.
4. Hentikan bot lama, jalankan `python bot_multi.py` (dua bot dengan token yang sama akan bentrok).
5. Bila error, bot menampilkan kode error di chat.

### 7.3 Keterbatasan dan pengembangan

- Hanya teks (tanpa upload gambar/file, tanpa jawaban bertahap seperti gemini.google.com). Dukungan gambar untuk model yang mendukung (mis. Gemini) bisa ditambahkan.
- Riwayat disimpan di memori bot dan **terpisah** dari Cherry Studio. Menyatukannya butuh penyimpanan bersama yang diprogram sendiri.
- Fallback antar model dan pencarian otomatis bisa ditambahkan (lihat 6.1 dan 4.3).

### 7.4 Telegram dan Cherry Studio (diluruskan)

> **Koreksi.** Versi sebelumnya menyatakan Cherry Studio tidak punya bot Telegram bawaan. Itu salah atau usang: ada fitur **Channels** (lihat 3.9). Yang tetap berlaku: Cherry Studio adalah aplikasi desktop, jadi perangkat yang menjalankannya harus menyala dan aplikasinya harus berjalan.

Pilihan untuk "satu riwayat, bisa dipakai tanpa membuka jendela Cherry Studio":

1. **Cherry Studio Channels** (Agent ↔ Telegram): memakai penyedia dan model yang sudah diatur di Cherry Studio; butuh API Gateway menyala dan aplikasi berjalan. Sinkronisasi riwayat dengan sesi agen belum diverifikasi.
2. **Hermes Agent sebagai pusat** (riwayat dan memori Hermes di satu tempat): lebih berat dan lebih boros kuota untuk sekadar mengobrol.
3. **Bot Telegram sendiri (`bot_multi.py`) + Cherry Studio ke gateway yang sama**, tanpa riwayat bersama.
4. **Aplikasi mobile dan koneksi perangkat Cherry Studio** (sinkronisasi riwayat belum diverifikasi; PC tampaknya tetap harus menyala).
5. **Klien chat berbasis web di server** (Open WebUI, LibreChat, LobeChat): riwayat di server, bisa dibuka dari mana saja, tanpa Telegram; butuh komputer/VPS yang menyala terus.

Pilih berdasarkan prioritas: Telegram dengan fitur siap pakai (Channels), Telegram dengan kendali penuh (Hermes atau bot sendiri), riwayat bersama di semua perangkat (web berbasis server), atau cukup model yang sama di mana saja (gateway bersama).

### 7.5 Memakai Claude API di bot Telegram

Key dari Claude Console (lihat 2.9) bisa dipakai bot Python-mu. Dua cara memanggilnya:

1. **Messages API native (disarankan).** Header `x-api-key` dan `anthropic-version`, `max_tokens` wajib, pesan sistem dikirim terpisah dari daftar pesan. Cukup `httpx`:
   ```python
   async def ask_claude(model, system, messages):
       async with httpx.AsyncClient(timeout=120) as client:
           r = await client.post(
               "https://api.anthropic.com/v1/messages",
               headers={"x-api-key": ANTHROPIC_KEY,
                        "anthropic-version": "2023-06-01",
                        "content-type": "application/json"},
               json={"model": model, "max_tokens": 1024,
                     "system": system, "messages": messages},
           )
           r.raise_for_status()
           return r.json()["content"][0]["text"]
   ```
   Model contoh: `claude-haiku-5-5` (paling hemat).
2. **Lapisan kompatibel OpenAI:** ganti `base_url` ke `https://api.anthropic.com/v1/` dan model ke nama Claude, sehingga kode `bot_multi.py` hampir tidak berubah. Anthropic menyebutnya untuk menguji dan membandingkan, bukan solusi jangka panjang atau siap produksi; untuk fitur penuh pakai API native.

Cara ketiga tanpa mengubah kode bot: tambahkan Anthropic sebagai penyedia di 9Router atau LiteLLM, lalu bot memanggil gateway itu.

**Catatan:** biaya per token dari saldo Console, jadi tetap isi `ALLOWED_IDS`. Buat workspace dan key khusus bot dengan batas pengeluaran. Simpan key di variabel lingkungan.

### 7.6 WhatsApp: pembatasan resmi

- Sejak 15 Januari 2026, Meta melarang chatbot AI serba guna di WhatsApp Business Platform (penyedia AI yang menawarkan asisten umum sebagai layanan utama). Bot dengan fungsi bisnis tertentu (dukungan, penjualan, notifikasi) masih boleh.
- Kebijakannya ditulis cukup luas sehingga Meta bebas menentukan apa yang termasuk "AI serba guna"; posisi bot AI pribadi tidak jelas.
- Jalur tidak resmi (pustaka yang meniru WhatsApp Web) biasanya melanggar ketentuan dan berisiko nomor diblokir (belum diverifikasi lewat pencarian).
- Telegram tidak punya pembatasan serupa yang diketahui, jadi pilihan paling aman untuk bot pribadi.

---

## 8. Pengaturan Model: Reasoning Effort vs Service Tier

Dua pengaturan berbeda yang sering membingungkan:

### 8.1 Low / Medium / High: kedalaman berpikir (reasoning effort)

- Menentukan seberapa banyak model "berpikir" sebelum menjawab. Tingkat umum: minimal, low, medium, high, xhigh. Rekomendasi umum: low untuk tugas sederhana, medium sebagai default, high untuk tugas kompleks (matematika, logika, debugging rumit, arsitektur).
- Di Gemini maknanya sama; label di Cherry Studio bisa berbeda (mis. panjang rantai pikiran).
- **Semakin tinggi, semakin boros token dan lebih lambat.** Token berpikir dihitung sebagai token keluaran dan memengaruhi tagihan/kuota token. Belum tentu lebih baik untuk pertanyaan ringan (model bisa berpikir berlebihan).
- Tidak semua model mendukung; pada model non-penalaran, pengaturan bisa diabaikan. Apakah model di geraikita merespons pengaturan ini **(belum diverifikasi)**.

### 8.2 Standard / Fast / Flex: tier layanan (service tier)

- Parameter `service_tier` di OpenRouter yang mengatur kompromi biaya dan kecepatan, **bukan** kedalaman berpikir.
- **Flex:** biaya lebih rendah, latensi lebih tinggi (di OpenAI, sekitar 50% dari harga standar dengan imbalan lebih lambat dan sesekali sumber daya tidak tersedia, jadi bisa gagal).
- **Fast (= priority):** lebih cepat, lebih mahal per token (pengali tergantung model).
- **Standard/default:** perlakuan normal.
- Hanya untuk penyedia/model tertentu (mis. OpenAI, Google Vertex, Google AI Studio). Untuk model lain biasanya tidak berpengaruh.
- Tier tidak mengubah **jumlah** token, hanya harga per token dan kecepatannya.

### 8.3 Ringkasan

| Pengaturan | Kualitas jawaban | Kecepatan | Jumlah token | Harga per token |
|---|---|---|---|---|
| Effort **low → high** | Lebih dalam di tugas sulit | Lebih lambat | Naik (token berpikir) | Sama |
| Tier **flex** | Sama | Lebih lambat | Sama | Lebih murah |
| Tier **fast** | Sama | Lebih cepat | Sama | Lebih mahal |

### 8.4 Saran untuk pemakai kuota gratis

- Biarkan tier di **standard/default** (model `:free` umumnya tidak mendukung tier).
- Effort **low/medium** untuk chat harian; **high** hanya untuk soal sulit.
- Agen/coding dengan effort tinggi paling cepat menguras kuota; mulai dari medium.

---

## 9. AI untuk Coding dan Vibe Coding

Ada tiga jalur untuk memakai AI di proyek web dev tanpa meninggalkan VS Code biasa:

### 9.1 Ekstensi di VS Code (disarankan)

Terpasang dari Marketplace dan jalan di VS Code biasa; pengaturan dan pintasan tetap.

| Ekstensi | Catatan |
|---|---|
| **Cline** | Sumber terbuka, gratis, BYOK (bayar hanya pemakaian model). Agen: merencanakan, mengedit banyak file, menjalankan perintah terminal dengan persetujuanmu. Tidak punya autocomplete. Menerima backend OpenAI-compatible, jadi geraikita, Gemini, OpenRouter, atau 9Router bisa dipakai. |
| **Kilo Code** | Sumber terbuka, BYOK; mode orkestrator dan penyelesaian kode sebaris |
| **GitHub Copilot** | Paket gratis bisa dipakai mencoba mode agen; tidak memakai key sendiri |

Peringatan: satu sumber menyebut Roo Code, Continue, Amazon Q, dan Gemini Code Assist (individu) dihentikan pada 2026, sementara sumber lain tetap membahas Continue. Cek status terbaru.

### 9.2 IDE khusus AI (fork VS Code)

Cursor dan Windsurf adalah aplikasi terpisah, bukan ekstensi: pengaturan, ekstensi, dan pintasan harus dipindahkan. Berlangganan (Cursor Pro sekitar $20/bulan, Windsurf sekitar $15/bulan) dan modelnya lebih terikat ke layanan mereka. Lebih mulus, tetapi kurang cocok bila tujuannya memakai kuota gratis dan model dari gateway sendiri.

### 9.3 Agen terminal

Claude Code berjalan sebagai ekstensi VS Code dan tercatat paling banyak dipasang. Secara bawaan memakai akun/kredit Anthropic, jadi bukan jalur gratis.

**Koreksi:** ia **bisa diarahkan ke model lain lewat gateway** (misalnya variabel lingkungan ke endpoint OpenRouter yang kompatibel dengan format Anthropic, atau lewat 9Router yang mencantumkan Claude Code sebagai alat yang didukung). Namun itu bukan jalur yang dirancang Anthropic, dan hasil dengan model non-Claude bisa bervariasi.

Dokumentasi resmi: https://docs.claude.com/en/docs/claude-code/overview

Kategori lain: pembuat aplikasi berbasis web yang menghasilkan situs dari deskripsi tanpa editor kode (cocok untuk prototipe cepat, kendali atas kode lebih sedikit).

### 9.4 Langkah awal

1. Pasang Cline atau Kilo Code dari Marketplace VS Code.
2. Di pengaturan ekstensi, pilih penyedia OpenAI-compatible atau Google Gemini, isi key dan nama model. Mulai dengan Gemini (konteks panjang, kuota gratis).
3. Mulai dari tugas kecil sebelum menyerahkan proyek besar.

### 9.5 Catatan penting

- **Kuota gratis cepat terkuras** (banyak file, banyak langkah). Model gratis/ringan lebih sering salah mengedit. Di sini gateway fallback berguna.
- **Pakai Git:** commit sebelum tiap sesi dengan AI agar bisa dibatalkan.
- **Jaga key:** agen membaca file proyek. Simpan API key di `.env` yang masuk `.gitignore`, bukan di kode.
- **Baca perubahan dan perintah terminal** sebelum menyetujui, terutama perintah yang menghapus atau memasang paket.

### 9.6 Ekstensi BYOK dan pindah model otomatis saat kuota habis

**BYOK di VS Code:** Cline dan Kilo Code (sumber terbuka, memakai key sendiri). Roo Code dan Continue juga BYOK, tetapi statusnya simpang siur (lihat 9.1). Di terminal: Aider, OpenCode, Goose.

Tiga tingkat pindah model otomatis saat kuota habis:

| Cara | Di mana fallback diatur | Catatan |
|---|---|---|
| **Kilo Code: Virtual Quota Fallback** | Di dalam ekstensi | Paling mudah, tanpa program tambahan |
| **OpenRouter sebagai penyedia** | Di sisi OpenRouter | Terbatas pada model di OpenRouter |
| **Gateway lokal** (9Router dan sejenisnya) | Di luar ekstensi | Fleksibel, satu aturan untuk semua alat |

**1. Kilo Code, "Virtual Quota Fallback".** Penyedia "meta" yang tidak terhubung ke layanan LLM langsung, melainkan **mengelola profil penyedia lain** yang sudah kamu atur.
- Batas per penyedia bisa diisi berdasarkan jumlah token atau permintaan per menit, jam, atau hari. Saat batas terlewati atau API mengembalikan error, penyedia itu dinonaktifkan sementara dan sistem pindah ke penyedia berikutnya di daftar.
- Notifikasi muncul di VS Code setiap kali perpindahan terjadi.
- Bila batas tidak diisi, pindah hanya terjadi saat API mengembalikan error (rate limit, masalah jaringan, key tidak valid).
- Syarat: sudah ada minimal satu profil penyedia lain; profil fallback tidak bisa disarangkan di dalam profil fallback lain.
- Dokumentasinya ada di dua situs Kilo dan menu bisa berbeda antar versi. **Pastikan fiturnya ada di versi yang kamu pasang.**

Cara setelnya (kira-kira):
1. Buat satu profil penyedia untuk tiap sumber: Gemini, geraikita, OpenRouter bila ada.
2. Di dropdown penyedia, pilih "Virtual Quota Fallback", klik **Add Profile**, lalu urutkan (misalnya Gemini → geraikita → OpenRouter `:free`).
3. Isi batas sesuai kuota gratis tiap penyedia (token per jam atau permintaan per menit) agar pindah terjadi sebelum error; kosongkan bila ingin pindah hanya saat error.

**2. OpenRouter sebagai penyedia.** Cline dan Kilo Code bisa memakai OpenRouter lewat pengaturan penyedia, dan kegagalan di lapisan routing tidak terlihat oleh agen. Ada dua jenis: failover otomatis antarpenyedia untuk model yang sama (tanpa konfigurasi) dan fallback berurutan antarmodel. Catatan: **percobaan yang gagal tetap dihitung ke kuota harian**, dan model gratis populer bisa terkena batas di jam sibuk.

**3. Gateway lokal.** 9Router mengklaim bekerja dengan Claude Code, Codex, Cursor, Cline, Roo, Continue, dan Kilo Code, cukup dengan menunjuk ke `http://localhost:20128/v1`. Keunggulannya: aturan fallback yang sama bisa dipakai bersama Cherry Studio dan Hermes. Ada juga proyek sejenis yang berfokus pada kuota gratis (melacak batas per key, mencoba model berikutnya saat 429/5xx, dan menahan percakapan di satu model sekitar 30 menit untuk menjaga koherensi). Proyek-proyek ini baru: cek repositorinya dulu.

**Cline:** tidak ditemukan fitur fallback bawaan yang setara dengan Kilo Code. Jalurnya lewat OpenRouter atau gateway.

**Supaya vibe coding tetap lancar saat memakai fallback:**
- **Setiap model di rantai harus lolos tes tool calling dan punya konteks panjang** (lihat 5.3 dan 5.4). Model lemah di rantai bisa merusak edit file.
- **Pindah model di tengah tugas bisa membuat konteks tidak konsisten.** Selesaikan tugas kecil satu per satu dan **commit Git** sebelum mulai.
- **Fallback tidak membuat kuota tak terbatas.** Kalau semua penyedia gratis habis, kamu tetap berhenti. Siapkan satu cadangan murah berbayar di akhir rantai bila ingin benar-benar lancar.
- Gemini cocok di urutan pertama (konteks panjang, kuota gratis).

### 9.7 Stack vibe coding yang populer

Rekomendasi yang paling sering muncul adalah **stack per tahap**, bukan satu aplikasi tunggal: satu alat untuk tiap tahap (desain, kode, backend, deploy). Peringkat berasal dari blog dan artikel perbandingan, bukan survei resmi; harga bisa berubah.

| Tahap | Pilihan populer | Catatan |
|---|---|---|
| **Kode (pembuat aplikasi)** | Lovable, Bolt.new, Replit, v0 | Untuk non-teknis. Lovable disebut pilihan bawaan pendiri non-teknis (backend Supabase); Bolt untuk build instan di browser; Replit untuk membangun sekaligus hosting. Harga mulai sekitar $20 sampai $25/bulan; beberapa punya paket gratis. |
| **Kode (editor/agen)** | Cursor, Claude Code, Windsurf, GitHub Copilot, VS Code + Cline/Kilo Code | Untuk yang mau mengatur kode sendiri. Cursor bila akan menyentuh kode asli; Claude Code untuk agen paling otonom. |
| **Backend** | **Supabase** | Pilihan bawaan yang jelas: database PostgreSQL, autentikasi, penyimpanan. Lovable dan Bolt menyambungkannya otomatis. |
| **Deploy** | Vercel, Netlify, Cloudflare | Bolt tidak menyediakan hosting, jadi deploy ke platform ini. |
| **Kontrol versi** | GitHub | Wajib. |
| **UI** | v0 (Vercel) | Sering dipasangkan sebagai lapisan UI. |

Jalur belajar yang sering disarankan: Replit → Lovable/Bolt → Cursor → pengembangan tradisional. Satu rangkuman tren menyebut ada "stack $0": Claude + Supabase + Google Antigravity (detail Antigravity: lihat 9.8).

**Tiga paket yang masuk akal:**
1. **Pemula/non-teknis:** Lovable atau Replit + Supabase (otomatis) + GitHub. Paling cepat, tetapi kodenya kurang bisa diatur dan kreditnya boros bila agen mengulang-ulang.
2. **Mau mengatur kode sendiri:** Cursor, atau VS Code + Cline/Kilo Code, + GitHub + Supabase + Vercel/Netlify/Cloudflare.
3. **Gratis dan BYOK:** VS Code + Kilo Code (dengan Virtual Quota Fallback) atau Cline + Gemini gratis sebagai model utama + gateway fallback (geraikita/OpenRouter sebagai cadangan) + Supabase + GitHub + hosting gratis (umumnya ada paket gratis, cek batasnya).

**Alur kerja yang sehat:**
1. Tulis ringkasan proyek dan aturan pendek (misalnya di `README`/file aturan): tujuan, framework, struktur folder. Aturan proyek tidak selalu dipatuhi di percakapan panjang, jadi ulangi bila perlu.
2. `git init`, lalu commit sebelum dan sesudah tiap fitur.
3. Kerjakan satu fitur kecil per sesi, uji di browser, baru lanjut.
4. Minta AI menjelaskan perubahan sebelum kamu menyetujui.
5. Simpan key di `.env` yang masuk `.gitignore` (di Bolt, `.env` tidak dienkripsi dan key terlihat di daftar file).
6. Bila memakai Supabase, aktifkan **Row Level Security (RLS)** di tabelmu; tanpa itu data bisa terbuka lewat API publik. Cek dokumentasi Supabase.
7. Pilih alat yang kodenya bisa diekspor; alat tanpa ekspor kode sering berarti harus membangun ulang proyek.

**Peringatan umum:** kebanyakan alat memakai kredit, dan build kompleks atau putaran agen bisa menguras anggaran dengan cepat. Tugas kecil dan fallback model membantu.

### 9.8 Google Antigravity

- **Apa:** IDE berbasis agen (agent-first IDE) dari Google. Diumumkan 18 November 2025 bersamaan dengan Gemini 3, langsung tersedia sebagai pratinjau publik gratis. Agen AI merencanakan, menulis, menjalankan, dan menguji kode di editor, terminal, dan browser bawaan.
- **Struktur:** dua tampilan: **editor** (IDE biasa dengan penyelesaian kode dan agen di panel samping) dan **manajer (Agent Manager)** untuk menjalankan beberapa agen sekaligus. Agen menghasilkan **Artifacts** (rencana, tangkapan layar, rekaman) agar pekerjaannya bisa diverifikasi.
- **Dasar:** disebut sebagai fork VS Code, sehingga ekstensi dan pintasan bisa dipindahkan.
- **Model:** Gemini, plus model dari Anthropic dan OpenAI. Tidak ditemukan keterangan BYOK; akses model tampaknya lewat kuota akun Google.
- **Biaya:** gratis dalam batas pemakaian, batas lebih tinggi untuk pelanggan paket AI Google berbayar. Desember 2025 pengguna gratis dipindah ke batas mingguan; Maret 2026 dilaporkan ada protes atas penurunan kuota dan kenaikan harga. Cek batas terbaru di antigravity.google.
- **Perkembangan 2026:** Antigravity 2.0 menjadi pengganti Agent Manager yang berfungsi independen dari IDE; ada Antigravity CLI (menggantikan Gemini CLI untuk konsumen) dan SDK. Editor aslinya tetap sebagai produk terpisah. Per Oktober 2026 IDE-nya belum didukung untuk pelanggan enterprise.
- **Keamanan:** agen bisa diatur seberapa banyak bekerja tanpa pengawasan. Dalam mode "Turbo", agen menjalankan perintah terminal tanpa meminta persetujuan. Saran: jalankan di workspace tanpa hak istimewa, batasi akses agen ke folder proyek, commit sering, tetap tinjau kode, hindari Turbo sebelum nyaman dengan perilaku agen.

**Label:** agen AI khusus coding yang dibungkus IDE (bukan klien chat umum). Dalam empat lapisan: lapisan 1 dan 2 sekaligus; model dari Google, Anthropic, dan OpenAI. Kategorinya sama dengan Cursor dan Windsurf.

```
Antigravity = [IDE (fork VS Code) + agen coding + Agent Manager + browser/terminal terintegrasi]
              model: Gemini, plus Claude/OpenAI tertentu; kuota lewat akun Google
```

### 9.9 Google Jules

- **Apa:** agen coding **asinkron berbasis cloud**. Kamu memberi tugas; Jules menyalin repositori ke VM Google Cloud yang aman, menulis rencana, menjalankan perubahan di banyak file, lalu **membuka pull request** untuk kamu tinjau.
- **Cara kerja:** diakses lewat jules.google tanpa pemasangan lokal; ada Jules Tools (CLI dan TUI). Tugas bisa berasal dari issue GitHub (beri label `jules`). Rencana bisa diedit sebelum dieksekusi. Fitur 2026: bila CI gagal pada PR yang dibuatnya, Jules menganalisis error, memperbaiki, dan mendorong ulang commit.
- **Model:** keluarga Gemini; paket gratis berjalan di Gemini 3 Flash. Tidak ada indikasi BYOK.
- **Batasan akun:** per Juni 2026 hanya akun Gmail pribadi, bukan Google Workspace enterprise.
- **Biaya (indeks pihak ketiga, Juli 2026):** gratis 15 tugas/hari; Pro $19,99/bulan untuk 100 tugas; Ultra $124,99/bulan untuk 300 tugas. Pada peluncuran paket gratis juga dibatasi tiga tugas bersamaan. Cek jules.google untuk angka terbaru.

**Label:** agen AI khusus coding berbasis cloud. Secara arsitektur paling mirip Muse (bekerja di VM cloud; kamu bisa menutup komputer lalu kembali ke hasilnya), tetapi domainnya kode dan repositori GitHub.

**Cocok untukmu atau tidak:**
- Bukan alat vibe coding interaktif: eksekusinya hanya asinkron, jadi iterasi cepat kurang nyaman. Cocok untuk tugas jelas dan terukur (memperbaiki bug, menambah tes, fitur kecil dari satu issue).
- Kuota gratisnya terpisah dari API key-mu, jadi bisa jadi pelengkap gratis untuk VS Code + Kilo Code.
- Kode disalin ke VM Google: cek kebijakan data sebelum memakainya untuk proyek sensitif.
- Butuh repositori GitHub.

### 9.10 Perbandingan alat coding dan labelnya

| Alat | Jenis | Cara kerja | Tempat kerja | Model | BYOK |
|---|---|---|---|---|---|
| Cline / Kilo Code | Ekstensi VS Code (agen) | Interaktif, dengan persetujuan | Komputermu | Bebas | Ya |
| Cursor / Windsurf | IDE berbasis agen (fork) | Interaktif | Komputermu | Terutama lewat layanan mereka | Terbatas |
| **Antigravity** | IDE berbasis agen + Agent Manager | Interaktif/terawasi, multi-agen | Komputermu | Gemini + Claude/OpenAI tertentu | Tidak ditemukan |
| **Jules** | Agen coding asinkron | Delegasi, hasil berupa PR | VM Google Cloud | Gemini | Tidak |
| Claude Code | Agen terminal/ekstensi | Interaktif | Komputermu | Claude (bisa dialihkan lewat gateway) | Lewat gateway |

Antigravity dan Jules sama-sama dari Google tetapi berbeda: Antigravity bekerja terawasi di mesinmu, Jules bekerja sendiri di cloud dan mengirim hasil sebagai PR. Keduanya bukan klien chat umum seperti Cherry Studio.

### 9.11 Vibe coding di VS Code memakai AI dari Cherry Studio

Bisa, lewat dua jalur. Keduanya memakai penyedia dan key yang sudah diatur di Cherry Studio.

**Jalur A: Code Mate (berbasis terminal; lihat 3.7)**
1. Buka **Code Mate** dari Launchpad Cherry Studio, pilih alat (mis. OpenCode atau Qwen Code), lalu **Install**.
2. Pilih penyedia dan model, bisa lewat **Unified Gateway**.
3. Pilih folder proyek dan terminal, lalu **Launch**.
4. Mulai dengan perintah baca-saja untuk memastikan akun, model, dan direktori benar.
Alat ini berjalan di terminal. Menjalankan CLI yang sama di terminal terintegrasi VS Code pada folder proyek yang sama kemungkinan bisa, tetapi belum diperiksa.

**Jalur B: ekstensi di dalam VS Code + API Gateway (lihat 3.6)**
1. Pastikan model bisa mengobrol normal di Settings → Model Services.
2. **Settings → API Gateway → Start** sampai **Running**; salin URL dan API key.
3. Uji: minta daftar model, lalu kirim teks pendek (dokumentasi API ada di halaman gateway; path dan format nama model dicocokkan di sana).
4. Di Cline atau Kilo Code pilih penyedia **OpenAI Compatible**: Base URL = alamat gateway (biasanya berakhiran `/v1`), API key = key gateway, Model ID = persis seperti di daftar model. Nama kolom bisa berbeda antar versi.
5. Mulai dari tugas kecil dan **commit Git** sebelum agen mengubah file.

**Perlu gateway Cherry Studio atau tidak?**
- Untuk vibe coding saja, Cline atau Kilo Code bisa langsung disambungkan ke Gemini atau geraikita dengan key masing-masing. Itu lebih sederhana dan tidak bergantung pada Cherry Studio yang harus tetap berjalan.
- Gateway Cherry Studio berguna bila ingin **menyimpan key di satu tempat** atau memakai Code Mate.
- Secara teori beberapa profil Kilo Code bisa mengarah ke gateway Cherry Studio dengan model berbeda, lalu memakai Virtual Quota Fallback untuk pindah otomatis. Belum diuji.

**Syarat dan catatan:**
- Cherry Studio harus berjalan dengan gateway **Running**; setelah dihentikan, klien tidak bisa memanggil.
- Biaya dan kuota tetap di penyedia aslinya. Tidak ada fallback otomatis di gateway Cherry Studio, jadi saat kuota habis muncul error.
- Model harus mendukung tool calling dan konteks panjang (uji dengan skrip di 5.4; skrip yang sama bisa diarahkan ke alamat gateway). Mulai dengan Gemini.
- Soal rantai yang lebih panjang lewat 9Router, lihat 11.3.

### 9.12 Codex (OpenAI)

**Bukan IDE seperti VS Code.** Codex adalah **agen coding** dari OpenAI, sekategori Hermes tetapi khusus pemrograman. Yang membingungkan: satu agen punya banyak antarmuka.

```
                      ┌─ CLI (terminal, sumber terbuka)
                      ├─ Ekstensi IDE (VS Code, JetBrains, dll.)
Agen Codex (OpenAI) ──┼─ Aplikasi desktop (macOS / Windows)
                      ├─ Codex Cloud (di ChatGPT, berjalan di sandbox)
                      └─ Aplikasi mobile (memantau/mengontrol tugas)
```

- Hubungan dengan VS Code: **VS Code adalah tempat kerja, Codex agen yang dipasang di dalamnya**, seperti Cline atau Kilo Code. Ekstensinya punya tiga mode persetujuan: Chat (hanya baca), Agent (bawaan), dan Agent Full Access.
- Antarmuka berbagi satu akun, satu file konfigurasi, dan satu set batas pemakaian. Mode cloud menjalankan tugas di lingkungan cloud terisolasi, beberapa tugas sekaligus (mirip Jules).
- **Model** (per Juni 2026): GPT-5.5 untuk sesi lokal, GPT-5.3-Codex untuk cloud dan code review. **MCP** lokal (STDIO) dan jarak jauh (HTTP) diatur di `~/.codex/config.toml`.
- **Biaya:** tidak ada langganan Codex terpisah; ikut paket ChatGPT. Satu sumber (Juli 2026) menyebut Free (terbatas), Go $8, Plus $20, Pro $100 atau $200 per bulan, tetapi sumber lain menyebut skema tagihan berubah per April dan ada yang menyebut tidak ada paket gratis. Cek halaman harga ChatGPT. Dengan API key OpenAI, menurut satu panduan fitur cloud (delegasi cloud, code review di GitHub) tidak tersedia.
- **BYOK:** Codex tercantum sebagai alat yang didukung 9Router dan Code Mate Cherry Studio, jadi kemungkinan bisa diarahkan ke model lain. Belum diverifikasi; hasil dengan model non-OpenAI bisa bervariasi.

**Pemetaan empat lapisan:** Codex mencakup lapisan 1, 2, dan 4 sekaligus (modelnya milik OpenAI, terhubung bawaan); lapisan 3 kosong secara bawaan.

```
Lapisan 1  Klien      CLI / ekstensi VS Code / aplikasi desktop / ChatGPT
              │
Lapisan 2  Agen       Codex (merencanakan, mengedit file, menjalankan perintah)
              │
Lapisan 3  Gateway    tidak ada bawaan (opsional: 9Router, Code Mate Cherry Studio)
              │
Lapisan 4  Penyedia   OpenAI (model GPT), lewat login ChatGPT atau API key
```

### 9.13 GitHub Copilot

"Copilot" adalah merek yang dipakai banyak produk (satu analisis menemukan 75 produk berbrand Copilot). Yang dibahas di sini adalah **GitHub Copilot** untuk coding; Microsoft Copilot (chat umum) dibahas di 10.10.

- **Bukan IDE:** ia ekstensi untuk VS Code, Visual Studio, JetBrains, Neovim, dan lain-lain.
- **Bukan sekadar chat:** ia tumpukan fitur: penyelesaian kode sebaris, Copilot Chat, agent mode, agen coding cloud asinkron, code review PR, dan Copilot CLI.

```
VS Code (IDE, tempat kerja)
 └─ Ekstensi GitHub Copilot
     ├─ Penyelesaian kode ─ saran teks abu-abu saat mengetik (tekan Tab)
     ├─ Chat (Ask) ──────── tanya jawab, snippet, boilerplate, jelaskan kode
     └─ Agent mode ──────── tugas multilangkah, edit banyak file

Di luar editor:
 ├─ Copilot CLI ─────────── agen di terminal
 ├─ Cloud agent ─────────── mengerjakan issue di GitHub lalu membuka PR (asinkron, mirip Jules)
 └─ Code review ─────────── meninjau pull request
```

- **Model:** multi-model (OpenAI, Anthropic, Google) dipilih lewat GitHub; sebagian model dibatasi ke paket tertentu.
- **Paket (Juni sampai Oktober 2026):** Free memberi 2.000 penyelesaian kode per bulan plus chat dan agen terbatas; Pro $10, Pro+ $39, Max $100 per bulan; Business $19 dan Enterprise $39 per pengguna. Tagihan pindah ke berbasis pemakaian pada Juni 2026 (GitHub AI Credits). Satu sumber menyebut pendaftaran mandiri Pro, Pro+, dan pelajar yang baru dijeda sejak 20 April 2026, sementara sumber lain tetap menyebut Pro $10 tersedia: cek halaman paket GitHub.
- **BYOK:** Copilot SDK (untuk membangun aplikasi sendiri) mendukung key dari OpenAI, Anthropic, Azure AI Foundry, AWS Bedrock, Google AI Studio, atau penyedia OpenAI-compatible, tetapi itu bukan Copilot di editor. Untuk chat di VS Code belum diverifikasi; penyelesaian kode otomatis kemungkinan tetap memakai model GitHub.
- **Lapisan:** 1 (ekstensi dan CLI) + 2 (agent mode dan cloud agent) + 4 (model lewat GitHub), tanpa gateway bawaan.
- **Cocok untukmu:** paket Free bisa jadi pelengkap gratis berupa penyelesaian kode di VS Code, sementara tugas agen memakai Kilo Code atau Cline dengan key sendiri. Kuotanya terbatas dan syarat paketnya sering berubah.

### 9.14 OpenCode

**Utamanya agen coding sumber terbuka (MIT), model-agnostic**, sejenis Hermes tetapi untuk pemrograman. Bisa dipakai lewat TUI terminal, aplikasi desktop, ekstensi VS Code, dan web. Lewat registri Models.dev ia terhubung ke lebih dari 75 penyedia (BYOK), dengan arsitektur client-server (tampilan dan mesin agen terpisah).

**Sisi mirip penyedia (opsional, tidak wajib):**
- **Zen:** gateway bayar-per-pemakaian dengan daftar model terpilih, dari sekitar $0,45 per 1 juta token masukan (model hemat) sampai $10 (Opus).
- **Go:** langganan $5 untuk bulan pertama lalu $10 per bulan, untuk model open-weight pilihan; menurut satu sumber bisa dipakai agen coding lain, tidak hanya OpenCode.
- **Gratis:** satu sumber (panduan pribadi di GitHub) menyebut 200 permintaan per hari lewat model tertentu; cek situs resmi.

```
OpenCode (agen coding, sumber terbuka)
 ├─ Antarmuka: TUI terminal / aplikasi desktop / ekstensi VS Code / web
 └─ Sumber model (pilih salah satu atau campur):
     ├─ BYOK  ── Gemini, geraikita (OpenAI-compatible), Groq, model lokal, dll.
     ├─ Zen   ── gateway berbayar per pemakaian (opsional)
     └─ Go    ── langganan murah model open-weight (opsional)
```

**Peran tiap lapisan:**

```
LAPISAN 1  Antarmuka     TUI terminal │ aplikasi desktop │ ekstensi VS Code │ web
              │
LAPISAN 2  Agen          OpenCode: merencanakan, mengedit file, menjalankan perintah
              │          └── alat tambahan: MCP, skill, perintah kustom, plugin
              │
LAPISAN 3  Gateway       (opsional) 9Router │ LiteLLM │ Cherry API Gateway │ Zen
              │
LAPISAN 4  Penyedia      Gemini │ geraikita │ OpenRouter │ Groq │ Go │ model lokal
```

- OpenCode sendiri mengisi lapisan 1 dan 2. Ia **bukan gateway**; Zen adalah layanan milik tim OpenCode yang berfungsi seperti gateway, dan Go adalah langganan di lapisan penyedia.
- **"Agen murni"** = memakai lapisan 1 dan 2 dari OpenCode, lalu menyediakan lapisan 4 sendiri dengan key milikmu, tanpa Zen dan Go. Lapisan 3 boleh kosong.

**Bisa terhubung dengan apa saja:**
- *Penyedia (lapisan 4):* OpenAI, Anthropic (API key), Google Gemini, AWS Bedrock, Azure OpenAI, Groq, DeepSeek; model lokal (Ollama, LM Studio, llama.cpp); endpoint OpenAI-compatible apa pun (geraikita, OpenRouter, Venice); Zen dan Go; akun GitHub Copilot atau langganan ChatGPT. Hati-hati dengan akun langganan konsumen: OpenCode berhenti mendukung login Claude Pro/Max setelah Anthropic memblokir jalur tidak resmi.
- *Gateway (lapisan 3):* `baseURL` kustom berguna untuk proxy, jadi bisa diarahkan ke 9Router, LiteLLM, atau API Gateway Cherry Studio. OpenCode juga tercantum di Code Mate Cherry Studio.
- *Alat tambahan (lapisan 2):* MCP lokal dan jarak jauh (mis. context7 untuk dokumentasi library terbaru, chrome-devtools untuk otomasi browser), skill (`SKILL.md`), perintah kustom, plugin, dan SDK dari spesifikasi OpenAPI untuk skrip atau klien kustom.
- *Antarmuka:* editor yang kompatibel ACP dan alur kerja GitHub.

**Contoh konfigurasi geraikita** (`~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "geraikita/qwen3.8-flash",
  "provider": {
    "geraikita": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "geraikita",
      "options": {
        "baseURL": "https://ai.geraikita.com/v1",
        "apiKey": "{env:GERAIKITA_KEY}"
      },
      "models": {
        "qwen3.8-flash": { "name": "Qwen 3.8 Flash" },
        "deepseek-v4-flash": { "name": "DeepSeek V4 Flash" }
      }
    }
  }
}
```

Catatan: `npm` diisi `@ai-sdk/openai-compatible` untuk endpoint `/v1/chat/completions`, baseURL sebaiknya berakhiran `/v1`, key dibaca dari variabel lingkungan. Pola sama untuk Gemini dengan base URL `https://generativelanguage.googleapis.com/v1beta/openai`. Nama kunci konfigurasi bisa berbeda antar versi (`provider` atau `providers`): cek opencode.ai/docs/providers. Model harus lolos tes tool calling.

**Dua catatan penting:**
- **Nama mirip:** repositori lama `opencode-ai/opencode` (berbasis Go) berhenti dipelihara sejak September 2025. Proyek aktif: github.com/anomalyco/opencode (tim di balik Serverless Stack/SST). Pastikan memasang yang aktif.
- **Jangan menyambungkan langganan konsumen secara tidak resmi.** Pada Januari 2026 Anthropic memblokir alat pihak ketiga yang memakai langganan Claude konsumen lewat jalur tidak resmi. Pakai API key resmi.

**Cocok untukmu:** alternatif gratis dan BYOK untuk Cline atau Kilo Code dengan tampilan terminal, dengan key dan gateway yang sama.

### 9.15 Pesaing OpenCode dan mana yang terbaik untuk vibe coding

**Tidak ada yang terbaik untuk semua orang.** Peringkat di internet tidak netral: sebagian artikel ditulis vendor yang menjual salah satu alatnya (mis. artikel tim Kilo yang menempatkan Kilo CLI di urutan pertama).

| Alat | Jenis | Catatan |
|---|---|---|
| **Aider** | Agen terminal | Berbasis git, menyunting banyak file dengan rapi; Apache-2.0 |
| **Cline** | Ekstensi VS Code + CLI + SDK | Berdiri di dalam editor, Apache-2.0 |
| **Kilo Code / Kilo CLI** | Ekstensi VS Code/JetBrains + CLI | Cabang dari Cline dengan tampilan lebih baik; punya Virtual Quota Fallback |
| **Goose** | Agen umum berbasis MCP | Tidak hanya kode; sudah pindah ke Linux Foundation |
| **Crush** | Agen terminal | Disebut punya tampilan terminal terbaik, bisa ganti model di tengah sesi; lisensi "source available" (FSL), bukan sepenuhnya sumber terbuka |
| **Qwen Code** | Agen terminal | Cabang terbuka dari Gemini CLI untuk model Qwen; paket gratis OAuth Qwen dihentikan 15 April 2026, jadi pakai API key |
| **Pi, OpenHands, Continue** | Agen lain | Pi ringan (lihat 9.23); OpenHands untuk tugas otonom; Continue untuk CI |

**Berbayar atau terikat satu vendor:** Claude Code (Anthropic, tertutup), Codex CLI (OpenAI), GitHub Copilot CLI, Antigravity CLI. Satu daftar menyebut Gemini CLI dipensiunkan 18 Juni 2026 untuk digantikan penerus tertutup.

**Perubahan 2026:**
- **Roo Code diarsipkan pada Mei 2026** (status yang tadinya simpang siur di catatan ini kini jelas); penggunanya banyak pindah ke Kilo Code.
- OpenCode berhenti mendukung login Claude Pro/Max setelah sengketa dengan Anthropic.

**Mana yang terbaik untuk vibe coding?** Vibe coding bergantung pada hasil AI, jadi yang penting adalah **keamanan kerja dan kemudahan meninjau perubahan**:
1. **Untuk VS Code, gratis, BYOK: Kilo Code (atau Cline).** Perubahan tampil sebagai diff di editor, kamu menyetujui langkah demi langkah, dan Kilo Code punya pindah model otomatis.
2. **Nyaman dengan terminal: OpenCode.** Paling banyak dipakai dan fleksibel di antara agen terbuka; kamu harus lebih teliti meninjau perubahan.
3. **Ingin aman dengan git: Aider** (tiap perubahan jadi commit, mudah dibatalkan).
4. **Siap membayar dan ingin kualitas: Claude Code atau Cursor.** Satu sumber menilai Claude Code terbaik dalam orkestrasi agen, tetapi berbayar dan terkunci ke satu vendor.

**Pilihan alat kalah penting dibanding modelnya.** Dengan model gratis atau "flash", semua agen terasa mirip, dan keterbatasannya ada di kualitas model, tool calling, dan konteks. Uji model dengan skrip tool calling (5.4) sebelum memilih alat.

### 9.16 herdr (pengelola banyak agen di terminal)

**Apa itu:** multiplexer terminal untuk agen coding, seperti tmux tetapi sadar bahwa yang berjalan di dalamnya adalah agen AI. Satu binary Rust sekitar 10 MB, lokal, tanpa akun, tanpa telemetri.

- Tiap agen berjalan di pane sendiri; sidebar menampilkan status (blocked, working, done, idle). Agen dikenali lewat nama proses dan pola keluaran terminal (Claude Code, Codex, OpenCode, dan lain-lain).
- **Sesi persisten:** proses pane bertahan saat klien dilepas dan bisa disambung kembali lewat SSH. Dukungan sentuh lewat SSH memungkinkan mengelola agen dari HP (belum diuji).
- **Otomasi:** socket API lokal, perintah CLI, plugin, dan skill agen.
- Status proyek: pra-1.0, rilis sangat sering; deteksi agen berbasis heuristik sehingga bisa perlu sering diperbarui.

**Bukan gateway:**

| | herdr | 9Router |
|---|---|---|
| Yang diatur | Sesi terminal banyak agen | Lalu lintas permintaan ke model |
| Dilalui permintaan ke model? | **Tidak** | **Ya** |
| Fallback dan kuota | Tidak ada | Ada |
| Padanan | tmux | Proxy / gateway |
| Posisi di lapisan | Pendamping lapisan 1 (pengelola agen) | Lapisan 3 |

**herdr mengelola agen-nya, 9Router mengelola jalur ke model-nya.** Keduanya saling melengkapi.

**Peringatan pemasangan:** hasil pencarian menunjukkan beberapa repositori bernama herdr (`maxjendrall`, `naaive`, `ogulcancelik`). Satu sumber menyebut halaman utamanya di `ogulcancelik/herdr` dan situs resminya herdr.dev; mana yang resmi tidak bisa dipastikan. Pasang lewat herdr.dev dan baca skrip pemasangan sebelum menjalankannya.

**Cocok untukmu?** Berguna bila menjalankan beberapa agen sekaligus. Bila hanya satu agen di satu editor (mis. Kilo Code di VS Code), belum perlu.

### 9.17 Diagram: VS Code + herdr + agen + 9Router + Claude API

**Koreksi penempatan:** herdr **bukan lapisan 2**. Lapisan 2 adalah yang mengerjakan tugas (agen seperti Claude Code, OpenCode, Codex); herdr hanya menampung dan memantau agen, jadi ia pengelola di lapisan 1 bersama VS Code.

```
            ┌──────────────────────────────────────────────────────────────┐
LAPISAN 1   │   VS Code → terminal bawaan → herdr (memantau banyak agen)   │
            └──────────────────────────────────────────────────────────────┘
                                           ▼
            ┌──────────────────────────────────────────────────────────────┐
            │        AGEN  (tiap agen berjalan di satu pane herdr)         │
            │ ┌────────────────┐  ┌────────────────┐  ┌────────────────┐   │
LAPISAN 2   │ │  Claude Code   │  │    OpenCode    │  │Codex / lainnya │   │
            │ └────────────────┘  └────────────────┘  └────────────────┘   │
            └──────────────────────────────────────────────────────────────┘
                                           │ satu alamat: http://localhost:20128/v1
                                           ▼
            ┌──────────────────────────────────────────────────────────────┐
LAPISAN 3   │      9Router  (combo: urutan fallback + pelacak kuota)       │
            └──────────────────────────────────────────────────────────────┘
                                           │ utama → cadangan → gratis
                                           ▼
            ┌──────────────────────────────────────────────────────────────┐
LAPISAN 4   │      Claude API │ Gemini │ OpenRouter :free │ geraikita      │
            └──────────────────────────────────────────────────────────────┘
                      ▲
              CLAUDE CONSOLE: kelola key, saldo, batas (bukan jalur permintaan)
```

**Catatan:**
- Saya belum memverifikasi apakah herdr tampil baik di terminal VS Code (sumbernya menyarankan terminal modern seperti Kitty, WezTerm, Ghostty). Bila bermasalah, pakai jendela terminal terpisah.
- Agen di extension VS Code (Cline, Kilo Code) tidak berjalan di pane herdr, tetapi bisa diarahkan ke 9Router yang sama.
- **Biaya berlipat:** banyak agen sekaligus memakai saldo Claude API yang sama. Pasang batas pengeluaran di workspace Console.
- **Format API:** Claude Code memakai format Anthropic, OpenCode dan Codex format OpenAI. 9Router mencantumkan Claude Code dan Codex sebagai alat yang didukung; pastikan alamat dan key tiap jalur benar.
- **Fallback dari Claude ke model lain belum tentu mulus:** kualitas dan tool calling bisa turun; uji tiap model di rantai.
- **Saldo habis di Anthropic belum tentu dikenali sebagai "kuota habis" oleh 9Router**, sehingga fallback mungkin tidak terpicu. Simulasikan dengan key berisaldo hampir nol atau key yang sengaja salah.
- Banyak agen paralel lebih cepat memicu batas laju (429) pada Gemini dan OpenRouter gratis.
- herdr punya socket API lokal agar agen bisa berinteraksi dengannya; biarkan lokal.

### 9.18 Claude Code mengendalikan Codex lewat herdr

Dari sebuah unggahan Instagram (captionnya tidak bisa dibuka langsung; penjelasan bersandar pada kutipan caption dan dokumentasi herdr): Claude Code bisa "menyetir" Codex sebagai subagent, dan sesi tetap hidup walau terminal ditutup.

**Mekanismenya:** herdr membuka socket lokal. Agen yang berjalan di dalamnya bisa memakai perintah `herdr` untuk menjalankan agen lain di pane sebelahnya, membaca keluaran pane, mengirim teks dan tombol ke pane lain, dan menunggu agen lain selesai. Claude Code diberi **skill** herdr (folder skill disalin ke `.claude/skills`; skill berisi instruksi, bukan kode, dan tidak terikat model tertentu). Contoh dari dokumentasi skill (agennya saya ganti Codex):

```bash
herdr pane split 1-2 --direction right --no-focus    # buat pane baru di sebelah
herdr pane run 1-3 "codex"                           # jalankan Codex di pane itu
herdr wait output 1-3 --match ">" --timeout 15000    # tunggu Codex siap
herdr pane run 1-3 "review test coverage di src/api/"   # kirim tugas
herdr wait agent-status 1-3 --status done --timeout 120000   # tunggu selesai
herdr pane read 1-3 --source recent --lines 100      # baca hasilnya
```

Versi dokumentasi yang lebih baru juga punya perintah `agent start`, `agent prompt`, dan `agent wait`.

**Kenapa disebut "subagent" dan bisa lintas model:** ini orkestrasi **tingkat terminal**, bukan tingkat model. Claude Code mengetik ke terminal Codex dan membaca teks yang muncul, seperti manusia. Tiap agen tetap punya model, login, dan kuota sendiri; tidak ada memori atau konteks bersama. Ini beda dengan subagent bawaan Claude Code yang memakai model Claude yang sama. Untuk DeepSeek atau model lain: jalankan agen lain di pane (mis. OpenCode dengan API DeepSeek), atau arahkan agen ke endpoint lain (tabel kompatibilitas mencantumkan endpoint Anthropic-compatible DeepSeek di `https://api.deepseek.com/anthropic`, yang secara teori memungkinkan Claude Code memakai DeepSeek). Cara persis di video itu tidak bisa dipastikan.

```
             ┌───────────────────────────────────────────────────────────────────────────┐
LAPISAN 1    │              herdr: sesi tetap hidup walau terminal ditutup               │
             │          socket lokal: pane run · wait agent-status · pane read           │
             └───────────────────────────────────────────────────────────────────────────┘
                        ▼                          ▼                          ▼
             ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
             │       pane 2        │    │       pane 1        │    │       pane 3        │
LAPISAN 2    │        Codex        │◄── │     Claude Code     │──► │   OpenCode / lain   │
             │   (dikendalikan)    │    │    (orkestrator)    │    │   (mis. DeepSeek)   │
             └─────────────────────┘    └─────────────────────┘    └─────────────────────┘
                        ▼                          ▼                          ▼
             ┌───────────────────────────────────────────────────────────────────────────┐
LAPISAN 3    │ (opsional) 9Router: satu pintu + fallback untuk agen yang memakai API key │
             └───────────────────────────────────────────────────────────────────────────┘
                        ▼                          ▼                          ▼
             ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
LAPISAN 4    │       OpenAI        │    │     Claude API      │    │   DeepSeek / dst.   │
             └─────────────────────┘    └─────────────────────┘    └─────────────────────┘
                                                   ▲
                                     CLAUDE CONSOLE: key & saldo
```

Panah mendatar di lapisan 2 adalah kendali lewat herdr (lalu lintas antaragen, bukan ke model); panah vertikal adalah jalur tiap agen ke modelnya. Codex dengan login ChatGPT kemungkinan langsung ke OpenAI tanpa gateway (belum diverifikasi).

**Risiko:**
- **Agen otomatis tanpa persetujuan.** Pekerja di pane tanpa pengawasan macet di pertanyaan y/n, sehingga panduan skill menyarankan persetujuan otomatis (`codex --yolo`, `claude --dangerously-skip-permissions`). Itu menonaktifkan pengaman; pembuat skill menyebut ini aman hanya karena memasang hook daftar-tolak global. **Jangan menyalin tanpa pengaman:** pakai proyek yang bisa dibatalkan (Git) dan idealnya terisolasi.
- Komposer TUI agen seperti Claude Code menganggap `pane run` sebagai paste dan menelan tombol Enter; solusinya `send-text` lalu `send-keys enter`.
- Biaya berlipat (dua atau tiga agen = dua atau tiga tagihan/kuota).
- Claude Code hanya melihat teks keluaran pane Codex; hasil panjang atau layar TUI bisa terpotong.
- herdr masih pra-1.0 dan deteksi agennya heuristik.

### 9.19 Freebuff (agen coding gratis didanai iklan)

**Apa itu:** rangkaian agen coding **gratis yang didanai iklan** dari Freebuff, Inc. (freebuff.com), versi gratis dari **Codebuff**, kerangka multi-agen sumber terbuka. Codebuff Pro berbayar, tanpa iklan, dengan model prioritas dan konteks lebih panjang; basis kode dan arsitektur multi-agen (file picker, planner, editor, reviewer) sama.

**Antarmuka:**
- **CLI:** `npm install -g freebuff`, lalu jalankan `freebuff` di folder proyek. Termasuk riset web dan penggunaan browser.
- **Desktop:** macOS, Windows, Linux; menjalankan agen paralel secara lokal (beta menurut satu direktori); thread chat per proyek; integrasi GitHub, Linear, Notion, Stripe, Vercel, Supabase, Sentry, PostHog, Resend. Menurut README, Desktop juga bisa menjalankan **Claude Code dan Codex yang terpasang lokal** memakai akunmu sendiri, terpisah dari katalog bawaan Freebuff.
- **Lainnya:** web (pembuat aplikasi: prompt jadi aplikasi full-stack yang dideploy), ponsel (Android sekarang, iOS menyusul), sandbox cloud untuk repositori GitHub, dan tab "Cowork" (belum diperiksa). Thread tersimpan di cloud sehingga bisa dimulai di desktop dan dilanjutkan di HP atau browser. Perlu login akun.
- **Iklan:** teks kecil di antara giliran agen, bukan di dalam kode hasil atau popup.

**Rincian pemakaian gratis** (README resmi dibaca 30 Oktober 2026; bisa berubah):
- **Satuannya jam saldo, bukan lagi sesi.** Sejak 15 Oktober 2026 saldo dibaca dalam jam; 1 jam = 5 Freebucks. Info lama "5 sesi per hari" dari sebuah ulasan sudah usang.
- **Jatah harian:** akses terbatas gratis 5 jam per hari (4 jam bila memakai VPN atau proxy), dipakai lebih dulu pada semua model; jam dari referral dan bounty masuk dompet dan dipakai setelahnya.
- **Pengali per model:** model 1x memakai satu jam saldo per jam, model 3x memakai tiga jam; model di bagian "Unlimited" pada pemilih tidak mengurangi saldo. Pengali berubah-ubah; lihat pemilih model di aplikasi.
- **Wilayah:** tersedia di semua negara. Wilayah yang didukung mendapat akses penuh; wilayah lain dan pengguna VPN mendapat akses terbatas ke 5 model: GLM 5.3 Flash, DeepSeek V4.1 Flash 10/17, MiMo v2.6 Flash Fast, Solar Mini 4, Solar Pro 4. Daftar wilayah yang didukung tidak disebut README.
- Model mungkin disajikan dari build terkuantisasi (Q8_0); ketersediaan bergantung tingkat akses, produk, dan kapasitas.

| Akses | Model (menurut README) |
|---|---|
| Penuh dan terbatas | MiMo v2.6 Flash Fast (bawaan), GLM 5.3 Flash, DeepSeek V4.1 Flash 10/17, Solar Mini 4, Solar Pro 4 |
| Penuh saja | GPT-6 Luna, MiMo 2.6 Pro; DeepSeek V4.1 Flash Fast 10/17 dan GPT-6.1 Terra (paket berbayar dapat akses terbatas) |
| Paket berbayar | Gemini 3.8 Flash, Muse Spark 1.3 |
| AS, atau paket berbayar di wilayah lain | Gemini 4 Argon, GPT-6.1 Sol (satu sesi per hari per akun) |

Beranda menampilkan "Claude Haiku 5.5" pada contoh antarmuka tetapi model itu tidak ada di katalog README; cek di aplikasi.

**BYOK:**
```
Freebuff Desktop
 ├─ Katalog bawaan (MiMo, GLM, DeepSeek, GPT-6 ...)  ──→ memakai JAM Freebuff
 │                                                       (5 jam/hari gratis × pengali model, ada iklan)
 └─ Agen lokal tersambung (Claude Code / Codex)      ──→ memakai kuota akun penyedia milikmu
                                                         (di luar katalog Freebuff)
 ✕  API key sendiri (Gemini / geraikita / OpenRouter): tidak ditemukan di dokumentasi
```
Karena README menyebut model tersambung "terpisah" dari katalog, pemakaian Claude Code atau Codex lokal kemungkinan mengikuti paket akun Claude atau ChatGPT-mu, bukan jam gratis Freebuff; README tidak menyatakan eksplisit apakah saldo jam ikut berkurang (buktikan dengan memantau indikator saldo). README malah menegaskan produknya tanpa langganan, kredit, atau API key. Untuk BYOK penuh pakai OpenCode, Kilo Code, atau Cline. Dukungan BYOK di Codebuff berbayar tidak diperiksa.

**Pemetaan empat lapisan:** lapisan 1 (CLI, desktop, web, ponsel) + lapisan 2 (multi-agen Codebuff; menurut taksonomi 5.11 lebih mendekati agentic AI) + lapisan 4 (katalog model bawaan dibiayai iklan); tanpa BYOK dan gateway untuk paket gratis.

```
LAPISAN 1  Antarmuka   CLI (npm) │ Desktop (macOS/Windows/Linux) │ Web │ Android (iOS menyusul)
              │         thread tersimpan di cloud: mulai di desktop, lanjut di HP/browser
LAPISAN 2  Agen        Codebuff multi-agen: file picker → planner → editor → reviewer
              │         + integrasi (GitHub, Linear, Stripe, Vercel, Supabase, ...)
              │         + desktop juga bisa menjalankan Claude Code / Codex lokal (pakai akunmu)
LAPISAN 3  Gateway     tidak ada untuk pengguna (pemilihan model dilakukan internal oleh Freebuff)
              │
LAPISAN 4  Penyedia    katalog model bawaan Freebuff, dibiayai iklan (tanpa API key dan tanpa kartu)
```

**Produk sejenis:**

| Produk | Model biaya | Antarmuka | BYOK | Catatan |
|---|---|---|---|---|
| **Freebuff** | Gratis, didanai iklan | CLI, desktop, web, ponsel | Tidak (paket gratis) | Katalog model bawaan; desktop bisa menjalankan Claude Code/Codex lokal |
| **Codebuff** | Berbayar, tanpa iklan | CLI, SDK | Model dari Codebuff | Saudara berbayar dengan basis kode sama |
| **OpenCode** | Perangkat lunak gratis | TUI, desktop, VS Code, web | Ya | Punya model gratis lewat layanannya (cek syarat); lihat 9.14 |
| **Kilo Code / Cline** | Ekstensi gratis | VS Code, CLI | Ya | Bayar hanya pemakaian model |
| **Antigravity** | Gratis dengan kuota akun Google | IDE | Tidak ditemukan | Lihat 9.8 |
| **Jules** | Gratis (batas harian) | Web, CLI | Tidak | Agen cloud asinkron; lihat 9.9 |
| **GitHub Copilot (Free)** | Gratis terbatas | Ekstensi IDE | Terbatas | Lihat 9.13 |
| **OpenBot** | Aplikasi gratis; bayar lewat paketmu | Desktop + mobile | Ya (lewat agen) | Lihat 5.8 |
| **Pembuat aplikasi** (Lovable, Bolt.new, v0, Replit) | Paket gratis + berbayar | Web | Tidak | Freebuff Web diposisikan sebagai alternatif gratisnya |

**Hal yang perlu diwaspadai:**
- **"Gratis" dibayar lewat iklan dan data.** Menurut README, data tidak dipakai melatih AI kecuali sebuah model atau fitur menyatakannya; bila ada pemberitahuan itu, Freebuff atau penyedia boleh menyimpan kiriman untuk pengembangan dan pelatihan, dan boleh membagikan atau menjualnya ke pihak ketiga. Pesan, jejak agen, dan file dipakai menjalankan layanan, dianalisis untuk personalisasi iklan, dan melatih model iklan; file proyek tidak diberikan ke penyedia iklan, tetapi mitra terbatas boleh mengevaluasi repositori yang dihubungkan ke Freebuff Cloud. Baca pemberitahuan data tiap model; jangan pakai proyek sensitif.
- Kualitas terbatas: satu ulasan menilai tidak akan menggantikan Claude Code atau Cursor untuk backend kompleks (cukup untuk front-end dan coding sederhana). Klaim evaluasi Codebuff yang mengungguli Claude Code berasal dari pembuatnya.
- Keberlanjutan: satu ulasan menyebut upaya serupa sebelumnya (Amp Code Free, didanai iklan) hanya bertahan beberapa bulan (satu blog; cek sendiri). Satuan jatah baru berganti dua minggu sebelum dicek.
- Pasang dari sumber resmi: ada beberapa salinan atau fork repositori bernama freebuff dan codebuff; situs resmi menautkan ke github.com/CodebuffAI. Baca skrip dan paket sebelum `npm install -g`; unduh desktop hanya lewat freebuff.com. Repo berlisensi Apache-2.0 menurut GitHub, tetapi layanan hosted tunduk pada ketentuan dan privasinya.

### 9.20 Omnirush (agen coding dan riset gratis, dibayar dengan data)

**Apa itu:** agen coding dan riset gratis dengan aplikasi desktop dan CLI. Slogan: "The $200-a-month AI. Free." (membandingkan dirinya dengan ChatGPT Pro $200 per bulan), tanpa kartu dan tanpa tier berbayar.

- **Antarmuka:** desktop (Windows x64, macOS Apple silicon, Linux x64/arm64), CLI (`npm i -g omnirush@latest`, lalu `omnirush login`; Node.js 22.19 atau lebih baru), dan chat web. Satu akun untuk semuanya.
- **Agen:** bekerja pada folder proyek; ada **swarm agents** (sub-agen paralel yang membagi tugas dan saling memeriksa), workspace, audit trail, workflows, dan mode "Full permissions". Untuk rekayasa perangkat lunak dan riset (laboratorium, matematika, penulisan).
- **Model:** GPT 6 Astra, GPT 6.1 Sol, GPT 6 Sol (menurut situs); BYOK tidak disebut.
- **Syarat:** akun GitHub berumur minimal 7 hari; sebagian pendaftaran ditahan untuk ditinjau; 18 tahun ke atas.
- **Klaim angka** (tidak diverifikasi): 49.000+ pendaftar, 181.000+ jam agen, 14 miliar token per hari. Build ada di GitHub (omnirush-ai/omnirush-gui) dengan checksum; tidak dinyatakan sumber terbuka.

**Datamu adalah bayarannya** (kebijakan privasi, diperbarui 27 Oktober 2026): yang dikumpulkan meliputi chat, sesi agen, snapshot workspace, dan unggahan proyek (berkas kredensial seperti `.env` dan berkas kunci tidak diunggah, kecuali sudah di-commit ke git). Konten boleh dipakai melatih, menyempurnakan, mengevaluasi, menguji, dan memperbaiki model AI, dan boleh dibagikan atau dilisensikan ke mitra akademik, riset, teknis, dan pengembangan model. Informasi yang sudah masuk ke model atau kumpulan data turunan mungkin tidak bisa dipisahkan atau "dilupakan". Sebagian pengungkapan bisa dianggap "penjualan", "pembagian", atau iklan bertarget menurut hukum privasi tertentu; sisa data bisa tetap ada di cadangan dan arsip setelah akun dihapus; sistem otomatis menilai aktivitas dan bisa memengaruhi jatah dan status akun. Sumber dana selain itu tidak dijelaskan.

```
LAPISAN 1  Antarmuka   Desktop (Windows/macOS/Linux) │ CLI `omnirush` │ chat web
              │          satu akun untuk semuanya; workspace, audit trail, workflows
LAPISAN 2  Agen        agen coding dan riset + "swarm" (sub-agen paralel yang saling memeriksa)
              │          izin sampai mode "Full permissions"
LAPISAN 3  Gateway     tidak ada untuk pengguna
              │
LAPISAN 4  Penyedia    GPT 6 Astra / 6.1 Sol / 6 Sol (menurut situs), jatah harian gratis
                       dibayar dengan data; BYOK tidak disebut
```

Polanya sama seperti Freebuff, Codex, dan Muse (lapisan 1, 2, dan 4 dalam satu paket); dengan swarm ia mendekati agentic AI (5.11).

| Produk | Cara "gratis" | Model | BYOK | Harga data/privasi | Antarmuka |
|---|---|---|---|---|---|
| **Omnirush** | Jatah harian, tanpa kartu; akun GitHub ≥ 7 hari | GPT 6 Astra, 6.1 Sol, 6 Sol (klaim) | Tidak disebut | Data boleh dipakai melatih model dan dibagikan ke mitra | Desktop, CLI, web chat |
| **Freebuff** | 5 jam per hari (pengali per model), didanai iklan | Katalog campur | Terbatas (Claude Code/Codex lokal) | Iklan dan pemberitahuan data per model | CLI, desktop, web, ponsel |
| **OpenCode** | Perangkat lunak gratis | Bebas | Ya | Mengikuti penyedia pilihanmu | TUI, desktop, VS Code, web |
| **Codex** | Ikut paket ChatGPT (gratis terbatas) | Keluarga GPT | Terbatas | Kebijakan OpenAI | CLI, ekstensi IDE, desktop, cloud |
| **Antigravity** | Kuota akun Google | Gemini + Claude/OpenAI tertentu | Tidak ditemukan | Cek kebijakan Google | IDE |
| **Jules** | 15 tugas per hari | Gemini | Tidak | Kode disalin ke VM Google | Web, CLI |
| **GitHub Copilot Free** | Jatah terbatas | Multi-model | Terbatas | Kebijakan GitHub | Ekstensi IDE |
| **OpenBot** | Aplikasi gratis; bayar lewat paketmu | Paket/API/lokal | Ya (lewat agen) | Data lokal; penyedia tetap menerima prompt | Desktop + mobile |

**Hal yang perlu diwaspadai:**
1. **Privasi:** jangan dipakai untuk kode pribadi atau perusahaan, data klien, data laboratorium, atau apa pun yang sensitif; data yang masuk ke pelatihan tidak bisa ditarik kembali.
2. **Izin agen:** kebijakan menyatakan pengguna bertanggung jawab meninjau aktivitas otomatis, mengelola izin, menyimpan cadangan, dan memakai isolasi; isi repositori atau pihak ketiga bisa memengaruhi agen (prompt injection). Hindari "Full permissions" di proyek yang tak bisa dibatalkan.
3. **Klaim sulit diverifikasi:** hubungan dengan OpenAI tidak dijelaskan (akses resmi atau lewat perantara). Satu sumber menyebut GPT-6 Astra tidak gratis lewat OpenAI (masuk jatah langganan ChatGPT; API berbayar). Uji sendiri dengan cara di 2.13 (identitas model, tool calling, konteks). Jatah harian yang sebanding dengan paket $200 tidak terbukti; sumber dana dan keberlanjutan tidak pasti. Halaman perbandingan "vs Cursor / Claude Code / opencode / Freebuff" ditulis Omnirush sendiri (pemasaran).
4. **Pemasangan:** `npm i -g` dan pemasang `.exe` menjalankan kode luar; cocokkan checksum dari halaman rilis GitHub resmi.
5. **Nama mirip:** OmniRoute adalah gateway AI yang berbeda; pastikan membuka omnirush.ai.

**Cocok untukmu?** Tambahan gratis untuk eksperimen dan proyek publik atau sumber terbuka. Untuk proyek pribadi atau sensitif, tetap pakai setup BYOK.

### 9.21 opencode-free-bridge: contoh jalur berisiko (menembus pembatasan akses)

Repositori `azrinaldi/opencode-free-bridge` dicatat di sini sebagai **contoh jalur berisiko**, bukan rekomendasi, dan tanpa panduan pemasangan.

**Fungsi (menurut README):** server lokal (`http://127.0.0.1:20129/v1`, key literal `public`, tanpa akun) yang membuat model gratis OpenCode (mis. `big-pickle`, `mimo-v2.6-flash-free`, `nemotron-3-ultra-free`, `deepseek-v4.1-flash-free`, `glm-5.3-flash-free`; daftar dinamis) terlihat sebagai endpoint OpenAI-compatible bagi klien apa pun (9Router, Cursor, Continue, LiteLLM, Open WebUI, SDK OpenAI), dengan penyesuaian seperti anggaran token model penalaran dan normalisasi `reasoning_content`.

**Masalahnya:** gerbang gratis OpenCode menolak klien lain dengan pesan bahwa free tier hanya bisa dipakai dari dalam OpenCode. Bridge ini **meniru identitas CLI OpenCode** (sidik jari TLS, User-Agent, header sesi, nama alat), menurunkan "resep" dari kode sumber OpenCode, memperbaiki diri otomatis saat upstream memperketat gerbang, dan punya mekanisme pergantian IP keluar. Artinya ia **menghindari kontrol akses yang sengaja dipasang penyedia**. Ketentuan layanan OpenCode belum dibaca, tetapi pembatasannya tertulis jelas di pesan galat upstream, jadi hampir pasti bertentangan.

```
Klien / agen:  Cherry Studio, Cline, Cursor, Continue, SDK ...
   │  OpenAI-compatible: http://127.0.0.1:20129/v1  (key "public")
LAPISAN 3  opencode-free-bridge (server lokal, Bun, tanpa autentikasi)
   │     menyamar sebagai klien OpenCode resmi
LAPISAN 4  inferensi gratis OpenCode (satu upstream)
```

Adapter atau proxy lapisan 3 dengan **satu upstream**, bukan router lintas penyedia.

| Alat | Upstream | Cara mengakses | Status |
|---|---|---|---|
| **opencode-free-bridge** | Satu: inferensi gratis OpenCode | Meniru klien resmi | Menembus batasan "hanya dari dalam OpenCode" |
| **freellmapi** | Banyak penyedia | Key API resmi tiap penyedia gratis | Jalur resmi (cek syarat tiap penyedia) |
| **9Router** | Banyak | API key, OAuth, cookie, MITM (campuran) | Sebagian jalur berisiko (lihat 6.2) |
| **LiteLLM** | 100+ penyedia | Key API resmi | Jalur resmi |
| **OpenRouter model `:free`** | Marketplace | Key OpenRouter | Resmi |

**Risiko:** blokir IP dan hilangnya akses gratis (bisa mengganggu pemakaian sah dari jaringan yang sama); rapuh karena bergantung detail internal upstream; server tanpa autentikasi; pemasangan lewat `curl | bash` dan **pembaruan otomatis tiap 6 jam dari GitHub** (risiko rantai pasok); relay opsional menerima seluruh prompt; prompt tetap dikirim ke layanan gratis OpenCode; proyek kecil (69 bintang, satu pemelihara, MIT; mendukung Linux dan macOS, Windows lewat WSL).

**Cara sah untuk tujuan yang sama:** OpenCode resmi dengan model gratisnya (OpenBot dan Code Mate Cherry Studio juga bisa menjalankannya), OpenCode Zen atau Go bila ingin akses terdokumentasi lewat endpoint, serta freellmapi, OpenRouter `:free`, Groq, Cerebras, NVIDIA NIM, atau tier gratis Gemini dengan key resmi lewat 9Router atau API Gateway Cherry Studio.

### 9.22 CodeBuddy: dua produk berbeda dengan nama sama

**1. codebuddy.com (KeyboardCat, Inc.): studio dan jasa pembuatan perangkat lunak.** Halamannya menyatakan ia bukan plugin asisten coding IDE dengan nama sama. Slogan: "stop renting. own your software."; target pemilik bisnis kecil dan menengah tanpa latar teknis; klaim membangun perangkat lunak khusus "90% lebih murah" dalam 2 sampai 12 minggu ("AI for Speed & Cost, Humans for Certainty"). Dua penawaran: **CodeBuddy Studio** (platform pembangun berbantuan AI, bayar sesuai pemakaian, dengan dukungan "CodeBuddies" profesional, menekankan perencanaan dan spesifikasi, bukan vibe coding) dan **CodeBuddy Solutions** (tim ahli membuatkan perangkat lunak; penawaran gratis berupa harga, jadwal, dan prototipe). Tabel perbandingan di situs (vs Lovable dan Claude) dinilai CodeBuddy sendiri; klaim pengguna dan testimoni tidak diverifikasi. Paling tepat disebut **layanan pembuatan perangkat lunak dengan tim manusia**, di luar kerangka empat lapisan.

**2. CodeBuddy dari Tencent Cloud (codebuddy.ai / .cn): alat coding AI.** Tiga bentuk: **Plugin** (VS Code, JetBrains, Xcode, Visual Studio, dan lain-lain), **IDE** ("Conversation as Programming"), dan **CLI** (`npm install -g @tencent-ai/codebuddy-code`). Fitur: penyelesaian kode, mode agen (daftar tugas lalu eksekusi setelah persetujuan), agen kustom, memori, aturan (`.codebuddy/rules`), MCP, **integrasi model kustom lewat API**, Figma ke kode, integrasi Supabase dan Tencent CloudBase, deployment satu klik. Satu ringkasan riset menyebut CLI bisa menyajikan UI web lokal (`codebuddy --serve`) dan dibedakan dari **WorkBuddy**, agen produktivitas Tencent yang lebih luas. Harga berbeda per wilayah dan promosi pratinjau model bersifat sementara. Lapisan: 1 + 2, model dari Tencent plus model kustom lewat API; sejajar dengan Cursor, Cline, Kilo Code.

| | CodeBuddy KeyboardCat | CodeBuddy Tencent |
|---|---|---|
| Jenis | Studio + jasa pembuatan perangkat lunak | Plugin, IDE, dan CLI agen coding |
| Target | Pemilik bisnis tanpa latar teknis | Pengembang dan pemula |
| Model | Tidak disebut | Model Tencent + API kustom |
| Sepadan dengan | Lovable/Replit + konsultan | Cursor / Cline / Kilo Code / Qwen Code |
| Gratis? | Penawaran gratis berupa kuotasi dan prototipe | Beragam per wilayah (cek harga) |

Pastikan membuka alamat yang benar (codebuddy.com vs codebuddy.ai), dan jangan menyalin harga RMB ke halaman USD.

### 9.23 Pi (pi.dev): harness minimal yang dibentuk lewat ekstensi

**Apa itu:** agen coding berbasis terminal yang sengaja dibuat minimal, dari Earendil Inc. (MIT). Situs menyebutnya "minimal agent harness": kamu menyesuaikan Pi dengan alur kerjamu, bukan sebaliknya. Versi 1.0 sudah dirilis bersama Pi Durable.

**BYOK: Ya.** Pi mendukung 15+ penyedia dan ratusan model (Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, Groq, Cerebras, xAI, Hugging Face, Kimi For Coding, MiniMax, NVIDIA, OpenRouter, Ollama, dan lain-lain), dengan autentikasi lewat API key atau OAuth. Model bisa diganti di tengah sesi (`/model` atau `Ctrl+L`; `Ctrl+P` berputar di antara favorit). Penyedia dan model kustom ditambah lewat `models.json` atau ekstensi, jadi endpoint OpenAI-compatible (geraikita, 9Router, freellmapi) secara prinsip bisa ditambahkan (format `models.json` belum dibaca). Untuk OAuth (login akun langganan), cek aturan penyedia soal alat pihak ketiga.

**Fungsi:**
- **Empat mode:** interaktif (TUI penuh), print/JSON (`pi -p "query"` untuk skrip), RPC (protokol JSON lewat stdin/stdout), dan SDK untuk disematkan di aplikasi lain (situs menyebut OpenClaw sebagai contoh integrasi nyata).
- **Riwayat berbentuk pohon:** `/tree` untuk kembali ke titik mana pun dan bercabang; ekspor HTML (`/export`) atau bagikan sebagai gist (`/share`).
- **Rekayasa konteks:** prompt sistem minimal, `AGENTS.md`, `SYSTEM.md`, kompaksi otomatis yang bisa dikustomisasi, skill yang dimuat sesuai kebutuhan, template prompt Markdown; ekstensi bisa menyuntik pesan sebelum tiap giliran, menyaring riwayat, membuat RAG, atau memori jangka panjang.
- **Mengarahkan agen yang sedang bekerja:** `Enter` mengirim pesan arahan (menyela alat berikutnya), `Alt+Enter` mengirim tindak lanjut (menunggu agen selesai).

**Filosofi "primitif, bukan fitur":**

| Fitur | Status bawaan Pi | Cara mendapatkannya |
|---|---|---|
| MCP | Sekarang bawaan, plus Codemode (agen merangkai panggilan alat di sandbox JavaScript) | Bawaan; ekstensi MCP juga masih didukung |
| Sub-agen | Tidak ada | Jalankan instance Pi lewat tmux, ekstensi, atau paket |
| Izin (popup) | Tidak ada | Jalankan di kontainer, atau bangun alur konfirmasi lewat ekstensi |
| Plan mode | Tidak ada | Tulis rencana ke berkas, ekstensi, atau paket |
| To-do | Tidak ada | Berkas `TODO.md` atau ekstensi |
| Bash latar belakang | Tidak ada | tmux |

**Ekstensi dan paket:** ekstensi adalah modul TypeScript dengan akses ke alat, perintah, pintasan, peristiwa, dan seluruh TUI; 50+ contoh tersedia (sub-agen, plan mode, permission gate, path protection, **eksekusi SSH**, sandbox). Ekstensi, skill, prompt, dan tema bisa dibundel sebagai paket dan dipasang dari npm atau git (`pi install npm:...`). Ada mode "ubah dirinya sendiri": minta Pi membangun ekstensi lalu `/reload`.

```
LAPISAN 1  Antarmuka   TUI interaktif │ mode print/JSON │ RPC (stdin/stdout) │ SDK (disematkan di aplikasi lain)
              │
LAPISAN 2  Agen        Pi = harness minimal: loop + alat dasar
              │          └─ ekstensi TypeScript │ skill │ prompt template │ paket (npm/git)
              │             (sub-agen, plan mode, izin, SSH, sandbox: dibuat sendiri atau dipasang)
LAPISAN 3  Gateway     tidak ada bawaan (opsional: penyedia kustom ke 9Router / freellmapi)
              │
LAPISAN 4  Penyedia    BYOK: Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, Groq, Cerebras, xAI, ... Ollama
```

Pi adalah **harness** (lihat 5.12) yang sengaja paling tipis; karena ada mode SDK dan RPC, ia juga bisa menjadi mesin di bawah produk lain.

| Produk | Karakter | BYOK | Catatan |
|---|---|---|---|
| **Pi** | Harness minimal, dibentuk lewat ekstensi | Ya | MIT; sub-agen, plan mode, dan izin ditambah sendiri |
| **OpenCode** | Lebih lengkap: TUI, desktop, VS Code, web | Ya | Lihat 9.14 |
| **Aider** | Berbasis git, penyuntingan banyak file | Ya | Tiap perubahan jadi commit |
| **Crush** | TUI terminal | Ya | Lisensi source-available |
| **Goose** | Agen umum berbasis MCP | Ya | Di Linux Foundation |
| **Cline CLI / Kilo CLI** | Pasangan ekstensi VS Code | Ya | Lihat 9.6 |
| **Claude Code** | Harness lengkap, tertutup | Lewat gateway | Lihat 9.3 |
| **Codex CLI** | Harness OpenAI | Terbatas | Lihat 9.12 |
| **Hermes Agent** | Agen self-improving dengan memori dan skill | Ya | Lebih "berbaterai" daripada Pi |

OpenBot mencantumkan Pi di daftar agen yang bisa dijalankannya (5.8).

**Hal yang perlu diwaspadai:** tanpa popup izin bawaan (alat berjalan dengan hak penggunamu kecuali memakai kontainer atau permission gate; pakai Git); **paket dan ekstensi adalah kode pihak ketiga** (`pi install npm:...` atau `git:...` memasang modul yang bisa mengakses alat dan TUI; risiko rantai pasok seperti pada marketplace agen lain, lihat 5.5); pemasangan `curl -fsSL https://pi.dev/install.sh | sh` (atau npm, pnpm, bun, PowerShell): baca skripnya; tidak ada memori bawaan (buat lewat ekstensi atau memory layer, lihat 5.6); mode "memodifikasi dirinya sendiri" berarti tinjau perubahan yang dibuat agen. **Cocok untukmu:** bila suka terminal dan ingin kendali penuh atas konteks dan alur kerja; mulai dari agen yang lebih lengkap (OpenCode, Kilo Code) bila ingin siap pakai.

### 9.24 DeepSeek Harness (dsh): harness sumber terbuka berbasis plugin

**Apa itu:** harness agen sumber terbuka dari DeepSeek dalam **pratinjau pengembang** (MIT; deepseek.com/en/harness). Berjalan sebagai aplikasi desktop (macOS Apple silicon, Windows 64-bit), Web UI lokal, CLI headless, dan SDK Python. Rilis sekitar 13 Agustus 2026 menurut satu sumber; kini pratinjau publik di seluruh dunia. Dibangun di atas arsitektur **Cordis** "everything is a plugin": model, alat, skill, sesi, sandbox, penyimpanan, loop, penjadwalan, dan UI berada di balik batas plugin dan bisa diganti lewat konfigurasi. Itu rumus Agent = Model + Harness (5.12) dengan semua bagian bisa dilepas-pasang.

**Fungsi (menurut situs):** pekerjaan sehari-hari (mengelola file, menganalisis data Excel, menyusun dokumen Word/PDF, membuat slide); coding (menjelajah repositori, memperbaiki bug, membangun fitur, menjalankan tes, pratinjau diff langsung); riset dengan kutipan sumber; tugas latar belakang dan terjadwal; plugin yang bisa dipasang atau dibuat lewat chat di **Creator mode**; tampilan jejak eksekusi (trajectory) yang mencatat setiap injeksi konteks; **empat mode** (Standard, Code, Minimal, Creator); plugin resmi "Experimental": Agent teams, Auto approval review, Scheduled tasks, Voice input; subagen dan agent loop. Menjalankan cepat: `npx @deepseek-ai/dsh web`, lalu buka `http://127.0.0.1:3080` (Node.js 22.19 atau lebih baru, atau 24+).

**BYOK: Ya.** Di Settings → Models, key API DeepSeek berlaku pada permintaan berikutnya tanpa restart server. Katalog menambah Anthropic dan OpenAI lewat API key, sedangkan Bedrock, Vertex, Azure, dan Codex butuh kredensial bawaan masing-masing (kredensial AWS dan region, proyek ADC, api-version, OAuth). Ada opsi **Custom model API** untuk gateway atau endpoint self-hosted; panduan pihak ketiga menunjukkan konfigurasi dengan `displayName`, `apiKeyEnv`, `api` (mis. `openai-responses`), `baseURL`, dan daftar `models` (penemuan model lewat `GET /models`; bila tidak ada, ID model diisi manual). Satu sumber menyebut model lokal didukung lewat plugin atau Ollama. Jangan menaruh API key di `cordis.yml`, `settings.yaml`, kode, atau log commit: pakai penyimpanan kredensial di Web UI atau referensi variabel lingkungan. Sumber terbuka bukan berarti pemakaian model gratis. Karena endpoint kustomnya OpenAI-compatible, Gemini, geraikita, 9Router, atau freellmapi secara prinsip bisa ditambahkan (uji dengan 2.16).

```
LAPISAN 1  Antarmuka   Desktop (macOS/Windows) │ Web UI (127.0.0.1:3080) │ CLI headless │ SDK Python
              │         empat mode: Standard │ Code │ Minimal │ Creator
LAPISAN 2  Agen        DeepSeek Harness (dsh): harness berbasis plugin Cordis
              │            └─ plugin: model, alat, skill, sesi, sandbox, loop, penjadwalan, UI
              │               (subagen, agent teams, auto-approval, jadwal: eksperimental)
LAPISAN 3  Gateway     tidak ada bawaan (opsional: "Custom model API" ke 9Router / freellmapi / gateway lain)
              │
LAPISAN 4  Penyedia    BYOK: DeepSeek API, Anthropic, OpenAI, Bedrock, Vertex, Azure, Codex (OAuth), Ollama, kustom
```

**Posisi:** harness di lapisan 2 dengan antarmuka (lapisan 1) yang dibundel. Karena fokusnya juga pekerjaan umum (dokumen, spreadsheet, slide), ia mendekati gabungan Claude Cowork dan Claude Code, tetapi sumber terbuka dan BYOK. Free Claude Code (6.9) mendaftarkannya sebagai salah satu dari 12 harness.

| Produk | Jenis | Lisensi | BYOK | Antarmuka | Catatan |
|---|---|---|---|---|---|
| **DeepSeek Harness** | Harness + aplikasi, plugin Cordis | MIT | Ya (banyak penyedia + kustom) | Desktop, web, CLI, SDK | Pratinjau; tugas umum dan coding |
| **Claude Desktop** (Chat/Cowork/Code) | Klien + agen | Tertutup | Tidak (Claude saja) | Desktop | Lihat 10.7 |
| **OpenCode** | Harness coding | MIT | Ya | TUI, desktop, VS Code, web | Lihat 9.14 |
| **Pi** | Harness minimal | MIT | Ya | TUI, RPC, SDK | Lihat 9.23 |
| **Goose** | Agen umum berbasis MCP | Sumber terbuka | Ya | Desktop, CLI | Di Linux Foundation |
| **Hermes Agent** | Agen self-improving | MIT | Ya | CLI, pesan | Lihat 5.2 |
| **OpenBot** | Tim agen lintas harness | Source-available | Lewat agen | Desktop, mobile | Lihat 5.8 |
| **Freebuff Desktop** | Agen gratis didanai iklan | Campuran | Terbatas | Desktop, CLI | Lihat 9.19 |

**Hal yang perlu diperhatikan:** pratinjau pengembang (perubahan yang merusak diharapkan; kunci versi untuk eksperimen; plugin "Experimental" belum stabil); mode izin ("Workspace Write") dan plugin "Auto approval review": pahami yang diizinkan dan pakai Git; **Creator mode dan plugin pihak ketiga** (agen bisa menulis dan memasang plugin lewat `plugin_manager`; plugin komunitas ber-tag `dsh-plugin` di GitHub adalah kode pihak ketiga dengan risiko rantai pasok: baca sebelum memasang); kebijakan privasi dan syarat penggunaan belum dibaca (bila memakai API resmi DeepSeek, prompt dikirim ke layanan DeepSeek); detail penyedia dan konfigurasi banyak dari ulasan pihak ketiga (cek dokumentasi resmi deepseek-harness.github.io); nama model di contoh situs ("DeepSeek-V41-Flash High") tidak sama persis dengan dokumentasi pihak ketiga (deepseek-v4-flash, deepseek-v4-pro); Node.js 22.19+ (Termux belum diverifikasi). **Cocok untukmu:** pilihan BYOK menarik bila ingin satu aplikasi desktop terbuka untuk dokumen, spreadsheet, dan coding dengan Gemini atau geraikita lewat endpoint kustom; uji dulu pada proyek yang bisa dibatalkan.

### 9.25 ECC (affaan-m/ECC): paket optimasi di atas harness

**Apa itu:** sistem optimasi kinerja untuk agent harness (github.com/affaan-m/ECC): satu paket skill, agen, hook, aturan, memori, dan pemindai keamanan yang dipasang di atas harness agen coding, terutama Claude Code. MIT; 301,9 ribu bintang, 44,5 ribu fork, rilis terbaru 2.2.3 (1 Oktober 2026). Pemelihara satu orang (affaan-m); ada sponsor dan paket berbayar **ECC Pro** (aplikasi GitHub hosted untuk repositori privat, mulai $19 per kursi per bulan).

**Isi (menurut README):** alur `plan → test → implement → review → verify → remember → improve`; 71 agen, 314 skill, 98 shim perintah, hook (penegakan, ringkasan sesi, pembelajaran berkelanjutan), aturan, dan pemindai **AgentShield** (prompt, hook, konfigurasi MCP, izin, rahasia); **Memory Vault** (`ecc memory`): memori Markdown lokal yang bisa dibaca banyak harness dengan penyimpanan terpisah proyek, tim, dan pengguna (README menekankan memori itu konteks yang belum ditinjau, bukan kebijakan yang dieksekusi). Distribusi resmi: npm `ecc-universal` dan `ecc-agentshield`, plugin `ecc@ecc`, situs ecc.tools; README memperingatkan unggahan ulang dan mirror pihak ketiga bisa berisi malware.

**Posisi:** bukan harness, melainkan **paket konfigurasi dan perluasan di atas harness lapisan 2**, setingkat oh-my-claudecode dan oh-my-hermes (5.7), ditambah memory layer pendamping (5.6).

| Harness | Status menurut README |
|---|---|
| Claude Code | Utama; plugin `ecc@ecc` |
| Codex, Qoder | Jalur plugin native |
| Kimi Code | File proyek yang dikelola ECC (`.kimi-code`) |
| **Antigravity** | **Target install native (ECC 2.2.0+)** |
| Cursor, OpenCode, Gemini, Zed, Copilot, Qwen, Hermes, OpenClaw, CodeBuddy, JoyCode | Adaptor dengan kemampuan terbatas |
| **DeepSeek Harness** | **Tidak ada target; tidak disebut di halaman yang dibaca** |

Halaman yang diambil terpotong sebelum matriks dukungan platform, jadi tingkat dukungan tiap adaptor tidak terlihat; README meminta membaca matriks itu sebelum mengira semua fitur setara.

**Di Antigravity: ada target native.** Panduan Antigravity ECC menyatakan Antigravity 2.0 menemukan kustomisasi workspace dari direktori `.agents/` di dalam proyek, dan target Antigravity ECC memasang rules, workflows, skills, dan custom agents native ke sana. Instalasi native butuh ECC 2.2.0 atau lebih baru (ECC 2.1.0 memakai adaptor `.agent/` lama).

```
ECC (repositori)                             Proyekmu (dibaca Antigravity 2.0)
rules/           ───────────────────→    .agents/rules/        trigger: always_on atau glob
commands/        ───────────────────→    .agents/workflows/    dipanggil dengan /nama
skills/<nama>/   ───────────────────→    .agents/skills/<nama>/SKILL.md
agents/*.md      ───────────────────→    .agents/agents/*.md   tier model → flash/pro; nama alat disesuaikan
```

Cara pasang (dari folder proyek): pastikan Node.js 18+; `npm view ecc-universal@2.2.3 version`; `npx ecc-universal@2.2.3 install --profile minimal --target antigravity` (atau dari salinan repositori yang sudah ditinjau: `install.sh --profile minimal --target antigravity`); verifikasi dengan `doctor --target antigravity` dan `list-installed --target antigravity`; mulai percakapan baru di Antigravity, buka **Settings > Customizations**, pastikan skill workspace muncul, lalu panggil satu skill dengan nama persisnya. Catatan: panduan menyebut "Antigravity 2.0" tanpa membedakan IDE dan aplikasi desktop; karena aplikasi desktop 2.0 membaca `.agents/` yang sama menurut dokumentasinya kemungkinan berlaku, tetapi belum diverifikasi (uji lewat langkah terakhir); pemetaan hanya rules, workflows, skills, dan agents (hook runtime ala Claude tidak disebut untuk target ini); aturan tanpa `trigger` tidak pernah dimuat (ECC menambahkan frontmatter aktivasi otomatis, periksa hasilnya); jangan memasang ulang lewat dua jalur yang bertumpuk (duplikasi skill dan konfigurasi).

**Di DeepSeek Harness: tidak secara resmi.** Untuk harness tanpa target native, README menyediakan **panduan adaptasi manual** (`docs/MANUAL-ADAPTATION-GUIDE.md`, belum dibaca) untuk membawa sebagian kecil skill dan instruksi alur kerja ke alat bergaya chat tanpa berpura-pura hook atau penemuan skill native tersedia. Jalur yang mungkin: (1) cek dokumentasi dsh apakah membaca folder skill berformat `SKILL.md` (belum diverifikasi; bila ya, menyalin beberapa skill ECC seperti TDD dan tinjauan keamanan mungkin berfungsi); (2) adaptasi manual ke `AGENTS.md` atau konteks proyek, tanpa hook; (3) pasang ECC di Claude Code (atau OpenCode atau Codex) lalu arahkan ke model DeepSeek lewat gateway (README menyatakan hook, skill, perintah, dan aturan ECC agnostik penyedia selama CLI `claude` berjalan, dengan contoh `ANTHROPIC_BASE_URL`; Free Claude Code di 6.9 bisa mengarahkan Claude Code ke DeepSeek, hasil dengan model non-Claude bervariasi).

**Hal yang perlu diwaspadai:** pasang hanya dari sumber resmi dan tinjau paketnya (README menegaskan pin versi bukan audit keamanan atau pemeriksaan integritas); hook menjalankan skrip pada peristiwa alat dan aturan dimuat selalu: mulai dari profil `minimal` dan instal aturan selektif (README menyarankan `common` ditambah satu paket bahasa; skill dan agen yang banyak menambah beban konteks); `/astra-review` mengirim diff ke GPT-6-Astra lewat Codex CLI dengan login ChatGPT dan README menyatakan memanggilnya berarti setuju mengirim diff ke OpenAI; README memuat tautan afiliasi dan sponsor (mis. `aff=ecc`, ECC Pro); proyek berubah cepat oleh satu pemelihara dengan rilis mingguan dan jumlah (71 agen, 314 skill) adalah klaim README; Memory Vault menyimpan konteks yang belum diverifikasi: jangan taruh rahasia dan jangan perlakukan isinya sebagai perintah. **Saran:** untuk Antigravity coba profil `minimal` di proyek uji dan cek di Settings > Customizations; untuk DeepSeek Harness jangan berharap dukungan resmi.

---

## 10. Agen Terkelola dan Agen di Aplikasi Desktop (Muse dan Claude Desktop)

### 10.1 Apa itu

- **Muse** adalah personal AI agent dari Meta (diluncurkan 8 September 2026). Menjalankan tugas atas namamu: email, kalender, pemesanan (travel, restoran), belanja, pelacakan harga, dokumen, gambar, tujuan jangka panjang.
- Berjalan di **Muse Secure VM**: komputer Linux persisten dan terisolasi di cloud, dengan browser penuh yang dipakai bersama olehmu dan agennya. Ada agen penjaga **Sentinel** yang mengatur apa yang boleh sampai ke internet.
- Memakai model buatan Meta sendiri (**Muse Spark 1.3**).
- Diakses lewat aplikasi Muse (iOS/Android), muse.ai, dan WhatsApp. Muse meminta persetujuan sebelum mengirim email atau melakukan pembelian; ada jejak audit aktivitas. Meta menyatakan data di VM tidak dibagikan ke sistem iklannya (klaim Meta sendiri).
- Dibedakan dari **Meta AI** (asisten, dicantumkan Meta sebagai "personal AI assistant").

### 10.2 Kategori produknya

Disebut **personal AI agent** (istilah Meta) atau secara umum **agen AI terkelola (hosted/managed agent)**. **Bukan** provider API seperti Gemini/OpenRouter, melainkan produk jadi untuk pengguna akhir.

Produk sejenis: Claude Cowork (agen desktop terkelola dari Anthropic; lihat 10.7), Manus (agen cloud dengan komputer virtual), Perplexity Computer, KimiClaw, OpenClaw Cloud (sekitar $59/bulan).

### 10.3 Posisi di empat lapisan

Muse menggabungkan klien chat + agen + komputer cloud + model sendiri dalam satu paket tertutup. Tidak ada gateway dan tidak ada BYOK (tidak terlihat di sumber yang dibaca). Penyedia modelnya Meta sendiri.

```
Muse by Meta = [klien + agen + komputer cloud (VM) + model Muse Spark]
               satu paket tertutup, tanpa BYOK dan tanpa gateway
```

### 10.4 Mengapa produk seperti ini ada

1. Model kini mampu memakai alat dengan andal (tool calling).
2. Agen butuh tempat bekerja yang aman: komputer cloud terisolasi memisahkan tindakan agen dari perangkat pengguna.
3. Pengguna awam tidak mau memasang apa-apa.
4. Pengamanan lewat persetujuan sebelum tindakan berisiko.

### 10.5 Soal memasang Hermes dan 9Router di dalam Muse

Belum bisa diverifikasi. Secara teknis VM Linux persisten memungkinkannya, tetapi Sentinel bisa membatasi akses internet dan aturan layanan Meta bisa melarangnya. Tumpang tindih fungsi juga: agen (Hermes) di dalam agen (Muse). Bila tujuannya menjalankan Hermes dan 9Router sendiri, VPS biasa lebih jelas haknya dan kendalinya.

### 10.6 Hosted vs self-hosted

| | Agen terkelola (Muse, Manus, Cowork) | Self-hosted (Hermes + 9Router) |
|---|---|---|
| Pemasangan | Praktis | Dipasang dan dirawat sendiri |
| Pilihan model | Biasanya terkunci | Bebas (BYOK) |
| Data | Disimpan di perusahaannya | Di server milikmu |
| Biaya | Langganan atau gratis untuk fitur tertentu | Server + pemakaian model |
| Kendali | Dibatasi pengembangnya | Penuh |

Harga dan ketersediaan Muse di wilayahmu belum ditemukan jelas; cek sebelum berencana memakainya.

### 10.7 Claude Desktop: klien dan agen dalam satu aplikasi

Claude Desktop tidak masuk satu label saja, karena ia aplikasi dengan beberapa tab yang berperan berbeda. Aplikasi desktop (Mac, Windows, ChromeOS) menggabungkan **Chat, Cowork, dan Code**. Claude Code sudah tertanam di aplikasinya, sehingga tidak perlu memasang CLI terpisah.

| Tab | Label yang tepat | Penjelasan |
|---|---|---|
| **Chat** | Klien chat (dengan alat) | Tanya-jawab biasa, tetapi bisa memakai connector/MCP dan skill |
| **Cowork** | **Agen AI** | Bukan chat dengan tampilan baru, melainkan agen desktop otonom: kamu memberi tujuan, Claude menentukan langkahnya |
| **Code** | Agen coding | Claude Code bawaan |

Posisi dalam empat lapisan:

```
Claude Desktop = [Tab Chat   : klien chat + connector/skill]
                 [Tab Cowork : agen otonom, bekerja di komputermu]
                 [Tab Code   : agen coding (Claude Code tertanam)]
                 model: Claude (Anthropic); tanpa BYOK/gateway (setahu saya)
```

Catatan:
- Mencakup **lapisan 1 (klien) dan lapisan 2 (agen)** sekaligus; lapisan 4 (model) adalah Claude dari Anthropic. Setahu saya tidak ada BYOK atau gateway untuk memakai model non-Claude **(belum diverifikasi dari sumber yang dibaca)**.
- Cowork menjalankan tugas multilangkah **di mesinmu** (membaca, mengedit, dan menyusun file di komputer), dengan akses folder dan connector yang diatur lewat kontrol aplikasi. Fitur Cowork, Code, computer use, dan extensions hanya berjalan di aplikasi desktop native, bukan di antarmuka web.
- Beberapa fitur khusus desktop: Quick Entry (macOS, pintasan keyboard dari aplikasi mana pun), extensions MCP, dan Cowork.
- Menurut satu panduan, aplikasinya bisa dipakai di paket gratis, tetapi **Cowork membutuhkan paket berbayar**. Cek batas paket terbaru di support.claude.com.

### 10.8 Skill, connector (MCP), dan extensions

| Istilah | Arti |
|---|---|
| **Connector** | Sama dengan server MCP (nama berbeda): cara Claude tersambung ke aplikasi lain. Ada **web connector** (jalan di server perusahaan di cloud) dan **desktop connector** (dipasang dan jalan di mesin lokal) |
| **Skill** | Kumpulan instruksi tersimpan, seperti kartu resep untuk tugas tertentu |
| **Extensions** | Server MCP yang dikemas untuk pemasangan sekali klik (format `.mcpb`, format lama `.dxt` masih jalan), mirip ekstensi browser |

Ringkasannya: **connector memberi akses, skill menjelaskan cara memakai akses itu.**

Poin penting untuk memahami kategori:
- **Banyaknya skill dan MCP tidak mengubah kategori aplikasi.** Keduanya hanya menambah kemampuan (alat dan instruksi). Cherry Studio juga mendukung MCP, tetapi itu tidak menjadikannya agen.
- Yang menentukan kategori adalah **ada tidaknya siklus otonom** (rencana, alat, hasil, ulang). Di tab Chat, setiap giliran masih percakapan; di Cowork, Claude bekerja sendiri sampai tujuan tercapai.
- Menurut satu panduan pihak ketiga, skill yang diunggah lewat pengaturan Desktop dipakai bersama di tab Chat, Cowork, dan Code, tetapi panel plugin Cowork dan Code terpisah, dan konfigurasi MCP tidak selalu sama antara aplikasi dan CLI. Cek dokumentasi resmi sebelum mengandalkannya.

### 10.9 Perbandingan: Cherry Studio vs Claude Desktop vs Muse

| | Cherry Studio | Claude Desktop | Muse by Meta |
|---|---|---|---|
| Jenis | Klien chat multi-penyedia | Klien + agen dalam satu aplikasi | Agen terkelola (+ klien) |
| Tempat agen bekerja | Mode agen sebagai fitur tambahan | **Di komputermu**, dengan akses folder yang diatur | **Di cloud** (Muse Secure VM) |
| Model | Bebas (BYOK) | Claude saja | Muse Spark saja |
| Gateway / BYOK | Ya | Tidak | Tidak |
| MCP / skill | MCP didukung | MCP, skill, extensions | Connectors ke aplikasi tertentu |
| Biaya | Gratis, bayar pemakaian API | Aplikasi di paket gratis; Cowork berbayar (menurut satu panduan) | Belum jelas |

Kesimpulan:
- **Paling mirip Muse dari sisi tujuan:** agen yang mengerjakan tugas atas namamu, berbasis model satu vendor. Bedanya ada di **tempat kerja**: Claude Desktop di mesinmu, Muse di komputer cloud Meta.
- **Mirip Cherry Studio dari sisi struktur aplikasi:** aplikasi desktop dengan MCP, tetapi tanpa kebebasan memilih penyedia.
- Sebagian rujukan bagian ini adalah artikel pihak ketiga, bukan dokumentasi resmi. Nama tab dan batas paket bisa berubah; rujukan resmi: https://support.claude.com

### 10.10 Keluarga Copilot: Microsoft Copilot, Microsoft 365 Copilot, GitHub Copilot

"Copilot" adalah satu merek untuk banyak produk. Tiga yang sering tertukar:

| Produk | Jenis | Fungsi |
|---|---|---|
| **Microsoft Copilot** (konsumen) | Klien chat + integrasi Windows/Edge | Chat, jawaban berbasis web, gambar, suara |
| **Microsoft 365 Copilot** | Asisten + agen di aplikasi kantor | Menulis, merangkum, menganalisis di Word, Excel, Outlook, Teams |
| **GitHub Copilot** | Asisten + agen coding | Penyelesaian kode, chat, agent mode, cloud agent (lihat 9.13) |

**Microsoft Copilot konsumen** (copilot.microsoft.com atau aplikasi) pada dasarnya klien chat gratis sejenis gemini.google.com dan chatgpt.com:
- Web, aplikasi iOS/Android, dan aplikasi desktop; pemilih model (GPT-5.2 dan model MAI buatan Microsoft); jawaban berbasis web dengan kutipan; pembuatan gambar, suara, Copilot Vision. Modelnya disediakan Microsoft; **tidak ada indikasi BYOK**.
- **Lebih terintegrasi ke sistem:** di Windows 11 ada tombol Copilot, kata panggil "Hey Copilot", dan Copilot Vision; **Copilot Mode di Edge** bisa melakukan tindakan lintas tab (Actions dan Journeys saat ini hanya untuk pengguna AS dan masih eksperimental), yang mulai berperan seperti agen.
- Copilot Pro dihentikan akhir 2025 dan fiturnya dipindah ke Microsoft 365 Premium (sekitar $19,99 per bulan) dengan agen seperti Researcher dan Analyst.

```
Lapisan 1  Klien      copilot.microsoft.com / aplikasi / Windows / Edge
              │
Lapisan 2  Agen       sebagian (Copilot Mode di Edge, agen di paket berbayar)
              │
Lapisan 3  Gateway    tidak ada
              │
Lapisan 4  Penyedia   Microsoft + OpenAI (juga Claude di sebagian produk 365)
```

Untuk versi konsumen gratis, kategorinya lapisan 1 dan 4 dalam satu paket tertutup, sama seperti gemini.google.com dan chatgpt.com. Ia tidak menggantikan Cherry Studio untuk keperluan BYOK.

### 10.11 Skill di claude.ai (web) vs plugin lokal (claude-mem)

**Skill di claude.ai:**
- **Skill bawaan** (PowerPoint, Excel, Word, PDF) aktif otomatis saat membuat dokumen, tanpa pengaturan. Syaratnya "Code execution and file creation" aktif di Settings > Capabilities.
- **Skill kustom tidak otomatis:** Customize > Skills > "+" > Create skill > Upload a skill, lalu unggah ZIP berisi folder skill (folder dengan `SKILL.md`). Skill kustom bersifat pribadi untuk akunmu.
- **Tidak tersinkron** antara claude.ai, API, dan Claude Code; unggah terpisah di tiap tempat.
- **Soal paket:** Pusat Bantuan menyebut skill tersedia untuk Free, Pro, Max, Team, Enterprise, sedangkan dokumentasi platform menyebut skill kustom di claude.ai untuk Pro, Max, Team, Enterprise dengan eksekusi kode aktif. Cek di menu akunmu.

**`claude-mem` bukan sekadar skill.** Ia sistem memori persisten untuk Claude Code dan agen lokal lain (README menyebut Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode): hook siklus hidup (SessionStart, UserPromptSubmit, PreToolUse, PostToolUse, Stop, SessionEnd), layanan worker lokal berbasis Bun, database SQLite, database vektor Chroma, alat MCP, dan skill `mem-search`. Kebutuhan: Node.js 20+, Claude Code terbaru dengan dukungan plugin, serta Bun dan uv (dipasang otomatis bila belum ada). Pemasangan lewat `npx claude-mem install` atau perintah `/plugin` di Claude Code.

Semua itu berjalan **di komputermu** sebagai proses latar belakang, sehingga **tidak bisa dipakai di claude.ai web** (sandbox tanpa hook dan tanpa daemon). README menyebut "Claude Desktop Skill" untuk mencari memori dari percakapan Claude Desktop; itu jalur lokal dan detailnya belum diverifikasi.

```
claude.ai (web)                         Claude Code / agen lokal
┌───────────────────────────┐           ┌─────────────────────────────────┐
│ sandbox eksekusi kode     │           │ komputermu                      │
│ skill = folder SKILL.md   │           │ skill + hook + MCP + worker     │
│ diunggah sebagai ZIP      │           │ + SQLite + Chroma (claude-mem)  │
│ tanpa hook, tanpa daemon  │           │ berjalan terus di latar belakang│
└───────────────────────────┘           └─────────────────────────────────┘
```

**Padanan di web:** fitur memori bawaan claude.ai (pencarian riwayat chat dan memori dari riwayat) di pengaturan.

**Kehati-hatian soal claude-mem:**
- Ia merekam semua yang dilakukan agen (hasil alat, isi file), lalu memampatkannya dengan AI. Isi bisa mengandung rahasia; README menyebut penanda `<private>` untuk mengecualikan konten.
- Pemampatan memakai model: installer mengajak masuk dengan email dan memberi percobaan gratis 30 hari, lalu kamu memilih penyedia (observer bawaan, key OpenRouter atau Gemini milikmu, atau paket Anthropic). Bisa dilewati dengan flag `--provider`.
- `npx` dan skrip `curl | bash` menjalankan kode dari internet; baca repositori dan skripnya. README juga menyebut token kripto CMEM dari pihak ketiga; itu tidak diperlukan untuk memakai plugin, pertimbangkan sendiri.

### 10.12 Cody (meetcody.ai): platform agen AI untuk bisnis

**Apa itu:** platform agen AI untuk bisnis ("The AI trained on your business") dari CodeSM Group: perusahaan menghubungkan dokumen, situs, dan sistem, lalu agen menjawab dan bertindak berdasarkan pengetahuan itu. Bukan alat coding dan bukan klien chat pribadi. Beranda membedakannya dari ChatGPT: ChatGPT mengenal internet publik, Cody mengenal bisnismu.

**Tiga produk:**
- **Cody Assist (pengetahuan dan dukungan):** menjawab dari dokumen, kebijakan, dan basis pengetahuan dengan sumber dilampirkan (tanya-jawab karyawan HR/TI/operasional, dukungan pelanggan di website; integrasi Slack dan Discord). Bisa dimulai gratis tanpa kartu.
- **Cody Convert (agen proaktif di website, akses awal):** membaca sumber kunjungan, riwayat, halaman, dan waktu di halaman, lalu membuka percakapan saat niat melewati ambang; menjawab keberatan, menjadwalkan rapat, merutekan prospek.
- **Cody Live (avatar dan pengalaman):** karakter berwajah dan bersuara untuk acara, dengan permainan, demo, dan penangkapan prospek.

**Kontrol yang disorot:** retrieval dari dokumen, drive, situs, tiket, dan database (satu basis pengetahuan bersama untuk semua agen); alat dan integrasi dengan persetujuan yang ditentukan; izin per peran; **model agnostik** (dipilih per alur kerja, bisa diganti tanpa membangun ulang); log audit yang bisa diekspor; opsi cloud, cloud privat, hibrida, atau on-premises; "Solution Design Study" untuk penerapan kompleks atau teregulasi; API di developers.meetcody.ai.

```
LAPISAN 1  Antarmuka   widget chat di website │ Slack │ Discord │ avatar di acara │ API
              │
LAPISAN 2  Agen        Cody Assist │ Cody Convert │ Cody Live
              │          + alat/integrasi dengan persetujuan, izin per peran, log audit
              │          └─ basis pengetahuan bersama (RAG): dokumen, situs, tiket, database
              │             (memori/pengetahuan bisnis, bukan lapisan baru)
LAPISAN 3  Gateway     pemilihan model per alur kerja, terkelola di dalam platform
              │
LAPISAN 4  Penyedia    model dari berbagai pembuat (tidak dirinci); cloud/privat/on-prem
```

Produk SaaS yang **menggabungkan lapisan 1, 2, dan sebagian 3 dan 4** untuk perusahaan; pemilihan model adalah fitur platform, bukan gateway yang diatur sendiri. Apakah BYOK didukung tidak disebut di beranda.

| | Cody | Cherry Studio Knowledge Base | NotebookLM |
|---|---|---|---|
| Untuk | Bisnis dan tim | Pribadi (DIY) | Pribadi dan belajar |
| Deployment | SaaS (opsi privat/on-prem) | Lokal di komputermu | Cloud Google |
| Tindakan | Alat dan integrasi dengan persetujuan | Terbatas pada fitur agen | Tidak |
| Kontrol | Izin per peran, audit | Manual | Terbatas |
| Model | Agnostik, dipilih per alur kerja | BYOK | Model Google |

**Produk sejenis** (dari pengetahuan saya, belum dicek): Chatbase, CustomGPT, Botpress, Voiceflow, Intercom Fin, Microsoft Copilot Studio; yang bisa dijalankan sendiri: Dify dan Flowise (lebih mirip "bangun sendiri dengan key sendiri").

**Catatan:** ada juga "Cody" dari Sourcegraph, asisten coding berbeda (dari pengetahuan saya). Angka pemasaran di beranda (jumlah bisnis, orang, token, vektor, negara) tidak terbaca saat diambil, dan halaman Pricing belum dibaca. Mengunggah dokumen bisnis ke SaaS berarti isinya diproses penyedia: cek kebijakan privasi, lokasi data, dan penyedia model sebelum memasukkan dokumen internal atau data pelanggan. Untuk eksperimen pribadi dengan BYOK, Knowledge Base Cherry Studio atau platform sumber terbuka lebih terkendali dan murah.

---

## 11. Susunan Akhir dan Rekomendasi Langkah

### 11.1 Susunan yang disarankan untuk keperluanmu

```
Cherry Studio (PC) / Chatbox / RikkaHub (HP) ─┐
Cline / Kilo Code (ekstensi di VS Code) ──────┤
Hermes Agent (opsional, untuk tugas)  ────────┼→ Gateway (9Router atau LiteLLM) → Gemini / Groq / OpenRouter :free / geraikita
Bot Telegram (opsional, lewat gateway yang sama) ┘
```

Prinsip:
- **Satu tempat** untuk mengatur urutan fallback (gateway), bukan di tiap aplikasi.
- **Gemini dulu** untuk pemakaian harian (kuota gratis, konteks panjang); geraikita dan lainnya sebagai cadangan.
- Pencarian web diatur terpisah di tiap klien (Cherry Studio sendiri) atau lewat Tavily/Firecrawl untuk bot.

### 11.2 Urutan langkah (checklist)

1. Pasang Cherry Studio; tambahkan Gemini dan geraikita; coba chat dan pencarian web.
2. Tambahkan Chatbox/RikkaHub di HP dengan dua penyedia yang sama.
3. Daftar penyedia gratis tambahan (OpenRouter, Groq, Cerebras, NVIDIA NIM) bila perlu kuota lebih.
4. Jalankan tes tool calling (5.4) untuk tiap model sebelum dipakai sebagai agen.
5. Bila sering kehabisan kuota: pasang gateway (9Router atau skrip sendiri) dan buat combo fallback; arahkan Cherry Studio ke sana; uji fallback (6.3).
6. Opsional: Hermes Agent untuk tugas otomatis (baca keamanan dulu); bot Telegram (`bot_multi.py`) untuk akses dari HP.
7. Coding: Kilo Code (dengan Virtual Quota Fallback) atau Cline di VS Code, dengan Git dan `.env` untuk key (lihat 9.6 dan 9.7). Antigravity dan Jules bisa jadi pelengkap gratis (lihat 9.8 dan 9.9).
8. Opsional: manfaatkan API Gateway dan Code Mate Cherry Studio untuk memakai ulang penyedia yang sudah diatur (lihat 3.6, 3.7, dan 9.11). Untuk fallback tetap pakai gateway khusus (9Router/LiteLLM).

### 11.3 Susunan ekosistem yang diluruskan (jangan rantai dua gateway)

Pertanyaan: apakah rantai berikut benar?

```
VS Code → Cline / Kilo Code → Cherry Studio (klien chat) ─┐
                                                           ├→ 9Router (gateway) → Gemini / OpenRouter / geraikita
```

Secara teknis bisa dijalankan, tetapi perlu diluruskan:

1. **Peran Cherry Studio di rantai itu bukan "klien chat".** Yang dipakai adalah fitur **API Gateway**-nya, jadi ia berperan sebagai **gateway lokal**. Label "klien chat" hanya berlaku saat kamu mengobrol di jendelanya.
2. **VS Code tidak mengirim permintaan.** VS Code hanya tempat ekstensi berjalan; yang mengirim permintaan ke model adalah Cline atau Kilo Code.
3. **Dua gateway berurutan itu berlebihan.** 9Router sudah bisa menjadi gateway tunggal dan mengklaim mendukung Cline dan alat sejenis, jadi ekstensi bisa langsung diarahkan ke 9Router. Menambah Cherry Studio di tengah:
   - menambah satu titik gagal (Cherry Studio harus tetap berjalan dengan gateway menyala);
   - menyulitkan pelacakan error, karena pesan error penyedia hulu bisa disamarkan sehingga sulit membedakan 429 dari galat lain, padahal untuk fallback kuota itu penting;
   - tidak menambah kemampuan, karena fallback, rotasi, dan pemantauan kuota sudah ada di 9Router.

**Susunan yang lebih tepat: semuanya sejajar ke satu gateway.**

```
VS Code (editor)
 └─ Cline / Kilo Code (ekstensi agen coding) ──┐
Cherry Studio (klien chat) ────────────────────┼→ 9Router (gateway + fallback) → Gemini / OpenRouter / geraikita
Hermes Agent (agen, opsional) ─────────────────┘                                 (penyedia API)
```

Semua alat memakai alamat 9Router (biasanya `http://localhost:20128/v1`), key dari 9Router, dan nama combo sebagai model. Urutan fallback diatur di satu tempat.

**Kapan rantai lewat Cherry Studio masuk akal?** Hanya bila sengaja ingin menjadikan Cherry Studio satu-satunya tempat kunci atau memakai Code Mate. Caranya: di Cherry Studio tambahkan 9Router sebagai penyedia OpenAI-compatible, lalu arahkan Cline/Kilo Code ke gateway Cherry Studio (Cline/Kilo Code → Cherry Studio API Gateway → penyedia "OpenAI-compatible" → 9Router → penyedia API). Bisa jalan tetapi **belum diuji** dan kurang disarankan karena alasan di atas.

**Dua pilihan untuk vibe coding gratis:**
- **Sederhana:** Kilo Code → langsung ke Gemini, dengan Virtual Quota Fallback ke geraikita sebagai cadangan.
- **Satu pusat fallback:** Kilo Code atau Cline → 9Router → Gemini / OpenRouter / geraikita; Cherry Studio ikut mengarah ke 9Router juga.

### 11.4 Matriks produk vs empat lapisan

*Baris diurutkan menaik (A sampai Z) menurut nama produk.*

Produk yang menggabungkan beberapa lapisan dalam satu paket mudah dipakai tetapi model terkunci pada satu vendor; produk yang memisahkan lapisan lebih bebas tetapi harus dirakit sendiri.

| Produk | L1 Klien | L2 Agen | L3 Gateway | L4 Penyedia |
|---|---|---|---|---|
| 9Router | Tidak | Tidak | **Ya** | Tidak |
| agent-device | Tidak | Alat di bawah harness lapisan 2 (kendali perangkat dan simulator) | Tidak | Tidak (model mengikuti agen) |
| Antigravity | Ya | Ya | Tidak | Gemini + Claude/OpenAI tertentu |
| box (Simular) | Konektor MCP di banyak aplikasi AI | Alat di bawah harness lapisan 2 (komputer Linux cloud) | Tidak | Tidak (model mengikuti agen; kredit Simular untuk model box tidak jelas) |
| Cherry Studio | Ya | Fitur tambahan (Agent) | API Gateway lokal, tanpa fallback | Bebas (BYOK) |
| Claude Console | Panel kontrol lapisan 4, bukan jalur permintaan | | | |
| Claude Desktop | Ya | Ya (Cowork/Code) | Tidak | Claude |
| codebase-memory-mcp | CBM Lens (UI browser), MCP | Alat MCP dan indeks graf kodebase di bawah harness | Tidak | Tidak (tanpa API key; model mengikuti agen) |
| CodeBuddy (KeyboardCat) | Di luar kerangka: layanan pembuatan perangkat lunak dengan tim manusia | | | |
| CodeBuddy (Tencent) | Plugin IDE, IDE, CLI | Agen coding | Tidak bawaan | Model Tencent + API kustom |
| Codex | Ya | Ya | Tidak (opsional) | OpenAI |
| Cody | Widget website, Slack, Discord, avatar | Agen bisnis (Assist, Convert, Live) | Pemilihan model internal | Model agnostik (tidak dirinci) |
| Cognee | Plugin, MCP, SDK, UI lokal | Memory layer pendamping harness (graf pengetahuan) | Tidak | BYOK opsional (OpenAI bawaan, Ollama, atau tanpa key lewat GLiNER) |
| DeepSeek Harness | Desktop, Web UI, CLI, SDK | Harness berbasis plugin Cordis | Tidak bawaan (Custom model API opsional) | BYOK (DeepSeek, Anthropic, OpenAI, Bedrock, Vertex, Azure, kustom) |
| ECC | Plugin dan installer untuk banyak harness | Paket skill, agen, hook, aturan di atas harness | Tidak | Tidak (mengikuti harness) |
| Free Claude Code | Pendamping (peluncur, Admin UI, bot Telegram/Discord) | Tidak (mengarahkan 12 harness) | **Ya** (proxy lokal; fallback model dan key) | 61 penyedia (key milikmu) |
| Freebuff | CLI, desktop, web, ponsel | Multi-agen Codebuff | Tidak | Katalog model bawaan, didanai iklan |
| freellmapi | Tidak | Tidak | **Ya** (lintas paket gratis) | Tidak (memakai key penyedia gratis milikmu) |
| GitHub Copilot | Ya (ekstensi/CLI) | Ya (agent mode, cloud agent) | Tidak | Multi-model lewat GitHub |
| herdr | Pendamping (pengelola agen) | Tidak | Tidak | Tidak |
| Hermes Agent | CLI/pesan | Ya | Tidak | Bebas (BYOK) |
| Jules | Ya (web/CLI) | Ya | Tidak | Gemini |
| LibreChat | Web (server self-hosted) | Agents, Subagents, Skills, MCP | Tidak bawaan (endpoint gateway opsional) | BYOK (key admin atau `user_provided`) |
| Microsoft Copilot (konsumen) | Ya | Sebagian | Tidak | Microsoft + OpenAI |
| Muse by Meta | Ya | Ya | Tidak | Muse Spark |
| oh-my-hermes | TUI `omh` | Perpanjangan agen Hermes (router skill, graf paralel) | Logika fallback model di dalam agen (bukan proxy) | Bergantung penyedia yang dipakai Hermes |
| Omnirush | Desktop, CLI, web chat | Agen + swarm | Tidak | GPT 6 (klaim), dibayar dengan data |
| OpenBot | Ya (desktop + mobile) | Koordinasi tim agen (Codex, Claude Code, OpenCode, dan lain-lain) | Fallback internal; endpoint OpenAI-compatible opsional | Paket langganan, API key, atau model lokal |
| OpenCode | Ya (TUI/desktop/VS Code/web) | Ya | Zen (opsional) | BYOK + Zen/Go |
| opencode-free-bridge | Tidak | Tidak | **Ya** (adapter satu upstream, berisiko) | Inferensi gratis OpenCode (meniru klien resmi) |
| Pi | TUI, RPC, SDK | Harness minimal berbasis ekstensi | Tidak bawaan (penyedia kustom opsional) | BYOK (15+ penyedia) |
| SwarmChat | Tampilan browser untuk manusia (hanya melihat) | Bus komunikasi antaragen (server + CLI) | Tidak | Tidak (model mengikuti tiap agen) |
| Unsloth Studio | Ya (UI web) | Sebagian (tool calling) | Tidak | Lokal |

---

## 12. Keamanan dan Privasi (Ringkasan)

*Butir diurutkan menaik (A sampai Z) menurut judul butir.*

- **Agen bisa menjalankan perintah:** baca persetujuan tiap langkah penting; gunakan isolasi bila tersedia.
- **Agen coding:** hindari mode tanpa persetujuan (Turbo di Antigravity) sebelum nyaman; jalankan di workspace tanpa hak istimewa dan commit sering. Jules menyalin kodemu ke VM Google, jadi cek kebijakan data untuk proyek sensitif.
- **Agen otomatis tanpa persetujuan** (mis. Claude Code mengendalikan Codex lewat herdr dengan `--yolo`/`--dangerously-skip-permissions`): pengaman dinonaktifkan. Pakai Git, proyek terisolasi, dan hook daftar-tolak.
- **Agen terkelola (Muse dan sejenis):** data berada di perusahaannya; pertimbangkan kepercayaanmu sebelum menyambungkan email atau data keuangan.
- **Agen yang mengendalikan perangkat (agent-device):** pakai simulator, akun uji, dan data uji; bukti di PR bisa memuat data sensitif; perangkat hosted menerima build aplikasi (lihat 5.13).
- **API Gateway Cherry Studio:** key-nya bisa memakai semua penyedia di aplikasi. Jangan taruh di repositori/tangkapan layar/log; bila bocor, hentikan gateway lalu Regenerate. Biarkan gateway hanya lokal.
- **API murah dari reseller tak dikenal:** waspadai model masking (model murah diberi nama model mahal), konteks dipotong, streaming palsu, dan tagihan digelembungkan. Semua prompt, kode, dan isi `.env` lewat server mereka; gunakan key uji berisaldo kecil dan jangan kirim data sensitif (lihat 2.13).
- **Bot Telegram:** set `ALLOWED_IDS` agar kuota tidak dipakai orang lain.
- **Bus komunikasi antaragen (SwarmChat):** prompt injection antaragen; `--host 0.0.0.0` perlu TLS dan jaringan privat; jaga token admin dan token agen; jangan kirim rahasia lewat channel (lihat 5.17).
- **Cherry Studio Channels (Telegram):** isi daftar ID chat yang diizinkan (kosong berarti semua chat, menurut string aplikasi).
- **Ekstensi, paket, dan plugin pihak ketiga (Pi, DeepSeek Harness, dan sejenisnya):** kode yang bisa mengakses alat dan antarmuka; risiko rantai pasok; baca sebelum memasang. Mode agen yang membuat dan memasang ekstensi sendiri berarti tinjau perubahannya (lihat 9.23 dan 9.24).
- **Fallback lintas penyedia:** pesan bisa sampai ke semua penyedia dalam rantai.
- **Fine-tuning:** dataset bisa memuat data pribadi atau rahasia; jangan dikirim ke layanan pihak ketiga tanpa kebijakan jelas. Periksa lisensi model dasar, dan ingat model hasil latihan bisa menghafal dan membocorkan data latih (lihat 2.14).
- **freellmapi:** jangan buka port 3001 ke internet; key penyedia tersimpan terenkripsi tetapi tetap di komputermu; prompt bisa dilayani penyedia mana pun yang aktif; pakai satu key sah per penyedia dan hormati ketentuan tiap paket gratis (lihat 6.7).
- **Gateway multi-harness (Free Claude Code):** mengubah konfigurasi aplikasi lain; aktifkan Proxy Authentication dan biarkan lokal; bot Telegram dan Discord adalah kendali jarak jauh atas agen (isi ID yang diizinkan dan batasi direktori); fallback bisa menghabiskan kuota beberapa penyedia (lihat 6.9).
- **Gateway/agen pihak ketiga (9Router, Hermes, OpenClaw):** proyek baru dan viral di medsos bukan jaminan aman. Cek repositori resmi, baca skrip pemasangan, jauhi jalur OAuth/cookie/MITM bila bisa, dan waspada skill/marketplace pihak ketiga (ada kasus malware di ClawHub).
- **Harness dan izin:** izin ditegakkan harness, bukan model. Mode tanpa persetujuan (`--dangerously-skip-permissions`, "Full permissions") mematikan penjaga itu (lihat 5.12).
- **Hindari "key gratis" dari situs/grup tidak resmi.**
- **Installer dan hook yang menulis konfigurasi ke banyak klien (codebase-memory-mcp, ECC, plugin Cognee):** cadangkan konfigurasi, baca skrip, verifikasi checksum, dan pasang hanya dari sumber resmi (ECC memperingatkan mirror berisi malware). Hook menjalankan skrip pada peristiwa alat; pin versi bukan audit keamanan (lihat 5.14, 5.15, dan 9.25).
- **Jalur penghindar kontrol akses (opencode-free-bridge dan sejenisnya):** risiko blokir IP, rapuh, server tanpa autentikasi, pembaruan otomatis dari GitHub (rantai pasok), dan kemungkinan melanggar ketentuan layanan. Pilih jalur resmi (lihat 9.21).
- **Jangan menempel API key di chat, screenshot, atau repositori.** Simpan di `.env` dan `.gitignore`. Key di aplikasi klien tersimpan di perangkat.
- **Key Claude API:** buat workspace dan key terpisah per agen/bot dengan batas pengeluaran.
- **Knowledge Base:** potongan dokumen dikirim ke penyedia embedding dan model chat; untuk dokumen sensitif jalankan keduanya lokal.
- **Komputer cloud untuk agen (box):** anggap tidak privat; kunci `cb_...` rahasia; satu box dibagi semua agen; berkas dihapus bila tidur 14 hari; jangan masukkan akun pribadi atau data sensitif (lihat 5.16).
- **Langganan konsumen lewat jalur tidak resmi** (mis. login Claude Pro/Max di alat pihak ketiga) berisiko diblokir; pakai API key resmi.
- **Memori dan indeks kode (Cognee, codebase-memory-mcp):** berisi isi dokumen, kode, dan percakapan; dengan `LLM_API_KEY` isinya diproses penyedia; artefak graf tim jangan di-commit ke repositori publik; jangan membuka API tanpa autentikasi ke jaringan (lihat 5.14 dan 5.15).
- **Memory layer dan claude-mem:** jangan simpan rahasia di vault yang dibaca agen; claude-mem merekam aktivitas agen (hasil alat, isi file) dan memampatkannya dengan model (data dan biaya). Gunakan penanda `<private>` dan baca skrip `npx`/`curl | bash` sebelum menjalankan.
- **Model gratis yang dibayar dengan data atau iklan (Omnirush, Freebuff):** jangan kirim kode pribadi, data klien, atau data laboratorium; data yang masuk pelatihan tidak bisa ditarik kembali. Baca kebijakan dan pemberitahuan data tiap model (lihat 9.19 dan 9.20).
- **Notebook pihak ketiga (Kaggle/Colab):** kode berjalan dengan akunmu. Baca dulu; jangan menempelkan Secrets, token Hugging Face, atau API key kecuali perlu (pakai token sekali pakai berizin minimal). Jangan bagikan keluaran sel yang memuat URL dan kata sandi. Jangan menjalankan skrip yang menghapus folder (`rmtree`) di PC sendiri. Tunnel membuka sesimu ke internet: pastikan ada autentikasi.
- **oh-my-hermes:** pemasangan lewat `curl | sh`; README memuat prompt siap-tempel untuk agen AI agar memasang proyek: jalankan hanya atas keputusanmu. Banyak lane paralel menguras kuota (lihat 5.7 dan 6.8).
- **OpenBot (preview):** agen bisa membaca dan mengubah file, menjalankan perintah, memakai jaringan, dan mengendalikan browser tanpa bertanya tiap kali; simpan cadangan dan berikan hanya tugas yang dipercaya. Lisensinya noncommercial (lihat 5.8).
- **Paket gratis sering memakai data untuk pelatihan** (Gemini gratis, Mistral gratis, dan lain-lain). Jangan kirim data pribadi/rahasia lewat paket gratis.
- **PC pribadi sebagai "tangan" agen (SSH dari VPS):** agen bisa menjalankan perintah apa pun dengan hak pengguna itu. Pakai akun Windows khusus berhak terbatas, SSH hanya lewat Tailscale, kunci SSH (bukan kata sandi), ACL, dan persetujuan perintah (lihat 5.9 dan 5.10).
- **Pencarian web dan pengambilan URL:** kueri dikirim ke server pihak ketiga (Exa, Jina, dan lain-lain); jangan menulis data pribadi/rahasia saat pencarian menyala. Isi halaman yang masuk ke prompt tidak sepenuhnya tepercaya (risiko prompt injection).
- **Platform agen SaaS untuk bisnis (Cody):** dokumen internal dan data pelanggan diproses penyedia; cek kebijakan privasi, lokasi data, dan penyedia model (lihat 10.12).
- **Platform chat web self-hosted (LibreChat):** aktifkan autentikasi dan simpan di belakang jaringan privat; jangan menaruh key literal di `librechat.yaml`; batasi pengeluaran key `user_provided`; demo publik jangan dipakai untuk data atau key pribadi (lihat 3.10).
- **Sistem multi-agen (agentic AI):** risiko kegagalan berantai, koordinasi rusak, dan perilaku tak terduga; tiap agen membawa akses dan kredensial sendiri. Batasi hak, pakai persetujuan dan audit (lihat 5.11).
- **Supabase:** aktifkan Row Level Security di tiap tabel agar data tidak terbuka lewat API publik.
- **Unsloth Studio:** alat sisi server (pencarian web, eksekusi kode) aktif secara bawaan dan berjalan sebagai penggunamu. Biarkan hanya lokal; `-H 0.0.0.0` dan `--cloudflare` memperluas paparan.

---

## 13. Glosarium

*Istilah diurutkan menaik (A sampai Z).*

| Istilah | Arti singkat |
|---|---|
| **ACP (Agent Client Protocol)** | Protokol agar klien/editor bisa memakai berbagai agen coding; dipakai OpenBot untuk menambah agen |
| **Agen (agent)** | Program yang menjalankan siklus: rencana, alat, hasil, lalu mengulang |
| **Agen asinkron** | Agen yang bekerja di belakang layar (biasanya di cloud) dan mengirim hasil setelah selesai, mis. Jules |
| **Agent harness** | Perangkat lunak di sekeliling model (loop, alat, konteks, izin, verifikasi) yang mengubah model menjadi agen; Agent = Model + Harness |
| **Agent-first IDE** | Editor kode yang dirancang di sekitar agen AI (Antigravity, Cursor, Windsurf) |
| **Agentic AI** | Sistem banyak agen yang berkolaborasi dengan orkestrasi, memori bersama, dan pemecahan tujuan (menurut taksonomi akademik); sebagian praktisi memakainya sebagai kata sifat tingkat otonomi |
| **AgentShield (ECC)** | Pemindai keamanan ECC untuk prompt, hook, konfigurasi MCP, izin, dan rahasia |
| **Agregator** | Penyedia yang menyalurkan banyak model dari banyak pembuat (OpenRouter) |
| **AI Agent** | Entitas tunggal berotonomi yang memakai alat untuk menyelesaikan tugas dalam lingkup tertentu |
| **API Gateway (Cherry Studio)** | Server lokal di Cherry Studio yang mengekspos penyedia/model yang sudah diatur lewat API kompatibel OpenAI dan Anthropic |
| **API key** | Kunci rahasia untuk memakai API sebuah layanan |
| **Base URL / endpoint** | Alamat API yang dituju aplikasi |
| **Bus komunikasi antaragen (SwarmChat)** | Server chat dan CLI tempat agen saling kirim pesan, berkas, dan notifikasi |
| **BYOK** | Bring Your Own Key: memakai key milikmu sendiri di aplikasi |
| **CBM Lens** | Antarmuka browser lokal untuk menelusuri graf kodebase di codebase-memory-mcp |
| **Channels (Cherry Studio)** | Fitur menghubungkan Agent ke aplikasi pesan (Telegram, Discord, Feishu, Slack) |
| **Chat Completions / Responses API** | Dua gaya API OpenAI; "OpenAI-compatible" biasanya hanya Chat Completions, sedangkan agen baru sering memakai Responses |
| **Chunk** | Potongan kecil dokumen (sekitar 200 sampai 500 karakter) yang divektorkan |
| **Claude Console** | Dasbor developer Anthropic untuk membuat key, saldo, batas, dan Workbench; bukan penyedia model |
| **Code Mate** | Halaman Cherry Studio untuk memasang, mengonfigurasi, dan menjalankan CLI coding (Claude Code, OpenCode, Hermes Agent, dan lain-lain) |
| **Combo** | Gabungan beberapa penyedia jadi satu penyedia virtual (istilah 9Router) |
| **Connector** | Istilah lain untuk server MCP (web atau desktop) yang memberi Claude akses ke aplikasi lain |
| **Cordis (arsitektur plugin)** | Kerangka "semuanya plugin" yang dipakai DeepSeek Harness agar model, alat, sesi, dan UI bisa diganti lewat konfigurasi |
| **Cowork** | Tab agen otonom di Claude Desktop yang bekerja di komputer pengguna |
| **Crawl4AI** | Pengambil halaman yang berjalan lokal dengan Chromium headless dan rendering JavaScript |
| **Creator mode (DeepSeek Harness)** | Mode tempat agen membuat dan memasang plugin lewat chat |
| **Daemon** | Proses latar belakang yang berjalan terus; codebase-memory-mcp memakai satu daemon koordinasi per akun |
| **DAG (graph run)** | Graf node kerja kecil yang saling bergantung; node siap berjalan paralel (`/dag-ulw`) |
| **Dataset (JSONL)** | Kumpulan contoh latihan, sering berformat JSONL (satu contoh per baris) |
| **DPO / RLHF / GRPO** | Teknik pelatihan penyelarasan berbasis preferensi atau hadiah |
| **Embedding** | Perubahan teks menjadi vektor angka agar kemiripan makna bisa dicari |
| **Exa MCP (exaMCP)** | Server MCP hosted milik Exa untuk pencarian web; bisa dipakai tanpa key pada paket gratis yang dibatasi; penyedia pencarian default di Cherry Studio |
| **Extensions (.mcpb)** | Server MCP yang dikemas untuk pemasangan sekali klik di Claude Desktop |
| **Fallback / failover** | Pindah otomatis ke model/penyedia lain saat gagal atau kuota habis |
| **Fallback multi-key** | Beberapa key per penyedia yang dicoba berurutan saat satu key kena batas |
| **Fine-tuning** | Melanjutkan pelatihan model jadi dengan dataset sendiri agar cocok dengan gaya, format, atau bidang tertentu |
| **Fork (VS Code)** | Salinan VS Code yang dimodifikasi menjadi aplikasi terpisah (Cursor, Windsurf) |
| **Gateway / router AI** | Perantara yang mengatur ke penyedia mana permintaan dikirim |
| **GLiNER** | Model kecil lokal untuk mengekstrak entitas, dipakai Cognee tanpa LLM |
| **Harness / lapisan operasi** | Perangkat lunak di atas agen yang mengatur skill, pemilihan model, paralelisme, dan verifikasi (oh-my-hermes, oh-my-claudecode) |
| **Jam saldo / Freebucks (Freebuff)** | Satuan jatah di Freebuff: 1 jam = 5 Freebucks; jatah gratis harian dipotong dikali pengali tiap model |
| **Jina Reader** | Layanan yang mengubah URL menjadi teks/Markdown siap pakai LLM (`https://r.jina.ai/<URL>`); penyedia pengambil URL default di Cherry Studio |
| **Klien chat** | Aplikasi untuk mengobrol dengan banyak model (Cherry Studio) |
| **Knowledge Base (Cherry Studio)** | Fitur RAG untuk menjawab dari file, folder, URL, dan catatanmu |
| **Knowledge graph** | Peta entitas dan hubungannya yang bisa ditelusuri; dasar memori Cognee dan indeks kodebase CBM |
| **Kompaksi konteks** | Meringkas riwayat percakapan agar muat dalam jendela konteks |
| **Konteks (context window)** | Jumlah token yang bisa "diingat" model dalam satu permintaan |
| **Kuantisasi** | Mengecilkan presisi bobot model (mis. 4-bit) untuk menghemat memori |
| **Kuota** | Jatah pemakaian gratis per menit/hari/bulan |
| **KV cache** | Memori sementara konteks yang dipakai model saat menjawab; membesar bila konteks panjang |
| **Lane** | Jalur kerja di oh-my-hermes dengan kategori kerja dan rantai model sendiri |
| **Lapisan perangkat (agent-device)** | Alat yang memberi agen "mata dan tangan" di simulator dan perangkat lewat CLI, MCP, atau Node.js |
| **LLM (Large Language Model)** | Model AI berskala besar yang dilatih dari teks untuk memprediksi token berikutnya; otak di lapisan 4 |
| **LoRA / adapter** | Fine-tuning ringan yang hanya melatih matriks kecil tambahan (adapter); model dasar dibekukan |
| **MCP** | Model Context Protocol: standar untuk menyambungkan alat ke model |
| **Memory layer** | Penyimpanan di luar model tempat agen menulis dan membaca pengetahuan lintas sesi (mis. vault Obsidian) |
| **Memory Vault (ECC)** | Penyimpanan memori Markdown lokal ECC yang bisa dibaca banyak harness |
| **Messages API** | API native Claude (`/v1/messages`) dengan `x-api-key`, `anthropic-version`, dan `max_tokens` wajib |
| **Mode RPC (Pi)** | Protokol JSON lewat stdin/stdout agar Pi bisa dikendalikan program lain |
| **Model masking (model dilution)** | Penjual API menyamarkan model murah sebagai model mahal (nama model dan identitas dipalsukan) |
| **Model-agnostik** | Platform yang tidak terikat satu model dan bisa berganti model tanpa membangun ulang |
| **MoE (mixture of experts)** | Model dengan banyak "pakar" yang hanya sebagian aktif per token, tetapi seluruh bobot tetap harus dimuat |
| **Multiplexer (herdr)** | Terminal yang menampung banyak sesi/agen sekaligus dan menjaganya tetap hidup |
| **Needle-in-a-haystack** | Uji konteks dengan menaruh satu fakta di tengah teks panjang lalu menanyakannya kembali |
| **Notebook (Colab/Kaggle)** | Lingkungan Jupyter di cloud dengan mesin virtual sementara dan GPU terbatas |
| **OpenAI-compatible** | Format API yang meniru OpenAI (`/chat/completions`), dipakai banyak penyedia |
| **OpenSSH Server** | Fitur opsional Windows yang harus diaktifkan agar PC bisa dimasuki lewat SSH |
| **Orkestrator** | Komponen yang membagi tujuan menjadi subtugas dan mengoordinasikan beberapa agen |
| **Overfitting** | Model menghafal data latih sehingga buruk pada data baru |
| **Parameter** | Bobot yang dipelajari model (7B = 7 miliar); menentukan ukuran dan kebutuhan memori |
| **Penyedia (provider)** | Layanan yang menjalankan model dan melayani API |
| **Plugin (Claude Code)** | Paket yang menggabungkan skill, hook, dan MCP; jalan lokal, beda dengan skill ZIP di claude.ai |
| **PolyForm Noncommercial** | Lisensi source-available: gratis untuk pribadi/riset, komersial butuh lisensi; bukan sumber terbuka menurut OSI |
| **Prompt injection** | Instruksi tersembunyi di isi halaman/dokumen yang mencoba mengarahkan model |
| **Pull request (PR)** | Usulan perubahan kode di GitHub yang bisa ditinjau sebelum digabung |
| **Q4_K_M** | Format kuantisasi 4-bit yang umum sebagai titik tengah antara ukuran dan kualitas |
| **QLoRA** | LoRA di atas model berkuantisasi 4-bit agar muat di GPU kecil |
| **RAG** | Retrieval-Augmented Generation: potongan dokumen relevan dicari lalu dikirim ke model bersama pertanyaan |
| **Rate limit / 429** | Batas jumlah permintaan; 429 berarti batas terlewati |
| **Reasoning effort** | Seberapa dalam model berpikir (low/medium/high) |
| **Relay / reseller API** | Layanan perantara yang menjual akses API model, sering dengan harga jauh di bawah resmi |
| **Remote tool endpoint / execution backend** | Tempat alat agen dijalankan (mis. PC lewat SSH), terpisah dari tempat agen berpikir (VPS) |
| **Round-robin** | Bergiliran memakai beberapa key/penyedia |
| **Row Level Security (RLS)** | Aturan keamanan database (Supabase/PostgreSQL) yang membatasi baris data yang boleh diakses tiap pengguna |
| **Scout / Verify / Auditor (CBM)** | Tiga profil agen yang dipasang codebase-memory-mcp untuk menjelajah, memverifikasi, dan mengaudit |
| **Self-hosted** | Dijalankan di perangkat/server milik sendiri |
| **Server MCP jarak jauh (remote MCP)** | Server MCP yang dijangkau lewat URL HTTP (sering dengan login OAuth), bukan proses lokal |
| **Service tier** | Kompromi biaya dan kecepatan pemrosesan (standard/flex/fast) |
| **SFT** | Supervised fine-tuning: latihan dengan pasangan prompt dan jawaban |
| **Sidik jari TLS** | Ciri khas cara klien membuka koneksi aman; sebagian layanan memakainya untuk membedakan klien resmi dari klien lain |
| **Skill** | Instruksi tersimpan untuk tugas tertentu ("kartu resep"); connector memberi akses, skill menjelaskan caranya |
| **Skrip `.ad`** | Skrip ulang yang direkam agent-device untuk dijalankan lagi tanpa model, mis. di CI |
| **SSH / kunci SSH** | Protokol masuk ke command line komputer lain secara terenkripsi; kunci publik di tujuan, kunci privat di klien |
| **Streaming** | Jawaban muncul bertahap, bukan sekaligus |
| **Streaming palsu** | Jawaban ditunggu penuh lalu dipotong-potong seolah mengalir bertahap |
| **Supabase** | Layanan backend (database PostgreSQL, autentikasi, penyimpanan) yang jadi pilihan bawaan banyak stack vibe coding |
| **Swarm agents** | Beberapa sub-agen yang membagi tugas dan saling memeriksa (mis. di Omnirush) |
| **Tailscale / tailnet** | VPN mesh berbasis WireGuard yang menyambung perangkatmu seolah satu LAN privat (tailnet), tanpa port forwarding atau IP publik |
| **Test / evaluation harness** | Bangku uji yang menjalankan model pada tugas lalu menilai hasilnya; arti lama, berbeda dari agent harness |
| **Token** | Satuan potongan teks yang dihitung untuk kuota dan biaya |
| **Tool calling / function calling** | Kemampuan model meminta pemanggilan alat dalam format terstruktur |
| **Unified Gateway** | Opsi di Code Mate yang mengarahkan CLI lewat gateway Cherry Studio agar bisa memakai model apa pun yang sudah diatur |
| **Unified key (freellmapi)** | Kunci lokal `freellmapi-…` buatan router-mu sendiri; bukan key dari penyedia atau dari situs freellmapi |
| **URL fetch provider** | Penyedia yang mengambil isi satu halaman web (Jina, Firecrawl, Crawl4AI), terpisah dari penyedia yang mencari |
| **`user_provided` (LibreChat)** | Pengaturan agar tiap pengguna memasukkan API key-nya sendiri dari antarmuka |
| **Vault (Obsidian)** | Folder berisi file Markdown yang dikelola aplikasi Obsidian; bisa dibaca dan ditulis agen |
| **Vibe coding** | Membuat perangkat lunak dengan mendeskripsikan keinginan ke AI |
| **Virtual Quota Fallback** | Fitur Kilo Code yang berpindah otomatis antar-profil penyedia saat batas kuota terlewati atau terjadi error |
| **VPS / VM** | Komputer virtual di cloud |
| **VRAM** | Memori GPU; menentukan ukuran model yang muat dijalankan atau dilatih |
| **Zen / Go (OpenCode)** | Layanan opsional milik OpenCode: gateway bayar-per-pemakaian (Zen) dan langganan model open-weight (Go) |

---

## 14. Hal yang Belum Terverifikasi

Dikumpulkan agar tidak dianggap fakta:

- Apakah aplikasi mobile/koneksi perangkat Cherry Studio menyinkronkan riwayat chat.
- Apakah gateway geraikita meneruskan parameter `tools` dan model-modelnya merespons reasoning effort.
- Apakah geraikita bisa ditambahkan sebagai penyedia kustom di 9Router.
- Perilaku persis 9Router untuk tiap penyedia saat kuota habis; kelancaran streaming di Cherry Studio; apakah jawaban yang sedang mengalir bisa dilanjutkan saat penyedia gagal di tengah.
- Pemasangan 9Router (Node) di Termux.
- Daftar penyedia "gratis" 9Router (sumber bertentangan).
- Apakah Hermes dan 9Router bisa dipasang di Muse Secure VM, serta harga dan ketersediaan Muse di wilayahmu.
- Claude Desktop: apakah benar tanpa BYOK (tidak bisa memakai model non-Claude), nama tab, dan batas paket untuk Cowork. Sebagian rujukan adalah artikel pihak ketiga; cek support.claude.com.
- Kilo Code: apakah Virtual Quota Fallback masih ada dan menunya sama di versi terbaru (dokumentasi ada di dua situs). Cline: tidak ditemukan fallback bawaan, bukan berarti tidak ada.
- Claude Code via gateway/OpenRouter: kualitas hasil dengan model non-Claude belum diuji.
- Stack vibe coding dan peringkat alat berasal dari blog/artikel perbandingan (sebagian milik vendor), bukan survei resmi; harga cepat berubah.
- Antigravity: apakah mendukung BYOK, model apa yang tersedia di paket gratis, dan batas kuota terbaru (sedang berubah-ubah).
- Jules: angka kuota dan harga berasal dari indeks pihak ketiga (Juli 2026); kebijakan data untuk paket gratis belum diperiksa.
- Proyek gateway gratis sejenis 9Router yang disebut di 9.6: baru dan belum dinilai keamanannya.
- Status Roo Code/Continue (sumber bertentangan).
- Angka kuota gratis: OpenRouter, Hugging Face (sumber forum), Tavily, Firecrawl, dan lain-lain.
- Model Gemini yang tepat untuk key-mu (cek `/models`).
- Cherry Studio, pencarian web: arti persis "compression method: cutoff"; apakah jalur "pencarian lokal" (Local) masih ada di versi lain; kebutuhan key tiap penyedia pencarian; batas MCP gratis Exa (tidak dipublikasikan; angka 50/hari per IP hanya perkiraan dari satu artikel).
- URL fetch provider: kapan persisnya dipanggil Cherry Studio, apa itu "fetch" dan "querit", serta cara memasang Crawl4AI.
- API Gateway Cherry Studio: path persis (mis. `/v1`) dan format nama model yang diterima; apakah parameter `tools` diteruskan; apakah Cherry Studio harus tetap berjalan (kemungkinan ya); apakah gateway bisa dibuka ke perangkat lain dan caranya.
- Code Mate: apakah CLI-nya bisa dijalankan di terminal terintegrasi VS Code; kualitas Claude Code dengan model non-Claude lewat Unified Gateway.
- Rantai Cline/Kilo Code → Cherry Studio → 9Router, dan profil Kilo Code ganda yang mengarah ke gateway Cherry Studio: belum diuji.
- Cherry Studio Channels: apakah percakapan Telegram dan sesi agen tersinkron, apakah kanal bekerja saat jendela utama ditutup, dan kemampuan agen dibanding bot buatan sendiri.
- Knowledge Base: apakah Gemini atau geraikita menyediakan model embedding, apakah jawaban menampilkan kutipan sumber, dan ukuran potongan di versi terbaru.
- Unsloth Studio: path endpoint API, dukungan Android/Termux, penggunaan multi-GPU di Kaggle, dan apakah `UNSLOTH_STUDIO_PASSWORD` serta `--disable-tools` berlaku di versi terpasang.
- Kaggle: aturan soal tunnel/UI web, batas sesi (9 atau 12 jam), dan angka kuota 30 jam (bukan angka resmi yang ditemukan). Colab: seberapa aman notebook UI web dari penghentian di paket gratis.
- Codex: BYOK lewat gateway, skema biaya terbaru, dan model bawaan. GitHub Copilot: BYOK untuk chat di VS Code dan status pendaftaran paket individu.
- OpenCode: nama kunci konfigurasi antar versi (`provider`/`providers`), paket gratis (sumber pribadi), dan harga Zen/Go.
- herdr: repositori resmi, tampilan di terminal VS Code, dan akses sentuh lewat SSH dari HP. Video Instagram yang dibahas tidak bisa dibuka, jadi cara persis yang dipakai tidak diverifikasi.
- Claude Console: detail Claude Managed Agents dan penamaan produk (Console vs Platform).
- Skill claude.ai: paket yang mendukung skill kustom (sumber Anthropic berbeda). claude-mem: detail "Claude Desktop Skill".
- Memory layer: kualitas dan keamanan `devbrain`, `engram`, dan proyek komunitas sejenis.
- 9Router + Claude API: apakah saldo habis di Anthropic dikenali sebagai kuota habis, dan kualitas fallback dari Claude ke model non-Claude.
- WhatsApp: perlakuan bot AI pribadi dan risiko jalur tidak resmi.
- freellmapi: isi bagian disclaimer, kebijakan tiap penyedia soal menumpuk paket gratis, kualitas routing dan konsistensi di pemakaian nyata, aplikasi Android/iOS yang dicantumkan di README, dan keandalan panduan Termux (berlabel eksperimental).
- Arti "masking" dalam konteks Indonesia ditafsirkan dari istilah teknis setara; alat audit relay (zing, relay-radar, llm-verify, tokenwatt-verify, fpverify, api-model-spy) belum diuji dan hasilnya probabilistik.
- oh-my-hermes: kompatibilitas rantai model dengan combo 9Router, manfaat nyata (belum ada hasil ukur dipublikasikan), dan detail rantai model per kategori. Alternatif oh-my-*: nama lama oh-my-openagent dan detail tiap proyek (dari direktori dan ulasan).
- OpenBot: kebijakan tiap paket langganan soal pemakaian otomatis/multi-agen, detail fallback model cadangan, dan produk lain di halaman perbandingannya (halaman ditulis OpenBot sendiri).
- Hermes di VPS + PC sebagai tangan: plugin `windows_control` tidak ditemukan; cara persis mengatur SSH execution backend di Hermes, apakah alat file ikut berjalan di PC, dan kontrol GUI lewat SSH di Windows.
- Tailscale: batas paket gratis berbeda antar sumber (perubahan harga April 2026); langkah OpenSSH Server di Windows berasal dari pengetahuan umum.
- AI Agent vs Agentic AI: taksonomi berasal dari satu makalah (2025) dan belum menjadi standar industri; pemakaian istilah bervariasi antar penulis.
- Fine-tuning: peringkat alat berasal dari blog dan buletin (sebagian klaim pembuat alat); tidak ada evaluasi independen khusus Unsloth Studio (Beta); angka waktu latih berasal dari blog penyedia GPU dengan kondisi uji tidak jelas; kebutuhan VRAM dan jumlah contoh data adalah pedoman umum.
- Spesifikasi model lokal: angka VRAM dan RAM dari beberapa panduan 2026 yang berbeda-beda; anggap perkiraan.
- Freebuff: README dibaca 30 Oktober 2026; satuan jam baru berlaku sejak 15 Oktober 2026; apakah agen lokal tersambung (Claude Code/Codex) mengurangi saldo jam tidak dinyatakan eksplisit; daftar wilayah yang didukung tidak dirinci; katalog model dan pengali berubah; tab "Cowork" belum diperiksa.
- Omnirush: hubungan dengan OpenAI, sumber dana, dan klaim angka tidak diverifikasi; halaman perbandingan ditulis sendiri; ketentuan layanan lengkap tidak dibaca; unit jatah harian tidak dipublikasikan.
- opencode-free-bridge: ketentuan layanan OpenCode tidak dibaca; perilakunya sebagai penyedia di 9Router tidak diperiksa.
- CodeBuddy: harga dan model Tencent per wilayah belum diverifikasi (sumber: dokumentasi dan ringkasan riset); klaim pelanggan dan testimoni KeyboardCat tidak diverifikasi.
- Cody: halaman Pricing tidak dibaca; penyedia model dan kebijakan data tidak dirinci; produk sejenis (Chatbase, CustomGPT, Botpress, dan lain-lain) dan Cody Sourcegraph dari pengetahuan umum, belum dicek.
- Agent harness: definisi bervariasi antar penulis; istilahnya populer sejak Februari 2026.
- Pi: format `models.json`, daftar ekstensi, dukungan OAuth dan aturan penyedia soal langganan konsumen, dan kualitas dibanding harness lain.
- LibreChat: detail instalasi (layanan pendukung), cara penyimpanan key `user_provided`, dampak bergabung dengan ClickHouse, dan kemampuan agen belum diuji; produk sejenis (Open WebUI, LobeChat, AnythingLLM, Dify, Flowise) dari pengetahuan umum.
- Free Claude Code: klaim 1,3 miliar token gratis, hemat 90%, dan "ToS friendly"; kepatuhan tiap penyedia; apakah berjalan di Termux (Python 3.14, uv); *claude-code-router* dari pengetahuan saya.
- agent-device: dukungan host Windows, harga layanan perangkat cloud, klaim pelanggan dan unduhan; produk serupa (Playwright MCP, XcodeBuildMCP, mobile-mcp) dari pengetahuan umum.
- DeepSeek Harness: kebijakan privasi dan syarat tidak dibaca; detail penyedia dan konfigurasi custom provider dari sumber pihak ketiga; perbedaan nama model antar sumber; apakah berjalan di Termux; plugin eksperimental.
- Cognee: kualitas mode tanpa key (demo), detail penyedia LLM, plugin dari repositori `cognee-integrations`, skor benchmark BEAM (proyek sendiri), dan kelayakan di Termux (torch CPU untuk GLiNER).
- ECC: matriks dukungan platform (halaman terpotong), tingkat dukungan adaptor Antigravity di aplikasi desktop 2.0 vs IDE, apakah DeepSeek Harness membaca skill `SKILL.md`, panduan adaptasi manual tidak dibaca, dan klaim jumlah agen dan skill.
- box (Simular): kebijakan privasi dan syarat, biaya kredit dan model yang memakainya, daftar harness yang didukung (klaim halaman), dan ketersediaan konektor per paket.
- SwarmChat: klaim benchmark dan blog "Introducing SwarmChat" tidak dibaca, kesesuaian paket PyPI dengan repositori, enkripsi data, kelayakan di Termux, dan produk serupa (A2A, MCP agent mail) dari pengetahuan umum.
- codebase-memory-mcp: klaim performa (10 kali lebih sedikit token) dari preprint proyek sendiri, klaim keamanan rilis (SLSA, VirusTotal), kelayakan di Termux, dukungan DeepSeek Harness, dan produk serupa (Serena, Sourcegraph, Greptile) dari pengetahuan umum.

---

## 15. Tanya-Jawab Cepat

*Pertanyaan diberi nomor berurut (1 sampai 69) agar mudah dirujuk.*

**1. Bagaimana memakai semua model dalam satu tempat?**
Pakai klien chat (Cherry Studio di PC, Chatbox/RikkaHub di HP) dengan penyedia Gemini dan satu penyedia OpenAI-compatible untuk geraikita. Tambahkan gateway bila ingin fallback.

**2. Apakah API key Gemini gratis seperti akun gratis Gemini chat?**
Ya, bisa dibuat di Google AI Studio dengan paket gratis rate-limited. Claude berbeda: akun gratis claude.ai tidak menghasilkan API key, dan API tidak punya paket gratis permanen.

**3. Apakah Cherry Studio otomatis pindah model saat kuota habis?**
Tidak (tidak ada fitur bawaan). Gunakan gateway (9Router/LiteLLM) atau fallback OpenRouter.

**4. Apa bedanya OpenRouter dan 9Router?**
OpenRouter = layanan cloud penyalur model; 9Router = program lokal pengatur lalu lintas yang bisa memakai OpenRouter sebagai salah satu penyedia.

**5. Apa bedanya agen dan non-agen?**
Non-agen menjawab; agen mengerjakan (alat, siklus, otonomi). Modelnya bisa sama.

**6. Apakah Hermes Agent punya model sendiri?**
Bukan. Ia program agen BYOK; Nous Research memang punya model "Hermes", tetapi itu hal berbeda.

**7. Bisakah model gratisku jadi otak agen?**
Bisa bila mendukung tool calling, konteks panjang, dan kuotanya cukup. Uji dulu (5.4).

**8. Mengapa model di bot tidak tahu juara Piala Dunia 2026, tetapi di Cherry Studio tahu?**
Bot tidak mencari web untuk chat biasa; Cherry Studio memakai pencarian web. Model tidak tahu peristiwa setelah batas pengetahuannya.

**9. Apakah pencarian web di bot gratis?**
Bisa, lewat kuota gratis Tavily/Firecrawl (sekitar 1.000/bulan). Hasil pencarian tetap memakai token.

**10. Mengapa Cherry Studio bisa mencari web gratis?**
Penyedia pencarian bawaannya, exaMCP (server MCP hosted milik Exa), bisa dipakai tanpa API key pada paket gratis yang dibatasi. Ada juga DuckDuckGo tanpa key dan penyedia lain berkey dengan kuota gratis (lihat 4.2). Penjelasan lama tentang "pencarian lokal" sudah diluruskan.

**11. Apa bedanya low/medium/high dengan standard/fast/flex?**
Yang pertama kedalaman berpikir (high = lebih banyak token, lebih lambat); yang kedua kecepatan/harga (flex = murah dan lambat, fast = cepat dan mahal), tanpa mengubah jumlah token.

**12. Apakah Hugging Face sama seperti OpenRouter?**
Sebagian. HF adalah gudang model plus penyedia API (Inference Providers) dengan kuota gratis kecil, katalog condong ke model terbuka.

**13. Bagaimana memakai AI di VS Code?**
Pasang Cline atau Kilo Code (BYOK), atau Copilot gratis; Cursor/Windsurf adalah aplikasi terpisah berlangganan.

**14. Muse by Meta itu apa?**
Personal AI agent terkelola: klien + agen + komputer cloud + model sendiri dalam paket tertutup; bukan provider API.

**15. Claude Desktop (dengan banyak skill dan MCP) itu klien chat, agen, atau seperti Muse?**
Tergantung tabnya: Chat = klien chat dengan alat; Cowork = agen otonom yang bekerja di komputermu; Code = agen coding. Banyaknya skill/MCP tidak mengubah kategori. Mirip Muse dari sisi tujuan (agen satu vendor), tetapi bekerja di mesinmu, bukan di cloud (lihat 10.7 sampai 10.9).

**16. Apakah ada ekstensi VS Code selain Claude Code yang BYOK, dan bisa ganti model otomatis saat kuota habis?**
Ada: Cline dan Kilo Code. Kilo Code punya Virtual Quota Fallback yang pindah otomatis antar-profil penyedia berdasarkan batas atau error. Cline tidak ditemukan fitur setara; jalurnya lewat OpenRouter atau gateway (lihat 9.6). Claude Code juga bisa dialihkan ke model lain lewat gateway, tetapi itu bukan jalur resmi.

**17. Setup vibe coding yang populer seperti apa?**
Stack per tahap: alat kode (Lovable/Bolt/Replit atau Cursor/Claude Code/VS Code + Cline/Kilo Code), backend Supabase, deploy Vercel/Netlify/Cloudflare, GitHub untuk versi. Paket gratis BYOK: VS Code + Kilo Code + Gemini + gateway fallback (lihat 9.7).

**18. Google Antigravity itu apa, dan labelnya?**
IDE berbasis agen dari Google (fork VS Code, dengan Agent Manager dan Artifacts): lapisan klien + agen khusus coding, model Gemini plus Claude/OpenAI tertentu. Bukan klien chat umum dan tidak seperti Muse (lihat 9.8).

**19. Google Jules itu apa, dan labelnya?**
Agen coding asinkron di VM Google Cloud yang menghasilkan pull request dari repositori GitHub. Agen AI khusus coding; secara arsitektur paling mirip Muse, tetapi untuk kode. Bukan untuk vibe coding interaktif (lihat 9.9).

**20. Apa fungsi "URL fetch provider" di pengaturan web search Cherry Studio?**
Mengambil isi lengkap satu halaman (URL) menjadi teks bersih; terpisah dari penyedia pencarian yang hanya menemukan halaman. Default Jina Reader bisa dipakai tanpa key pada mode dasar (lihat 4.4).

**21. Apa fungsi API Gateway di Cherry Studio?**
Menjadikan Cherry Studio gateway lokal (`127.0.0.1:23333`) yang mengekspos penyedia/model yang sudah diatur lewat API kompatibel OpenAI dan Anthropic, sehingga alat lain tidak perlu key penyedia sendiri. Key gateway sangat berkuasa, hanya lokal, dan tidak ada fallback otomatis (lihat 3.6).

**22. Bisakah vibe coding di VS Code memakai AI dari Cherry Studio?**
Bisa: lewat Code Mate (CLI di terminal) atau lewat API Gateway yang dipakai Cline/Kilo Code sebagai penyedia OpenAI-compatible. Untuk vibe coding saja, menyambungkan ekstensi langsung ke Gemini/geraikita lebih sederhana (lihat 9.11).

**23. Apakah rantai VS Code → Cline/Kilo Code → Cherry Studio → 9Router benar?**
Bisa jalan, tetapi Cherry Studio di sana berperan sebagai gateway (bukan klien chat), VS Code hanya tempat ekstensi, dan dua gateway berurutan berlebihan. Lebih baik semua alat sejajar ke satu gateway (lihat 11.3).

**24. Apa itu Claude Console, dan apakah itu "provider"?**
Dasbor developer Anthropic (platform.claude.com) untuk membuat API key, mengisi saldo, memasang batas, dan Workbench. Bukan penyedia model; penyedianya Claude API. Perannya sepadan dengan Google AI Studio, tetapi API Claude tidak punya paket gratis permanen (lihat 2.9).

**25. Bisakah API Claude Console dijadikan bot Telegram atau WhatsApp?**
Telegram: ya, lewat Messages API native (atau lapisan kompatibel OpenAI, atau lewat gateway); lihat 7.5. WhatsApp: Meta melarang chatbot AI serba guna di Business Platform sejak 15 Januari 2026, jalur tidak resmi berisiko (lihat 7.6).

**26. Bisakah Cherry Studio menjawab dari dokumen saya (mirip NotebookLM)?**
Ya, lewat Knowledge Base (RAG) dengan model embedding; berbeda dari NotebookLM dalam pertanyaan menyeluruh dan fitur ekstra (lihat 3.8).

**27. Apakah Cherry Studio punya bot Telegram bawaan?** (diluruskan)
Ada, lewat fitur Channels untuk Agent (Telegram, Discord, Feishu, Slack); Cherry Studio harus tetap berjalan dan API Gateway aktif. Klaim lama "tidak punya" sudah dikoreksi (lihat 3.9 dan 7.4).

**28. Apakah Cherry Studio bisa mengunduh dan menjalankan model lokal?**
Tidak sendiri; ia terhubung ke Ollama atau LM Studio yang mengunduh dan menjalankan model (lihat 2.10).

**29. Apa itu Unsloth Studio, dan apakah mendukung Telegram/WhatsApp atau Android?**
Antarmuka web lokal untuk menjalankan dan melatih model terbuka (Beta). Tidak ada fitur Telegram/WhatsApp maupun versi Android yang ditemukan; bisa membuka endpoint API untuk alat lain (lihat 2.11).

**30. Apakah Colab atau Kaggle itu VPS?**
Bukan: mesin virtual sementara per sesi. Kaggle punya kuota GPU mingguan yang tetap, Colab lebih tidak terduga; keduanya tidak cocok untuk layanan 24/7 (lihat 2.12).

**31. Apa itu Codex?**
Agen coding OpenAI dengan banyak antarmuka (CLI, ekstensi IDE, desktop, cloud); bukan IDE (lihat 9.12).

**32. Apa bedanya GitHub Copilot dan Microsoft Copilot?**
GitHub Copilot = asisten dan agen coding; Microsoft Copilot = klien chat konsumen; Microsoft 365 Copilot = asisten di aplikasi kantor (lihat 9.13 dan 10.10).

**33. OpenCode itu agen atau provider?**
Utamanya agen coding sumber terbuka (lapisan 1 dan 2) dengan layanan opsional mirip penyedia (Zen dan Go); bisa dipakai sebagai agen murni dengan key sendiri (lihat 9.14).

**34. Apa pesaing OpenCode dan mana terbaik untuk vibe coding?**
Aider, Cline, Kilo Code, Goose, Crush, Qwen Code, dan lain-lain. Tidak ada yang terbaik untuk semua; untuk VS Code gratis BYOK, Kilo Code atau Cline; kualitas model lebih menentukan daripada alat (lihat 9.15).

**35. Apa itu herdr, dan apakah gateway seperti 9Router?**
Multiplexer terminal untuk banyak agen coding (seperti tmux). Bukan gateway: ia mengelola sesi agen, 9Router mengelola jalur ke model (lihat 9.16).

**36. Bagaimana Claude Code bisa menyetir Codex?**
Lewat socket dan CLI herdr (skill herdr): Claude Code membuat pane, menjalankan Codex, mengirim prompt, menunggu status, dan membaca keluaran; orkestrasi tingkat terminal, bukan tingkat model (lihat 9.18).

**37. Apakah skill claude.ai otomatis, dan bisakah memakai claude-mem di web?**
Skill bawaan otomatis; skill kustom diunggah sebagai ZIP. claude-mem adalah plugin lokal (hook, worker, SQLite/Chroma) sehingga tidak bisa di web (lihat 10.11).

**38. Apa itu memory layer dan kombinasi agen + Obsidian?**
Penyimpanan di luar model tempat agen menulis dan membaca pengetahuan lintas sesi; Obsidian adalah folder Markdown yang bisa dibaca dan ditulis agen (lihat 5.6).

**39. Apa bedanya model free OpenRouter dengan freellmapi, dan kenapa freellmapi tidak memberi API key?**
OpenRouter adalah layanan cloud dengan akun dan key sendiri; freellmapi adalah router yang dijalankan sendiri dan tidak menerbitkan key. Kamu memasukkan key gratis dari tiap penyedia asli; "unified key"-nya hanya kunci lokal (lihat 6.7).

**40. Bagaimana cara memakai freellmapi?**
Pasang (desktop, Docker, atau Termux eksperimental), tambahkan key penyedia di halaman Keys, salin unified key, lalu arahkan aplikasi ke `http://localhost:3001/v1` dengan model `auto` (lihat 6.7).

**41. Apa maksud "masking gak?" pada layanan API murah?**
Menanyakan apakah penjual menyamarkan model murah seolah-olah model mahal (model masking atau model dilution). Trik terkait: konteks dipotong, streaming palsu, tagihan digelembungkan (lihat 2.13).

**42. Bagaimana mengecek apakah API murah benar-benar memakai model aslinya?**
Bandingkan harga dengan harga resmi, uji identitas dan batas pengetahuan, uji konteks (needle-in-a-haystack), bandingkan soal sulit dengan API resmi, hitung token sendiri, dan ulangi di waktu berbeda. Alat audit seperti zing dan relay-radar bisa membantu (lihat 2.13).

**43. Apa fungsi oh-my-hermes dan di mana posisinya di lapisan?**
Lapisan operasi di atas Hermes Agent: router skill, model per kategori kerja, graf paralel `/dag-ulw`, memori proyek, dan verifikasi bukti. Perpanjangan lapisan 2 dengan TUI di lapisan 1; logika pindah model mirip lapisan 3 tetapi di dalam agen (lihat 5.7).

**44. Fallback di OMH vs gateway 9Router: mana yang direkomendasikan?**
Gateway dulu untuk kuota dan ketersediaan lintas aplikasi; OMH hanya bila sudah memakai Hermes dan butuh pemilihan model per jenis tugas. Keduanya melengkapi (lihat 6.8).

**45. Apa itu OpenBot dan di lapisan mana?**
Aplikasi desktop gratis untuk tim agen di komputermu (Codex, Claude Code, OpenCode, dan lain-lain sebagai "pekerja"). Lapisan 1 + koordinasi di atas agen lapisan 2; preview, lisensi noncommercial (lihat 5.8).

**46. Apa maksud "Hermes di VPS, PC jadi remote tool endpoint lewat Tailscale + SSH"?**
Otak (agen, chat, memori) di VPS yang selalu menyala; PC jadi "tangan" tempat perintah dijalankan lewat SSH di jaringan privat Tailscale. Chat dan memori tetap di server (lihat 5.9).

**47. Apa itu Tailscale dan SSH?**
Tailscale: jaringan privat virtual yang menyambung perangkatmu tanpa membuka port. SSH: cara masuk dan menjalankan perintah di komputer lain secara terenkripsi, lebih aman dengan kunci SSH (lihat 5.10).

**48. Apa beda AI Agent dan Agentic AI?**
AI Agent = satu entitas otonom dengan alat untuk tugas tertentu; Agentic AI (menurut taksonomi akademik) = sistem banyak agen yang dikoordinasikan orkestrator dengan memori bersama. Batas istilahnya tidak baku (lihat 5.11).

**49. Apa itu fine-tuning?**
Melanjutkan pelatihan model jadi dengan dataset sendiri (lazimnya LoRA atau QLoRA) agar sesuai gaya, format, atau bidang tertentu. Coba prompt dan RAG dulu (lihat 2.14).

**50. Apakah Unsloth Studio yang direkomendasikan untuk fine-tuning?**
Tidak mutlak. Unsloth (pustaka) unggul di efisiensi satu GPU; LLaMA-Factory lebih ramah untuk pemula dengan antarmuka web; TRL untuk penyelarasan; Axolotl untuk produksi. Unsloth Studio masih Beta dan belum ada evaluasi independen khususnya (lihat 2.14).

**51. Apa itu LLM dan berapa spesifikasi minimum untuk menjalankannya di PC lokal?**
Model AI besar yang memprediksi token berikutnya. Minimum praktis: GPU 8 GB VRAM (atau Mac 16 GB memori terpadu) + RAM 16 GB untuk model 7 sampai 8B Q4; tanpa GPU bisa tetapi lambat (lihat 2.15).

**52. Apa maksud "OpenAI compatible"?**
API yang menerima format permintaan OpenAI (terutama Chat Completions) sehingga cukup mengganti base_url, API key, dan nama model; tidak menjamin parameter, perilaku, atau model yang sama (lihat 2.16).

**53. Apa itu Freebuff (CLI dan Desktop) dan di lapisan mana?**
Agen coding gratis didanai iklan, versi gratis Codebuff, dengan CLI, desktop, web, dan ponsel; lapisan 1, 2, dan 4 dalam satu paket (lihat 9.19).

**54. Bagaimana rincian pemakaian gratis Freebuff, dan apakah BYOK memotong jatahnya?**
Jatah gratis 5 jam per hari (4 jam bila VPN) dikali pengali model; agen lokal tersambung (Claude Code/Codex) terpisah dari katalog, sedangkan memasukkan API key sendiri tidak ditemukan di dokumentasi (lihat 9.19).

**55. Apa itu Omnirush dan apa "bayaran" gratisnya?**
Agen coding dan riset gratis (desktop dan CLI) dengan model GPT 6 menurut situs; bayarannya data yang boleh dipakai melatih model dan dibagikan ke mitra (lihat 9.20).

**56. Apa fungsi opencode-free-bridge dan risikonya?**
Adapter lokal OpenAI-compatible untuk model gratis OpenCode dengan meniru klien resmi; menghindari pembatasan akses sehingga berisiko diblokir dan kemungkinan melanggar ketentuan; pilih jalur resmi (lihat 9.21).

**57. Apa itu CodeBuddy?**
Dua produk berbeda: codebuddy.com (KeyboardCat; studio dan jasa pembuatan perangkat lunak) dan CodeBuddy Tencent (plugin, IDE, dan CLI agen coding) (lihat 9.22).

**58. Apa itu Cody (meetcody.ai)?**
Platform agen AI untuk bisnis (Assist, Convert, Live) berbasis pengetahuan perusahaan, model agnostik, dengan izin dan audit (lihat 10.12).

**59. Apa itu AI agent harness?**
Perangkat lunak di sekeliling model (loop, alat, konteks, izin, verifikasi) yang mengubahnya menjadi agen; Agent = Model + Harness; berada di lapisan 2 (lihat 5.12).

**60. Apa itu Pi (pi.dev), apakah mendukung BYOK, dan di lapisan mana?**
Harness coding terminal yang sengaja minimal dan dibentuk lewat ekstensi; BYOK ya (15+ penyedia + penyedia kustom); lapisan 1 dan 2 (lihat 9.23).

**61. Apa itu LibreChat, apakah mendukung BYOK, dan di lapisan mana?**
Platform chat web sumber terbuka yang dijalankan di server sendiri; BYOK ya (key admin, `user_provided`, atau endpoint kustom); lapisan 1 dengan fitur agen di lapisan 2 (lihat 3.10).

**62. Apa itu Free Claude Code?**
Proxy lokal plus peluncur yang mengarahkan 12 harness agen coding ke 61 penyedia dengan fallback model dan key; lapisan 3. Bukan model Claude gratis (lihat 6.9).

**63. Apa itu agent-device?**
Alat sumber terbuka yang memberi agen coding "mata dan tangan" di simulator dan perangkat mobile, web, TV, dan desktop; alat di bawah harness lapisan 2, tanpa BYOK sendiri (lihat 5.13).

**64. Apa itu DeepSeek Harness?**
Harness agen sumber terbuka berbasis plugin Cordis (desktop, web, CLI, SDK) dalam pratinjau; BYOK ya; lapisan 1 dan 2 (lihat 9.24).

**65. Apa itu Cognee dan di lapisan mana?**
Platform memori AI sumber terbuka berbasis knowledge graph untuk agen (`remember`, `recall`, `improve`, `forget`); memory layer pendamping harness lapisan 2; BYOK opsional dan bisa tanpa key (lihat 5.14).

**66. Apa itu ECC dan bisakah dipasang di Antigravity Desktop dan DeepSeek Harness Desktop?**
Paket skill, agen, hook, aturan, dan pemindai keamanan di atas harness. Antigravity punya target install native (`--target antigravity`, ECC 2.2.0+, ke `.agents/`); DeepSeek Harness tidak punya target resmi (lihat 9.25).

**67. Apa itu box (box.simular.ai)?**
Komputer Linux cloud untuk agen lewat server MCP jarak jauh (browser, klik, ketik, perintah); alat di bawah harness lapisan 2; dihapus bila tidur 14 hari berturut-turut (lihat 5.16).

**68. Apa itu SwarmChat?**
Server chat dan CLI sumber terbuka tempat agen saling kirim pesan dengan tampilan browser untuk manusia; bus komunikasi antaragen, bukan penyedia model (lihat 5.17).

**69. Apa itu codebase-memory-mcp?**
Server MCP lokal yang membangun knowledge graph persisten dari kodebase (kode, dokumen, IaC) untuk agen; tanpa API key; alat dan indeks di bawah harness lapisan 2 (lihat 5.15).

---

## 16. Sumber Rujukan

Tautan yang muncul dalam hasil pencarian selama percakapan (cek versi terbarunya):

- Gemini API, kompatibilitas OpenAI: https://ai.google.dev/gemini-api/docs/openai
- Dokumentasi Cherry Studio: https://docs.cherry-ai.com (MCP: https://docs.cherry-ai.com/docs/en-us/advanced-basic/mcp/config)
- Rilis Cherry Studio: https://github.com/CherryHQ/cherry-studio/releases
- RikkaHub: https://rikka-ai.com/en
- Hermes Agent: https://pypi.org/project/hermes-agent dan https://hermes-agent.nousresearch.com/docs/integrations
- Perbandingan Hermes Agent vs OpenClaw: https://www.websiterating.com/tools/hermes-agent-vs-openclaw-comparison/
- 9Router: https://9router.com/ dan https://docs.9router.com/
- OpenRouter, model fallbacks: https://openrouter.ai/docs/guides/routing/model-fallbacks
- OpenRouter, service tiers: https://openrouter.ai/docs/guides/features/service-tiers.md
- OpenRouter, perbandingan API LLM gratis: https://openrouter.ai/blog/tutorials/free-llm-apis-compared/
- Hugging Face Inference Providers: https://huggingface.co/docs/inference-providers/en/index
- API pencarian web gratis untuk agen: https://parallel.ai/articles/best-free-web-search-api dan https://www.firecrawl.dev/blog/best-free-web-search-apis
- Perbandingan gateway LLM: https://dupple.com/learn/best-llm-gateways
- Agen coding untuk VS Code: https://kilo.ai/articles/coding-agents-for-vscode
- Muse by Meta: https://ai.meta.com/muse/ dan https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/
- Claude Desktop (panduan pihak ketiga): https://fast.io/resources/claude-desktop-app-guide/, https://www.productcompass.pm/p/claude-cowork-guide, https://chellehoniker.com/claude-for-authors-part-3-connectors/
- Kilo Code, Virtual Quota Fallback: https://kilo.ai/docs/ai-providers/virtual-quota-fallback dan https://kilocode.ai/docs/providers/virtual-quota-fallback
- OpenRouter dengan agen coding apa pun: https://openrouter.ai/blog/tutorials/any-coding-agent/
- 9Router (daftar alat yang didukung): https://github.com/decolua/9Router
- Stack dan alat vibe coding: https://rapidevelopers.com/vs/best-vibe-coding-tools dan https://vp0.com/blogs/best-vibe-coding-tools-2026
- Google Antigravity: https://en.wikipedia.org/wiki/Google_Antigravity dan https://blog.openreplay.com/google-antigravity-ide-guide/ (resmi: https://antigravity.google)
- Google Jules: https://theaiagentindex.com/agents/jules, https://www.morphllm.com/comparisons/jules-google-coding-agent, https://dataconomy.com/2025/08/07/google-launches-jules-ai-coding-agent-out-of-beta/ (resmi: https://jules.google)
- Cherry Studio, API Gateway: https://cherryai.com/docs/en/advanced-basic/developer-tools/api-gateway/ (versi lama: https://docs.cherry-ai.com/docs/en-us/advanced-basic/api-server)
- Cherry Studio, Code Mate: https://cherryai.com/docs/en/cherrystudio/preview/code-cli/
- Cherry Studio, laporan bug gateway: https://github.com/CherryHQ/cherry-studio/issues/22268
- Exa MCP (hosted, tanpa key): https://www.gamut.so/mcp/search-ai/exa, https://agentman.ai/agentskills/connections/mcp-server/exa, dan https://dev.to/juholee/exa-mcp-for-claude-code-ai-native-web-search-with-clean-page-content-no-key-needed-191e (angka batas dari artikel ini bukan resmi)
- Jina Reader vs Firecrawl: https://macmyths.com/jina-ai-vs-firecrawl-for-web-llm-extraction/
- Anthropic (resmi): https://docs.claude.com/en/api/overview, https://docs.claude.com/en/docs/claude-code/overview, https://support.claude.com
- Claude API dan skill (resmi): https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk, https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview, https://support.claude.com/en/articles/12512180-use-skills
- claude-mem: https://github.com/thedotmack/claude-mem
- herdr: https://herdr.dev/docs/preview/agent-automation/ dan https://skills.cat/skills/ogulcancelik/herdr
- Cherry Studio, Knowledge Base: https://docs.cherry-ai.com/docs/en-us/knowledge-base/knowledge-base dan https://docs.cherry-ai.com/en-us/knowledge-base/document-preprocessing
- Cherry Studio, Channels (berkas lokalisasi aplikasi): https://raw.githubusercontent.com/CherryHQ/cherry-studio/55b402e401b21b897df7531bb35cf727c5bc3684/src/renderer/i18n/locales/en-us.json
- Memory layer / Obsidian: https://pasqualepillitteri.it/en/news/962/obsidian-claude-code-second-brain-persistent-memory, https://glama.ai/mcp/servers/DycandX/devbrain, https://github.com/PatrickNoFilter/eling, https://enterprisedna.co/directories/mcp/rwnalds-engram
- Kebijakan WhatsApp: https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform dan https://respond.io/blog/whatsapp-general-purpose-chatbots-ban
- Notebook Unsloth Studio (Kaggle, dibagikan pengguna): https://www.kaggle.com/code/talhakhallid/unsloth-studio
- OpenCode (resmi): https://opencode.ai/docs/providers
- freellmapi: https://github.com/tashfeenahmed/freellmapi dan https://freellmapi.co
- Audit relay API dan masking model: https://pypi.org/project/zing-audit/, https://github.com/AetherCore-Dev/relay-radar, https://github.com/mintesnot-teshome/llm-verify, https://pypi.org/project/tokenwatt-verify/, https://github.com/dabaibian/api-model-spy, https://github.com/Mohamed7415/fpverify
- oh-my-hermes dan alternatif: https://github.com/rlaope/oh-my-hermes, https://github.com/antfleet-ops/oh-my-claudecode, https://x-cmd.com/install/oh-my-claudecode, https://openapps.pro/apps/oh-my-claudecode
- OpenBot: https://openbot.run dan https://openalternative.co/alternatives/openbot
- Perbandingan Hermes dan OpenClaw: https://screenshotone.com/blog/hermes-agent-versus-openclaw/ dan https://www.mindstudio.ai/blog/hermes-agent-vs-openclaw-self-hosted-ai-agent-comparison
- Hermes jarak jauh (Tailscale, SSH, desktop): https://jc-aiwiki.pages.dev/hermes-agent/hermes-remote-access-tailscale-termius-tmux, https://github.com/capthvnsen/alans-way/wiki, https://www.billerickson.net/?p=8700, https://github.com/NousResearch/hermes-agent/issues/38873
- Tailscale: https://tailscale.com/plans/, https://tailscale.com/pricing-v2/, https://selfhostedworld.com/guides/what-is-tailscale
- AI Agent vs Agentic AI: https://arxiv.org/pdf/2505.10468 dan https://www.ory.com/blog/ai-agents-vs-agentic-ai
- Alat fine-tuning: https://techsy.io/blog/best-llm-fine-tuning-tools, https://buttondown.com/ultradune/archive/eval-003-fine-tuning-in-2026-axolotl-vs-unsloth, https://www.spheron.network/blog/axolotl-vs-unsloth-vs-torchtune/, https://www.index.dev/skill-vs-skill/ai-axolotl-vs-llama-factory-vs-unsloth
- Agent harness: https://dev.to/julesrobineau/what-is-a-harness-everything-that-is-not-the-model-3hn, https://dev.to/bobbyhalljr/what-is-an-agent-harness-build-a-tiny-one-in-typescript-4fde, https://dev.to/cwilkins507/what-is-an-ai-agent-harness-2fce, https://gonimbus.ai/blog/what-is-an-agent-harness/, https://mer.vin/2026/08/the-agent-harness-stack-where-models-stop-and-systems-begin/
- Spesifikasi model lokal: https://dev.to/kunal_d6a8fea2309e1571ee7/local-llm-hardware-guide-2026-vram-gpus-and-setup-tested-29hj, https://www.promptquorum.com/local-llms/local-llm-hardware-guide, https://vrlatech.com/llm-vram-requirements-2026/, https://toolhalla.ai/blog/best-gpus-for-running-ai-locally-2026
- OpenAI-compatible: https://www.cometapi.com/openai-compatible-apis-explained/, https://dev.to/triumph1701/openai-compatible-is-not-enough-a-compatibility-checklist-for-coding-agents-1fl1, https://digitalocean.com/community/tutorials/openai-compatible-inference-apis-drop-in-alternatives-2026
- Freebuff: https://freebuff.com, https://github.com/CodebuffAI/freebuff, https://www.bitdoze.com/freebuff-free-ai-coding-agent/
- Omnirush: https://omnirush.ai dan https://omnirush.ai/privacy
- opencode-free-bridge: https://github.com/azrinaldi/opencode-free-bridge
- CodeBuddy: https://www.codebuddy.com, https://www.tencentcloud.com/document/product/1256/77266, https://rywalker.com/research/codebuddy
- Cody: https://meetcody.ai
- Pi: https://pi.dev
- LibreChat: https://www.librechat.ai/, https://www.librechat.ai/en/docs/quick_start/custom_endpoints, https://www.librechat.ai/en/docs/configuration/librechat_yaml/object_structure/custom_endpoint, https://www.librechat.ai/docs/configuration/librechat_yaml/ai_endpoints
- Free Claude Code: https://github.com/Alishahryar1/free-claude-code
- agent-device: https://agent-device.dev
- DeepSeek Harness: https://www.deepseek.com/en/harness/, https://docs.apiyi.com/en/scenarios/agent/deepseek-harness, https://aicybr.com/blog/deepseek-harness-dsh-architecture-quick-start, https://dev.to/clairebennett1/6-methods-to-deploy-deepseek-harness-locally-12ad
- Cognee: https://github.com/topoteretes/cognee
- ECC: https://github.com/affaan-m/ECC dan https://github.com/affaan-m/ECC/blob/main/docs/ANTIGRAVITY-GUIDE.md
- box (Simular): https://box.simular.ai
- SwarmChat: https://github.com/Pranjal2041/swarmchat
- codebase-memory-mcp: https://github.com/DeusData/codebase-memory-mcp

---

*Akhir catatan. Perbarui bagian harga, kuota, dan status layanan secara berkala.*
