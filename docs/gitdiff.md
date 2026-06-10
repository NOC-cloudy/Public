# gitdiff.sh

Script bash untuk menampilkan `git diff` dengan format yang lebih rapi dan mudah dibaca. Mendukung output ke terminal dengan warna, file Markdown, atau file HTML.

---

## Fitur

- Tampilan diff berwarna di terminal dengan nomor baris jelas
- Export ke file **HTML** dengan tampilan dark theme
- Export ke file **Markdown** dengan format diff block
- Info commit (hash, pesan, author, tanggal) di bagian atas
- Ringkasan jumlah file, baris ditambah, dan baris dihapus
- Mendukung semua referensi git: hash, HEAD, branch, tag, remote

---

## Cara Pakai

```bash
bash gitdiff.sh [OPSI] [ARGUMEN GIT DIFF]
```

### Opsi

| Opsi | Keterangan |
|------|-----------|
| `-h`, `--help` | Tampilkan bantuan |
| `-o <file>` | Output ke file (`.html` atau `.md`) |
| `-U<n>` | Jumlah baris context (default: `2`) |
| `--staged` / `--cached` | Bandingkan staging vs commit terakhir |

---

## Contoh Pemakaian

```bash
# Working tree vs staging (belum di-add)
bash gitdiff.sh

# Staging vs commit terakhir
bash gitdiff.sh --staged

# Working tree vs commit terakhir
bash gitdiff.sh HEAD

# Dua commit tertentu
bash gitdiff.sh 7ce6e13 a9d104b

# Commit terakhir vs sebelumnya
bash gitdiff.sh HEAD~1 HEAD

# Antar branch
bash gitdiff.sh main feature/login

# Branch lokal vs remote
bash gitdiff.sh main origin/main

# Antar tag
bash gitdiff.sh v1.0.0 v2.0.0

# File tertentu saja
bash gitdiff.sh HEAD~1 HEAD -- src/index.js

# Beberapa file sekaligus
bash gitdiff.sh HEAD~1 HEAD -- src/index.js src/utils.js

# Semua file dengan ekstensi tertentu
bash gitdiff.sh HEAD~1 HEAD -- '*.js'

# Folder tertentu
bash gitdiff.sh HEAD~1 HEAD -- src/

# Context lebih banyak
bash gitdiff.sh -U5 HEAD~1 HEAD

# Output ke HTML
bash gitdiff.sh HEAD~1 HEAD -o diff.html

# Output ke Markdown
bash gitdiff.sh HEAD~1 HEAD -o diff.md

# Pipe ke less
bash gitdiff.sh HEAD~1 HEAD | less -R
```

---

## Format Output Terminal

```
========================================
FILE : src/index.js
========================================

   4|4   import Crypto from 'crypto';
-  5     import FileType from 'file-type'
+  5     import { fileTypeFromBuffer } from 'file-type'
   6|6   import { fileURLToPath } from 'url'

----------------------------------------
```

| Tampilan | Keterangan |
|----------|-----------|
| `lama\|baru` | Baris tidak berubah |
| `-  lama` | Baris dihapus (merah) |
| `+  baru` | Baris ditambah (hijau) |

---

## Dependensi

| Tool | Keterangan |
|------|-----------|
| `bash` | Shell utama |
| `git` | Wajib |
| `awk` | Untuk mode terminal dan Markdown |
| `gawk` | Diperlukan untuk mode HTML dan Markdown |
