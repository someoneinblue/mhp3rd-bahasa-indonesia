# Monster Hunter Portable 3rd — Bahasa Indonesia

Patch terjemahan Bahasa Indonesia untuk Monster Hunter Portable 3rd,
versi PSP (ULJM05800) dan HD Ver. (NPJB40001).

**Made by blue with the help of Muse Spark (AI).**
Terjemahan ini dibuat dengan bantuan AI, namun diterjemahkan secara alami mengikuti gaya bicara tiap karakter, dan telah diuji langsung dalam permainan sebelum dibagikan. Terjemahannya sudah 100% untuk semua teks yang bisa diterjemahkan; yang tersisa bahasa aslinya hanya bagian yang memang tidak bisa diubah, seperti teks yang menempel pada gambar.

Patch ini dibangun di atas patch Inggris TMO oleh Twin_Master
(Team Maverick ONE), dengan referensi tools mhtools oleh codestation.
Terima kasih untuk keduanya.

Paket ini hanya berisi patch. Tidak ada file game di dalamnya —
kamu memakai file game milikmu sendiri.

Gaya terjemahan: kalimat, dialog, dan antarmuka dalam Bahasa Indonesia.
Nama item, monster, tempat, dan istilah khas Monster Hunter tetap
Bahasa Inggris supaya mudah dicari di wiki/panduan.

## Yang dibutuhkan

- PPSSPP
- File game MHP3rd yang **sudah terpatch Bahasa Inggris** (TMO):
  - PSP: file `.iso` ULJM05800 versi Inggris
  - HD Ver.: file `EBOOT.PBP` atau `.iso` NPJB40001
- Python 3 (di HP bisa lewat Termux, di PC juga bisa)
- Ruang kosong sekitar 2× ukuran file game, karena setiap langkah
  membuat salinan baru dan file aslimu tidak diubah

## Cara pasang — versi PSP

Buka Termux/terminal, masuk ke folder `psp`, lalu jalankan tiga
perintah ini berurutan. Setiap langkah menghasilkan file baru;
pakai file hasil langkah sebelumnya untuk langkah berikutnya.

```bash
cd psp
python3 patch_iso_id.py game.iso MHP3RD_DATA_ID.bin
python3 patch_quests.py game_ID.iso
python3 patch_sysmsg.py game_IDQ.iso sysmsg_jp2id.json
```

Ganti `game.iso` dengan nama file game Inggris milikmu.
File hasil langkah terakhir (berakhiran `_SYS.iso`) adalah hasil
akhirnya — buka file itu di PPSSPP. Nama file boleh diganti sesukamu.

## Cara pasang — HD Ver.

Buka Termux/terminal, masuk ke folder `hd`.

Kalau file game-mu berbentuk `EBOOT.PBP`, keluarkan dulu ISO-nya
(butuh modul pycryptodome):

```bash
cd hd
pip install pycryptodome
python3 extract_hd_iso.py EBOOT.PBP MHP3rd-HD.iso
```

Lalu jalankan tiga perintah ini berurutan, sama seperti versi PSP:

```bash
python3 patch_hd_id.py MHP3rd-HD.iso MHP3RD_DATA_ID_HD.bin
python3 patch_quests.py MHP3rd-HD_ID.iso
python3 patch_sysmsg.py MHP3rd-HD_IDQ.iso sysmsg_jp2id.json --hd
```

File hasil langkah terakhir (berakhiran `_SYS.iso`) adalah hasil
akhirnya — buka file itu di PPSSPP.

## DLC Bahasa Indonesia (opsional)

Folder `dlc` berisi quest DLC yang sudah diterjemahkan. Cara pasang:

1. Salin isi folder `dlc` (`MHP3RD.BIN` dan `PARAM.SFO`) ke
   `PPSSPP/PSP/SAVEDATA/ULJM05800QST/`
   (buat foldernya kalau belum ada).
2. Buka game, lalu masuk menu **Download** di dalam game.
   Quest DLC baru aktif setelah langkah ini — menyalin file saja
   belum cukup.

## Catatan

- File game aslimu tidak pernah diubah; semua langkah menulis
  salinan baru. Kalau hasilnya bermasalah, ulangi dari file Inggris
  yang bersih.
- Patch ini untuk file yang sudah Bahasa Inggris. File Jepang murni
  tidak akan diterima skripnya.
- Simpan (save) lamamu tetap bisa dipakai.

## Saran opsional

Texture pack HD oleh HolographicWings membuat gambarnya jauh lebih
tajam di PPSSPP (unduh dari sumber resminya, tidak termasuk paket ini):
https://github.com/HolographicWings/Monster-Hunter-Portable-3rd-HD-Pack-Enhanced

## Kredit

- Terjemahan Indonesia: blue, dengan bantuan Muse Spark (AI)
- Patch Inggris TMO: Twin_Master (Team Maverick ONE)
- Referensi tools: codestation (mhtools)
- Monster Hunter Portable 3rd © Capcom. Proyek penggemar, bukan
  produk resmi, dan tidak berafiliasi dengan Capcom.
