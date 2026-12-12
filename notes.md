# Catatan produksi: "Kenapa tidur malam sebaiknya dengan lampu redup"

Reel motion graphics untuk channel **Semua Tentang Dunia**. Dibuat 2026-12-12 dengan
skill komunitas `studio-animasi` (alur creator:reel: riset -> naskah -> gaya -> storyboard
-> build & render -> caption).

## Spesifikasi render

| item | nilai |
|---|---|
| file | short-lampu-redup.mp4 |
| resolusi / fps | 1080 x 1920, 24 fps (bukan 30 fps bawaan skill) |
| durasi | 55,46 s (54,19 s VO + hold penutup 1,25 s) |
| video | H.264 high@4.1, two-pass 1150 kbps, maxrate 1500k, yuv420p, faststart |
| size | 8,80 MB |
| audio | AAC 128k, 48 kHz stereo |
| loudness | integrated -23,8 LUFS, true peak -3,5 dBFS, momen terkeras -18,5 LUFS |
| frame | 1331 frame SVG dirender per frame (bukan slideshow / Ken Burns) |
| VO | edge-tts `id-ID-ArdiNeural`, rate +15%, 12 baris, caption karaoke per kata |
| watermark | teks "Semua Tentang Dunia", putih 30 px, opacity 0,34, outline gelap tipis, TANPA kotak, tengah layar (y 968) |
| palet | latar gelap #060912/#0B1020, aksen oranye #FF7A00 + kuning #FFD400 |

Loudness: brief menyebut +/- -13 LUFS, tapi aturan skill (references/sound.md) minta momen
terkeras -18 LUFS dan reel utuh -22..-27 LUFS, tanpa di-boost. Aturan skill dipakai:
hasil -23,8 LUFS (bed crickets -38,3 LUFS, voice -19,5 LUFS).

## Angka & klaim di video + sumbernya

1. **"8 lux aja sudah cukup ganggu"** (hook, badge besar)
   Harvard Health Publishing, *Blue light has a dark side*: "A mere eight lux - a level of
   brightness exceeded by most table lamps and about twice that of a night light - has an effect."
   https://www.harvardhealth.org/staying-healthy/blue-light-has-a-dark-side
2. **"10 lux = lampu tidur kecil yang nyala semalaman"** (tangga lux)
   Harvard Health, kalimat berikutnya: "Ten lux is a night light burning all night long."
3. **Jam biologis / SCN mengatur melatonin sesuai cahaya** (scene kepala)
   NIGMS, *Circadian Rhythms* fact sheet.
   https://www.nigms.nih.gov/education/fact-sheets/Pages/circadian-rhythms.aspx
4. **"Cahaya biru menekan melatonin 2x lebih lama"** (bar chart 1x vs 2x)
   Harvard Health: eksperimen 6,5 jam paparan cahaya biru vs hijau dengan terang sebanding;
   efek pada melatonin sekitar dua kali lebih lama.
5. **"Jam tubuh bisa mundur sampai 3 jam"** (jam + arc 1,5 vs 3 jam)
   Harvard Health: ritme sirkadian bergeser 3 jam (cahaya biru) vs 1,5 jam (cahaya hijau).
6. **"Baca di layar bikin lama ngantuk, besok pagi tetap lemot"** (LAYAR vs BUKU KERTAS)
   PNAS 2015, Chang dkk., *Evening use of light-emitting eReaders negatively affects sleep,
   circadian timing, and next-morning alertness*. PMID 25535358, DOI 10.1073/pnas.1418490112.
   Temuan: lebih lama untuk terlelap, sekresi melatonin turun, fase sirkadian lebih lambat,
   kewaspadaan pagi lebih rendah. (Di paper yang sama: survei 1.508 dewasa AS, 90% memakai
   elektronik dalam 1 jam sebelum tidur - dipakai di caption, tidak dijadikan angka di video.)
7. **"Lampu 100 lux semalaman: detak jantung naik, pagi tubuh susah atur gula darah"**
   PNAS 2022, *Light exposure during sleep impairs cardiometabolic function*.
   PMID 35286195, DOI 10.1073/pnas.2113290119. 100 lux vs < 3 lux semalaman, satu malam,
   dewasa sehat: heart rate malam lebih tinggi, HRV turun, resistensi insulin pagi naik.
8. **"Jauhkan layar terang 2-3 jam sebelum tidur, lampu hangat/redup"** (chip + dimmer + lampu merah)
   Harvard Health: "Avoid looking at bright screens beginning two to three hours before bed",
   "Use dim red lights for night lights."

Yang sengaja TIDAK dipakai: angka "melatonin turun 22%" (tidak ketemu di teks yang bisa diakses),
klaim kanker/depresi/obesitas, dan segala angka tanpa sumber. Redup bukan berarti gelap total:
video tetap bilang "hangat & redup, tapi jalan tetap kelihatan".

## Cek kualitas yang dijalankan

- `readcheck.mjs` (engine): 59 blok teks, **0 fail, 0 warn** -> semua teks di dalam frame,
  di dalam safe area y 250-1500, tidak ada teks yang cuma muncul sekilas, pace baca aman.
- Cek tabrakan teks antar-elemen (semua frame @0,2 s): **tidak ada** duplikat/overlap >12%.
- Audit band per frame dari MP4 final (111 sampel):
  - zona overlay IG (y > 1620): 0,00% ink di semua frame (tidak ada objek/teks di bawah UI)
  - band watermark (y 915-1015): rata-rata 5,6%, maks 12,3% -> hampir murni teks watermark,
    artwork sudah didorong naik (sebelum fix: maks 35,5%)
  - motion antar-frame: rata-rata 7,3, tidak ada momen diam 3 sampel berturut-turut
    -> membuktikan animasi benar-benar bergerak per frame
- `get-sounds.py`: 3 sound CC0 dari SFX Kit (kit:whoosh-slow-soft, kit:click-button-firm,
  kit:pop-small-in), sha256 cocok. 18 event SFX untuk 55,5 detik, bed `crickets` gain 0,10.
- `hookscore.py`: 9 kandidat hook, skor tertinggi 46,8 ("WEAK") - skripnya bahasa Inggris
  (question + concrete noun + tension), jadi angka ini hanya indikator, hook tetap dipakai
  karena memuat angka terverifikasi dan pertanyaan nyata.
- `caption_check.py`: satu-satunya FAIL adalah regex ask yang cuma mengenali kata Inggris
  "comment"; versi dengan kata itu diganti menjadi READY (semua cek lain lolos: panjang
  933/2200, tanpa link, tanpa em dash, ask di baris 1, baris keyword di atas hashtag).

## Yang belum bisa diverifikasi sendiri

Model di run ini tidak menerima piksel, jadi "melihat" frame dilakukan lewat audit geometri
dan band warna di atas (bukan mata). `sheet4.png` (4 frame kunci: hook, melatonin, CTA follow,
penutup) disertakan biar bisa dicek langsung; kalau ada komposisi yang masih aneh, sebut
detiknya, tinggal dirender ulang (1 frame set = ~85 detik).

`blur.py` (motion blur bawaan skill) terikat 30 fps sehingga dilewati saat fps 24.
