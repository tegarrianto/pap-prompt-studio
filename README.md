# PAP Prompt Studio

Generator prompt foto modern yang membaca seluruh pilihan dari `bank.md`.

## Fitur

- Upload dan preview foto referensi secara lokal
- Puluhan menu yang dibangun otomatis dari bank data
- Preset PAP, randomizer, prompt editable, copy, dan download TXT
- Riwayat dan preset custom melalui localStorage
- Responsive, dark/light mode, tanpa framework dan tanpa backend
- Siap untuk GitHub Pages
- Smart auto mix & match dengan compatibility presets
- Searchable menu, field lock, dan 10 pilihan variasi sekaligus
- Advanced controls untuk kamera, lensa, exposure, cuaca, rambut, makeup, aksesori, warna, skin rendering, serta camera imperfections
- Professional app shell dengan sidebar, workflow tabs, command palette, prompt inspector, compatibility score, dan autosave
- Searchable custom dropdowns, project import/export JSON, undo, multi-reference board, serta quality diagnostics
- Variant result cards terpisah dengan Copy, Regenerate, Favorite, Download, inline editing, dan Compare mode per prompt
- Content modes SFW, Romantic, Flirty, dan Naughty 18+ non-explicit dengan flirt intensity, outfit coverage, safety guardrails, dan Convert to SFW per prompt
- 462 komponen outfit terstruktur (atasan, bawahan, dress, outerwear, footwear, aksesori, material, vibe, coverage, occasion) dengan compatibility-aware outfit mixer
- Coverage spectrum terpisah untuk SFW covered, SFW skin-showing, Flirty controlled, 18+ suggestive non-explicit, dan mature non-explicit boundary
- 50 pilihan bikini/swimwear, 20 mature heat styling presets, heat intensity 1–10, serta upload galeri terpisah untuk wajah, outfit, dan lokasi
- Dua mode dewasa terpisah: 21+ Mature NSFW non-explicit dan 21+ After Party dengan scene, kondisi, jejak pesta, recovery action, serta conflict guard untuk intoxication
- Beginner-friendly onboarding dengan tiga jalur, guided progress, quick-start directions, mode pemula, contextual tooltips, dan karakter pixel interaktif bernama Pipi
- Distraction-free help: Pipi minimized secara default tanpa pop-up otomatis, plus Bikini Only Lock yang menonaktifkan dan menghapus seluruh komponen outfit yang bertabrakan
- Prompt Sync Preview untuk semua kontrol: prompt, mode, scene, camera, pose, outfit, lighting, flash, color treatment, framing, serta camera imperfections diperbarui real-time. Gambar referensi hanya menerima simulasi styling; perubahan pose/outfit visual memerlukan image-generation backend.
- Dedicated 21+ Auto Mix engine dengan full reroll seluruh kontrol yang tidak dikunci, anti-repeat per kategori, bank adult-only non-explicit, jalur bikini-only, dan Girlfriend Material Lock aktif secara default

## Menjalankan lokal

Karena aplikasi mengambil `bank.md` menggunakan `fetch`, jalankan web server sederhana:

```bash
python3 -m http.server 8080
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

Untuk GitHub Pages, pilih **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.

## Memperbarui pilihan

Edit `bank.md` dengan struktur heading dan bullet yang sama. Menu generator akan membaca opsi baru secara otomatis.
