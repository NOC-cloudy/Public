# tree.Read.sh

Script bash untuk memindai dan menampilkan struktur direktori, sekaligus menghasilkan file teks berisi perintah rekonstruksi folder dan isi file. Mendukung dua mode: **tree scan** dan **find/search**.

---

## Fitur

- Tampilkan struktur direktori seperti perintah `tree`
- Generate perintah `mkdir` dan `touch` untuk rekonstruksi folder
- Sertakan isi file teks langsung di output (heredoc format)
- File teks besar dikompres otomatis (gzip + base64)
- File biner ditampilkan sebagai placeholder, dengan opsi upload ke server
- Mode pencarian interaktif: cari berdasarkan nama folder, nama file, atau isi file
- Ignore list folder/file yang dapat dikonfigurasi secara persisten
- Fallback otomatis: `tree` → `python3` → `find`

---

## Cara Pakai

```bash
# Mode tree — pindai direktori saat ini
bash tree.Read.sh

# Mode tree — pindai direktori tertentu
bash tree.Read.sh /path/to/dir

# Mode find — pencarian interaktif
bash tree.Read.sh m:find
bash tree.Read.sh m:find /path/to/dir
```

---

## Mode Tree

Memindai seluruh direktori, menampilkan struktur, lalu menyimpan output ke file `tree.Read_YYYY-MM-DD_HH-MM-SS.txt` di dalam direktori yang dipindai.

File output berisi:
- Info path, tanggal, dan waktu scan
- Struktur direktori
- Perintah `mkdir` untuk semua subfolder
- Perintah `touch` untuk semua file
- Isi lengkap file teks dalam format heredoc
- File teks besar (>768KB) dikompres gzip lalu di-encode base64

```
./
├── src/
│   ├── index.js
│   └── utils.js
└── package.json

2 directories, 3 files
```

---

## Mode Find

Pencarian interaktif dengan tiga jenis mode:

| Mode | Keterangan |
|------|-----------|
| `1` | Cari berdasarkan nama folder |
| `2` | Cari berdasarkan nama file |
| `3` | Cari berdasarkan isi file |

Hasil ditampilkan dalam format tree dengan highlight kata yang dicari.

---

## Ignore List Default

**Folder:** `.git`, `.svn`, `.hg`, `node_modules`, `__pycache__`, `venv`, `.venv`, `.idea`, `.vscode`, `.next`, `.nuxt`, `.output`, `.svelte-kit`, `.astro`, `storybook-static`, `dist`, `build`, `.cache`, `.env`, `attached_assets`

**File:** `*.log`, `*.tmp`, `*.swp`, `*.DS_Store`, `Thumbs.db`, `package-lock.json`, `*.d.ts`, `tsconfig.tsbuildinfo`, `next-env.d.ts`, `nuxt.d.ts`, `vite-env.d.ts`, `.eslintcache`, `.stylelintcache`, `.replit`, `tree.Read*.*`

Ignore list dapat diubah secara interaktif di mode find, dan tersimpan persisten di `~/.config/tree.read/`.

---

## Konfigurasi Server Upload

File biner dapat diunggah ke server secara opsional. Edit variabel berikut di dalam script:

```bash
_PRIVATE_KEY="..."        # Harus sama dengan PRIVATE_KEY di server
_SERVER_URL="https://..."  # URL server tujuan
```

---

## Dependensi

| Tool | Keterangan |
|------|-----------|
| `bash` / `zsh` | Shell utama |
| `python3` | Direkomendasikan untuk output terbaik |
| `tree` | Opsional, fallback ke python3 jika tidak ada |
| `curl` | Diperlukan untuk fitur upload server |
