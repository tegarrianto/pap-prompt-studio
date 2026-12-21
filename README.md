# PAP Prompt Studio

Generator prompt foto statis yang membaca seluruh pilihan dari `dist/bank.md`.

## Fitur

- Upload dan preview foto referensi secara lokal
- Puluhan menu yang dibangun otomatis dari bank data
- Preset PAP, randomizer, prompt editable, copy, dan download TXT
- Riwayat dan preset custom melalui localStorage
- Responsive, dark/light mode, tanpa framework dan tanpa backend
- Siap untuk GitHub Pages

## Menjalankan lokal

Karena aplikasi mengambil `bank.md` menggunakan `fetch`, jalankan web server sederhana:

```bash
python3 -m http.server 8080 -d dist
```

Buka `http://localhost:8080`.

## Upload ke GitHub

```bash
git init
git add .
git commit -m "Build PAP Prompt Studio"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

Untuk GitHub Pages, pilih **Settings → Pages → Deploy from a branch**, branch `main`, folder `/dist`.

## Memperbarui pilihan

Edit `dist/bank.md` dengan struktur heading dan bullet yang sama. Menu generator akan membaca opsi baru secara otomatis.
