# update-deps.sh

Script bash untuk mengecek dan memperbarui semua dependensi di `package.json` ke versi terbaru secara otomatis.

---

## Fitur

- Deteksi package manager otomatis (`bun`, `pnpm`, `yarn`, `npm`)
- Mendukung semua section: `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies`
- Perbandingan semver — hanya update jika versi lebih lama
- Mendukung npm alias (`npm:package@version`)
- Skip otomatis untuk git/file/url specifier
- Output berwarna dengan ringkasan di akhir

---

## Cara Pakai

```bash
# Gunakan package.json di direktori saat ini
bash update-deps.sh

# Tentukan path package.json secara manual
bash update-deps.sh /path/to/package.json
```

---

## Contoh Output

```
[INFO] Package manager : pnpm
[INFO] Scanning        : package.json

[OK]      [dependencies] express  ^4.18.2 (latest: 4.18.2)
[UPDATE]  [dependencies] axios  ^0.27.0 → ^1.6.8
[SKIP]    [devDependencies] typescript  ^5.0.0 (latest: 5.0.0)
[FAILED]  some-private-pkg → cannot fetch from registry

================================
Updated : 1 package(s)
OK      : 2 package(s)
Ignored : 0 package(s)
Failed  : 1 package(s)
================================

[INFO] Run 'pnpm install' to apply changes.
```

---

## Status Label

| Label | Keterangan |
|-------|-----------|
| `[OK]` | Versi sudah terbaru |
| `[UPDATE]` | Ada versi lebih baru, `package.json` diperbarui |
| `[SKIP]` | Specifier non-semver (git, file, url), dilewati |
| `[FAILED]` | Gagal fetch versi dari registry |

---

## Catatan

- Script hanya **mengubah `package.json`**, tidak menjalankan install secara otomatis
- Jalankan `install` sesuai package manager setelah script selesai
- Butuh `node` tersedia di PATH
