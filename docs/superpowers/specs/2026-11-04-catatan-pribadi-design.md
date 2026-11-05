# Catatan Pribadi — Desain v1

- **Tanggal:** 2026-11-04 (revisi 2026-11-05)
- **Status:** Revisi 2 menunggu review pemilik
- **Repo kode:** `alxjze/catatan-pribadi` (privat)
- **Riwayat:** Revisi 1 menargetkan iOS & macOS dengan Tauri 2. Revisi 2 menggantinya dengan **PWA**, karena Tauri butuh Xcode dan Rust yang terlalu besar untuk disk pemilik.

## 1. Tujuan

Aplikasi catatan pribadi berbentuk **PWA** (aplikasi web yang bisa di-install) untuk **iPhone/iPad (Safari → Tambahkan ke Layar Utama)** dan **Mac (Safari → Tambahkan ke Dock)**, dari satu basis kode. Aplikasi ini bisa dipakai offline. Catatan disinkronkan antar perangkat ke **repo GitHub privat milik pengguna** sebagai file Markdown biasa, lewat GitHub API, tanpa server sendiri.

### Kriteria berhasil v1

1. Pengguna bisa membuat, mengedit, menghapus, dan memindahkan catatan di dalam folder (notebook).
2. Editor Markdown dengan preview.
3. Pencarian teks penuh dan penyaringan berdasarkan tag mengembalikan hasil yang benar di semua catatan.
4. Catatan yang dibuat di Mac muncul di iPhone (dan sebaliknya) setelah sync, termasuk saat keduanya mengedit sambil offline. Tidak ada catatan yang hilang saat konflik.
5. Aplikasi bisa dibuka dan dipakai penuh saat offline, setelah pernah dibuka sekali saat online.
6. Di repo data, catatan berupa file `.md` standar yang bisa dibuka di Obsidian, VS Code, atau GitHub.
7. Tidak perlu memasang toolchain tambahan. Node yang sudah terpasang (v18) cukup untuk mengembangkan aplikasi.

### Keputusan dari pemilik

| Topik | Keputusan |
|---|---|
| Jenis | Aplikasi yang dipasang di iPhone dan Mac |
| Platform | iOS dan macOS, satu kode |
| Bentuk | PWA (bukan aplikasi native), karena kendala disk |
| Penyimpanan/sync | File Markdown di repo GitHub privat; sync lewat GitHub API |
| Fitur v1 | Editor Markdown + preview, cari & tag, folder/notebook |
| Visibilitas repo kode | Privat |
| Alur kode | Branch `feat/v1` + PR ke `main` |

### Asumsi (belum dikonfirmasi eksplisit)

- Aplikasi hanya untuk satu pengguna (pemilik), tanpa akun atau multi-user.
- Repo data catatan adalah repo GitHub privat **terpisah** dari repo kode ini dan dibuat sendiri oleh pengguna.
- Autentikasi memakai *fine-grained personal access token* GitHub yang hanya memberi izin *Contents: Read and write* untuk repo data catatan.
- Hosting di **Vercel** (paket gratis, dari repo privat). Yang di-host hanya kode aplikasi. Catatan tidak pernah melewati Vercel.

## 2. Di luar cakupan v1

Aplikasi native/App Store, sync di background saat aplikasi tertutup, Android dan Windows sebagai target yang diuji, kunci PIN/biometrik, enkripsi end-to-end, gambar/lampiran, editor WYSIWYG, berbagi catatan, dan sync selain GitHub.

## 3. Arsitektur

```
┌──────────────────────── ui/ (React) ────────────────────────┐
│  Sidebar folder & tag │ Daftar catatan + cari │ Editor/preview │
└───────────┬───────────────────┬───────────────────┬──────────┘
       storage/             search/               sync/
   (NoteStore API)      (indeks MiniSearch)   (SyncEngine + mergeTrees)
            │                                       │
       IndexedDB  ◄─────── snapshot / apply ───────►│
   (catatan + base sync)                      GitHub REST API
                                          (Git Data API, CORS)
        service worker (offline shell) ── di-host di Vercel
```

### 3.1 Unit

| Unit | Tugas | Bergantung pada | Antarmuka utama |
|---|---|---|---|
| `storage/` | CRUD catatan & folder di IndexedDB; snapshot dan penerapan hasil sync | `idb` | `NoteStore`: `list()`, `listFolders()`, `read(path)`, `create(folder, title)`, `save(note)`, `remove(path)`, `move(path, folder)`, `createFolder(path)` |
| `search/` | Indeks teks penuh dan tag | data `Note` | `index`, `upsert`, `remove`, `query(text, tags)`, `allTags()` |
| `sync/` | Klien GitHub API, merge per file, alur sync, status | `fetch`, `crypto.subtle` | `SyncEngine.sync()`, `status`, `mergeTrees(base, local, remote)` (fungsi murni) |
| `ui/` | Tampilan responsif | ketiga unit di atas lewat store Zustand | — |
| `pwa/` | Manifest, service worker, prompt pembaruan, penyimpanan persisten | `vite-plugin-pwa` | `registerApp()` |

Semua logika berjalan di Node dalam test, memakai `fake-indexeddb` dan server GitHub tiruan di memori.

### 3.2 Teknologi

- **Frontend:** React, TypeScript (strict), Vite, Zustand, dengan versi yang mendukung Node 18
- **PWA:** `vite-plugin-pwa` (Workbox) untuk manifest, service worker, dan offline
- **Editor:** CodeMirror 6 + `@codemirror/lang-markdown`
- **Preview:** `markdown-it` dengan `html: false` (tanpa HTML mentah dari catatan)
- **Pencarian:** MiniSearch (di memori)
- **Penyimpanan lokal:** IndexedDB lewat `idb`. Aplikasi meminta `navigator.storage.persist()`.
- **Sync:** GitHub REST API langsung dari browser (`api.github.com` mendukung CORS), tanpa server perantara
- **Test:** Vitest, React Testing Library, jsdom, `fake-indexeddb`
- **Hosting:** Vercel, deploy otomatis dari `main` dan preview untuk setiap PR

## 4. Format data

Catatan di repo data: satu catatan = satu file `.md`, dan folder = notebook.

```markdown
---
title: Ide proyek
tags: [ide, kerja]
created: 2026-11-04T10:00:00Z
updated: 2026-11-04T10:30:00Z
---
Isi catatan... #ide juga terbaca sebagai tag
```

Aturan:
- **Nama file** dibuat dari judul (slug) saat catatan dibuat. Jika nama sudah dipakai, ditambah `-2`, `-3`, dan seterusnya. Mengganti judul **tidak** mengganti nama file.
- **Tag** = gabungan `tags` di frontmatter + `#tag` di isi (huruf kecil, tanpa duplikat). Tag di isi hanya dikenali jika didahului spasi atau awal baris, dan tidak di dalam blok kode.
- **Frontmatter hilang atau rusak:** file tetap ditampilkan. Judul diambil dari nama file, dan `created`/`updated` dari waktu sync pertama kali file itu diterima. Frontmatter rusak tidak ditimpa sampai pengguna mengedit catatan itu.
- **Folder kosong** disimpan sebagai file `<folder>/.keep` (Git tidak menyimpan folder kosong). File ini tidak tampil di UI.
- File selain `.md` (misalnya `.obsidian/*`) **tidak diunduh** dan tidak tampil di UI, tetapi **tetap dipertahankan** di repo saat sync.

Penyimpanan lokal (IndexedDB `catatan-pribadi`):
- `notes`: `path → { content }` (isi file mentah)
- `sync`: `base` (peta `path → blob sha` dari sync terakhir yang berhasil), `baseCommit`, dan `remoteOnly` (entri non-`.md` yang dipertahankan)
- `meta`: pengaturan (URL repo, nama perangkat) dan token

## 5. Sync

### 5.1 Pemicu

- Saat aplikasi dibuka atau kembali terlihat (`visibilitychange` → visible)
- Tombol **Sync** manual
- Otomatis 2 menit setelah edit terakhir, selama aplikasi terbuka
- Saat aplikasi disembunyikan (`visibilitychange` → hidden). Ini hanya upaya terbaik, karena iOS bisa menghentikan halaman.

Hanya satu sync yang berjalan pada satu waktu. Pemicu yang datang saat sync berjalan menjadwalkan satu sync lagi setelahnya.

### 5.2 Langkah

Sync memakai tiga pohon: **base** (sync terakhir, disimpan lokal), **lokal** (blob sha dihitung dari isi di IndexedDB, rumus Git `sha1("blob <len>\0" + isi)`), dan **remote** (`GET /git/trees/<sha>?recursive=1`).

1. Ambil `refs/heads/main`. Jika repo kosong, inisialisasi dengan membuat `.keep` lewat Contents API, lalu ulangi.
2. Ambil tree remote. Ambil snapshot lokal (isi + sha per path).
3. Jika lokal = base dan `remoteHead` = `baseCommit`, sync selesai tanpa perubahan.
4. Hitung `mergeTrees(base, lokal, remote)` per file:

   | Lokal | Remote | Hasil |
   |---|---|---|
   | berubah | tidak berubah | ambil lokal |
   | tidak berubah | berubah | ambil remote |
   | berubah | berubah (isi sama) | ambil salah satu |
   | berubah | berubah (isi beda) | remote di path asli + lokal disimpan sebagai `nama (konflik-<perangkat>).md` |
   | dihapus | diedit | pertahankan versi yang diedit |
   | diedit | dihapus | pertahankan versi yang diedit |
   | dihapus | dihapus | hapus |
   | baru | baru (path sama, isi beda) | konflik, seperti baris keempat |

5. Unduh blob remote yang dibutuhkan (hanya `.md`).
6. Jika hasil berbeda dari remote: unggah blob lokal yang baru, buat tree lengkap, lalu buat commit dengan parent `remoteHead` dan pesan `sync: <nama-perangkat> <ISO timestamp>`. Setelah itu perbarui ref dengan `force: false`. Jika ditolak karena perangkat lain baru saja push, ulangi dari langkah 1 **satu kali**.
7. Terapkan hasil ke IndexedDB dalam **satu transaksi**, bersama `base` dan `baseCommit` yang baru. Jika sebuah catatan diedit di perangkat ini **selama** sync dan hasil sync mengubah catatan itu, isi editan tersebut disimpan sebagai salinan konflik. Tidak ada ketikan yang hilang.

Prinsip: sync **tidak pernah** menghapus atau menimpa isi lokal tanpa salinan. Sync juga aman diulang: jika aplikasi tertutup di antara langkah 6 dan 7, sync berikutnya mendapatkan hasil yang sama tanpa duplikat.

### 5.3 Status

`✓ tersinkron` · `● ada perubahan lokal` · `● belum tersinkron` (offline) · `↻ sedang sync` · `⚠ error` (dengan pesan singkat)

### 5.4 Setup pertama kali

Layar setup menawarkan dua pilihan:
- **Sambungkan repo:** isi URL repo data (`https://github.com/<owner>/<repo>`), token, dan nama perangkat (default `mac` atau `iphone` dari jenis perangkat). Aplikasi memeriksa akses lalu menjalankan sync pertama. Repo kosong juga diterima.
- **Pakai tanpa sync:** catatan hanya disimpan di perangkat ini. Repo bisa disambungkan kapan saja dari Pengaturan, dan catatan yang sudah ada digabung lewat aturan §5.2 dengan base kosong.

## 6. Penanganan error

| Situasi | Perilaku |
|---|---|
| Offline / jaringan gagal | Aplikasi tetap bisa dipakai penuh; status `● belum tersinkron`; dicoba lagi pada pemicu berikutnya |
| Token salah/kedaluwarsa (401, atau 403 tanpa batas API) | Banner "Perbarui token". Sync berhenti sampai token diganti. Data lokal tidak disentuh. |
| Batas API GitHub habis (403/429 dengan header rate limit) | Status `⚠ error` "Batas GitHub tercapai, dicoba lagi nanti" |
| Repo tidak ditemukan (404) | Banner dengan tautan ke Pengaturan |
| Gagal menulis IndexedDB (misalnya kuota penuh) | Pesan error. Isi editor tetap di memori dan dicoba disimpan lagi setiap 5 detik. Navigasi keluar dari catatan meminta konfirmasi. |
| Konflik merge | Bukan error: file konflik dibuat dan pengguna diberi notifikasi berisi daftar file yang perlu dicek |
| Penyimpanan tidak persisten dan aplikasi belum di-install | Peringatan di Pengaturan: "Tambahkan ke Layar Utama/Dock supaya catatan tidak dihapus Safari." |
| Versi aplikasi baru tersedia | Banner "Versi baru tersedia" dengan tombol "Muat ulang". Draft disimpan dulu sebelum memuat ulang. |

## 7. Tampilan

Satu set komponen dengan breakpoint:

- **Mac dan iPad (≥ 768px):** 3 kolom. Kiri: folder dan tag. Tengah: daftar catatan dengan kolom cari di atas, urut dari `updated` terbaru. Kanan: editor dengan mode edit, preview, atau berdampingan.
- **iPhone (< 768px):** navigasi bertumpuk, yaitu Folder → Daftar catatan → Editor. Tombol edit/preview di atas editor. Cari dan filter tag di layar daftar.
- Penyimpanan otomatis 1 detik setelah berhenti mengetik. Tidak ada tombol Simpan.
- Indikator status sync selalu terlihat (header). Tata letak menghormati *safe area* iPhone (`env(safe-area-inset-*)`).

## 8. Keamanan

- Token disimpan di IndexedDB perangkat. Ini **lebih lemah daripada Keychain**: siapa pun yang bisa menjalankan skrip di origin aplikasi bisa membacanya. Mitigasinya:
  - Content-Security-Policy ketat lewat `vercel.json`: `script-src 'self'`, `connect-src 'self' https://api.github.com`, tanpa skrip pihak ketiga
  - Preview Markdown tanpa HTML mentah, dan link `javascript:` diblokir
  - Token hanya dikirim ke `https://api.github.com`, tidak pernah ditulis ke log atau pesan error
  - Panduan menyarankan token fine-grained untuk satu repo dengan masa berlaku (misalnya 90 hari). Tombol "Putuskan" di Pengaturan menghapus token.

## 9. Testing

- **Unit (Vitest):** parsing frontmatter dan tag, `storage/` di atas `fake-indexeddb`, `search/`, hash blob Git (vektor uji: isi `hello\n` → `ce013625030ba8dba906f756967f9e9ca394464a`), klien GitHub dengan `fetch` palsu, dan `mergeTrees` untuk setiap baris tabel §5.2.
- **Integration sync:** dua "perangkat" (masing-masing IndexedDB terpisah) sync ke **server GitHub tiruan di memori** yang mengimplementasikan endpoint yang dipakai. Skenario: repo kosong, edit berbeda, konflik, hapus vs edit, update ref ditolak lalu dicoba ulang, file non-`.md` dipertahankan, dan edit selama sync.
- **UI (React Testing Library):** buat catatan, edit, cari, filter tag, pindah folder, dan setup.
- **CI:** GitHub Actions menjalankan `lint`, `typecheck`, `test`, dan `build` di setiap push dan PR.
- **Manual:** di Safari Mac (di-install ke Dock) dan iPhone (di-install ke Layar Utama) lewat URL preview Vercel, sebelum v1 dianggap selesai.

## 10. Risiko

| Risiko | Mitigasi |
|---|---|
| Safari menghapus data situs yang tidak di-install | Minta penyimpanan persisten dan tampilkan peringatan install. Catatan yang sudah tersinkron aman di GitHub. |
| Tidak ada sync di background di iOS | Sync saat aplikasi dibuka atau kembali terlihat adalah jaminan utamanya. Status "belum tersinkron" selalu terlihat. |
| Batas API GitHub (5.000 request/jam) | Sync pertama mengunduh blob satu per satu dengan maksimal 6 sekaligus. Cukup untuk ribuan catatan pribadi. |
| Token di penyimpanan browser | Lihat §8 |
| Node 18 sudah EOL | Pilih versi dependensi yang masih mendukung Node 18. CI juga menguji di Node 22 supaya upgrade nanti mulus. |
