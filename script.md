---
status: done
fps: 24
brand: Semua Tentang Dunia
---

# Kenapa tidur sebaiknya dengan lampu redup

Reel 1080x1920, 55,4 detik, 24 fps. Hook spoken di detik 0, CTA follow di tengah
(L07, 29,9-33,2 s), ajakan komentar di akhir (L11). Flat vector 2D, latar gelap,
aksen oranye #FF7A00 + kuning #FFD400.

## Sources (semua angka di video berasal dari sini)

- **Harvard Health Publishing, "Blue light has a dark side"** —
  https://www.harvardhealth.org/staying-healthy/blue-light-has-a-dark-side
  - "A mere **eight lux** — a level of brightness exceeded by most table lamps and
    about twice that of a night light — has an effect." -> klaim "8 lux" di hook.
  - "**Ten lux** is a night light burning all night long." -> baris L03.
  - Eksperimen Harvard: **6,5 jam** paparan cahaya biru vs hijau dengan terang
    sebanding -> biru menekan melatonin sekitar **dua kali lebih lama** dan
    menggeser ritme sirkadian **dua kali lebih banyak (3 jam vs 1,5 jam)** -> L05, L06.
  - "Use **dim red lights** for night lights." -> lampu hangat/merah di L10.
  - "Avoid looking at bright screens beginning **two to three hours before bed**."
    -> chip "2-3 jam sebelum tidur" di L10.
- **PNAS 2015 - Chang, Aeschbach, Duffy, Czeisler, "Evening use of light-emitting
  eReaders..."**, PMID 25535358, DOI 10.1073/pnas.1418490112 — baca di layar
  dibanding buku cetak: lebih lama jatuh tidur, sekresi melatonin turun, fase jam
  sirkadian lebih lambat, dan kewaspadaan pagi hari lebih rendah -> L08. Survei
  1.508 dewasa AS: 90% pakai elektronik dalam 1 jam sebelum tidur (dipakai di
  caption, tidak di angka video).
- **PNAS 2022 - "Light exposure during sleep impairs cardiometabolic function"**,
  PMID 35286195, DOI 10.1073/pnas.2113290119 — 100 lux vs <3 lux semalaman (satu
  malam, dewasa sehat, di lab): detak jantung malam lebih tinggi, HRV turun,
  resistensi insulin pagi hari naik -> L09 ("tubuh susah atur gula darah").
- **NIGMS, Circadian Rhythms fact sheet** —
  https://www.nigms.nih.gov/education/fact-sheets/Pages/circadian-rhythms.aspx —
  SCN di otak mengatur produksi melatonin menurut sinyal cahaya dari mata -> L01, L02.

Tidak ada angka yang tidak bersumber. "Melatonin turun 22%" sengaja DIBUANG: tidak
ketemu di teks yang bisa diakses. Klaim medis berat (kanker, depresi, obesitas) tidak dipakai.

## Hooks (9 kandidat, hookscore.py English-only -> semua skor < 50 "WEAK")

skor 46.8 / 39.8 / 38.4 / 30.6 x3 / 29.2 x2. Dipilih: **"Lampu nyala pas tidur?
Delapan lux aja sudah ganggu."** — pertanyaan nyata, angka terverifikasi, kata
"ganggu" bikin tegang, muat di 4 detik.

## Copy (spoken)

L00 Lampu nyala pas tidur? Delapan lux aja sudah ganggu.
L01 Di kepala kita ada jam biologis, dan dia cuma nurut ke cahaya.
L02 Kena cahaya, melatonin berhenti. Begitu gelap, hormon ngantuk naik lagi.
L03 Sepuluh lux saja, itu setara lampu tidur kecil yang nyala semalaman.
L04 Layar HP penuh cahaya biru, yang paling bikin otak melek.
L05 Eksperimen Harvard: cahaya biru menekan melatonin dua kali lebih lama.
L06 Jam tubuh kita ikut mundur, bisa sampai tiga jam.
L07 Biar nggak kelewat, follow Semua Tentang Dunia.
L08 Riset PNAS: baca di layar sebelum tidur bikin lama ngantuk, besoknya tetap lemot.
L09 Riset 2022: lampu seratus lux semalaman bikin detak jantung naik, dan gula darah
     pagi hari lebih susah diatur.
L10 Jadi, jauhkan layar terang dan redupin lampu sebelum tidur.
L11 Lo tim lampu redup, lampu tidur, atau gelap total? Tulis di komentar.

## What the viewer watches per LINE (hero object)

L00 (4,0 s) hero: lampu kamar + kasur, kerucut cahaya, badge **8 lux** menghitung 0->8.
L01 (3,8 s) profil kepala: mata -> jalur putus-putus ke SCN -> jam besar dengan jarum.
L02 (5,7 s) **hero reel**: saklar CAHAYA digeser ON->OFF, sinar padam, tetesan
melatonin berjatuhan mengisi tabung takaran.
L03 (4,0 s) tangga lux 3 / 8 / 10 / 100, bar tumbuh, lampu tidur kecil menyala.
L04 (3,6 s) HP miring dengan sinar biru ke wajah, mata melek, judul "CAHAYA BIRU".
L05 (4,1 s) bar chart hijau vs biru + badge **2x**, garis putus-putus 1x.
L06 (3,4 s) jam dinding, jarum berputar mundur, dua arc: 1,5 jam vs 3 jam, bulan bergeser.
L07 (3,2 s) **CTA follow**: kartu "Semua Tentang Dunia", kursor klik tombol FOLLOW ->
"MENGikuti" + burst partikel.
L08 (4,9 s) dua panel: buku kertas vs layar menyala + dua bar waktu sampai terlelap.
L09 (6,5 s) lampu plafon 100 lux di atas kasur, jantung berdenyut + counter BPM,
bar gula darah pagi.
L10 (3,8 s) dimmer diputar, HP digeser menjauh + garis kecepatan, bohlam merah redup.
L11 (5,3 s) tiga chip pilihan + gelembung komentar dengan titik ngetik.

## Look

flat-vector.md: bentuk membulat, warna solid, outline gelap, drop shadow keras,
satu hero per beat, easing back/out + squash small-scale.
Global unity: **seluruh reel ikut meredup** — luminance latar turun bertahap
0,95 -> 0,24 mengikuti narasi (patahan besar saat saklar di L02 dan saat saran di L10).
Watermark "Semua Tentang Dunia" putih 30 px opacity 0,34 + outline gelap tipis,
tanpa kotak, di TENGAH layar (y 968): zona objek berhenti di y 915, caption mulai
y ~1150, jadi watermark tidak pernah menimpa objek/angka.

## Beat table

| t (s) | scene | aksi | SFX |
|---|---|---|---|
| 0,16 | hook | lampu pop, glow pulse | plink |
| 1,28 | hook | badge 8 lux menghitung & mengunci | glass |
| 8,35 | melatonin | saklar masuk | tap |
| 11,20 | melatonin | flip ON->OFF, sinar padam (diam ~2,8 s sebelumnya) | drop |
| 13,10 | melatonin | tabung terisi | bell |
| 15,3 / 16,4 | lux ladder | baris 8 & 10 mendarat | tick |
| 18,35 | layar HP | HP masuk | plink |
| 24,60 | chart | badge 2x pop | glass |
| 26,90 | jam mundur | scene swap | slide |
| 29,95 | CTA follow | kartu masuk | kit:whoosh-slow-soft |
| 31,30 / 31,60 | CTA follow | klik tombol + status Mengikuti | kit:click-button-firm, kit:pop-small-in |
| 38,40 | 100 lux | lampu plafon / scene cut | wood |
| 41,3 / 41,75 | 100 lux | denyut BPM | tick |
| 45,15 | saran | dimmer berputar | slide |
| 49,05 | penutup | chip + gelembung komentar | bell2 |

Bed: `crickets` gain 0,13. 18 event SFX untuk 55 detik; momen terkeras -18,5 LUFS,
reel -24,5 LUFS (aturan sound.md, bukan -13 LUFS).

## Story check

satu ide utuh (cahaya -> jam tubuh -> melatonin -> bukti riset -> aksi), kontras
kamar terang vs kamar redup, satu hero per beat, hook = angka terverifikasi paling
mengejutkan, CTA follow di tengah, komentar di akhir. Tidak ada klaim medis berlebihan.

## Open questions (diputuskan sendiri)

- fps 24 sesuai brief -> blur.py (terikat 30 fps) dilewati, REEL_BLUR=0.
- Loudness: brief menyebut -13 LUFS, aturan skill minta momen terkeras -18 LUFS dan
  reel -22..-27 LUFS. Aturan skill dipakai; hasil -24,5 LUFS.
- Handle IG tidak diketahui -> kartu follow memakai nama channel saja.
