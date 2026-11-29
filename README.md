# Cicilan NMAX

Tampilan aplikasi pencatatan cicilan motor, berjalan di GitHub Pages:
**https://itakh.github.io/cicilan-nmax/**

Data dan bukti transfer **tidak** ada di repo ini. Semuanya tersimpan di Google Sheet dan Drive
milik pencatat, dan dibaca lewat server Apps Script (repo privat `cicilan-nmax-server`).
Untuk melihat data perlu **kode lihat**, dan untuk mencatat perlu **PIN**.

## Yang perlu diedit
- `config.js`: URL web app Apps Script (berakhiran `/exec`). Hanya satu baris.

## Tautan untuk pemberi pinjaman
`https://itakh.github.io/cicilan-nmax/#k=KODE-LIHAT`. Kode cukup dibuka sekali, lalu tersimpan di perangkat itu.

## Berkas
- `index.html`: seluruh aplikasi (dibuat dari `build.py` di repo server; jangan diedit tangan bila ingin tetap sinkron)
- `manifest.webmanifest`, `sw.js`, `icons/`: agar bisa dipasang di layar utama HP
