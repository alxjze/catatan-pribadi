# Catatan Pribadi — Desain v1

- **Tanggal:** 2026-11-04
- **Status:** Disetujui pemilik. Revisi 2026-11-04: target dipersempit ke iOS & macOS.
- **Repo kode:** `alxjze/catatan-pribadi` (privat)

## 1. Tujuan

Aplikasi catatan pribadi yang dipasang di **iPhone/iPad (iOS) dan Mac (macOS)**, dari **satu basis kode**. Catatan disimpan sebagai file Markdown biasa dan disinkronkan antar perangkat lewat **Git ke repo GitHub privat milik pengguna**, tanpa server sendiri.

### Kriteria berhasil v1

1. Pengguna bisa membuat, mengedit, menghapus, dan memindahkan catatan di dalam folder (notebook).
2. Editor Markdown dengan preview.
3. Pencarian teks penuh dan penyaringan berdasarkan tag mengembalikan hasil yang benar di semua catatan.
4. Catatan yang dibuat di Mac muncul di iPhone (dan sebaliknya) setelah sync, termasuk saat keduanya mengedit sambil offline. Tidak ada catatan yang hilang saat konflik.
5. Aplikasi bisa dipakai penuh saat offline.
6. Catatan tetap berupa file `.md` standar yang bisa dibuka di Obsidian, VS Code, atau GitHub.

### Keputusan dari pemilik

| Topik | Keputusan |
|---|---|
| Jenis | Aplikasi mobile + desktop |
| Platform | iOS dan macOS, satu kode |
| Penyimpanan/sync | File Markdown, sync lewat Git |
| Fitur v1 | Editor Markdown + preview, cari & tag, folder/notebook |
| Teknologi | Tauri 2 + React/TypeScript |
| Visibilitas repo kode | Privat |

### Asumsi (belum dikonfirmasi eksplisit)

- Aplikasi hanya untuk satu pengguna (pemilik), tanpa akun atau multi-user.
- Repo data catatan adalah repo GitHub privat **terpisah** dari repo kode ini dan dibuat sendiri oleh pengguna.
- Autentikasi Git memakai *fine-grained personal access token* GitHub yang hanya memberi akses ke repo data catatan.

## 2. Di luar cakupan v1

Android dan Windows, kunci PIN/biometrik, enkripsi end-to-end, gambar/lampiran, editor WYSIWYG, berbagi catatan, rilis ke App Store/Play Store, dan sync selain Git/GitHub.

## 3. Arsitektur

```
┌──────────────────────── ui/ (React) ────────────────────────┐
│  Sidebar folder & tag │ Daftar catatan + cari │ Editor/preview │
└───────────┬───────────────────┬───────────────────┬──────────┘
            │                   │                   │
       storage/             search/               sync/
   (NoteStore API)      (indeks MiniSearch)   (isomorphic-git)
            │                                       │
     tauri-plugin-fs                         tauri-plugin-http
            │                                       │
   folder catatan lokal  ◄── working tree Git ──►  GitHub (repo data)
```

### 3.1 Unit

| Unit | Tugas | Bergantung pada | Antarmuka utama |
|---|---|---|---|
| `storage/` | CRUD catatan & folder di disk. Satu-satunya unit yang menyentuh file catatan. | adapter FS (`tauri-plugin-fs`; adapter memori untuk test) | `NoteStore`: `list()`, `read(path)`, `write(note)`, `remove(path)`, `move(from, to)`, `createFolder(path)` |
| `search/` | Indeks teks penuh dan tag | data `Note` dari `storage/` | `index(notes)`, `upsert(note)`, `remove(path)`, `query(text, tags[])` |
| `sync/` | Commit, fetch, merge per file, push, status | adapter FS + HTTP, `isomorphic-git` | `sync(): SyncResult`, `status$`, `mergeTrees(base, local, remote): MergePlan` (fungsi murni) |
| `ui/` | Tampilan responsif | ketiga unit di atas lewat store Zustand | — |

`ui/` tidak pernah memanggil plugin Tauri langsung, selalu lewat `storage/` dan `sync/`. Karena itu semua logika bisa diuji di Node tanpa Tauri.

### 3.2 Teknologi

- **Shell:** Tauri 2 (target macOS + iOS)
- **Frontend:** React, TypeScript, Vite, Zustand
- **Editor:** CodeMirror 6 + `@codemirror/lang-markdown`
- **Preview:** `markdown-it` (HTML disanitasi, tanpa HTML mentah dari catatan)
- **Pencarian:** MiniSearch (di memori, dibangun saat start, diperbarui saat simpan)
- **Git:** `isomorphic-git` dengan klien HTTP kustom di atas `tauri-plugin-http` (menghindari CORS di webview)
- **Rahasia:** token GitHub disimpan di Keychain Apple (macOS & iOS) lewat perintah Rust dengan crate `keyring`, tidak dalam file biasa
- **Test:** Vitest, React Testing Library

## 4. Format data

Satu catatan = satu file `.md`. Folder di disk = notebook di aplikasi. Root folder catatan = working tree repo Git data.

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
- **Nama file** dibuat dari judul (slug) saat catatan dibuat. Jika nama sudah dipakai, ditambah `-2`, `-3`, dan seterusnya. Mengganti judul **tidak** mengganti nama file, supaya riwayat Git tetap rapi.
- **Tag** = gabungan `tags` di frontmatter + `#tag` di isi (huruf kecil, tanpa duplikat). Tag di isi hanya dikenali jika didahului spasi atau awal baris, dan tidak di dalam blok kode.
- **Frontmatter hilang atau rusak:** file tetap ditampilkan. Judul diambil dari nama file, `created`/`updated` dari waktu file. Frontmatter rusak tidak ditimpa sampai pengguna mengedit catatan itu.
- File selain `.md` dan folder yang diawali `.` (misalnya `.git`) diabaikan.

## 5. Sync

### 5.1 Pemicu

- Saat aplikasi dibuka
- Tombol **Sync** manual
- Otomatis 2 menit setelah edit terakhir (debounce)
- Saat aplikasi masuk ke background (iOS) atau jendelanya disembunyikan (macOS)

Hanya satu sync yang berjalan pada satu waktu. Pemicu yang datang saat sync sedang berjalan menjadwalkan satu sync lagi setelahnya.

### 5.2 Langkah

1. **Commit** semua perubahan lokal, dengan pesan `sync: <nama-perangkat> <ISO timestamp>`.
2. **Fetch** `origin/main`.
3. Jika remote tidak berubah: langsung ke langkah 5. Jika hanya remote yang berubah: **fast-forward**.
4. Jika keduanya berubah: hitung `mergeTrees(base, local, remote)` per file:

   | Lokal | Remote | Hasil |
   |---|---|---|
   | berubah | tidak berubah | ambil lokal |
   | tidak berubah | berubah | ambil remote |
   | berubah | berubah (isi sama) | ambil salah satu |
   | berubah | berubah (isi beda) | remote di path asli + lokal disimpan sebagai `nama (konflik-<perangkat>).md` |
   | dihapus | diedit | pertahankan versi yang diedit |
   | diedit | dihapus | pertahankan versi yang diedit |
   | dihapus | dihapus | hapus |

   Terapkan hasilnya, lalu buat **merge commit** dengan dua parent.
5. **Push**. Jika ditolak (non-fast-forward), ulangi dari langkah 2 **satu kali**. Jika masih gagal, tampilkan status error dan coba lagi pada pemicu berikutnya.

Prinsip: sync **tidak pernah** menghapus atau menimpa isi lokal yang belum ter-commit. Langkah 1 selalu dijalankan lebih dulu.

### 5.3 Status

`✓ tersinkron` · `● ada perubahan lokal` · `↻ sedang sync` · `⚠ error` (dengan pesan singkat)

### 5.4 Setup pertama kali

Layar setup menawarkan dua pilihan:
- **Sambungkan repo:** isi URL repo data dan token, lalu repo di-clone ke folder catatan. Repo kosong juga diterima (commit pertama dibuat oleh aplikasi).
- **Pakai tanpa sync:** folder catatan dibuat dan `git init` dijalankan secara lokal. Remote bisa disambungkan nanti dari Pengaturan.

## 6. Penanganan error

| Situasi | Perilaku |
|---|---|
| Offline / jaringan gagal | Aplikasi tetap bisa dipakai penuh; status `● belum tersinkron`; dicoba lagi pada pemicu berikutnya |
| Token salah/kedaluwarsa (401/403) | Banner "Perbarui token". Sync berhenti sampai token diganti. Data lokal tidak disentuh. |
| Repo tidak ditemukan (404) | Banner dengan tautan ke layar setup |
| Gagal tulis ke disk | Pesan error. Isi editor tetap di memori dan dicoba disimpan lagi. Navigasi keluar dari catatan meminta konfirmasi. |
| Konflik merge | Bukan error: file konflik dibuat dan pengguna diberi notifikasi berisi daftar file yang perlu dicek |
| Repo data berisi file non-`.md` | Diabaikan oleh UI dan tetap dipertahankan oleh Git |

## 7. Tampilan

Satu set komponen dengan breakpoint:

- **Mac dan iPad (≥ 768px):** 3 kolom. Kiri: folder dan tag. Tengah: daftar catatan dengan kolom cari di atas, urut dari `updated` terbaru. Kanan: editor dengan mode edit, preview, atau berdampingan.
- **iPhone (< 768px):** navigasi bertumpuk, yaitu Folder → Daftar catatan → Editor. Tombol edit/preview di atas editor. Cari dan filter tag di layar daftar.
- Penyimpanan otomatis 1 detik setelah berhenti mengetik. Tidak ada tombol Simpan.
- Indikator status sync selalu terlihat (header).

## 8. Testing

- **Unit (Vitest):**
  - parsing frontmatter dan tag (termasuk frontmatter rusak, `#` di blok kode)
  - `storage/` dengan adapter FS memori (buat, ubah judul, pindah, nama bentrok)
  - `search/` (teks, tag, kombinasi)
  - `mergeTrees` untuk setiap baris tabel di §5.2
- **Integration sync:** dua working tree tiruan sync ke satu bare repo lokal (Node + `isomorphic-git`). Skenario: edit berbeda, edit sama (konflik), hapus vs edit, dan push ditolak lalu dicoba lagi.
- **UI (React Testing Library):** buat catatan, edit, cari, filter tag, pindah folder.
- **CI:** GitHub Actions menjalankan `lint`, `typecheck`, dan `test` di setiap push dan PR.
- **Manual:** smoke test di macOS dan simulator iOS (ditambah iPhone fisik jika tersedia) sebelum v1 dianggap selesai.

## 9. Struktur repo kode

```
catatan-pribadi/
├── src/
│   ├── storage/      # NoteStore, adapter FS (tauri + memori), parsing frontmatter
│   ├── search/       # indeks MiniSearch
│   ├── sync/         # mergeTrees, alur sync, adapter HTTP
│   ├── ui/           # komponen React, store Zustand
│   └── main.tsx
├── src-tauri/        # konfigurasi Tauri 2 + plugin
├── tests/            # integration test sync
├── docs/superpowers/specs/
└── .github/workflows/ci.yml
```

## 10. Risiko

| Risiko | Mitigasi |
|---|---|
| Dukungan iOS di Tauri 2 masih relatif baru | Smoke test iOS dilakukan sejak awal (milestone pertama), bukan di akhir |
| Performa `isomorphic-git` untuk repo besar | Clone `depth: 1` dan `singleBranch`. Catatan teks tetap kecil, dan lampiran di luar cakupan v1. |
| iOS membatasi kerja aplikasi di background | Sync saat masuk background hanya upaya terbaik. Sync saat aplikasi dibuka adalah jaminan utamanya. |
