# PAP Girlfriend Studio

Pembuat momen PAP personal, natural, konsisten, dan terasa dikirim khusus kepada pacar; dari cute sampai mature 21+ non-explicit.

## Yang berubah pada rebuild ini

- Arsitektur baru tanpa framework dan tanpa build process: `index.html`, `styles.css`, dan `app.js`.
- Quick Create sebagai tampilan utama, dengan Fine Tune, Camera Lab, dan Prompt Inspector sebagai drawer.
- Tiga mode yang tetap girlfriend-material: Girlfriend, Girlfriend After Dark, dan Mature 21+ Non-Explicit.
- Moment Engine berisi 14 konteks dengan kombinasi lokasi, aktivitas, ekspresi, properti, lighting, outfit, dan caption yang relevan.
- Relationship Mood dan Visual Intensity dipisah.
- Body Focus Composer menghubungkan fokus tubuh dengan framing, pose, dan posisi tangan.
- Wardrobe Engine memakai schema terstruktur untuk pieces, coverage, fit, material, color, midriff, compatibility, dan construction.
- Exact Outfit Only dan Bikini Only menghapus komponen pakaian yang bertentangan pada prompt compiler.
- Random All, Random Section, Surprise Me, field/section lock, seeded RNG, serta recent-history anti-repeat lima hasil.
- Continuity Engine: Continue This Moment, Same Outfit New Pose, Two Hours Later, Change Activity/Location, Next Part of the Night, dan daypart progression.
- Tiga caption kontekstual per hasil: cute/manja, teasing/flirty, dan natural spontaneous.
- Live Scene Preview yang jujur sebagai representasi scene, bukan klaim hasil render AI.
- Draft, lock, history, dan state tersimpan melalui `localStorage`.
- Dark muted neo-brutalism menggunakan palette proyek dan responsive mobile stepper.

`dist/bank.md` tetap disertakan sebagai arsip bank data lama. Preset yang relevan sudah diringkas menjadi schema terstruktur di runtime baru; data lama tidak dihapus.

## Menjalankan

Tidak membutuhkan proses build. Jalankan static server dari root repository:

```bash
python3 -m http.server 8080 --directory dist
```

Kemudian buka `http://localhost:8080`.

## Pengujian

```bash
node tests/engine.test.js
node --check dist/app.js
```

Pengujian mencakup random tanpa lock, random dengan lock, random section, anti-repeat pose, Exact Outfit Only, Bikini Only, visible midriff, tiga mode, continuity, state round-trip, caption, dan safe after-party recovery.

## Batasan preview

Live Scene Preview memperbarui komposisi, outfit, lokasi, camera, lighting, mood, body focus, caption, dan lock secara real-time. Mengubah reference menjadi gambar final dengan pose/outfit baru membutuhkan image-generation API eksternal dan tidak dipalsukan oleh preview lokal.
