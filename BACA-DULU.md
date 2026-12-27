# Centralia — kota yang terbakar dari bawah (stickman 2D di dunia 3D, three.js)

1080x1920, 30 fps, 2058 frame = 68,6 detik (selesai 12 frame setelah kata terakhir). 34 shot, 7 set.

## Jalankan
- GitHub Actions: workflow `render-centralia`. Urutannya: `check.mjs` (gerbang standar) -> 30 pekerjaan x 69 frame -> digabung. Hasil: artifact `centralia-mp4`.
- Lokal: `npm install`, `export CHROME=/usr/bin/google-chrome`, `node render.mjs frames 0-2057`, `bash gabung.sh`.
- Pratinjau: `python3 -m http.server` dari folder `web/`, atau `npm i` lalu `node buat-satu-file.mjs` dan klik dua kali `centralia-satu-file.html`.
- Still: `VW=540 node render.mjs uji 8,300,1020,1245,1880,2040`. `CEPAT=1` untuk draf, `RESUME=1` melanjutkan render terputus.

## Gerbang standar
`node check.mjs` memeriksa 43 butir (potongan keras, whip pan, ekor penutup, shot berdiri sejajar, efek tanpa penyebab di gambar, kaki meluncur, wajah terpotong, subtitle menimpa wajah, watermark tetap, sebelas teknik render, kenyaringan, dst.) dan keluar dengan kode 1 bila satu saja gagal. `buat-suara.mjs` juga menolak hasil di luar batas.

## Cerita di gambar
Walt, sukarelawan pemadam (tokoh rekaan), ikut menyalakan tempat sampah tahun 1962, lalu seumur hidup mencoba memadamkannya. Retakan jalan yang berasap muncul berulang dengan arti yang berubah: tanda pertama -> lubang di bawah bocah -> kota kosong yang masih berasap.

## Sebelas teknik render
| Teknik | Letak dan pemakaian |
|---|---|
| Procedural Noise, Bump Mapping, Roughness Map | `kilap.js` -> `tambal()`: aspal, papan rumah, bata, tanah, batu bara |
| Subsurface Scattering | `kilap.js`: kain dan daun (tembus cahaya semu) |
| Planar Reflection | `kilap.js` -> `buatCermin()`: hanya aspal yang baru disiram dan lantai tambang yang lembap |
| Fresnel Rim | `kilap.js`: semua bahan, warnanya per suasana (`rim`) |
| Ambient Occlusion, Emissive Bloom, ACES Tone Mapping | `pasca.js` |
| Directional Shadow | `langit.js` (mati di dalam tambang) |
| Distance Fog | `main.js`, jaraknya per suasana (`kabutDekat`, `kabutJauh`): tipis pada 1962, tebal pada 1981 |

## Subtitle dan watermark
`node buat-subtitle.mjs`. Tinggi subtitle (`Y`) dan watermark (`YW`) tetap sepanjang video, watermark tepat di bawah subtitle. Naskah melaporkan bila teks menyentuh wajah atau badan.

## Suara
- `campuran.wav` = narator + musik + efek, dipakai `gabung.sh`. `centralia-suara.mp3` = salinan ringannya, hanya untuk didengarkan. `musik.wav` dan `sfx.wav` = lapisan terpisah. `suara.wav` = narator asli.
- `node buat-suara.mjs` membuat ulang semuanya; volume musik dan efek ada di baris `MUSIK` dan `EFEK`.
- Waktu efek hanya ada di `web/peristiwa.js`, dipakai bersama oleh gambar, suara, dan pemeriksaan. Ubah di sana, lalu jalankan `buat-suara.mjs`, `buat-subtitle.mjs`, `check.mjs`.

## Isi `web/`
| Berkas | Isi |
|---|---|
| animasi.js | 34 shot: kamera, transisi masuk, pose, ekspresi, suasana |
| kamera.js | interpolasi kamera dan aturan sambungan (whip, larut, tembus, potong) |
| peristiwa.js | daftar waktu kejadian dan efek suara |
| kota.js | lokasi utama: jalan Centralia pada 1962, 1981, dan hari ini |
| tempat.js | tempat sampah, terowongan tambang, irisan bawah tanah, halaman nenek dan lubang, ruang bawah tanah, jalan raya kosong |
| uap.js | uap, asap, api, semprotan air, retakan jalan yang membara |
| pohon.js | pohon dan semak |
| properti.js | ember, kalender, obor, papan SOLD, papan kode pos, spanduk |
| kilap.js | teknik permukaan dan pantulan |
| tangan.js, karakter.js | tangan makro dan tokoh 2D: Walt (1962, 1981, kini), hero, bocah, nenek, pejabat, ahli, warga, regu |
| pasca.js | AO, bloom, ACES, fokus, lintasan transisi |
| main, langit, bahan, bangunan, tekstur, efek, util | dasar yang sama seperti video sebelumnya |

## Pustaka & aset
three.js r160 (disertakan), font Anton, dan dua foto tekstur lama. Tidak ada pustaka, model, atau sampel suara baru.

## Catatan isi
Walt dan hero adalah rekaan. Pada 1981 bocah itu berpegangan pada akar pohon dan ditarik oleh sepupunya; di video Walt yang menariknya. Nama bocah tidak disebut. Bentuk kota, jalan raya, dan papan kantor pos disederhanakan, bukan salinan bangunan asli.
