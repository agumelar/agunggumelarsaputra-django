# Ringkasan batch soal 01 (November 2026)

Batch ini berisi 120 draf soal SKD baru, ditulis AI pada 30 November 2026 mengikuti kisi-kisi yang disetujui pada 9 November 2026. Semua soal masuk sebagai draf dan baru tayang setelah Anda tinjau satu per satu di /kelola/tinjau/.

Jumlah ini cukup untuk satu simulasi SKD (30 TWK, 35 TIU, 45 TKP), dengan sedikit cadangan kalau ada soal yang Anda tolak.

## Jumlah soal

| Subtes | Jumlah | Mudah | Sedang | Sulit | Target minimal |
| --- | --- | --- | --- | --- | --- |
| TWK | 32 | 10 | 14 | 8 | 30 |
| TIU | 40 | 11 | 19 | 10 | 35 |
| TKP | 48 | 17 | 20 | 11 | 45 |
| **Total** | **120** | 38 | 53 | 29 | 110 |

## Jumlah per subtopik

Satu file untuk satu subtopik, di folder `data/cpns/batch/`.

| Subtes | Subtopik | File | Jumlah | Mudah | Sedang | Sulit | Perlu cek |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TWK | Pancasila | `2026-11-twk-pancasila-01.json` | 4 | 2 | 1 | 1 | 2 |
| TWK | UUD 1945 | `2026-11-twk-uud-1945-01.json` | 4 | 1 | 2 | 1 | 0 |
| TWK | Bhinneka Tunggal Ika | `2026-11-twk-bhinneka-tunggal-ika-01.json` | 4 | 1 | 2 | 1 | 0 |
| TWK | NKRI | `2026-11-twk-nkri-01.json` | 4 | 1 | 2 | 1 | 0 |
| TWK | Nasionalisme | `2026-11-twk-nasionalisme-01.json` | 4 | 1 | 2 | 1 | 3 |
| TWK | Integritas | `2026-11-twk-integritas-01.json` | 4 | 1 | 2 | 1 | 3 |
| TWK | Bela Negara | `2026-11-twk-bela-negara-01.json` | 4 | 1 | 2 | 1 | 2 |
| TWK | Bahasa Negara | `2026-11-twk-bahasa-negara-01.json` | 4 | 2 | 1 | 1 | 0 |
| TIU | Analogi | `2026-11-tiu-analogi-01.json` | 5 | 2 | 2 | 1 | 0 |
| TIU | Silogisme | `2026-11-tiu-silogisme-01.json` | 5 | 1 | 2 | 2 | 0 |
| TIU | Analitis | `2026-11-tiu-analitis-01.json` | 5 | 1 | 3 | 1 | 0 |
| TIU | Deret Angka | `2026-11-tiu-deret-angka-01.json` | 5 | 1 | 2 | 2 | 0 |
| TIU | Hitungan | `2026-11-tiu-hitungan-01.json` | 5 | 2 | 2 | 1 | 0 |
| TIU | Perbandingan Kuantitatif | `2026-11-tiu-perbandingan-kuantitatif-01.json` | 5 | 1 | 3 | 1 | 0 |
| TIU | Soal Cerita | `2026-11-tiu-soal-cerita-01.json` | 5 | 1 | 3 | 1 | 0 |
| TIU | Figural | `2026-11-tiu-figural-01.json` | 5 | 2 | 2 | 1 | 0 |
| TKP | Pelayanan Publik | `2026-11-tkp-pelayanan-publik-01.json` | 8 | 3 | 4 | 1 | 0 |
| TKP | Jejaring Kerja | `2026-11-tkp-jejaring-kerja-01.json` | 8 | 3 | 3 | 2 | 0 |
| TKP | Sosial Budaya | `2026-11-tkp-sosial-budaya-01.json` | 8 | 3 | 3 | 2 | 0 |
| TKP | Teknologi Informasi dan Komunikasi | `2026-11-tkp-tik-01.json` | 8 | 3 | 4 | 1 | 0 |
| TKP | Profesionalisme | `2026-11-tkp-profesionalisme-01.json` | 8 | 3 | 3 | 2 | 0 |
| TKP | Anti Radikalisme | `2026-11-tkp-anti-radikalisme-01.json` | 8 | 2 | 3 | 3 | 0 |

## Soal yang ditandai perlu cek

Ada 10 soal TWK dengan `perlu_cek: true` dan rujukan kosong. Penulis tidak 100% yakin pada sumbernya, jadi rujukan tidak diisi supaya tidak mengarang. Nomor di bawah adalah nomor baris di dalam file.

| File | No. | Isi singkat | Alasan |
| --- | --- | --- | --- |
| `2026-11-twk-pancasila-01.json` | 2 | Perubahan sila pertama disahkan PPKI 18 Agustus 1945 | Tanggal sidang BPUPKI, Panitia Sembilan, PPKI, dan KNIP di opsi perlu dicocokkan dengan buku sejarah. |
| `2026-11-twk-pancasila-01.json` | 4 | Nilai dasar, instrumental, praksis | Pembagian ini berasal dari buku ajar Pendidikan Pancasila. Rujukan bukunya belum dicantumkan. |
| `2026-11-twk-nasionalisme-01.json` | 1 | Budi Utomo dan Hari Kebangkitan Nasional | Tahun berdiri organisasi di pembahasan perlu dicocokkan dengan buku sejarah. |
| `2026-11-twk-nasionalisme-01.json` | 2 | Nasionalisme dan chauvinisme | Soal konsep tanpa fakta pasal. Cukup periksa logikanya. |
| `2026-11-twk-nasionalisme-01.json` | 3 | Pengetik naskah proklamasi | Fakta sejarah proklamasi. Rujukan buku sejarah belum dicantumkan. |
| `2026-11-twk-integritas-01.json` | 2 | Arti integritas | Soal konsep tanpa fakta pasal. Cukup periksa logikanya. |
| `2026-11-twk-integritas-01.json` | 3 | Singkatan BerAKHLAK | Nomor aturan yang menetapkan BerAKHLAK (surat edaran MenPAN-RB dan UU ASN) belum dipastikan. |
| `2026-11-twk-integritas-01.json` | 4 | Konflik kepentingan dalam pengadaan | Soal konsep tanpa fakta pasal. Kalau ingin diberi rujukan, aturan tentang konflik kepentingan perlu dicek dulu. |
| `2026-11-twk-bela-negara-01.json` | 3 | Guru di perbatasan sebagai bela negara lewat profesi | Bentuk keikutsertaan bela negara diatur di UU Nomor 3 Tahun 2002, tetapi nomor pasalnya belum dipastikan. |
| `2026-11-twk-bela-negara-01.json` | 4 | Lima nilai dasar bela negara | Daftar nilainya perlu dicocokkan dengan UU Nomor 23 Tahun 2019. Nomor pasalnya belum dipastikan. |

22 soal TWK lainnya punya rujukan, kebanyakan ke pasal UUD 1945 dan Pembukaan UUD 1945. Mohon tetap cocokkan rujukan itu saat meninjau.

## Catatan untuk peninjauan

- **Pemeriksaan otomatis yang sudah dilakukan.** Semua 22 file lolos `--coba` di database lokal: Masuk penuh, Gagal 0. Tidak ada teks soal yang sama di antara file. Tidak ada tanda pisah panjang atau kata yang dilarang aturan proyek.
- **Kunci TIU.** Kunci soal hitungan, deret, perbandingan, soal cerita, analitis, dan putaran panah sudah dihitung ulang dengan program terpisah dari teks soal. Silogisme, analogi, dan figural diperiksa dengan membaca.
- **TKP.** Bobot 5 diberikan pada sikap ASN yang paling melayani, berintegritas, profesional, dan anti radikalisme. Letak jawaban terbaik diacak, jadi tidak selalu di E. Pembahasan pengecoh menyebut huruf opsi sesuai urutan skornya.
- **Figural** masih berupa uraian kata, belum ada gambar.
- **Soal lama di produksi.** Database lokal tidak memuat 50 soal lama, jadi kemiripan dengan soal lama belum diuji. Langkah `--coba` di produksi akan menolak soal yang teksnya sama dengan soal yang sudah ada di bank.

## Perintah impor di produksi

Jalankan hanya setelah Anda setuju. Kode dari branch `feat/cpns-batch-soal-1` harus sudah ada di VPS, karena folder repo dipasang ke kontainer sebagai `/app`.

Untuk setiap file, jalankan dulu perintah yang memakai `--coba`. Lanjutkan ke impor hanya kalau hasilnya `Gagal: 0 baris`. Kalau ada baris gagal, jangan impor file itu dan kirim pesan kesalahannya ke sesi penulis.

```
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-pancasila-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-pancasila-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-uud-1945-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-uud-1945-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-bhinneka-tunggal-ika-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-bhinneka-tunggal-ika-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-nkri-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-nkri-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-nasionalisme-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-nasionalisme-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-integritas-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-integritas-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-bela-negara-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-bela-negara-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-bahasa-negara-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-twk-bahasa-negara-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-analogi-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-analogi-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-silogisme-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-silogisme-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-analitis-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-analitis-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-deret-angka-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-deret-angka-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-hitungan-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-hitungan-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-perbandingan-kuantitatif-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-perbandingan-kuantitatif-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-soal-cerita-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-soal-cerita-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-figural-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tiu-figural-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-pelayanan-publik-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-pelayanan-publik-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-jejaring-kerja-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-jejaring-kerja-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-sosial-budaya-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-sosial-budaya-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-tik-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-tik-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-profesionalisme-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-profesionalisme-01.json

docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-anti-radikalisme-01.json --coba
docker exec ags-django-app python manage.py cpns_impor_soal data/cpns/batch/2026-11-tkp-anti-radikalisme-01.json
```

Jangan menjalankan perintah impor yang sama dua kali. Impor kedua akan menolak semua barisnya sebagai soal ganda, dan itu wajar.
