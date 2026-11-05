# Catatan Pribadi v1 (PWA) — Rencana Implementasi

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Membangun PWA catatan Markdown untuk iPhone dan Mac yang bisa dipakai offline (IndexedDB) dan menyinkronkan catatan ke repo GitHub privat lewat GitHub REST API.

**Architecture:** Ada lima unit. `storage/` (IndexedDB lewat `idb`), `search/` (MiniSearch), `sync/` (klien GitHub, `mergeTrees` murni, SyncEngine), `ui/` (React + Zustand), dan `pwa/` (service worker + manifest). Semua logika diuji di Node dengan `fake-indexeddb` dan server GitHub tiruan di memori yang dipasang sebagai `fetch`.

**Tech Stack:** React 18, TypeScript (strict), Vite 6, vite-plugin-pwa, Zustand, CodeMirror 6, markdown-it, MiniSearch, yaml, idb. Test: Vitest 3, React Testing Library, jsdom, fake-indexeddb. Lint/format: Biome.

**Spec:** `docs/superpowers/specs/2026-11-04-catatan-pribadi-design.md`

## Global Constraints

- **Node 18 harus cukup** (mesin pemilik: v18.15). Pilih versi yang `engines`-nya menerima Node 18: Vite 6, Vitest 3, jsdom 26, React 18. **Jangan pakai ESLint 9 atau typescript-eslint 8** (keduanya butuh Node ≥ 18.18); pakai Biome. CI menguji Node 18 **dan** 22.
- Tidak ada server sendiri. Satu-satunya host jaringan yang dihubungi adalah `https://api.github.com`.
- Satu catatan = satu file `.md` di repo data. Folder = notebook. Folder kosong = file `<folder>/.keep`.
- Frontmatter: `title`, `tags`, `created`, `updated` (ISO 8601 UTC tanpa milidetik, contoh `2026-11-04T10:00:00Z`).
- Nama file dibuat dari judul (slug) **saat catatan dibuat** dan tidak berubah saat judul diganti. Jika bentrok: `-2`, `-3`, …
- Tag = `tags` di frontmatter ∪ `#tag` di isi, huruf kecil, tanpa duplikat. `#tag` hanya dikenali jika didahului spasi atau awal baris dan tidak di dalam blok/inline code.
- UI mengabaikan file non-`.md`, `.keep`, dan path apa pun yang salah satu segmennya diawali `.`.
- File non-`.md` di repo data **tidak diunduh**, tetapi sha dan mode-nya dipertahankan di setiap commit sync.
- Hash blob = rumus Git `sha1("blob " + byteLength + "\0" + bytes)`, dengan isi di-encode UTF-8. Vektor uji: `"hello\n"` → `ce013625030ba8dba906f756967f9e9ca394464a`.
- Pesan commit sync: `sync: <nama-perangkat> <ISO timestamp>`. Author: `{ name: <nama-perangkat>, email: "<nama-perangkat>@catatan-pribadi.local" }`.
- Nama file konflik: `nama (konflik-<perangkat>).md`. Jika sudah ada: `nama (konflik-<perangkat>) 2.md`, `… 3.md`.
- Debounce sync otomatis **120000 ms**, debounce simpan otomatis **1000 ms**, dan coba ulang simpan yang gagal setiap **5000 ms**. Maksimal **6** unduhan/unggahan blob sekaligus.
- Label status sync (persis): `✓ tersinkron`, `● ada perubahan lokal`, `● belum tersinkron` (offline), `↻ sedang sync`, `⚠ error`.
- Breakpoint: `≥ 768px` = 3 kolom; `< 768px` = navigasi bertumpuk.
- Preview Markdown: `markdown-it` dengan `html: false`. Link `javascript:` tidak dirender.
- Token tidak boleh muncul di log, pesan error, atau URL. Token hanya dikirim sebagai header `Authorization: Bearer <token>` ke `https://api.github.com`.
- Header GitHub: `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`.
- Semua teks UI berbahasa Indonesia dan berasal dari `src/ui/labels.ts`.
- Perintah standar: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`. Keempatnya harus lolos di setiap commit.

## Review Focus

1. **Dua perangkat membuat catatan baru dengan nama file sama** (tidak ada di base, isi beda). Hasilnya harus konflik dengan dua salinan, bukan saling timpa. Test: `mergeTrees` "add/add berbeda" (Task 5).
2. **Judul yang menghasilkan slug kosong atau ilegal** (`"📌"`, `"???"`, `"Rapat: 5/11"`, `"CON"`). Hasilnya harus nama file valid yang tetap aman bila repo data dibuka di Windows/Obsidian, tanpa membuat subfolder. Test: `slugify` (Task 2).
3. **Menyambungkan repo yang sudah berisi catatan setelah memakai "Pakai tanpa sync"** (base kosong, `baseCommit` null). Hasilnya harus gabungan kedua sisi tanpa ada yang hilang. Test: integration "lokal lalu sambungkan" (Task 8).
4. **Mengetik saat sync menerapkan perubahan remote ke catatan yang sama.** Baik edit yang sudah tersimpan selama sync maupun ketikan di editor yang belum tersimpan harus jadi salinan konflik, bukan hilang. Test: integration "edit selama sync" (Task 8) dan app store "buffer belum tersimpan" (Task 10).
5. **Repo data berisi file non-`.md` dengan mode khusus** (`.obsidian/app.json`, gambar, skrip `100755`, symlink `120000`). Setelah sync dari perangkat mana pun, sha dan mode-nya harus sama persis. Test: integration "non-md dipertahankan" (Task 8).

---

## Struktur file

```
src/
  storage/
    note.ts          # Note, parseNote, serializeNote, extractTags, slugify
    db.ts            # openCatatanDb: skema IndexedDB (notes, sync, meta)
    noteStore.ts     # NoteStore: CRUD catatan & folder
    localRepo.ts     # LocalRepo: snapshot, base, apply hasil sync (satu transaksi)
    meta.ts          # MetaStore: pengaturan & token
  search/searchIndex.ts
  sync/
    tree.ts          # Tree, TreeEntry, gitBlobSha
    mergeTrees.ts    # mergeTrees, conflictPath
    github.ts        # GitHubClient, GitHubError, parseRepoUrl
    syncEngine.ts    # SyncEngine
    scheduler.ts     # createSyncScheduler
  pwa/
    register.ts      # registerApp, requestPersistence, isInstalled
  ui/
    labels.ts, appStore.ts, App.tsx, device.ts
    layout/DesktopLayout.tsx, layout/MobileLayout.tsx, layout/useIsMobile.ts
    components/Sidebar.tsx, NoteList.tsx, Editor.tsx, Preview.tsx, SyncBadge.tsx,
               Banners.tsx, SetupScreen.tsx, SettingsDialog.tsx
  main.tsx           # bootstrap
  test/setup.ts      # fake-indexeddb/auto, webcrypto polyfill, jest-dom
tests/
  fakeGitHub.ts      # server GitHub tiruan (dipasang sebagai fetch)
  fakeGitHub.test.ts
  sync.integration.test.ts
public/              # ikon PWA
vercel.json          # CSP + rewrite SPA
.github/workflows/ci.yml
```

Test unit diletakkan di samping filenya (`*.test.ts(x)`).

---

### Task 1: Scaffold Vite + React + TS, tooling, dan CI

**Files:**
- Create: hasil `npm create vite@6` (template `react-ts`), `biome.json`, `vitest.config.ts`, `src/test/setup.ts`, `src/smoke.test.ts`, `.github/workflows/ci.yml`
- Modify: `package.json`, `.gitignore`, `README.md` (bagian "Pengembangan")

**Interfaces:**
- Produces: script `dev`, `build` (`tsc -b && vite build`), `preview`, `lint` (`biome check .`), `format` (`biome format --write .`), `typecheck` (`tsc -b --noEmit` atau setara), `test` (`vitest run`). Field `"engines": { "node": ">=18.15" }`. Environment Vitest: `jsdom` untuk `src/ui/**`, `src/pwa/**`, dan `src/main.tsx`; `node` untuk yang lain. `src/test/setup.ts` dimuat untuk semua test.

- [ ] **Step 1: Scaffold** dengan `npm create vite@6` (template `react-ts`) di folder sementara, lalu salin ke root repo. Pertahankan `README.md` dan `docs/`, dan gabungkan `.gitignore`.
- [ ] **Step 2: Pasang dependensi**, dengan versi yang mendukung Node 18 (cek `engines` setiap paket bila ragu).
  Runtime: `react@18 react-dom@18 zustand idb minisearch markdown-it yaml @codemirror/state @codemirror/view @codemirror/commands @codemirror/lang-markdown`.
  Dev: `vite@6 @vitejs/plugin-react vitest@3 jsdom@26 @testing-library/react @testing-library/user-event @testing-library/jest-dom fake-indexeddb vite-plugin-pwa @biomejs/biome @types/markdown-it typescript`.
- [ ] **Step 3: `src/test/setup.ts`**: `import 'fake-indexeddb/auto'`, `import '@testing-library/jest-dom/vitest'`, dan jika `globalThis.crypto?.subtle` tidak ada, isi `globalThis.crypto` dengan `webcrypto` dari `node:crypto` (Node 18 tidak menyediakannya secara global).
- [ ] **Step 4: `biome.json`**: aktifkan linter + formatter (indent 2 spasi, kutip tunggal). Aturan `noRestrictedImports` melarang `react`/`zustand` di `src/storage/**`, `src/search/**`, dan `src/sync/**`, supaya logika tetap terpisah dari UI.
- [ ] **Step 5: `src/smoke.test.ts`**: `expect(typeof crypto.subtle.digest).toBe('function')` dan `expect(typeof indexedDB.open).toBe('function')`.
- [ ] **Step 6: Verifikasi** `npm run lint && npm run typecheck && npm test && npm run build`. Expected: semua lolos. `npm run dev` menyajikan halaman di `http://localhost:5173`.
- [ ] **Step 7: CI** `.github/workflows/ci.yml`: `ubuntu-latest`, matrix Node `18.x` dan `22.x`, `npm ci`, lalu `lint`, `typecheck`, `test`, `build`, untuk `push` dan `pull_request`.
- [ ] **Step 8: Commit** `chore: scaffold Vite + React + TS, Biome, Vitest, CI`.

---

### Task 2: Model catatan — parsing, serialisasi, tag, slug

**Files:**
- Create: `src/storage/note.ts`
- Test: `src/storage/note.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export interface Note {
    path: string;            // relatif, POSIX, contoh "kerja/ide-proyek.md"
    title: string;
    tags: string[];          // gabungan frontmatter + isi, lowercase, unik, terurut
    frontmatterTags: string[];
    created: string;         // ISO tanpa milidetik
    updated: string;
    body: string;            // tanpa frontmatter, line ending dinormalisasi ke \n
    frontmatterError: boolean;
  }
  export function parseNote(path: string, content: string, mtime: string): Note; // mtime ISO
  export function serializeNote(note: Note): string;
  export function extractTags(frontmatterTags: string[], body: string): string[];
  export function slugify(title: string): string;
  export function toIso(d: Date): string;   // "2026-11-04T10:00:00Z"
  ```

- [ ] **Step 1: Tulis test yang gagal**

```ts
const T = '2026-11-04T10:00:00Z';
test('frontmatter lengkap', () => {
  const n = parseNote('kerja/ide.md', '---\ntitle: Ide proyek\ntags: [ide, Kerja]\ncreated: 2026-11-04T10:00:00Z\nupdated: 2026-11-04T10:30:00Z\n---\nIsi #ide dan #Rencana\n', T);
  expect(n.title).toBe('Ide proyek');
  expect(n.tags).toEqual(['ide', 'kerja', 'rencana']);
  expect(n.frontmatterTags).toEqual(['ide', 'kerja']);
  expect(n.body).toBe('Isi #ide dan #Rencana\n');
  expect(n.frontmatterError).toBe(false);
});
test('tanpa frontmatter: judul dari nama file, waktu dari mtime', () => {
  const n = parseNote('a/belanja-mingguan.md', 'telur', '2026-01-02T03:04:05Z');
  expect(n.title).toBe('belanja-mingguan');
  expect(n.created).toBe('2026-01-02T03:04:05Z');
  expect(n.updated).toBe('2026-01-02T03:04:05Z');
});
test('frontmatter rusak ditandai', () => {
  const n = parseNote('x.md', '---\ntitle: [tidak tertutup\n---\nisi', T);
  expect(n.frontmatterError).toBe(true);
  expect(n.title).toBe('x');
});
test('CRLF dinormalisasi', () => {
  const n = parseNote('x.md', '---\r\ntitle: A\r\n---\r\nb #t\r\n', T);
  expect(n.title).toBe('A'); expect(n.body).toBe('b #t\n'); expect(n.tags).toEqual(['t']);
});
test('bukan tag: heading, URL, kode, tengah kata', () => {
  const body = '# Judul\nhttps://x.com/#bagian a#b `#inline`\n```\n#dalamkode\n```\n#asli #Asli';
  expect(extractTags([], body)).toEqual(['asli']);
});
test('serialize lalu parse = identitas', () => {
  const n = parseNote('x.md', '---\ntitle: A\ntags: [b]\ncreated: 2026-11-04T10:00:00Z\nupdated: 2026-11-04T10:00:00Z\n---\nisi\n', T);
  expect(parseNote('x.md', serializeNote(n), T)).toEqual(n);
});
test('toIso membuang milidetik', () => expect(toIso(new Date('2026-11-04T10:00:00.123Z'))).toBe(T));
test.each([
  ['Ide Proyek Baru', 'ide-proyek-baru'],
  ['Rapat: 5/11', 'rapat-5-11'],
  ['Café déjà vu', 'cafe-deja-vu'],
  ['📌', 'tanpa-judul'],
  ['???', 'tanpa-judul'],
  ['CON', 'con-catatan'],
  ['a'.repeat(200), 'a'.repeat(80)],
])('slugify(%s) = %s', (t, s) => expect(slugify(t)).toBe(s));
```

- [ ] **Step 2:** `npx vitest run src/storage/note.test.ts`. Expected: FAIL (modul tidak ada).
- [ ] **Step 3: Implementasi** di `src/storage/note.ts`. Frontmatter di-parse dengan `yaml`. Jika parse gagal atau hasilnya bukan objek, set `frontmatterError: true`. Tag di isi: buang blok ``` dan `inline code`, lalu regex `(?:^|\s)#([\p{L}\p{N}_-]+)` (flag `gmu`). `slugify`: NFKD, buang diakritik, lowercase, ganti selain `[a-z0-9]` dengan `-`, rapatkan dan potong `-`, maksimal 80 karakter. Hasil kosong → `tanpa-judul`. Nama terlarang Windows (`con prn aux nul com1-9 lpt1-9`) → tambah `-catatan`.
- [ ] **Step 4:** Jalankan test. Expected: PASS.
- [ ] **Step 5: Commit** `feat(storage): model catatan, frontmatter, tag, slug`.

---

### Task 3: IndexedDB dan NoteStore

**Files:**
- Create: `src/storage/db.ts`, `src/storage/noteStore.ts`
- Test: `src/storage/noteStore.test.ts`

**Interfaces:**
- Consumes: `Note`, `parseNote`, `serializeNote`, `slugify`, `toIso` (Task 2)
- Produces:
  ```ts
  // db.ts
  export interface NoteRecord { path: string; content: string; mtime: string }
  export interface CatatanSchema extends DBSchema {
    notes: { key: string; value: NoteRecord };          // keyPath "path"
    sync:  { key: 'base'; value: { tree: Array<[string, { sha: string; mode: string }]>; commit: string | null } };
    meta:  { key: string; value: unknown };
  }
  export type CatatanDb = IDBPDatabase<CatatanSchema>;
  export function openCatatanDb(name?: string): Promise<CatatanDb>;   // default "catatan-pribadi", versi 1

  // noteStore.ts
  export class NoteStore {
    constructor(db: CatatanDb, now?: () => Date);
    list(): Promise<Note[]>;                 // hanya .md yang terlihat (aturan Global Constraints)
    listFolders(): Promise<string[]>;        // dari path catatan + .keep; "" = root; terurut
    allPaths(): Promise<Set<string>>;        // semua path di store, termasuk .keep
    read(path: string): Promise<Note | null>;
    create(folder: string, title: string): Promise<Note>;   // title kosong → "Tanpa judul"
    save(note: Note): Promise<Note>;         // updated = now; tulis serializeNote
    saveAs(note: Note, path: string): Promise<Note>;        // tulis salinan ke path lain
    remove(path: string): Promise<void>;
    move(path: string, toFolder: string): Promise<Note>;    // nama bentrok → -2, -3
    createFolder(path: string): Promise<void>;              // tulis "<path>/.keep" berisi ""
  }
  ```
  Error IndexedDB dilempar apa adanya; UI yang menanganinya (Task 10).

- [ ] **Step 1: Tulis test yang gagal.** Setiap test memakai nama DB unik, misalnya `crypto.randomUUID()`, dan `now` tetap:
  - `create('kerja','Ide Proyek')` → path `kerja/ide-proyek.md` dengan `created === updated === toIso(now)`. Kalau dipanggil dua kali, yang kedua `kerja/ide-proyek-2.md`.
  - `save({...n, title:'Judul Baru'})` → path **tetap**, `updated` berubah, `created` tetap.
  - Record mentah `.obsidian/x.md`, `kerja/.keep`, dan `gambar.png` ada di `notes`. `list()` tidak mengembalikan ketiganya, dan `listFolders()` = `['', 'kerja']`.
  - `createFolder('pribadi')` → `listFolders()` berisi `pribadi`, dan `list()` tidak berubah.
  - `move('kerja/ide-proyek.md','pribadi')` saat `pribadi/ide-proyek.md` sudah ada → `pribadi/ide-proyek-2.md`, dan path asal hilang.
  - `remove` → `read()` mengembalikan `null`.
  - Record dengan frontmatter rusak yang hanya di-`read` → `content` di DB tidak berubah sama sekali.
  - Record tanpa frontmatter → `created` dan `updated` = `mtime` record.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(storage): IndexedDB + NoteStore`.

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
    index(notes: Note[]): void;
    upsert(note: Note): void;
    remove(path: string): void;
    query(text: string, tags: string[]): Set<string>;   // path; tag = AND; teks kosong = semua
    allTags(): Array<{ tag: string; count: number }>;   // urut count desc, lalu nama
  }
  ```

- [ ] **Step 1: Tulis test yang gagal:**
  - `"rapat"` cocok di judul maupun isi. `"rap"` (prefix) dan `"rapta"` (typo) juga cocok, dengan `prefix: true`, `fuzzy: 0.2`, `combineWith: 'AND'`, dan boost judul 2.
  - `query('', ['kerja','ide'])` hanya mengembalikan catatan yang punya kedua tag.
  - `query('rapat', ['kerja'])` = irisan teks dan tag.
  - Setelah `upsert` dengan isi baru, teks lama tidak cocok lagi. Setelah `remove`, path hilang dari hasil.
  - `allTags()` → `[{tag:'kerja',count:2},{tag:'ide',count:1}]`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi** dengan MiniSearch (`idField: 'path'`, fields `title` dan `body`). Filter tag memakai peta `path → tags` milik sendiri.
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(search): indeks teks & tag`.

---

### Task 5: Primitif sync — tree, hash blob, `mergeTrees`

**Files:**
- Create: `src/sync/tree.ts`, `src/sync/mergeTrees.ts`
- Test: `src/sync/tree.test.ts`, `src/sync/mergeTrees.test.ts`

**Interfaces:**
- Produces:
  ```ts
  // tree.ts
  export interface TreeEntry { sha: string; mode: string }   // "100644" | "100755" | "120000" | "160000"
  export type Tree = Map<string, TreeEntry>;
  export const FILE_MODE = '100644';
  export function gitBlobSha(bytes: Uint8Array): Promise<string>;   // crypto.subtle SHA-1
  export function utf8(text: string): Uint8Array;
  export function isDownloadable(path: string): boolean;            // .md atau nama file ".keep"
  export function sameEntry(a?: TreeEntry, b?: TreeEntry): boolean; // sha && mode sama; undefined === undefined

  // mergeTrees.ts
  export interface MergeResult {
    files: Map<string, { side: 'local' | 'remote'; sourcePath: string }>;  // target path → sumber
    conflicts: Array<{ path: string; conflictPath: string }>;
  }
  export function mergeTrees(base: Tree, local: Tree, remote: Tree, device: string): MergeResult;
  export function conflictPath(path: string, device: string, taken: Set<string>): string;
  ```
  Path yang tidak ada di `files` berarti dihapus. "Berubah" = `!sameEntry(base.get(p), x.get(p))`.

- [ ] **Step 1: Tulis test yang gagal:**
  - `gitBlobSha(utf8('hello\n'))` → `'ce013625030ba8dba906f756967f9e9ca394464a'`. `gitBlobSha(new Uint8Array())` → `'e69de29bb2d1d6434b8b29ae775ad8c2e48c5391'`.
  - `isDownloadable`: `a.md` dan `kerja/.keep` → true. `gambar.png` dan `.obsidian/app.json` → false.
  - Satu test `mergeTrees` per baris tabel spec §5.2, termasuk **add/add berbeda** dan add/add identik (Review Focus #1).
  - Konflik di `kerja/ide.md` dengan device `laptop` → `files.get('kerja/ide.md') = {side:'remote', sourcePath:'kerja/ide.md'}`, `files.get('kerja/ide (konflik-laptop).md') = {side:'local', sourcePath:'kerja/ide.md'}`, dan `conflicts = [{path:'kerja/ide.md', conflictPath:'kerja/ide (konflik-laptop).md'}]`.
  - `conflictPath('a.md','laptop', new Set(['a (konflik-laptop).md']))` → `'a (konflik-laptop) 2.md'`. File tanpa ekstensi: `conflictPath('LICENSE','x', new Set())` → `'LICENSE (konflik-x)'`.
  - Perubahan **mode saja** (sha sama, `100644` → `100755`) dihitung sebagai perubahan.
  - Base kosong + lokal `{a}` + remote `{b}` → keduanya ada di `files`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi** dengan iterasi union path. Tanpa I/O, dan jalan di Node maupun browser.
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(sync): tree, hash blob, mergeTrees`.

---

### Task 6: Klien GitHub API

**Files:**
- Create: `src/sync/github.ts`
- Test: `src/sync/github.test.ts`

**Interfaces:**
- Consumes: `Tree`, `TreeEntry` (Task 5)
- Produces:
  ```ts
  export interface RepoRef { owner: string; repo: string }
  export function parseRepoUrl(input: string): RepoRef | null;
  export type GitHubErrorKind = 'auth' | 'not-found' | 'rate-limit' | 'not-fast-forward' | 'offline' | 'truncated' | 'http';
  export class GitHubError extends Error { readonly kind: GitHubErrorKind; readonly status?: number }
  export interface Author { name: string; email: string; date: string }
  export interface GitHubClient {
    checkAccess(): Promise<void>;                       // GET /repos/{o}/{r}; permissions.push false → 'auth'
    getHead(): Promise<string | null>;                  // GET git/ref/heads/main; 409 (repo kosong) atau 404 → null
    initEmpty(message: string): Promise<void>;          // PUT contents/.keep (content ""), untuk repo kosong
    getTree(commitSha: string): Promise<Tree>;          // GET git/commits → GET git/trees/{sha}?recursive=1; ambil type blob & commit; truncated → 'truncated'
    getBlob(sha: string): Promise<Uint8Array>;          // GET git/blobs (base64, abaikan newline)
    createBlob(bytes: Uint8Array): Promise<string>;     // POST git/blobs {encoding:'base64'}
    createTree(tree: Tree): Promise<string>;            // POST git/trees, pohon lengkap, tanpa base_tree; mode 160000 → type 'commit', lainnya 'blob'
    createCommit(message: string, treeSha: string, parents: string[], author: Author): Promise<string>;
    updateHead(sha: string): Promise<void>;             // PATCH git/refs/heads/main {sha, force:false}; 422 → 'not-fast-forward'
  }
  export function createGitHubClient(opts: { repo: RepoRef; token: string; fetchImpl?: typeof fetch }): GitHubClient;
  ```
  Pemetaan error: `fetch` melempar → `offline`. 401 → `auth`. 403/429 dengan `x-ratelimit-remaining: 0` atau header `retry-after` → `rate-limit`. 403 lainnya → `auth`. 404 → `not-found` (kecuali `getHead`). Selain itu → `http` dengan status. Pesan error tidak pernah memuat token.

- [ ] **Step 1: Tulis test yang gagal** dengan `fetch` palsu yang mencatat request:
  - `parseRepoUrl`: `https://github.com/alxjze/catatan`, `…/catatan.git`, `…/catatan/`, dan `alxjze/catatan` → `{owner:'alxjze', repo:'catatan'}`. `https://gitlab.com/a/b` dan `foo` → `null`.
  - Setiap request: URL `https://api.github.com/repos/alxjze/catatan/...`, header `Authorization: Bearer t0k3n`, `Accept`, dan `X-GitHub-Api-Version` sesuai Global Constraints.
  - `getHead` dengan 409 → `null`. Dengan 200 → `object.sha`.
  - `getTree` membuang entri `type: 'tree'`, mempertahankan `mode`, dan melempar `truncated` saat `truncated: true`.
  - `getBlob` mendekode base64 yang berisi newline menjadi byte yang tepat, termasuk karakter UTF-8 seperti `é` dan `📌`.
  - `createTree` mengirim `[{path, mode, type, sha}]`, dengan `type: 'commit'` untuk `160000`.
  - `updateHead` mengirim `force: false`. 422 → `GitHubError` dengan `kind 'not-fast-forward'`.
  - Pemetaan error untuk 401, 403 + `x-ratelimit-remaining: 0`, 403 biasa, 404, `TypeError` dari `fetch`, dan 500. Untuk semuanya, `String(err)` dan `err.message` tidak mengandung `t0k3n`.
  - `checkAccess` dengan `permissions.push: false` → `auth`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.** Base64 dibuat tanpa `Buffer` (pakai `btoa`/`atob` per potongan), supaya jalan di browser.
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(sync): klien GitHub API`.

---

### Task 7: Server GitHub tiruan (alat test)

**Files:**
- Create: `tests/fakeGitHub.ts`
- Test: `tests/fakeGitHub.test.ts`

**Interfaces:**
- Consumes: `gitBlobSha`, `Tree` (Task 5), `createGitHubClient` (Task 6). Test-nya memakai klien sungguhan terhadap tiruan.
- Produces:
  ```ts
  export interface FakeGitHub {
    fetch: typeof fetch;                       // dipasang sebagai fetchImpl
    token: string;                             // token valid; token lain → 401
    owner: string; repo: string;               // "alxjze" / "catatan-data"
    head(): string | null;
    files(): Map<string, { text: string; mode: string }>;   // isi tree HEAD (blob didekode UTF-8)
    seed(files: Record<string, string | { bytes: Uint8Array; mode: string }>, message?: string): Promise<string>; // commit langsung ke main
    onRequest?: (method: string, path: string) => Promise<void>;   // hook sebelum request diproses
    requests: Array<{ method: string; path: string }>;
    setRateLimited(on: boolean): void;
    setPushAllowed(on: boolean): void;
  }
  export function createFakeGitHub(opts?: { empty?: boolean }): FakeGitHub;
  ```
  Endpoint yang ditiru (perilaku seperti GitHub):
  - `GET /repos/{o}/{r}` → `{ permissions: { push } }`
  - `GET git/ref/heads/main` → 409 jika kosong
  - `PUT contents/{path}` → hanya untuk repo kosong, membuat commit pertama
  - `GET git/commits/{sha}`
  - `GET git/trees/{sha}?recursive=1` (entri blob dan tree, `truncated: false`)
  - `GET`/`POST git/blobs` (base64; sha dihitung dengan `gitBlobSha`)
  - `POST git/trees` (path bersarang dibangun menjadi subtree)
  - `POST git/commits`
  - `PATCH git/refs/heads/main` → 422 jika commit baru tidak menurunkan HEAD saat ini, kecuali `force`

  Repo/owner lain → 404. Rate limited → 403 + `x-ratelimit-remaining: 0`.

- [ ] **Step 1: Tulis test yang gagal** (memakai `createGitHubClient` dengan `fetchImpl: fake.fetch`):
  - repo kosong: `getHead()` → `null`. Setelah `initEmpty`, head ada dan `files()` berisi `.keep`.
  - siklus lengkap `createBlob` → `createTree({'a/b.md':…})` → `createCommit` → `updateHead` → `files()` berisi `a/b.md`, dan `getTree(head)` mengembalikan `a/b.md` dengan sha yang benar.
  - `updateHead` dengan commit yang parent-nya bukan HEAD → `not-fast-forward`.
  - token salah → `auth`. `setRateLimited(true)` → `rate-limit`. Repo lain → `not-found`.
  - `seed` dengan `{bytes, mode:'100755'}` → `getTree` mengembalikan mode `100755`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi** penyimpanan objek di memori (blob, tree, commit berdasarkan sha). Sha tree dan commit boleh berupa hash isi JSON (tidak perlu format Git asli), selama konsisten dan unik.
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `test: server GitHub tiruan`.

---

### Task 8: LocalRepo dan SyncEngine

**Files:**
- Create: `src/storage/localRepo.ts`, `src/sync/syncEngine.ts`
- Test: `src/storage/localRepo.test.ts`, `src/sync/syncEngine.test.ts`, `tests/sync.integration.test.ts`

**Interfaces:**
- Consumes: `CatatanDb`, `NoteRecord` (Task 3); `Tree`, `gitBlobSha`, `utf8`, `isDownloadable`, `FILE_MODE`, `mergeTrees`, `conflictPath` (Task 5); `GitHubClient`, `GitHubError` (Task 6); `createFakeGitHub` (Task 7, hanya di test)
- Produces:
  ```ts
  // localRepo.ts
  export interface SyncBase { tree: Tree; commit: string | null }   // tree mencakup entri non-md
  export interface ApplyInput {
    snapshot: Map<string, string>;     // path → isi, saat sync mulai
    writes: Map<string, string>;       // path → isi baru
    deletes: string[];
    base: SyncBase;                    // base baru
    device: string;
  }
  export class LocalRepo {
    constructor(db: CatatanDb, now?: () => Date);
    snapshot(): Promise<Map<string, string>>;   // semua record yang isDownloadable
    getBase(): Promise<SyncBase>;               // default { tree: empty, commit: null }
    apply(input: ApplyInput): Promise<{ changedPaths: string[]; conflicts: string[] }>;
  }

  // syncEngine.ts
  export type SyncState = 'synced' | 'dirty' | 'offline' | 'syncing' | 'error';
  export interface SyncStatus { state: SyncState; message?: string; lastSyncedAt?: string }
  export type SyncResult =
    | { kind: 'ok'; conflicts: string[]; changedPaths: string[] }
    | { kind: 'local-only' }
    | { kind: 'offline' } | { kind: 'auth' } | { kind: 'not-found' } | { kind: 'rate-limit' }
    | { kind: 'error'; message: string };
  export interface SyncEngineOptions {
    repo: LocalRepo;
    github: () => Promise<GitHubClient | null>;   // null = belum ada remote
    device: () => string;
    now?: () => Date;
  }
  export class SyncEngine {
    constructor(opts: SyncEngineOptions);
    sync(): Promise<SyncResult>;           // single-flight: panggilan saat berjalan → tepat satu putaran tambahan
    hasLocalChanges(): Promise<boolean>;   // snapshot ≠ base untuk path downloadable
    readonly status: SyncStatus;
    subscribe(cb: (s: SyncStatus) => void): () => void;
  }
  ```

  **`LocalRepo.apply`** berjalan dalam **satu transaksi** readwrite atas `notes` dan `sync`, tanpa `await` pada apa pun selain operasi IDB di dalamnya. Untuk setiap path di `writes`/`deletes`: kalau isi saat ini ≠ `snapshot.get(path)` (diedit atau dibuat selama sync), simpan dulu isi saat ini ke `conflictPath(path, device, semua path)`, lalu terapkan write/delete. Record yang ditulis mendapat `mtime = now`. Setelah itu simpan `base`. `changedPaths` = path yang isinya berbeda dari snapshot setelah apply (termasuk yang dihapus). `conflicts` = path salinan konflik yang dibuat di sini.

  **`SyncEngine.sync()`** (spec §5.2):
  1. `github()` → `null` → `local-only` (status `dirty` jika `hasLocalChanges`, selain itu `synced`).
  2. `head = getHead()`. Kalau `null`, jalankan `initEmpty('sync: <device> <ISO>')` lalu ambil head lagi.
  3. `remote = getTree(head)`, `base = getBase()`, `snap = snapshot()`. `local` = sha `snap` (mode `FILE_MODE`) ∪ entri non-downloadable dari `base.tree`.
  4. Jika `local` sama dengan `base.tree` dan `head === base.commit` → `ok` tanpa perubahan.
  5. `m = mergeTrees(base.tree, local, remote, device)`. Tree hasil: untuk side `remote` pakai entri remote; untuk side `local` pakai sha lokal dengan `FILE_MODE`.
  6. Unduh blob remote yang dibutuhkan, yaitu path downloadable dengan side `remote` yang isinya berbeda dari snapshot (maksimal 6 sekaligus).
  7. Jika tree hasil ≠ `remote`: unggah blob lokal yang sha-nya belum ada di `remote` atau `base`, lalu `createTree`, `createCommit(pesan, tree, [head], author)`, dan `updateHead`. Kalau `not-fast-forward`, ulangi dari langkah 2 **satu kali**. Kalau masih gagal → `error`.
  8. `repo.apply({ snapshot: snap, writes, deletes, base: { tree: hasil, commit: commitBaru ?? head }, device })`.
  9. Kembalikan `ok` dengan `conflicts` = konflik merge ∪ konflik apply, dan `changedPaths` dari apply.

  Pemetaan `GitHubError`: `auth`, `not-found`, `rate-limit`, dan `offline` → hasil dengan kind yang sama. `truncated`/`http` → `error`. Status: `syncing` saat berjalan; setelah selesai `synced`, `offline` (`● belum tersinkron`), atau `error` (pesan bahasa Indonesia, tanpa token).

- [ ] **Step 1: Tulis unit test `localRepo.test.ts` yang gagal:**
  - `apply` menulis, menghapus, dan menyimpan base. `getBase()` mengembalikan tree yang sama, dengan mode tetap.
  - Path yang diedit setelah snapshot lalu ditimpa oleh `writes` → ada salinan `… (konflik-<device>).md` berisi editan, path asli berisi isi baru, dan keduanya tercantum di `changedPaths`/`conflicts`.
  - Path yang dibuat setelah snapshot dan tidak disentuh `writes`/`deletes` → dibiarkan apa adanya.
  - Kalau satu operasi di dalam transaksi gagal (simulasikan dengan `writes` berisi nilai yang membuat `put` melempar), tidak ada perubahan yang tersimpan sama sekali, termasuk base.
- [ ] **Step 2: Tulis integration test yang gagal** (`tests/sync.integration.test.ts`). Dua perangkat, masing-masing dengan DB terpisah dan `device` `mac`/`iphone`, terhubung ke satu `createFakeGitHub()`:
  - **repo kosong:** A membuat `a.md` lalu sync → `ok`, dan `fake.files()` berisi `a.md` dan `.keep`. B sync → B punya `a.md`.
  - **edit berbeda:** A ubah `a.md`, B buat `b.md`, lalu sync A, B, A → kedua perangkat dan remote punya kedua perubahan, tanpa konflik.
  - **konflik:** A dan B ubah `a.md` dengan isi berbeda. Sync A lalu B → B punya `a.md` (isi A) dan `a (konflik-iphone).md` (isi B), dan `conflicts` berisi path itu. Setelah A sync, A juga punya keduanya.
  - **hapus vs edit:** A hapus `a.md`, B edit `a.md`, keduanya sync → `a.md` ada dengan isi B di semua sisi.
  - **ref ditolak lalu diulang:** `fake.onRequest` menjalankan `await B.sync()` sekali sebelum PATCH ref pertama dari A → hasil A `ok`, dan `fake.files()` berisi perubahan A dan B.
  - **lokal lalu sambungkan (Review Focus #3):** remote sudah berisi `x.md` (lewat `seed`). B dimulai dengan `github → null`, membuat `y.md`, sync → `local-only`. Lalu `github` diaktifkan dan B sync → remote dan B punya `x.md` dan `y.md`.
  - **non-md dipertahankan (Review Focus #5):** `seed` dengan `.obsidian/app.json`, `run.sh` (mode `100755`), dan `link` (mode `120000`). A edit `a.md` lalu sync → ketiganya tetap ada di `fake.files()` dengan sha dan mode yang sama, tidak pernah diunduh (cek `fake.requests` tidak ada `GET git/blobs` untuk sha mereka), dan tidak muncul di `NoteStore.list()`.
  - **edit selama sync (Review Focus #4):** A punya `a.md`, remote mengubah `a.md` (lewat `seed`). `fake.onRequest` pada `GET git/blobs` pertama menulis isi baru ke `a.md` di DB A lewat `NoteStore.save` → setelah sync, A punya `a.md` (isi remote) dan salinan konflik berisi editan itu, dan sync berikutnya mengunggah salinan tersebut.
  - **idempoten:** setelah sync sukses, panggil `sync()` lagi → `ok` tanpa `POST`/`PATCH` (cek `fake.requests`).
  - **apply gagal setelah push:** A mengubah `a.md`, lalu buat `apply` melempar sekali (bungkus `LocalRepo`) → hasilnya `error`. Sync berikutnya → `ok`, tanpa salinan konflik, dan remote berisi isi A.
- [ ] **Step 3: Tulis unit test `syncEngine.test.ts` yang gagal** (GitHubClient palsu):
  - `getHead` melempar `offline` → `{kind:'offline'}`, status `offline`.
  - `auth`/`not-found`/`rate-limit` diteruskan sebagai kind yang sama. `http` → `error` dengan pesan yang tidak mengandung token.
  - `github()` → `null` → `local-only`.
  - Dua `sync()` bersamaan → `getHead` dipanggil tepat 2 kali, dan tiga panggilan bersamaan juga tetap 2.
  - Urutan status yang diterima `subscribe`: `syncing`, lalu `synced`.
- [ ] **Step 4:** `npm test`. Expected: test baru FAIL.
- [ ] **Step 5: Implementasi** `localRepo.ts` dan `syncEngine.ts`.
- [ ] **Step 6:** `npm test`. Expected: semua PASS.
- [ ] **Step 7: Commit** `feat(sync): LocalRepo + SyncEngine`.

---

### Task 9: Penjadwal sync

**Files:**
- Create: `src/sync/scheduler.ts`
- Test: `src/sync/scheduler.test.ts`

**Interfaces:**
- Consumes: `SyncResult` (Task 8)
- Produces:
  ```ts
  export interface SyncScheduler {
    noteEdited(): void; appVisible(): void; appHidden(): void; manual(): Promise<SyncResult>;
    dispose(): void;
  }
  export function createSyncScheduler(sync: () => Promise<SyncResult>, opts?: { idleMs?: number }): SyncScheduler; // default 120000
  ```

- [ ] **Step 1: Tulis test yang gagal** (fake timers):
  - `noteEdited()` tiga kali dengan jeda 30 detik → `sync` dipanggil sekali, tepat 120000 ms setelah edit terakhir.
  - `appVisible()`, `appHidden()`, dan `manual()` memanggil `sync` segera dan membatalkan debounce yang tertunda.
  - `dispose()` membatalkan timer.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(sync): penjadwal debounce 2 menit`.

---

### Task 10: App store (Zustand) dan teks UI

**Files:**
- Create: `src/ui/appStore.ts`, `src/ui/labels.ts`
- Test: `src/ui/appStore.test.ts`

**Interfaces:**
- Consumes: `NoteStore` (Task 3), `SearchIndex` (Task 4), `conflictPath` (Task 5), `SyncEngine`, `SyncStatus`, `SyncResult` (Task 8), `SyncScheduler` (Task 9)
- Produces:
  ```ts
  export interface AppDeps { notes: NoteStore; search: SearchIndex; engine: SyncEngine;
    scheduler: SyncScheduler; device: () => string; now?: () => Date }
  export type Banner =
    | { kind: 'auth' | 'not-found' | 'rate-limit' | 'write-failed' | 'update-available' | 'not-installed' }
    | { kind: 'conflicts'; paths: string[] };
  export interface AppState {
    notes: Note[]; folders: string[]; tags: Array<{ tag: string; count: number }>;
    selectedFolder: string | null;      // null = semua
    selectedPath: string | null;
    draft: { path: string; title: string; body: string; dirty: boolean } | null;
    query: string; tagFilter: string[];
    visibleNotes(): Note[];             // folder ∩ query ∩ tag, urut updated desc
    syncStatus: SyncStatus;
    banners: Banner[];
    load(): Promise<void>;
    selectFolder(f: string | null): void;
    selectNote(p: string | null): Promise<boolean>;   // false = batal
    setQuery(q: string): void; toggleTag(t: string): void;
    createNote(folder: string, title: string): Promise<void>;
    editDraft(patch: { title?: string; body?: string }): void;
    flushDraft(): Promise<void>;
    deleteNote(p: string): Promise<void>; moveNote(p: string, folder: string): Promise<void>;
    createFolder(path: string): Promise<void>;
    runSync(): Promise<void>;
    showBanner(b: Banner): void; dismissBanner(kind: Banner['kind']): void;
  }
  export function createAppStore(deps: AppDeps, confirm: (msg: string) => boolean): UseBoundStore<StoreApi<AppState>>;
  ```
  `labels.ts` mengekspor semua teks UI, antara lain:
  - `status: Record<SyncState, string>` dengan label persis dari Global Constraints (`synced` → `✓ tersinkron`, `dirty` → `● ada perubahan lokal`, `offline` → `● belum tersinkron`, `syncing` → `↻ sedang sync`, `error` → `⚠ error`)
  - `bannerAuth: 'Token GitHub tidak valid atau kedaluwarsa.'`, `actionUpdateToken: 'Perbarui token'`
  - `bannerNotFound: 'Repo catatan tidak ditemukan.'`, `actionOpenSettings: 'Buka pengaturan'`
  - `bannerRateLimit: 'Batas GitHub tercapai, dicoba lagi nanti.'`
  - `bannerWriteFailed: 'Gagal menyimpan catatan. Perubahan masih ada di editor dan akan dicoba lagi.'`
  - `bannerConflicts: (n: number) => \`Ada konflik di ${n} catatan. Cek file berikut:\``
  - `bannerUpdate: 'Versi baru tersedia.'`, `actionReload: 'Muat ulang'`
  - `bannerNotInstalled: 'Tambahkan ke Layar Utama/Dock supaya catatan tidak dihapus Safari.'`
  - `confirmLeaveUnsaved: 'Catatan ini belum tersimpan. Tetap keluar?'`
  - `confirmDelete: (title: string) => \`Hapus "${title}"?\``
  - `untitled: 'Tanpa judul'`

  Aturan:
  - **Autosave:** `editDraft` menjadwalkan `NoteStore.save` 1000 ms setelah edit terakhir, lalu `search.upsert` dan `scheduler.noteEdited()`.
  - **Gagal simpan:** banner `write-failed`, draft tetap `dirty`, dan dicoba ulang setiap 5000 ms sampai berhasil (lalu banner hilang).
  - **`selectNote`:** selalu `flushDraft()` dulu. Kalau draft masih `dirty` karena gagal simpan → `confirm(confirmLeaveUnsaved)`, dan hanya pindah jika jawabannya `true`.
  - **`runSync`:** `flushDraft()`, catat isi draft, `engine.sync()`, lalu muat ulang `notes`, `folders`, indeks, dan `tags`. Jika path terbuka ada di `changedPaths`:
    - draft tidak berubah sejak sync mulai → muat ulang draft dari store (atau tutup jika catatannya terhapus)
    - draft berubah sejak sync mulai (Review Focus #4) → `NoteStore.saveAs(draft, conflictPath(path, device, allPaths))`, muat ulang draft dari store, dan tambahkan path salinan ke banner `conflicts`
  - **Hasil sync → banner:** `auth`, `not-found`, `rate-limit` → banner yang sesuai. `ok` dengan konflik → banner `conflicts`.
  - `syncStatus` mengikuti `engine.subscribe`.

- [ ] **Step 1: Tulis test yang gagal** (NoteStore + SearchIndex asli di fake-indexeddb, engine/scheduler palsu, fake timers):
  - `createNote('kerja','Ide')` → muncul di `visibleNotes()` dan terpilih.
  - `editDraft({body:'x'})`, maju 999 ms → belum tersimpan. Maju 1 ms → tersimpan, dan `scheduler.noteEdited` dipanggil sekali.
  - `setQuery` + `toggleTag` menyaring dengan benar, urut `updated` desc.
  - `moveNote` memperbarui `folders` dan path terpilih. `deleteNote` menghapus dan mengosongkan pilihan.
  - `NoteStore.save` melempar → banner `write-failed`, draft tetap. Setelah pulih, maju 5000 ms → tersimpan dan banner hilang. `selectNote` saat gagal memanggil `confirm` dan menghormati jawabannya.
  - Engine `auth` → banner `auth`. `ok` dengan konflik → banner `conflicts` berisi path.
  - **Buffer belum tersimpan (Review Focus #4):** engine palsu menulis isi remote ke catatan terbuka lalu mengembalikan `changedPaths` berisi path itu. Selama `sync` tertunda, panggil `editDraft({body:'ketikan baru'})` → setelah selesai, draft = isi remote, ada salinan `… (konflik-<device>).md` berisi `ketikan baru`, dan banner `conflicts` muncul.
  - Catatan terbuka dihapus oleh sync (draft bersih) → `selectedPath` dan `draft` menjadi `null`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS.
- [ ] **Step 5: Commit** `feat(ui): app store, autosave, integrasi sync`.

---

### Task 11: Tampilan Mac/iPad (3 kolom) + editor & preview

**Files:**
- Create: `src/ui/App.tsx`, `src/ui/layout/DesktopLayout.tsx`, `src/ui/layout/useIsMobile.ts`, `src/ui/components/{Sidebar,NoteList,Editor,Preview,SyncBadge,Banners}.tsx`, `src/ui/styles.css`
- Test: `src/ui/components/*.test.tsx`

**Interfaces:**
- Consumes: `createAppStore`, `AppState`, `labels` (Task 10)
- Produces: `<App store={…} />`, `StoreContext`, dan `useIsMobile(): boolean` (`matchMedia('(max-width: 767px)')`). Komponen menerima store lewat `StoreContext`.

Perilaku:
- **Sidebar:** "Semua catatan", daftar folder, tombol "+ Folder" (input nama inline), dan daftar tag dengan jumlah. Klik tag = `toggleTag`, dan tag aktif disorot.
- **NoteList:** kolom cari di atas. "+ Catatan" membuka input judul inline (Enter = `createNote`, kosong → "Tanpa judul"). Item menampilkan judul, tanggal `updated` (format `id-ID`), dan tag. Menu item: "Pindahkan ke…" dan "Hapus" (dengan `confirmDelete`).
- **Editor:** input judul + CodeMirror 6 (`@codemirror/lang-markdown`, line wrapping), dan toggle `Edit | Preview | Berdampingan`.
- **Preview:** `markdown-it({ html: false, linkify: true })`. Link dibuka dengan `target="_blank" rel="noopener noreferrer"`.
- **SyncBadge:** label status + tombol "Sync" (`runSync`), selalu terlihat di header.
- **Banners:** satu baris per banner, dengan tombol aksi dari `labels` dan tombol tutup.
- **CSS:** variabel warna dengan mode gelap lewat `prefers-color-scheme`, font sistem (`-apple-system`), dan `padding: env(safe-area-inset-*)`.

- [ ] **Step 1: Tulis test yang gagal** (RTL, `matchMedia` di-mock sebagai lebar desktop):
  - Ketiga kolom tampil. Klik "+ Catatan", ketik "Rapat", Enter → item "Rapat" muncul dan editor terbuka dengan judul "Rapat".
  - Mengetik di editor lalu maju 1000 ms → `NoteStore.read` berisi teks tersebut.
  - Kolom cari menyaring daftar. Klik tag menyaring daftar.
  - "Pindahkan ke… → pribadi" memindahkan catatan.
  - `Preview` dengan `<script>alert(1)</script>` dirender sebagai teks (tidak ada elemen `script`). `[x](javascript:alert(1))` tidak menghasilkan `href` berawalan `javascript:`.
  - `SyncBadge` menampilkan `↻ sedang sync` saat status `syncing`.
  - Banner `auth` menampilkan `bannerAuth` dan tombol "Perbarui token".
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** Jalankan. Expected: PASS. `npm run dev` lalu cek visual di Safari Mac.
- [ ] **Step 5: Commit** `feat(ui): tampilan 3 kolom, editor & preview`.

---

### Task 12: Tampilan iPhone (navigasi bertumpuk)

**Files:**
- Create: `src/ui/layout/MobileLayout.tsx`
- Modify: `src/ui/App.tsx` (pilih layout lewat `useIsMobile`), `src/ui/styles.css`
- Test: `src/ui/layout/MobileLayout.test.tsx`

**Interfaces:**
- Consumes: komponen Task 11, dipakai ulang tanpa disalin.

- [ ] **Step 1: Tulis test yang gagal** (`matchMedia` di-mock < 768px):
  - Layar awal = daftar folder dan tag. Pilih folder → daftar catatan dengan kolom cari. Pilih catatan → editor. Tombol "‹ Kembali" menyusuri langkah sebaliknya.
  - Di atas editor ada toggle Edit/Preview, tanpa opsi "Berdampingan".
  - Kembali saat draft gagal disimpan memanggil `confirm`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.** Target sentuh minimal 44×44 px, dan input berukuran font ≥ 16px supaya Safari iOS tidak zoom otomatis.
- [ ] **Step 4:** Jalankan. Expected: PASS. Cek di Safari Mac → Develop → Responsive Design Mode (iPhone).
- [ ] **Step 5: Commit** `feat(ui): tampilan iPhone`.

---

### Task 13: Shell PWA — manifest, service worker, ikon, CSP

**Files:**
- Create: `src/pwa/register.ts`, `public/icon.svg`, ikon PNG (`pwa-192x192.png`, `pwa-512x512.png`, `apple-touch-icon-180x180.png`, `maskable-icon-512x512.png`), `vercel.json`
- Modify: `vite.config.ts`, `index.html`
- Test: `src/pwa/register.test.ts`, `src/pwa/vercelConfig.test.ts`

**Interfaces:**
- Produces:
  ```ts
  export function registerApp(opts: { onNeedRefresh: (reload: () => Promise<void>) => void }): void; // virtual:pwa-register, registerType 'prompt'
  export function requestPersistence(): Promise<boolean>;   // navigator.storage.persist; false bila tidak didukung
  export function isInstalled(): boolean;                   // display-mode standalone || navigator.standalone === true
  ```
  Konfigurasi:
  - `VitePWA`: `registerType: 'prompt'`. Manifest: `name: 'Catatan Pribadi'`, `short_name: 'Catatan'`, `lang: 'id'`, `display: 'standalone'`, `start_url: '/'`, `theme_color`/`background_color` sesuai CSS, dan ikon di atas. Workbox: precache aset build, `navigateFallback: '/index.html'`, **tanpa** runtime caching untuk `api.github.com`.
  - `index.html`: `lang="id"`, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `apple-mobile-web-app-capable`, `apple-mobile-web-app-title`, `apple-touch-icon`, dan `theme-color`.
  - `vercel.json`: rewrite semua path ke `/index.html`, dan header untuk `/(.*)`: `Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; connect-src 'self' https://api.github.com; img-src 'self' data: https:; manifest-src 'self'; worker-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`, `Referrer-Policy: no-referrer`, dan `X-Content-Type-Options: nosniff`.

- [ ] **Step 1: Tulis test yang gagal:**
  - `register.test.ts` (mock `virtual:pwa-register`): `registerApp` meneruskan callback `onNeedRefresh`, dan memanggil `reload` menjalankan `updateSW(true)`. `requestPersistence` → `false` tanpa `navigator.storage`, dan mengembalikan nilai `persist()` bila ada. `isInstalled` → `true` saat `matchMedia('(display-mode: standalone)')` cocok atau `navigator.standalone === true`.
  - `vercelConfig.test.ts`: baca `vercel.json` dan pastikan CSP memuat persis `script-src 'self'`, `connect-src 'self' https://api.github.com`, dan `frame-ancestors 'none'`, serta ada rewrite ke `/index.html`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Buat ikon:** `public/icon.svg` sederhana (lembar catatan di latar warna tema), lalu buat PNG sekali jalan dengan `npx @vite-pwa/assets-generator --preset minimal-2023 public/icon.svg`. Commit hasil PNG-nya, tanpa menambahkan generator ke `package.json`.
- [ ] **Step 4: Implementasi** `register.ts`, `vite.config.ts`, `index.html`, dan `vercel.json`. Tambahkan `vite-plugin-pwa/client` ke `types` di tsconfig supaya `virtual:pwa-register` lolos typecheck.
- [ ] **Step 5:** `npm test` → PASS. `npm run build && npm run preview` → di Safari Mac, manifest terbaca (Develop → Web Inspector → Storage/Application), service worker aktif, dan setelah server preview dimatikan halaman tetap terbuka saat dimuat ulang (offline).
- [ ] **Step 6: Commit** `feat(pwa): manifest, service worker, ikon, CSP`.

---

### Task 14: Pengaturan, setup, bootstrap, dan siklus hidup

**Files:**
- Create: `src/storage/meta.ts`, `src/ui/device.ts`, `src/ui/components/SetupScreen.tsx`, `src/ui/components/SettingsDialog.tsx`
- Modify: `src/main.tsx`, `src/ui/App.tsx`
- Test: `src/storage/meta.test.ts`, `src/ui/device.test.ts`, `src/ui/components/SetupScreen.test.tsx`, `src/ui/bootstrap.test.tsx`

**Interfaces:**
- Consumes: semua unit di atas, ditambah `registerApp`, `requestPersistence`, `isInstalled` (Task 13)
- Produces:
  ```ts
  // meta.ts
  export interface Settings { mode: 'unset' | 'local' | 'remote'; repo?: RepoRef; deviceName: string }
  export class MetaStore {
    constructor(db: CatatanDb);
    getSettings(): Promise<Settings>;          // default { mode:'unset', deviceName:'' }
    setSettings(patch: Partial<Settings>): Promise<void>;
    getToken(): Promise<string | null>; setToken(t: string): Promise<void>; clearToken(): Promise<void>;
  }
  // device.ts
  export function defaultDeviceName(userAgent: string, maxTouchPoints: number): string;
  // "iphone" | "ipad" (UA iPad, atau Macintosh dengan maxTouchPoints > 1) | "mac" | "perangkat"
  // main.tsx
  export function bootstrap(env: { db: CatatanDb; fetchImpl: typeof fetch; root: HTMLElement }): Promise<void>;
  ```

Perilaku:
- **`mode === 'unset'` → `SetupScreen`:**
  - **Sambungkan repo:** input URL repo (`parseRepoUrl`; tidak valid → "Alamat repo tidak valid. Contoh: https://github.com/nama/catatan"), token (`type="password"`, `autocomplete="off"`), dan nama perangkat (default `defaultDeviceName`). Tombol "Sambungkan" membuat klien sementara (`createGitHubClient` dengan token dari form) dan menjalankan `checkAccess()`. **Hanya jika berhasil**, simpan token, `repo`, `deviceName`, dan `mode: 'remote'`, lalu jalankan `scheduler.manual()`. Kalau sync pertama itu gagal (misalnya offline), pengaturan tetap tersimpan dan status sync menampilkan kondisinya. Error `checkAccess` ditampilkan di form ("Token tidak valid atau tidak punya izin tulis.", "Repo tidak ditemukan.", "Tidak ada koneksi internet.", "Batas GitHub tercapai, coba lagi nanti."), dan token tidak disimpan. Ada tautan teks ke halaman pembuatan fine-grained token GitHub, plus instruksi singkat: pilih hanya repo data, *Contents: Read and write*, masa berlaku 90 hari.
  - **Pakai tanpa sync:** `mode: 'local'`.
- **`SettingsDialog`:** nama perangkat, ganti token (target "Perbarui token"), sambungkan repo dari mode lokal (alur yang sama dengan setup), dan "Putuskan" (`clearToken`, `mode: 'local'`, catatan tetap ada). Kalau `!isInstalled()`, tampilkan `bannerNotInstalled`.
- **`bootstrap`:** buka store-store, buat `SyncEngine` (`github` membaca settings + token, dan `null` bila mode bukan `remote` atau token kosong), scheduler, dan app store, lalu render.
  - Setelah `load()`: `requestPersistence()` dan `scheduler.appVisible()`.
  - `visibilitychange` → `visible`: `appVisible()`. `hidden`: `flushDraft()` lalu `appHidden()`.
  - `registerApp({ onNeedRefresh })` menampilkan banner `update-available`, dan tombol "Muat ulang" menjalankan `flushDraft()` lalu `reload()`.

- [ ] **Step 1: Tulis test yang gagal:**
  - `meta.test.ts`: default settings, `setSettings` menggabungkan patch, dan token disimpan/dihapus.
  - `device.test.ts`: UA iPhone → `iphone`. UA iPad → `ipad`. UA Macintosh + `maxTouchPoints: 5` → `ipad`. UA Macintosh + `0` → `mac`. UA lain → `perangkat`.
  - `SetupScreen.test.tsx` (`fakeGitHub` sebagai `fetchImpl`):
    - URL tidak valid → pesan error.
    - Token salah → "Token tidak valid…", token **tidak** tersimpan, dan mode tetap `unset`.
    - Sukses → token tersimpan, mode `remote`, dan catatan dari remote (`seed`) tampil.
    - "Pakai tanpa sync" → layar utama dengan mode `local`.
  - `bootstrap.test.tsx`: event `visibilitychange` → `hidden` memanggil `flushDraft` sebelum `appHidden` (urutan diuji), dan `onNeedRefresh` menampilkan banner `update-available`.
- [ ] **Step 2:** Jalankan. Expected: FAIL.
- [ ] **Step 3: Implementasi.**
- [ ] **Step 4:** `npm run lint && npm run typecheck && npm test && npm run build` → semua lolos.
- [ ] **Step 5: Commit** `feat: setup, pengaturan, bootstrap, siklus hidup`.

---

### Task 15: Deploy, uji manual, dan dokumentasi (controller bersama pemilik)

Task ini menyentuh layanan luar dan perangkat pemilik, jadi dikerjakan controller, bukan subagent. **Minta persetujuan pemilik sebelum setiap langkah yang membuat sesuatu di layanan luar.**

**Files:**
- Modify: `README.md` (cara membuat repo data + token, cara install di iPhone/Mac, pengembangan, batasan v1 termasuk penyimpanan token)

- [ ] **Step 1: Perbarui README.** Commit `docs: panduan penggunaan & batasan v1`.
- [ ] **Step 2 (dengan persetujuan):** buat proyek Vercel dari `alxjze/catatan-pribadi`. Framework Vite, build `npm run build`, output `dist`. PR `feat/v1` menghasilkan URL preview.
- [ ] **Step 3: Pemilik** membuat repo data privat (misalnya `alxjze/catatan-data`) dan fine-grained token sendiri. Token tidak pernah dikirim lewat chat.
- [ ] **Step 4: Uji di Mac** (Safari → Tambahkan ke Dock): setup → sambungkan → buat folder, catatan, dan tag → cari → pindah folder → Sync. Cek file `.md` dan commit `sync: mac …` di repo data.
- [ ] **Step 5: Uji di iPhone** (Safari → Bagikan → Tambahkan ke Layar Utama): setup dengan repo yang sama → catatan dari Mac muncul. Edit di iPhone → Sync → muncul di Mac.
- [ ] **Step 6: Konflik nyata:** iPhone mode pesawat, edit catatan yang sama di kedua perangkat, matikan mode pesawat, lalu Sync keduanya → muncul `(konflik-…)` dan banner konflik.
- [ ] **Step 7: Offline & error:** mode pesawat → `● belum tersinkron`, aplikasi tetap terbuka dan bisa dipakai. Token dicabut di GitHub → banner "Perbarui token".
- [ ] **Step 8:** CI hijau di PR.

---

## Cakupan spec → task

| Spec | Task |
|---|---|
| §1 kriteria 1 (CRUD, folder) | 3, 10, 11, 12 |
| §1 kriteria 2 (editor + preview) | 11, 12 |
| §1 kriteria 3 (cari & tag) | 2, 4, 10, 11 |
| §1 kriteria 4 (sync tanpa kehilangan) | 5, 8, 10, 15 |
| §1 kriteria 5 (offline) | 3, 8, 13, 15 |
| §1 kriteria 6 (Markdown standar) | 2, 8 |
| §1 kriteria 7 (cukup Node 18) | 1 (Global Constraints) |
| §4 format, `.keep`, non-md | 2, 3, 5, 8 |
| §5.1 pemicu & single-flight | 8, 9, 14 |
| §5.2 langkah & tabel merge | 5, 6, 8 |
| §5.3 status | 8, 10, 11 |
| §5.4 setup | 14 |
| §6 error | 6, 8, 10, 11, 13, 14 |
| §7 tampilan | 11, 12 |
| §8 keamanan | 6, 11, 13, 14 |
| §9 testing & CI | semua, 1 (CI), 7 (tiruan), 15 (manual) |
| §10 risiko | 13 (persist), 8 (konkurensi 6), 1 (Node 18) |
