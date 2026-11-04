# Catatan Pribadi v1 — Rencana Implementasi

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Membangun aplikasi catatan Markdown untuk macOS dan iOS (Tauri 2) yang menyinkronkan catatan antar perangkat lewat Git ke repo GitHub privat.

**Architecture:** Empat unit dengan batas yang jelas: `storage/` (NoteStore di atas adapter FS), `search/` (MiniSearch), `sync/` (isomorphic-git + `mergeTrees` murni), dan `ui/` (React + Zustand). Semua logika berjalan di Node dengan `memfs` dan server Git HTTP lokal untuk test. Hanya adapter `platform/` yang menyentuh plugin Tauri.

**Tech Stack:** Tauri 2, React 18, TypeScript (strict), Vite, Zustand, CodeMirror 6, markdown-it, MiniSearch, isomorphic-git, yaml. Untuk test: Vitest, React Testing Library, jsdom, memfs, git-http-mock-server.

**Spec:** `docs/superpowers/specs/2026-11-04-catatan-pribadi-design.md`

## Global Constraints

- Target platform: **macOS dan iOS saja**. Android dan Windows di luar cakupan v1; jangan menambah konfigurasi atau kode khusus untuk keduanya.
- Node **22 LTS** (mesin saat ini masih Node 18; upgrade dulu, lihat Task 1). Rust stable untuk Tauri. Xcode penuh (bukan hanya Command Line Tools).
- Bundle identifier: `com.alxjze.catatanpribadi`. productName: `Catatan Pribadi`.
- Satu catatan = satu file `.md`. Folder = notebook. Root folder catatan = working tree Git (`<appDataDir>/notes`).
- Frontmatter: `title`, `tags`, `created`, `updated` (ISO 8601 UTC, contoh `2026-11-04T10:00:00Z`).
- Nama file dibuat dari judul (slug) **saat catatan dibuat** dan tidak berubah saat judul diganti. Jika bentrok: `-2`, `-3`, …
- Tag = `tags` di frontmatter ∪ `#tag` di isi, huruf kecil, tanpa duplikat. `#tag` di isi hanya dikenali jika didahului spasi atau awal baris dan tidak di dalam blok/inline code.
- Abaikan file non-`.md` dan folder yang diawali `.` di UI.
- Pesan commit sync: `sync: <nama-perangkat> <ISO timestamp>`.
- Nama file konflik: `nama (konflik-<perangkat>).md`.
- Debounce sync otomatis: **120000 ms** setelah edit terakhir. Debounce simpan otomatis: **1000 ms**. Coba ulang simpan yang gagal: setiap **5000 ms**.
- Label status sync (persis): `✓ tersinkron`, `● ada perubahan lokal`, `● belum tersinkron` (offline), `↻ sedang sync`, `⚠ error`.
- Breakpoint: `≥ 768px` = 3 kolom; `< 768px` = navigasi bertumpuk.
- Preview Markdown: `markdown-it` dengan `html: false` (tanpa HTML mentah dari catatan).
- Token GitHub tidak pernah ditulis ke file biasa, log, atau pesan error.
- `ui/` tidak boleh mengimpor `@tauri-apps/*`. Hanya `src/platform/` yang boleh.
- Perintah standar: `npm run lint`, `npm run typecheck`, `npm test`. Ketiganya harus lolos di setiap commit.

## Review Focus

1. **Dua perangkat membuat catatan baru dengan nama file sama** (tidak ada di base, isi berbeda). Harus jadi konflik dengan dua salinan, bukan saling timpa. Test: `mergeTrees` "add/add berbeda" (Task 5).
2. **Judul yang menghasilkan slug kosong atau ilegal** (`"📌"`, `"???"`, `"Rapat: 5/11"`, `"CON"`). Harus menghasilkan nama file valid di macOS/iOS yang tetap aman jika repo data dibuka di Windows (misalnya lewat Obsidian), tanpa membuat subfolder. Test: `slugify` (Task 2).
3. **Menyambungkan repo remote yang sudah berisi catatan setelah memakai "Pakai tanpa sync"** (riwayat tidak berhubungan). Harus digabung dengan base kosong, dan tidak ada catatan yang hilang. Test: integration "unrelated histories" (Task 7).
4. **Pengguna sedang mengetik saat sync menerapkan perubahan remote ke catatan yang sama.** Ketikan tidak boleh menimpa perubahan remote secara diam-diam. Test: app store "edit selama sync" (Task 9).
5. **`#` yang bukan tag**: heading `# Judul`, URL `https://x.com/#bagian`, `` `#x` ``, blok kode, dan file dengan line ending CRLF dari Windows/Obsidian. Test: `extractTags`/`parseNote` (Task 2).

---

## Struktur file

```
src/
  storage/
    note.ts            # tipe Note, parseNote, serializeNote, extractTags, slugify
    fs.ts              # tipe AppFs (PromiseFsClient + rename), helper path
    noteStore.ts       # NoteStore: CRUD catatan & folder
  search/
    searchIndex.ts     # SearchIndex (MiniSearch)
  sync/
    mergeTrees.ts      # fungsi murni merge per file + conflictPath
    gitHttp.ts         # makeHttpClient(fetchImpl) untuk isomorphic-git
    syncEngine.ts      # SyncEngine: commit/fetch/merge/push, status, single-flight
    setup.ts           # initLocal, connectRemote (clone / repo kosong)
    scheduler.ts       # createSyncScheduler (debounce 2 menit, pemicu)
  platform/
    tauriFs.ts         # AppFs di atas @tauri-apps/plugin-fs
    secrets.ts         # SecretStore (perintah Rust secret_get/set/delete)
    settings.ts        # SettingsStore di atas @tauri-apps/plugin-store
    device.ts          # nama perangkat default dari @tauri-apps/plugin-os
  ui/
    appStore.ts        # store Zustand: data, aksi, autosave, status sync
    labels.ts          # semua teks UI berbahasa Indonesia
    App.tsx            # routing setup vs utama, layout responsif
    layout/DesktopLayout.tsx, layout/MobileLayout.tsx, layout/useIsMobile.ts
    components/Sidebar.tsx, NoteList.tsx, Editor.tsx, Preview.tsx,
               SyncBadge.tsx, Banners.tsx, SetupScreen.tsx, SettingsDialog.tsx
  main.tsx             # polyfill Buffer, bootstrap adapter platform
src-tauri/             # Tauri 2 + plugin fs, http, store, os (+ secret commands)
tests/
  helpers/gitServer.ts # start/stop git-http-mock-server + bare repo
  sync.integration.test.ts
.github/workflows/ci.yml
```

Test unit diletakkan di samping filenya (`*.test.ts(x)`).

---

### Task 1: Scaffold proyek, tooling, dan CI

**Files:**
- Create: hasil `create-tauri-app` (React + TS), `vitest.config.ts`, `eslint.config.js`, `.github/workflows/ci.yml`, `src/smoke.test.ts`
- Modify: `.gitignore`, `README.md` (bagian "Pengembangan")

**Interfaces:**
- Produces: script npm `dev`, `tauri`, `lint`, `typecheck` (`tsc --noEmit`), `test` (`vitest run`); environment Vitest `jsdom` untuk `src/ui/**`, `node` untuk yang lain.

- [ ] **Step 1: Pasang prasyarat**
  Node 22 LTS (misalnya `nvm install 22 && nvm use 22`), Rust stable (`rustup`), dan Xcode penuh dari App Store (`sudo xcode-select -s /Applications/Xcode.app`), sesuai [prasyarat Tauri 2](https://v2.tauri.app/start/prerequisites/). Cek: `node --version` → `v22.x`, `cargo --version` sukses, `xcodebuild -version` sukses.
- [ ] **Step 2: Scaffold** di folder sementara dengan `npm create tauri-app@latest` (template `react-ts`, manager `npm`, identifier `com.alxjze.catatanpribadi`, nama `Catatan Pribadi`), lalu salin ke root repo. Pertahankan `README.md`, `docs/`, dan gabungkan `.gitignore`.
- [ ] **Step 3: Pasang dependensi**
  Runtime: `zustand isomorphic-git buffer minisearch markdown-it yaml @codemirror/state @codemirror/view @codemirror/lang-markdown @tauri-apps/plugin-fs @tauri-apps/plugin-http @tauri-apps/plugin-store @tauri-apps/plugin-os`.
  Dev: `vitest jsdom @testing-library/react @testing-library/user-event @testing-library/jest-dom memfs git-http-mock-server @types/markdown-it eslint typescript-eslint eslint-plugin-react-hooks`.
- [ ] **Step 4: Tulis `src/smoke.test.ts`** dengan `expect(1 + 1).toBe(2)`, lalu atur `vitest.config.ts` dengan `environmentMatchGlobs` (`src/ui/**` → jsdom).
- [ ] **Step 5: Tambahkan aturan ESLint** `no-restricted-imports` yang melarang `@tauri-apps/*` di `src/ui/**`, `src/storage/**`, `src/search/**`, dan `src/sync/**`.
- [ ] **Step 6: Verifikasi** `npm run lint && npm run typecheck && npm test`. Expected: semua lolos, 1 test PASS. Lalu `npm run tauri dev`: jendela "Catatan Pribadi" terbuka.
- [ ] **Step 7: Buat CI** `.github/workflows/ci.yml`: `ubuntu-latest`, Node 22, `npm ci`, `npm run lint`, `npm run typecheck`, `npm test` (git sudah terpasang di runner) untuk `push` dan `pull_request`.
- [ ] **Step 8: Commit** `chore: scaffold Tauri 2 + React + tooling + CI`, lalu push. Cek GitHub Actions hijau.

---

### Task 1b: Smoke test iOS sejak awal (mitigasi risiko §10)

**Files:**
- Create: `src-tauri/gen/apple/**` (hasil generate; ikuti `.gitignore` bawaan Tauri)
- Modify: `README.md` (cara menjalankan di simulator dan iPhone)

- [ ] **Step 1:** Pasang komponen iOS: `rustup target add aarch64-apple-ios aarch64-apple-ios-sim`, CocoaPods (`brew install cocoapods`), dan runtime simulator iOS di Xcode → Settings → Components.
- [ ] **Step 2:** `npm run tauri ios init` lalu `npm run tauri ios dev`. Expected: aplikasi scaffold terbuka di simulator iPhone.
- [ ] **Step 3 (jika ada iPhone fisik):** isi Team ID Apple Developer (akun gratis cukup untuk pemakaian pribadi) lalu jalankan di iPhone. Expected: aplikasi terbuka di iPhone.
- [ ] **Step 4:** Catat kendala di `README.md`. Kalau iOS tidak bisa jalan, **berhenti dan laporkan ke pemilik** sebelum lanjut, karena ini risiko utama pemilihan Tauri.
- [ ] **Step 5: Commit** `chore: init target iOS`.

---

### Task 2: Model catatan — parsing, serialisasi, tag, slug

**Files:**
- Create: `src/storage/note.ts`
- Test: `src/storage/note.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export interface Note {
    path: string;            // relatif ke root, POSIX, contoh "kerja/ide-proyek.md"
    title: string;
    tags: string[];          // gabungan frontmatter + isi, lowercase, unik, terurut
    frontmatterTags: string[];
    created: string;         // ISO
    updated: string;         // ISO
    body: string;            // isi tanpa frontmatter, line ending dinormalisasi ke \n
    frontmatterError: boolean;
  }
  export function parseNote(path: string, content: string, mtime: Date): Note;
  export function serializeNote(note: Note): string;   // selalu frontmatter valid + "\n" + body
  export function extractTags(frontmatterTags: string[], body: string): string[];
  export function slugify(title: string): string;
  ```

- [ ] **Step 1: Tulis test yang gagal**

```ts
test('frontmatter lengkap', () => {
  const n = parseNote('kerja/ide.md', '---\ntitle: Ide proyek\ntags: [ide, Kerja]\ncreated: 2026-11-04T10:00:00Z\nupdated: 2026-11-04T10:30:00Z\n---\nIsi #ide dan #Rencana\n', new Date());
  expect(n.title).toBe('Ide proyek');
  expect(n.tags).toEqual(['ide', 'kerja', 'rencana']);
  expect(n.frontmatterTags).toEqual(['ide', 'kerja']);
  expect(n.body).toBe('Isi #ide dan #Rencana\n');
  expect(n.frontmatterError).toBe(false);
});
test('tanpa frontmatter: judul dari nama file, waktu dari mtime', () => {
  const m = new Date('2026-01-02T03:04:05Z');
  const n = parseNote('a/belanja-mingguan.md', 'telur', m);
  expect(n.title).toBe('belanja-mingguan');
  expect(n.created).toBe('2026-01-02T03:04:05Z');
  expect(n.frontmatterError).toBe(false);
});
test('frontmatter rusak ditandai, isi dipertahankan', () => {
  const n = parseNote('x.md', '---\ntitle: [tidak tertutup\n---\nisi', new Date());
  expect(n.frontmatterError).toBe(true);
  expect(n.title).toBe('x');
});
test('CRLF dinormalisasi', () => {
  const n = parseNote('x.md', '---\r\ntitle: A\r\n---\r\nb #t\r\n', new Date());
  expect(n.title).toBe('A'); expect(n.body).toBe('b #t\n'); expect(n.tags).toEqual(['t']);
});
test('bukan tag: heading, URL, kode, tengah kata', () => {
  const body = '# Judul\nhttps://x.com/#bagian a#b `#inline`\n```\n#dalamkode\n```\n#asli';
  expect(extractTags([], body)).toEqual(['asli']);
});
test('serialize lalu parse = identitas', () => {
  const n = parseNote('x.md', '---\ntitle: A\ntags: [b]\ncreated: 2026-11-04T10:00:00Z\nupdated: 2026-11-04T10:00:00Z\n---\nisi\n', new Date());
  expect(parseNote('x.md', serializeNote(n), new Date())).toEqual(n);
});
test.each([
  ['Ide Proyek Baru', 'ide-proyek-baru'],
  ['Rapat: 5/11', 'rapat-5-11'],
  ['Café déjà vu', 'cafe-deja-vu'],
  ['📌', 'tanpa-judul'],
  ['???', 'tanpa-judul'],
  ['CON', 'con-catatan'],      // nama terlarang di Windows
  ['a'.repeat(200), 'a'.repeat(80)],
])('slugify(%s) = %s', (t, s) => expect(slugify(t)).toBe(s));
```

- [ ] **Step 2:** `npx vitest run src/storage/note.test.ts`. Expected: FAIL (modul tidak ada).
- [ ] **Step 3: Implementasi** di `src/storage/note.ts`. Frontmatter di-parse dengan paket `yaml`. Jika parse gagal atau hasilnya bukan objek, set `frontmatterError: true`. Regex tag: `(?:^|\s)#([\p{L}\p{N}_-]+)` (flag `gmu`) setelah blok ``` dan `inline code` dibuang. `slugify`: NFKD, buang diakritik, lowercase, ganti selain `[a-z0-9]` dengan `-`, rapatkan dan potong `-`, maksimal 80 karakter. Hasil kosong → `tanpa-judul`. Nama terlarang Windows (`con, prn, aux, nul, com1-9, lpt1-9`) → tambah `-catatan`.
- [ ] **Step 4:** Jalankan test. Expected: PASS.
- [ ] **Step 5: Commit** `feat(storage): model catatan, frontmatter, tag, slug`.

---

### Task 3: Adapter FS dan NoteStore

**Files:**
- Create: `src/storage/fs.ts`, `src/storage/noteStore.ts`
- Test: `src/storage/noteStore.test.ts`

**Interfaces:**
- Consumes: `Note`, `parseNote`, `serializeNote`, `slugify` (Task 2)
- Produces:
  ```ts
  // fs.ts — bentuk PromiseFsClient isomorphic-git + rename; memfs memenuhinya
  export interface AppFs { promises: {
    readFile(p: string, opts?: { encoding?: 'utf8' } | 'utf8'): Promise<Uint8Array | string>;
    writeFile(p: string, data: Uint8Array | string, opts?: unknown): Promise<void>;
    unlink(p: string): Promise<void>; readdir(p: string): Promise<string[]>;
    mkdir(p: string, opts?: unknown): Promise<void>; rmdir(p: string): Promise<void>;
    stat(p: string): Promise<AppStat>; lstat(p: string): Promise<AppStat>;
    readlink(p: string): Promise<string>; symlink(t: string, p: string): Promise<void>;
    chmod(p: string, mode: number): Promise<void>; rename(a: string, b: string): Promise<void>;
  } }
  export interface AppStat { isFile(): boolean; isDirectory(): boolean; isSymbolicLink(): boolean;
    mode: number; size: number; ino: number; uid: number; gid: number; dev: number;
    mtimeMs: number; ctimeMs: number; }
  export function joinPath(...parts: string[]): string;   // POSIX

  // noteStore.ts
  export class NoteStore {
    constructor(fs: AppFs, root: string, now?: () => Date);
    list(): Promise<Note[]>;                    // rekursif, hanya .md, lewati folder ".*"
    listFolders(): Promise<string[]>;           // relatif, "" = root, terurut
    read(path: string): Promise<Note>;
    create(folder: string, title: string): Promise<Note>;  // title kosong → "Tanpa judul"
    save(note: Note): Promise<Note>;            // set updated = now, tulis serializeNote
    remove(path: string): Promise<void>;
    move(path: string, toFolder: string): Promise<Note>;   // nama bentrok → -2, -3
    createFolder(path: string): Promise<void>;
  }
  ```
  Error tulis dilempar apa adanya (UI yang menangani, Task 9).

- [ ] **Step 1: Tulis test yang gagal** (memakai `createFsFromVolume(new Volume())` dari memfs dan `now` tetap):
  - `create('kerja','Ide Proyek')` → path `kerja/ide-proyek.md`, file berisi frontmatter dengan `created === updated === now`.
  - `create('kerja','Ide Proyek')` dua kali → `kerja/ide-proyek-2.md`.
  - `save({...n, title:'Judul Baru'})` → path **tetap** `kerja/ide-proyek.md`, `updated` berubah, `created` tetap.
  - `list()` mengabaikan `.git/**`, `.obsidian/**`, dan `gambar.png`. `listFolders()` mengembalikan `['', 'kerja']`.
  - `move('kerja/ide-proyek.md','pribadi')` ketika `pribadi/ide-proyek.md` sudah ada → `pribadi/ide-proyek-2.md`, file asal hilang.
  - `remove` lalu `list()` → catatan hilang.
  - catatan dengan `frontmatterError` yang hanya dibaca dan tidak di-`save` → isi file di disk tidak berubah byte per byte.
- [ ] **Step 2:** Jalankan test. Expected: FAIL.
- [ ] **Step 3: Implementasi** `fs.ts` (tipe + `joinPath`) dan `noteStore.ts`.
- [ ] **Step 4:** Jalankan test. Expected: PASS.
- [ ] **Step 5: Commit** `feat(storage): NoteStore di atas AppFs`.

---

### Task 4: Indeks pencarian

**Files:**
- Create: `src/search/searchIndex.ts`
- Test: `src/search/searchIndex.test.ts`

**Interfaces:**
- Consumes: `Note` (Task 2)
- Produces:
  ```ts
  export class SearchIndex {
    index(notes: Note[]): void;               // ganti seluruh isi
    upsert(note: Note): void;
    remove(path: string): void;
    query(text: string, tags: string[]): Set<string>;   // path; tags = AND; text kosong = semua
    allTags(): Array<{ tag: string; count: number }>;   // urut count desc, lalu nama
  }
  ```

- [ ] **Step 1: Tulis test yang gagal**:
  - teks `"rapat"` cocok dengan judul maupun isi. Prefix `"rap"` dan typo `"rapta"` juga cocok (`prefix: true`, `fuzzy: 0.2`, `combineWith: 'AND'`, boost judul 2).
  - `query('', ['kerja','ide'])` hanya mengembalikan catatan yang punya **kedua** tag.
  - `query('rapat', ['kerja'])` = irisan teks dan tag.
  - setelah `upsert` dengan isi baru, teks lama tidak lagi cocok. Setelah `remove`, path tidak muncul.
  - `allTags()` → `[{tag:'kerja',count:2},{tag:'ide',count:1}]`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi** dengan MiniSearch (`idField: 'path'`, fields `title`, `body`). Filter tag dihitung dari map `path → tags` milik sendiri.
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(search): indeks teks & tag`.

---

### Task 5: `mergeTrees` (fungsi murni)

**Files:**
- Create: `src/sync/mergeTrees.ts`
- Test: `src/sync/mergeTrees.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export type Tree = Map<string, string>;   // path → blob oid
  export interface MergeResult {
    files: Map<string, { side: 'local' | 'remote'; sourcePath: string }>; // target path → sumber
    conflicts: Array<{ path: string; conflictPath: string }>;
  }
  export function mergeTrees(base: Tree, local: Tree, remote: Tree, device: string): MergeResult;
  export function conflictPath(path: string, device: string, taken: Set<string>): string;
  ```
  Path yang tidak ada di `files` berarti dihapus.

- [ ] **Step 1: Tulis test yang gagal**, satu test per baris tabel spec §5.2 ditambah kasus tepi:
  - lokal berubah / remote tetap → `files.get(p).side === 'local'`
  - lokal tetap / remote berubah → `'remote'`
  - keduanya berubah dengan oid sama → ada di `files`, `conflicts` kosong
  - keduanya berubah dengan oid beda → `files.get(p) = {side:'remote', sourcePath:p}`, `files.get('kerja/ide (konflik-laptop).md') = {side:'local', sourcePath:p}`, `conflicts = [{path:p, conflictPath:'kerja/ide (konflik-laptop).md'}]`
  - lokal hapus / remote edit → `'remote'`. Lokal edit / remote hapus → `'local'`
  - keduanya hapus → tidak ada di `files`
  - **add/add berbeda (tidak ada di base)** → konflik seperti di atas (Review Focus #1)
  - add/add identik → satu entri, tanpa konflik
  - `conflictPath('a.md','laptop', new Set(['a (konflik-laptop).md']))` → `'a (konflik-laptop) 2.md'`
  - base kosong (riwayat tidak berhubungan) + lokal `{a:1}` + remote `{b:2}` → keduanya ada di `files`
  - file non-`.md` (misalnya `.obsidian/app.json`) mengikuti aturan yang sama. Konflik → `.obsidian/app (konflik-laptop).json`
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi** dengan iterasi union path. Tanpa I/O.
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(sync): mergeTrees per file`.

---

### Task 6: Klien HTTP Git

**Files:**
- Create: `src/sync/gitHttp.ts`
- Test: `src/sync/gitHttp.test.ts`

**Interfaces:**
- Produces:
  ```ts
  import type { HttpClient } from 'isomorphic-git';
  export function makeHttpClient(fetchImpl: typeof fetch): HttpClient;
  ```
  Di aplikasi, `fetchImpl` = `fetch` dari `@tauri-apps/plugin-http` (tanpa CORS). Di test integrasi, `fetchImpl` = `globalThis.fetch` milik Node.

- [ ] **Step 1: Tulis test yang gagal** dengan `fetch` palsu:
  - body request (`AsyncIterable<Uint8Array>` dua potong) dikirim sebagai satu `Uint8Array` gabungan, dan method serta header diteruskan
  - respons 200 → `statusCode: 200`, header menjadi objek biasa, dan `body` berupa async iterator yang menghasilkan byte respons
  - respons 401 tetap dikembalikan, tidak dilempar, supaya isomorphic-git yang memetakannya ke `HttpError`
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(sync): klien HTTP Git berbasis fetch`.

---

### Task 7: SyncEngine dan setup repo

**Files:**
- Create: `src/sync/syncEngine.ts`, `src/sync/setup.ts`, `tests/helpers/gitServer.ts`
- Test: `src/sync/syncEngine.test.ts` (unit, http palsu), `tests/sync.integration.test.ts`

**Interfaces:**
- Consumes: `AppFs` (Task 3), `mergeTrees`, `conflictPath` (Task 5), `HttpClient` (Task 6)
- Produces:
  ```ts
  export type SyncState = 'synced' | 'dirty' | 'offline' | 'syncing' | 'error';
  export interface SyncStatus { state: SyncState; message?: string; lastSyncedAt?: string }
  export type SyncResult =
    | { kind: 'ok'; conflicts: string[]; changedPaths: string[] }  // changedPaths = file working tree yang diubah oleh merge/ff
    | { kind: 'local-only' }   // belum ada remote
    | { kind: 'offline' } | { kind: 'auth' } | { kind: 'not-found' }
    | { kind: 'error'; message: string };
  export interface SyncEngineOptions {
    fs: AppFs; dir: string; http: HttpClient; device: string;
    getToken(): Promise<string | null>; now?: () => Date;
  }
  export class SyncEngine {
    constructor(opts: SyncEngineOptions);
    sync(): Promise<SyncResult>;     // single-flight: panggilan saat berjalan → satu putaran tambahan
    hasLocalChanges(): Promise<boolean>;
    readonly status: SyncStatus;
    subscribe(cb: (s: SyncStatus) => void): () => void;
  }
  // setup.ts
  export function initLocal(fs: AppFs, dir: string): Promise<void>;     // git init -b main
  export function connectRemote(opts: { fs: AppFs; dir: string; http: HttpClient; url: string;
    token: string; device: string }): Promise<SyncResult>;
  ```
  Auth: `onAuth: () => ({ username: 'x-access-token', password: token })`. Author commit: `{ name: device, email: `${device}@catatan-pribadi.local` }`.

  Algoritma `sync()` (spec §5.2):
  1. Commit semua perubahan (dari `statusMatrix` → `add`/`remove`) jika ada.
  2. Jika remote `origin` tidak ada → `local-only`.
  3. `fetch` (`singleBranch`, `ref: 'main'`). Jika `origin/main` tidak ada → push dan selesai.
  4. `base = findMergeBase`. Kalau tidak ada base, pakai tree kosong.
     - `remote == local` atau `base == remote` → hanya push
     - `base == local` → fast-forward (`merge fastForwardOnly` + `checkout force`), `changedPaths` dari diff tree
     - selain itu → baca tiga tree, jalankan `mergeTrees`, tulis blob ke working tree, hapus file yang tidak ada di `files`, stage, lalu commit dengan `parent: [local, remote]` dan pesan `sync: <device> <ISO>`
  5. `push`. Jika `PushRejectedError`, ulangi dari langkah 3 **satu kali**.
  6. Pemetaan error: `HttpError` 401/403 → `auth`, 404 → `not-found`, error jaringan (`TypeError`/fetch gagal) → `offline`, lainnya → `error` dengan pesan tanpa token.

  `connectRemote`: tambahkan remote `origin`, simpan URL ke `.git/config`, lalu jalankan `sync()`. Remote kosong dan riwayat tidak berhubungan ditangani lewat langkah 3–4. Untuk folder catatan yang belum di-`init`, panggil `initLocal` dulu. Jangan memakai `clone`, supaya satu jalur kode menangani "baru", "dari lokal", dan "repo kosong".

- [ ] **Step 1: Siapkan `tests/helpers/gitServer.ts`**: buat bare repo kosong di direktori temp (`git init --bare -b main`), jalankan `git-http-mock-server` (port acak), dan kembalikan `{ url, stop }`. Device A dan B masing-masing memakai direktori temp Node `fs` + `makeHttpClient(globalThis.fetch)`. Pastikan dulu push dari A terbaca oleh fetch B dalam satu sesi server. Jika `git-http-mock-server` tidak mempertahankan push (mode copy-on-write), ganti dengan server Node kecil yang membungkus `git http-backend` (CGI) di bare repo temp.
- [ ] **Step 2: Tulis test integrasi yang gagal** (`tests/sync.integration.test.ts`):
  - **repo kosong:** A `initLocal`, tulis `a.md`, `connectRemote` → `ok`. B `initLocal`, `connectRemote` → B punya `a.md`.
  - **edit berbeda:** A ubah `a.md`, B buat `b.md`, keduanya sync (A, B, A) → keduanya punya kedua versi, `conflicts` kosong.
  - **edit sama (konflik):** A dan B mengubah `a.md` dengan isi berbeda. A sync, lalu B sync → B punya `a.md` (isi A) dan `a (konflik-b).md` (isi B), `result.conflicts = ['a (konflik-b).md']`. Setelah A sync, A juga punya keduanya.
  - **hapus vs edit:** A hapus `a.md`, B edit `a.md`. Keduanya sync → `a.md` ada dengan isi B.
  - **push ditolak lalu diulang:** bungkus http A sehingga POST `git-receive-pack` pertama menjalankan `await B.sync()` lebih dulu → hasil A tetap `ok` dan B punya perubahan A setelah sync berikutnya.
  - **unrelated histories (Review Focus #3):** A sudah punya `x.md` dan sync ke remote. B `initLocal` dengan commit `y.md` lokal, lalu `connectRemote` → B punya `x.md` dan `y.md`, dan setelah A sync, A juga punya keduanya.
  - **tidak menimpa kerja lokal yang belum di-commit:** B mengubah `a.md` tanpa commit, A push perubahan `a.md`, B sync → perubahan B ada di `a.md` atau di salinan konflik. Isi B tidak pernah hilang.
- [ ] **Step 3: Tulis unit test yang gagal** (`syncEngine.test.ts`, memfs + http palsu):
  - http melempar `TypeError` → `{kind:'offline'}`, status `offline`
  - http 401 → `auth`. 404 → `not-found`. Pesan error tidak mengandung string token.
  - tanpa remote → `local-only`, perubahan tetap ter-commit
  - dua `sync()` bersamaan → hanya satu yang berjalan, lalu satu putaran tambahan (hitung panggilan `fetch` = 2)
  - urutan status: `syncing` lalu `synced`
- [ ] **Step 4:** `npm test`. Expected: test baru FAIL.
- [ ] **Step 5: Implementasi** `syncEngine.ts` dan `setup.ts`.
- [ ] **Step 6:** `npm test`. Expected: semua PASS.
- [ ] **Step 7: Commit** `feat(sync): SyncEngine + setup repo`.

---

### Task 8: Penjadwal sync

**Files:**
- Create: `src/sync/scheduler.ts`
- Test: `src/sync/scheduler.test.ts`

**Interfaces:**
- Consumes: `SyncEngine.sync` (Task 7)
- Produces:
  ```ts
  export interface SyncScheduler {
    noteEdited(): void; appOpened(): void; appBackgrounded(): void; manual(): Promise<SyncResult>;
    dispose(): void;
  }
  export function createSyncScheduler(sync: () => Promise<SyncResult>, opts?: { idleMs?: number }): SyncScheduler; // default 120000
  ```

- [ ] **Step 1: Tulis test yang gagal** (fake timers):
  - `noteEdited()` tiga kali dengan jeda 30 dtk → `sync` dipanggil **sekali**, 120000 ms setelah edit terakhir
  - `appOpened()`, `appBackgrounded()`, dan `manual()` memanggil `sync` segera dan membatalkan debounce yang tertunda
  - `dispose()` membatalkan timer
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(sync): penjadwal debounce 2 menit`.

---

### Task 9: App store (Zustand) dan teks UI

**Files:**
- Create: `src/ui/appStore.ts`, `src/ui/labels.ts`
- Test: `src/ui/appStore.test.ts`

**Interfaces:**
- Consumes: `NoteStore` (Task 3), `SearchIndex` (Task 4), `conflictPath` (Task 5), `SyncEngine`, `SyncStatus`, `SyncResult` (Task 7), `SyncScheduler` (Task 8)
- Produces:
  ```ts
  export interface AppDeps { notes: NoteStore; search: SearchIndex; engine: SyncEngine | null;
    scheduler: SyncScheduler | null; device: string; now?: () => Date }
  export interface AppState {
    notes: Note[]; folders: string[]; tags: Array<{ tag: string; count: number }>;
    selectedFolder: string | null;      // null = semua
    selectedPath: string | null;
    draft: { path: string; title: string; body: string; dirty: boolean } | null;
    query: string; tagFilter: string[];
    visibleNotes(): Note[];             // folder ∩ query ∩ tag, urut updated desc
    syncStatus: SyncStatus;
    banner: null | { kind: 'auth' | 'not-found' | 'write-failed' }
             | { kind: 'conflicts'; paths: string[] };
    load(): Promise<void>;
    selectFolder(f: string | null): void; selectNote(p: string | null): boolean; // false = batal (belum tersimpan & user menolak)
    setQuery(q: string): void; toggleTag(t: string): void;
    createNote(folder: string, title: string): Promise<void>;
    editDraft(patch: { title?: string; body?: string }): void;  // memicu autosave 1000 ms
    flushDraft(): Promise<void>;
    deleteNote(p: string): Promise<void>; moveNote(p: string, folder: string): Promise<void>;
    createFolder(path: string): Promise<void>;
    runSync(): Promise<void>; dismissBanner(): void;
  }
  export function createAppStore(deps: AppDeps, confirm: (msg: string) => boolean): UseBoundStore<StoreApi<AppState>>;
  ```
  `labels.ts` mengekspor semua teks UI, antara lain:
  - status: label persis dari Global Constraints
  - `bannerAuth: 'Token GitHub tidak valid atau kedaluwarsa.'`, `actionUpdateToken: 'Perbarui token'`
  - `bannerNotFound: 'Repo catatan tidak ditemukan.'`, `actionOpenSetup: 'Buka setup'`
  - `bannerWriteFailed: 'Gagal menyimpan catatan. Perubahan masih ada di editor dan akan dicoba lagi.'`
  - `bannerConflicts: (n: number) => \`Ada konflik di ${n} catatan. Cek file berikut:\``
  - `confirmLeaveUnsaved: 'Catatan ini belum tersimpan. Tetap keluar?'`
  - `untitled: 'Tanpa judul'`

  Aturan:
  - Autosave menulis lewat `NoteStore.save` 1000 ms setelah `editDraft` terakhir, lalu memanggil `search.upsert` dan `scheduler.noteEdited()`.
  - `selectNote` ke catatan lain selalu `flushDraft()` dulu. Jika tulis gagal: `banner = write-failed`, draft tetap `dirty`, dicoba ulang setiap 5000 ms sampai berhasil. Selama gagal, `selectNote` memanggil `confirm(confirmLeaveUnsaved)` dan hanya pindah jika jawabannya `true`.
  - `runSync`: `flushDraft()` dulu, catat isi draft saat itu, jalankan sync, lalu muat ulang `notes`, `folders`, indeks, dan tag. Jika catatan yang terbuka ada di `changedPaths`:
    - draft tidak diubah selama sync → muat ulang draft dari disk
    - draft diubah selama sync (Review Focus #4) → tulis isi draft ke `conflictPath(path, device, …)` lewat `NoteStore`, muat ulang draft dari disk, dan tampilkan banner `conflicts` dengan path tersebut
  - Hasil sync dipetakan ke banner: `auth` dan `not-found` → banner yang sesuai, `ok` dengan `conflicts.length > 0` → banner `conflicts`.

- [ ] **Step 1: Tulis test yang gagal** (memfs NoteStore, SearchIndex asli, engine/scheduler palsu, fake timers):
  - `createNote('kerja','Ide')` → muncul di `visibleNotes()` dan terpilih
  - `editDraft({body:'x'})`, maju 999 ms → belum tertulis. Maju 1 ms → tertulis, `scheduler.noteEdited` dipanggil sekali
  - `setQuery` + `toggleTag` menyaring dengan benar, urut `updated` desc
  - `moveNote` memperbarui `folders` dan path terpilih
  - fs `writeFile` melempar → `banner.kind === 'write-failed'`, draft tetap. Setelah fs pulih, maju 5000 ms → tertulis dan banner hilang. `selectNote` saat dirty memanggil `confirm` dan menghormati jawabannya
  - engine mengembalikan `auth` → banner `auth`. `ok` dengan konflik → banner `conflicts` berisi path
  - **edit selama sync:** engine palsu menulis versi remote ke file terbuka dan mengembalikan `changedPaths` berisi path itu. Selama `sync` berjalan, panggil `editDraft({body:'ketikan baru'})` → setelah selesai, draft = isi remote, ada file `… (konflik-<device>).md` berisi `ketikan baru`, dan banner `conflicts`
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(ui): app store, autosave, integrasi sync`.

---

### Task 10: Tampilan desktop (3 kolom) + editor & preview

**Files:**
- Create: `src/ui/App.tsx`, `src/ui/layout/DesktopLayout.tsx`, `src/ui/layout/useIsMobile.ts`, `src/ui/components/{Sidebar,NoteList,Editor,Preview,SyncBadge,Banners}.tsx`, CSS module/berkas CSS per komponen
- Test: `src/ui/components/*.test.tsx`, `src/ui/App.test.tsx`

**Interfaces:**
- Consumes: `createAppStore`, `AppState`, `labels` (Task 9)
- Produces: `<App store={…} />`. `useIsMobile(): boolean` (`matchMedia('(max-width: 767px)')`). Komponen menerima store lewat context `StoreContext`.

Perilaku:
- **Sidebar:** "Semua catatan", daftar folder, tombol "+ Folder", dan daftar tag dengan jumlah (klik = `toggleTag`, tag aktif disorot).
- **NoteList:** kolom cari di atas. Tombol "+ Catatan" membuka input judul inline (Enter = `createNote`, kosong → "Tanpa judul"). Item menampilkan judul, tanggal `updated`, dan tag. Menu item: Pindahkan ke…, Hapus (dengan konfirmasi).
- **Editor:** input judul + CodeMirror 6 (`@codemirror/lang-markdown`) dan toggle mode `Edit | Preview | Berdampingan`.
- **Preview:** `markdown-it({ html: false, linkify: true })`. Link dibuka di browser sistem, bukan di webview.
- **SyncBadge:** label status + tombol Sync (`runSync`), selalu terlihat di header.
- **Banners:** sesuai `banner` di store, dengan tombol aksi dari `labels`.

- [ ] **Step 1: Tulis test yang gagal** (RTL, `matchMedia` di-mock sebagai desktop):
  - ketiga kolom tampil. Klik "+ Catatan", ketik "Rapat", Enter → item "Rapat" muncul dan editor terbuka
  - mengetik di editor lalu maju 1000 ms → `NoteStore` berisi teks tersebut
  - mengetik di kolom cari menyaring daftar. Klik tag di sidebar menyaring daftar
  - "Pindahkan ke… → pribadi" memindahkan catatan
  - `Preview` dengan isi `<script>alert(1)</script>` dirender sebagai teks (tidak ada elemen `script`). Link `javascript:` tidak dirender sebagai `href`
  - `SyncBadge` menampilkan `↻ sedang sync` saat status `syncing`
  - banner `auth` menampilkan teks dan tombol "Perbarui token"
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS. `npm run tauri dev` → cek visual di desktop.
- [ ] **Step 5: Commit** `feat(ui): tampilan desktop, editor & preview`.

---

### Task 11: Tampilan mobile (navigasi bertumpuk)

**Files:**
- Create: `src/ui/layout/MobileLayout.tsx`
- Modify: `src/ui/App.tsx` (pilih layout lewat `useIsMobile`)
- Test: `src/ui/layout/MobileLayout.test.tsx`

**Interfaces:**
- Consumes: komponen Task 10 (dipakai ulang, tanpa salinan)

- [ ] **Step 1: Tulis test yang gagal** (`matchMedia` di-mock < 768px):
  - layar awal = daftar folder. Pilih folder → daftar catatan dengan kolom cari dan filter tag. Pilih catatan → editor. Tombol kembali menyusuri langkah sebaliknya
  - tombol Edit/Preview di atas editor (tanpa mode berdampingan di mobile)
  - tombol kembali saat draft gagal disimpan memanggil `confirm`
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(ui): tampilan mobile`.

---

### Task 12: Adapter platform Tauri (FS, rahasia, pengaturan, perangkat)

**Files:**
- Create: `src/platform/{tauriFs,secrets,settings,device}.ts`, `src-tauri/src/secrets.rs`
- Modify: `src-tauri/Cargo.toml`, `src-tauri/src/lib.rs`, `src-tauri/capabilities/default.json`
- Test: `src/platform/tauriFs.test.ts`, `src/platform/device.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export function createTauriFs(api: typeof import('@tauri-apps/plugin-fs')): AppFs;  // api diinjeksi supaya bisa di-test
  export interface SecretStore { get(k: string): Promise<string | null>; set(k: string, v: string): Promise<void>; delete(k: string): Promise<void> }
  export function createSecretStore(): SecretStore;   // invoke('secret_get'|'secret_set'|'secret_delete')
  export interface Settings { mode: 'unset' | 'local' | 'remote'; remoteUrl?: string; deviceName: string }
  export interface SettingsStore { get(): Promise<Settings>; set(patch: Partial<Settings>): Promise<void> }
  export function createSettingsStore(): SettingsStore;   // plugin-store, file "settings.json"
  export function defaultDeviceName(hostname: string | null, platform: string): string; // slug, fallback = platform ("macos", "ios")
  ```
  Kunci token: `github-token`, service Keychain: `com.alxjze.catatanpribadi`.

  **Rahasia:** perintah Rust memakai crate `keyring` (v3, fitur `apple-native`), yang menyimpan ke Keychain di macOS maupun iOS. Satu implementasi untuk kedua platform.

- [ ] **Step 1: Tulis test yang gagal** untuk `createTauriFs` dengan API plugin-fs palsu:
  - file tidak ada → `readFile`/`stat` melempar error dengan `code === 'ENOENT'` (isomorphic-git bergantung pada ini)
  - `readFile(p, 'utf8')` → string. Tanpa encoding → `Uint8Array`
  - `stat` mengembalikan `isFile/isDirectory/isSymbolicLink`, `mtimeMs`, `size`, dan `mode` (`0o100644` untuk file, `0o40000` untuk dir)
  - `readlink`/`symlink` melempar `code === 'ENOSYS'`
  - `defaultDeviceName('Alex’s MacBook Pro', 'macos')` → `alexs-macbook-pro`. `(null, 'ios')` → `ios`
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi** adapter TS, perintah Rust `secret_get/secret_set/secret_delete`, registrasi plugin `fs`, `http` (izinkan `https://github.com/**`), `store`, `os`, dan izin di `capabilities/default.json` (scope fs `$APPDATA/notes/**`).
- [ ] **Step 4:** `npm test` → PASS. `npm run tauri dev` → simpan dan baca token lewat konsol dev berhasil.
- [ ] **Step 5: Commit** `feat(platform): adapter Tauri fs, rahasia, pengaturan`.

---

### Task 13: Setup, pengaturan, bootstrap, dan siklus hidup aplikasi

**Files:**
- Create: `src/ui/components/SetupScreen.tsx`, `src/ui/components/SettingsDialog.tsx`
- Modify: `src/main.tsx`, `src/ui/App.tsx`
- Test: `src/ui/components/SetupScreen.test.tsx`, `src/ui/App.test.tsx`

**Interfaces:**
- Consumes: semua unit di atas. `initLocal`, `connectRemote` (Task 7), `SecretStore`, `SettingsStore`, `createTauriFs`, `defaultDeviceName` (Task 12)
- Produces: `bootstrap(platform: { fs: AppFs; http: HttpClient; secrets: SecretStore; settings: SettingsStore; notesDir: string; device: string }): Promise<void>` di `main.tsx`. Di test, `platform` diganti tiruan.

Perilaku:
- `main.tsx`: `globalThis.Buffer = Buffer` (paket `buffer`) **sebelum** mengimpor isomorphic-git.
- `settings.mode === 'unset'` → `SetupScreen` dengan dua pilihan:
  - **Sambungkan repo:** input URL repo data dan token (tipe password). Jalankan `connectRemote`. Hanya jika hasilnya `ok`, simpan token ke `SecretStore` dan set mode `remote`. Hasil lain (`auth`/`not-found`/`offline`/`error`) ditampilkan di form dan token tidak disimpan.
  - **Pakai tanpa sync:** `initLocal`, lalu set mode `local`.
- `SettingsDialog`: nama perangkat, ganti token (target tombol "Perbarui token"), sambungkan remote dari mode lokal (memakai `connectRemote`), putuskan remote (hapus token, set mode `local`, catatan tetap ada).
- Siklus hidup: setelah `load()` → `scheduler.appOpened()`. `document.visibilitychange` ke `hidden` → `flushDraft()` lalu `scheduler.appBackgrounded()`.

- [ ] **Step 1: Tulis test yang gagal**:
  - mode `unset` → SetupScreen tampil. "Pakai tanpa sync" → layar utama tampil dan folder notes punya `.git`
  - "Sambungkan repo" dengan `connectRemote` palsu yang mengembalikan `auth` → pesan error tampil, `secrets.set` tidak dipanggil, mode tetap `unset`
  - "Sambungkan repo" sukses → token tersimpan di `SecretStore`, mode `remote`, `appOpened` terpanggil
  - event `visibilitychange` → `hidden` memanggil `flushDraft` lalu `appBackgrounded` (urutan diuji)
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat: setup, pengaturan, bootstrap, siklus hidup`.

---

### Task 14: Smoke test end-to-end dan dokumentasi

**Files:**
- Modify: `README.md` (cara membuat repo data + fine-grained token dengan izin *Contents: Read and write* hanya untuk repo itu, cara menjalankan dev/test, batasan v1)

- [ ] **Step 1:** Buat repo data privat uji `alxjze/catatan-pribadi-data-test` (minta persetujuan pemilik dulu) dan fine-grained token yang dibuat **oleh pemilik sendiri**.
- [ ] **Step 2: Smoke test desktop (macOS):** setup → sambungkan repo → buat folder, catatan, dan tag → cari → pindah folder → tombol Sync → cek file `.md` dan commit `sync: …` di GitHub.
- [ ] **Step 3: Smoke test iOS** (simulator, dan iPhone fisik jika ada): setup dengan repo yang sama → catatan dari Mac muncul. Edit di iOS → sync → muncul di Mac.
- [ ] **Step 4: Skenario konflik nyata:** edit catatan yang sama di Mac dan iOS tanpa sync di antaranya (iPhone fisik dalam mode pesawat; atau di simulator, edit di kedua sisi sebelum menekan Sync) → sync keduanya → muncul `(konflik-…)` dan banner konflik di perangkat kedua.
- [ ] **Step 5: Skenario error:** cabut token di GitHub → banner "Perbarui token". Matikan jaringan → `● belum tersinkron` dan aplikasi tetap bisa dipakai.
- [ ] **Step 6:** `npm run lint && npm run typecheck && npm test` → semua lolos, dan CI hijau.
- [ ] **Step 7: Commit** `docs: panduan penggunaan & batasan v1`.

---

## Cakupan spec → task

| Spec | Task |
|---|---|
| §1 kriteria 1 (CRUD, folder) | 3, 9, 10, 11 |
| §1 kriteria 2 (editor + preview) | 10, 11 |
| §1 kriteria 3 (cari & tag) | 2, 4, 9, 10 |
| §1 kriteria 4 (sync, tanpa kehilangan) | 5, 7, 9, 14 |
| §1 kriteria 5 (offline) | 7, 9, 14 |
| §1 kriteria 6 (Markdown standar) | 2, 3 |
| §3.2 token di keychain | 12, 13 |
| §4 format & aturan nama file | 2, 3 |
| §5.1 pemicu & single-flight | 7, 8, 13 |
| §5.2 langkah & tabel merge | 5, 7 |
| §5.3 status | 7, 9, 10 |
| §5.4 setup | 7, 13 |
| §6 error | 7, 9, 10, 13 |
| §7 tampilan | 10, 11 |
| §8 testing & CI | semua, 1 (CI), 14 (manual) |
| §10 risiko iOS | 1b |
