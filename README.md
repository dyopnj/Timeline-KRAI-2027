# Timeline KRAI 2027 — Divisi Programming

Bento Dashboard & Timeline untuk **Divisi Programming ABU Robocon / KRAI 2027** (High-Level Builder Robot).

- **Live Website (24/7 Cloudflare):** https://robocon.iki24.online
- **Dokumen WBS v0.3:** [Google Docs](https://docs.google.com/document/d/1FVmDtdK0FLWlWUUnablc3O4kRrCQljXU-ppcgDv02Yc/edit)

## Fitur
- **Header Anggota & Filter PIC:** Dyo (Ungu) · Adam, Fadil, Fahmi (Biru / `CTRL`) · Fahri, Haidan, Daffa (Hijau / `CV`) · Adli, Yudha (Kuning / `SIM`).
- **Card 1 — Gantt Chart:** Ringkasan fase + mode expand detail penuh sebatas Bento Stage.
- **Card 2 — Kalender:** Mini kalender bulan + mode expand **Jadwal Mingguan Per Tim** + **double-click tanggal** untuk menambah deadline baru.
- **Card 3 — Deadline Terdekat:** Maksimal 3 deadline per orang berwarna sesuai tim, tersinkron penuh dengan Kalender + animasi *bubbling*.
- **Card 4A–4C — Quick Links:** GitHub, Hugging Face, dan Google Drive.

## Cara Edit
1. `git pull` repo ini.
2. Edit `index.html`.
3. Commit & push perubahan, lalu deploy ulang ke Cloudflare Workers (`robocon-krai-2027`).
