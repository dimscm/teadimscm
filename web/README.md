# Master Target Outlet — web

Tampilan web untuk workbook target bulanan. Tiap **sheet di Excel = satu
produk**, dan tiap baris = satu outlet dengan target bulan berjalan, realisasi
mingguan, kekurangan, serta achievement-nya.

Periode yang sedang tampil: **Desember 2026 (W48–W52, 5 minggu)**, realisasi
sampai W52 berjalan — 5 produk / 199 outlet bersalesman, dari
`DATA_PENTING_DIMAS_revisi.xlsx` (form DIMAS 23 Des, seluruh outlet JUP JAKTIM).

> **File 23 Des direvisi dengan cara yang sama** (form masih membawa `CR5` = 4
> dan rumus cashback sederhana): 162 rumus + `CR5`, 74 angka turunan, hanya
> di LM 1500+330. EKA JAYA 0 → Rp 480.000 (turun 2 zona, dibolehkan); RIFAI
> AGEN, CV.CEMERLANG, FIONA YUNITA, TIMUR JAYA turun satu zona setelah
> pembagi benar; TANGAYA AAN Rp 150.000 → 0 (400 crt, belum masuk zona E =
> 500 crt sebulan). Web cocok 199/199.

> **File 16 Des direvisi.** Form DIMAS masih membawa dua kesalahan yang sama
> dengan TARGET_DIMAS_DES: pembagi rata-rata mingguan LM 1500+330 `CR5` = 4
> (Desember 5 minggu), dan rumus cashback sederhana
> `IF(AND(zona>0, zona>=zona_target-1))` di kelima sheet ikat. Revisi hanya
> mengubah `CR5` (4 → 5) dan 162 sel rumus cashback menjadi rumus resmi
> (tabel di bawah), lalu memperbarui 59 angka turunan; sheet lain tidak
> berubah. Dampaknya hanya di LM 1500+330: RIFAI AGEN 0 → Rp 2.140.000 dan
> CV.CEMERLANG 0 → Rp 270.000 (turun 2 zona, dibolehkan), FIONA YUNITA
> Rp 3.170.000 → Rp 2.700.000 dan TIMUR JAYA Rp 1.493.600 → Rp 1.331.900
> (zona turun satu setelah pembagi benar). Web cocok 199/199.
>
> **Salesman.** Kolom SALESMAN+RAYON di sheet IKAT resmi disimpan ke
> `salesman_outlet.json` dan menang atas riwayat. Sheet S7K/KOPIKAP/ASPEN
> (tanpa RAYON) memakai master outlet lama — 13 outlet di sana masih tertulis
> salesman lama atau "TOB05 NON AKTIF" — jadi hanya mengisi outlet yang belum
> dikenal (mis. SINAR BARU → ANDI, AIR MURNI → AHMAD).

> **Program Desember.** Tiap sheet Desember membawa tabel strata sendiri
> (TPH AP 9356, Nipis Madu AP 9057); pembaca memakainya dan melaporkan bila
> berbeda dari yang tersimpan — tarifnya sama, yang berubah bonus produk TPH
> (SO D/C/B/A/A+ 20/40/45/50/75 crt, GROMIN G/F/E 1/5/10), dan itu ikut
> diperbarui di simulasi harga. **Nipis Madu tidak lagi mensyaratkan target
> 100%** (dideteksi otomatis dari angka kantor).
>
> **Aturan gugur turun zona (rumus resmi W48).** Cashback dibayar kalau
> ACH ≥ batas ATAU turun zona dari zona SPK tidak melebihi batas:
>
> | Produk | ACH bebas | Turun zona maks. |
> | --- | --- | --- |
> | LM 600 | 80% | 1 |
> | LM 1500+330 | 80% | 2 |
> | Nipis Madu | 80% | 2 |
> | TPH | 100% | 1 |
>
> Rumus `IF(zona_final >= zona_target - 1)` di file `TARGET_DIMAS_DES` adalah
> versi sederhana (tanpa pengecualian ACH, batas 1 untuk semua) dan tidak
> dipakai lagi. Dengan aturan resmi, cashback model cocok 134/134 dengan file resmi W48.
>
> **Kolom SALESMAN / RAYON.** File resmi punya kolom salesman per outlet;
> pembaca memakainya bila ada (outlet tanpa salesman dilewati) dan baru jatuh
> ke `salesman_outlet.json` bila kolom itu tidak ada.

> **Status program di kolom KETERANGAN paling kanan.** Form monitoring yang
> disiapkan sendiri menambah kolom KETERANGAN berisi FIX IKAT TARGET
> (MASTER) / (TAMBAHAN) / POTENSI — itu yang dipakai filter Keterangan dan
> penanda SPK. Kolom itu dikenali dari isinya, karena judulnya sama dengan
> kolom keterangan zona di tiap blok bulan (TURUN ZONA, GUGUR, ...), yang
> tetap tampil di panel outlet sebagai "Status zona". Outlet POTENSI ikut
> dihitung sisa cashback-nya, seperti di Oktober.

> **Tiga bentuk workbook, tiga pembaca.** Sampai September: "POTENSI ..."
> (`tools/build_data.py`). Oktober: sheet "IKAT ..." (`tools/build_ikat.py`).
> Mulai November: form monitoring resmi kantor
> (`tools/build_monitoring.py`) — satu workbook Jaktim + Bekasi, beberapa
> bulan berdampingan di tiap sheet (bulan yang dipakai dipilih otomatis:
> yang terbaru yang mingguannya sudah terisi), TPH dan Nipis Madu dipecah
> dua sheet yang digabung jadi satu produk, dan tanpa kolom salesman.
> Ketiganya menghasilkan `data.js` yang sama bentuknya. Di form monitoring
> cashback kantor dicocokkan dengan model tiap build; per W44 seluruh 353
> outlet di file cocok.

> **Dua bentuk workbook, dua pembaca.** Sampai September file target berbentuk
> "POTENSI ..." dan dibaca `tools/build_data.py`. Mulai Oktober bentuknya
> "IKAT ..." — tiap sheet membawa tabel stratanya sendiri plus kolom zona,
> rate, dan cashback yang sudah dihitung kantor — dan dibaca
> `tools/build_ikat.py`. Keduanya menghasilkan `data.js` yang sama bentuknya.

> **Cashback dihitung ulang tiap build.** Tiap baris dihitung dari strata
> dengan aturan programnya — Nipis Madu hanya kalau target tercapai; TPH
> mengikuti volume; LM gugur kalau turun terlalu jauh dari zona SPK. Batas
> turun zona LM di program Q4 **berbeda antar sheet** di form monitoring
> kantor: LM 600 gugur sejak turun 2, LM 1500+330 baru gugur di turun 3
> (outlet AGEN JJ turun 2 di keduanya: gugur di LM 600, dibayar di LM
> 1500+330). Web mengikuti kantor; belum dikonfirmasi mana yang sesuai surat
> program. Kalau hasilnya berbeda dari kolom
> cashback di file, yang dipakai hasil hitungan, build mencetak peringatan,
> dan panel outlet menampilkan kedua angkanya. Model ini mereproduksi seluruh
> 110 baris file 16 Oktober persis; di file 23 Oktober 27 baris dikoreksi
> karena kolom zona/tarif/cashback-nya masih angka minggu sebelumnya.
>
> **Kolom ACT dicocokkan dengan jumlah mingguannya.** Di file Oktober ada
> baris yang kolom ACT-nya tidak sama dengan W40–W43 di baris yang sama
> (rumus melewatkan W40; ACT MIX kosong padahal ACT 1500 dan 330 terisi),
> sementara kolom ACH % di baris itu memakai jumlah mingguan. Kalau begitu,
> pembaca memakai jumlah mingguan, menghitung ulang cashback berjalan dari
> strata, mencetak peringatan saat build, dan panel outlet menampilkan
> catatan koreksinya. Realisasi minus (retur) diberi status sendiri.
>
> **Sheet simulasi boleh tidak ikut.** Update mingguan yang hanya berisi
> sheet IKAT tetap memakai price list dan tabel program dari build
> sebelumnya, karena itu tidak berubah tiap minggu.

> **Galon 15L dibaca dari sheet monitoring** ("SO GALON OKT", "GRM GALON
> OKT") lewat `tools/galon.py`. Sheet itu tidak punya kolom salesman, jadi
> salesman tiap outlet diambil dari `salesman_outlet.json` — disusun dari
> seluruh riwayat data dan diperbarui tiap build dari sheet IKAT. Outlet yang
> tidak dikenal dilewati dan dilaporkan per subdist. Tabel stratanya dibaca
> dari kalimat di kepala sheet ("~1.500 – 4.999 GALLON MENDAPAT DISC RP.
> 300,-"); ambangnya per bulan, jadi tidak ikut jumlah minggu. Tingkatnya
> tidak berhuruf, di web dinamai T1 (terendah) sampai T6.

> Hanya baris yang **ada nama salesman**-nya yang diambil; baris tanpa
> salesman dilewati dan jumlahnya dilaporkan saat build.

> **Koordinat outlet bersifat opsional.** Kalau workbook memuat satu sheet
> daftar outlet dengan kolom `KODEOUTLET`, `Latitude`, dan `Langitude`, isinya
> otomatis disambungkan ke outlet berdasarkan kode, dan panel detail
> menampilkan tautan ke Google Maps. Sheet itu dikenali dari judul kolomnya,
> bukan dari namanya, dan koordinat 0,0 dianggap belum dipetakan. Kalau sheet
> itu tidak ikut dikirim, koordinat yang sudah ada di `data.js` dipakai lagi —
> lokasi toko tidak berubah tiap bulan.

> **Satuan tidak seragam.** TPH, Nipis Madu, dan LM dihitung per karton;
> Galon 15L per galon. Kalau tab **Semua Produk** aktif, halaman memasang
> peringatan bahwa angka gabungannya mencampur dua satuan.

> **Target ada dua versi.** Workbook memberi TGT MID dan TGT MAX, dan keduanya
> ditampilkan. **MID** adalah angka utama — dipakai untuk pengurutan dan warna
> pill; **maks** menyusul di baris kecil di bawahnya pada kolom Target,
> Kurang, dan ACH, di kartu ringkasan, di rekap per salesman/rayon, serta di
> panel detail. Baris yang MID dan maks-nya sama tidak menampilkan baris
> kedua. Di CSV keduanya jadi kolom sendiri.

## Cashback

Klik satu outlet, dan bagian paling atas panel detail menjawab dua hal yang
ditanyakan sales di depan toko: **target bulan ini** dan **sisa cashback** —
berapa rupiah yang masih bisa didapat toko itu kalau targetnya dikejar sampai
akhir bulan.

Cashback dihitung dari tabel strata program, bukan disalin dari kolom mana
pun:

> **cashback = omset x tarif zona**, dan **zona ditentukan volume omset**,
> bukan oleh targetnya.

Artinya tarif per karton ikut naik kalau toko naik zona, dan berlaku untuk
seluruh volume bulan itu. Yang ditampilkan:

| Baris | Arti |
|---|---|
| Sisa cashback | selisih antara cashback kalau target tercapai dan yang sudah aman sekarang |
| Cashback aman sekarang | yang sudah dikunci omset berjalan, kalau bulan ditutup hari ini |
| Kalau target tercapai | cashback pada target bulan ini |
| Tarif sekarang / di target | rupiah per karton beserta zonanya |

Aturan yang berbeda per program, semuanya dari surat program:

- **Nipis Madu** hanya membayar kalau ACH mencapai 100%. Program lain membayar
  mengikuti volume berapa pun yang masuk strata.
- **TPH** memakai dua tabel strata terpisah untuk outlet SO dan GROMIN.
- **LM 1500+330** tarifnya berbeda antara ukuran 1500ML dan 330ML; tarif
  gabungannya mengikuti komposisi omset outlet itu sendiri.

> **Strata itu minimum karton per minggu, bukan per bulan.** Itu sebabnya band
> bulanannya bergeser: September lima minggu, Oktober empat. Zona dihitung
> dari rata-rata mingguan omset, jadi tabel yang sama tetap benar tiap bulan
> tanpa ditulis ulang. Sejak Oktober tabel itu dibaca langsung dari sheetnya,
> jadi tidak perlu disalin ke kode sama sekali.

Untuk workbook bentuk "IKAT", cashback berjalan diambil apa adanya dari kolom
yang sudah dihitung kantor; yang dihitung sendiri hanya **cashback kalau
target tercapai** — angka yang tidak ada di file tetapi justru yang dicari
sales. Tarif model dicocokkan ke tarif yang tercetak di file setiap build; per
Oktober 23 baris bertarif, semuanya cocok.

Untuk workbook bentuk "POTENSI" yang lama, tabel strata ada di
`tools/cashback.py` dan diuji dengan `tools/uji_cashback.py`.

> Bonus triwulan Juli–September **belum** masuk web, karena hasil triwulannya
> memang belum keluar. Yang dihitung hanya bulan berjalan.

## Simulasi harga

Tombol **Simulasi Harga** di baris tampilan (sebelah Per Salesman / Per Rayon)
menjawab pertanyaan toko: *"kalau saya ambil segini, nett-nya jadi berapa?"*

Dasarnya dua sheet di workbook target, **SIMULASI NETT TPH OKT** dan
**SIMULASI NETT LM OKT**, yang disusun dari surat program. Dari situ web
mengambil price list, tangga DOF, tabel ikat target, dan bonusnya; rumusnya
persis yang ditulis di sheet itu:

| Program | Rumus nett akhir |
|---|---|
| TPH | PL − DOF − cashback/crt − bonus TPH350 /crt |
| LM 600 & LM 1500+330 | nett DOF − cashback/crt − bonus triwulan /crt |

> **Tiga angka yang waktunya berbeda, jangan dicampur.** DOF (*discount on
> faktur*) memotong harga di faktur, jadi **harga faktur = PL − DOF** adalah
> yang benar-benar dibayar toko saat beli. **Cashback bulanan tidak memotong
> faktur** — cairnya bulan berikutnya. **Bonus triwulan** cair lagi setelah
> triwulan ditutup. Karena itu web menampilkan harga faktur dan nett akhir
> sebagai dua angka terpisah, dan tiap baris cashback diberi keterangan kapan
> cairnya.

Zona TPH dihitung dari total mix 350+500 sebulan; zona LM dari rata-rata
mingguan (qty bulan ÷ jumlah minggu). Isiannya mengikuti sheet: channel,
**jumlah minggu**, price list lama/baru, qty tiap SKU, qty LM lain untuk tier
DOF, status triwulan, serta syarat-syarat TPH (capai 100% target, W03 ≥ 70%,
syarat DOF Rp900).

> **Bulan 4 minggu vs 5 minggu.** Semua tabel ikat target sebenarnya menyebut
> minimum **per minggu**, jadi ambang bulanannya bergeser: Oktober–November 4
> minggu, Desember 5. Sheet simulasi menuliskan ambang TPH sudah dikali 4; di
> web ambang itu dikembalikan ke per minggu lalu dikali jumlah minggu yang
> dipilih, persis seperti sel "JML WEEK BULAN" di sheet LM. Pilihan 4/5 minggu
> ada di baris isian dan ikut mengubah zona TPH, LM, dan strata produk
> sekaligus — tarif, bonus, dan tangga DOF tidak ikut berubah, karena DOF
> dihitung dari akumulasi qty, bukan dari minggu.
>
> Hasil 5 minggu sudah dicocokkan dengan strata September (bulan 5 minggu yang
> datanya ada): TPH SO 5.000/12.500/25.000/35.000/50.000, LM 600
> 500/1.250/3.250/7.500/12.500, Nipis Madu 200/325/1.000/2.000/3.000 —
> semuanya sama dengan tabel resmi September.
>
> Bonus triwulan dihitung per karton bulan berjalan, jadi untuk satu triwulan
> penuh tiap bulan disimulasikan sendiri dengan jumlah minggunya masing-masing.

Hasilnya: nett akhir tiap ukuran sebagai angka besar, rincian lengkap, dua
tangga program (DOF dan ikat target) dengan baris yang sedang berlaku
disorot, dan kalimat tawaran:

> Tambah 6.000 crt (jadi 10.000 mix) → zona C, cashback Rp 1.100 /crt, bonus
> 30 crt TPH 350. Nett 350 jadi Rp 59.518.

Kalimat itu yang paling berguna di depan toko, karena **tarif zona baru
berlaku untuk seluruh volume, bukan cuma tambahannya**.

Yang perlu diperhatikan:

- **Angkanya diuji terhadap sheetnya sendiri.** Ketujuh baris contoh di dua
  sheet simulasi dipakai sebagai kunci jawaban; isian yang sama harus
  menghasilkan angka yang sama sampai rupiah terakhir. Ujinya bisa diulang
  kapan saja: `python3 web/tools/uji_simulasi.py`.
- **Nipis Madu belum punya sheet simulasi**, jadi produk itu memakai simulasi
  sederhana: tangga strata cashback dengan harga jual diketik sendiri dan
  disimpan di peramban masing-masing. Kalau sheet simulasinya dibuat, produk
  itu ikut model yang sama dengan yang lain.
- **Tangga nett DOF LM berisi harga, bukan potongan**, dan tier yang lebih
  tinggi tidak boleh lebih mahal — dipakai harga termurah yang berlaku sampai
  qty itu.
- **Price list lama** dihitung dari price list baru dikurangi kenaikan yang
  tercantum di sheet (600 Rp1.000; 1500 & 330 Rp1.500).
- **Klik satu outlet → Simulasi harga** membuka simulasi dengan angka outlet
  itu: channel dari tipe outletnya, target sebagai qty, dan untuk LM 1500+330
  komposisi 1500/330 outlet itu sendiri.
- **Unduh CSV** saat tampilan simulasi aktif mengekspor hasil dan tangga
  programnya (di mode triwulan: tabel tiga bulannya).

### Mode triwulan

Pilihan **Periode: Triwulan (3 bulan)** menjumlahkan satu triwulan penuh.
Di mode ini qty diisi **per minggu**, karena memang begitu programnya bekerja:
qty sebulan = qty per minggu × jumlah minggu bulan itu. Jumlah minggu tiap
bulan bisa diatur sendiri (bawaan 4 · 4 · 5, pola yang sama dengan Q3 lalu).

Hasilnya tabel tiga bulan — qty, zona, harga faktur, cashback beserta **bulan
cairnya**, bonus, dan nett akhir — plus baris jumlah triwulan.

Karena zona ditentukan rata-rata mingguan dan qty per minggunya sama tiap
bulan, **zonanya sama di ketiga bulan**; yang berbeda hanya jumlah kartonnya —
bulan 5 minggu otomatis 25% lebih banyak. Tier DOF tetap dihitung dari qty
bulan itu sendiri, jadi harga fakturnya masih bisa berbeda antar bulan.

Angka yang sudah diketik ikut dikonversi saat ganti mode (dibagi atau dikali
jumlah minggu), jadi tidak perlu mengetik ulang.

## Yang bisa dilakukan

- **Pilih produk** lewat tab di atas, atau **Semua Produk** untuk gabungannya.
- **Cari outlet** dengan mengetik nama outlet, nomor outlet, atau alamat. Bisa
  beberapa kata sekaligus, mis. `rifai agen` atau `2038524`.
- **Filter** salesman, rayon, zona, tipe outlet (SO / GROMIN / GROSIR), dasar
  target (MID / MAX — tiap outlet boleh memakai salah satunya),
  keterangan (FIX IKAT TARGET / POTENSI), dan status pencapaian (belum ada
  order, di bawah 50%, 50–99%, 100% ke atas). Isi tiap dropdown menyesuaikan
  filter lain, jadi tidak pernah menghasilkan daftar kosong; filter yang
  isinya cuma satu nilai ikut disembunyikan.
- **Ringkasan** jumlah outlet, target, realisasi, kekurangan, dan achievement
  ikut berubah mengikuti filter yang aktif.
- **Rekap Per Salesman / Per Rayon** untuk melihat pencapaian tiap orang atau
  tiap rayon.
- **Simulasi Harga** untuk menghitung harga nett akhir setelah DOF, cashback,
  dan bonus pada volume berapa pun (lihat bagian di atas).
- **Klik satu outlet** untuk melihat sisa cashback dan target bulan ini di
  paling atas, lalu tautan **Buka di Google Maps** (kalau koordinatnya ada),
  realisasi per minggu, target MAX dan achievement-nya, tipe outlet,
  keterangan, zona, channel LBP, serta riwayat omset tiga kuartal dan acuan
  target.
- **Unduh CSV** sesuai filter yang sedang aktif.

## Menjalankan

Cukup buka `index.html` di browser — tidak perlu server, tidak perlu internet.

Berkas satu-file di `dist/master-target.html` isinya sama persis tetapi CSS,
JavaScript, dan datanya sudah digabung jadi satu, jadi enak dikirim lewat
WhatsApp/email atau disimpan di HP.

## Menerbitkan supaya bisa dibuka sales

Ada dua jalur, dan keduanya menyajikan isi yang sama.

**1. GitHub Pages tanpa Actions (paling cepat).** `build_single.py` sekaligus
menulis `docs/index.html` di akar repo. Di GitHub: **Settings → Pages → Build
and deployment → Source: Deploy from a branch**, pilih branch yang memuat
folder `docs`, lalu folder **/docs**, dan **Save**. Beberapa menit kemudian
situsnya hidup di `https://dimscm.github.io/teadimscm/`. Cara ini tidak
memakai GitHub Actions sama sekali.

**2. GitHub Pages lewat Actions.** `.github/workflows/pages.yml` mengunggah
seluruh folder `web/` setiap kali ada perubahan. Jalur ini butuh GitHub
Actions aktif; kalau akunnya sedang terkunci karena billing, semua job ditolak
sebelum jalan dan deploy tidak pernah terjadi. Pakai jalur 1 selama itu belum
beres.

> Situs GitHub Pages di repo publik bisa dibuka siapa saja yang tahu
> tautannya, tanpa login. Isi halaman ini adalah data outlet, nama salesman,
> alamat, dan target penjualan. Kalau itu tidak boleh terbuka ke luar,
> sebaiknya repo dipindah ke privat (Pages privat butuh paket berbayar) atau
> cukup kirim `dist/master-target.html` langsung ke tim.

## Memperbarui data

```bash
python3 web/tools/build_monitoring.py MONITORING_IKAT_TARGET_Q4....xlsx   # form monitoring resmi
python3 web/tools/build_ikat.py TARGET_OCT_23.xlsx   # bentuk "IKAT" (+ sheet galon)
python3 web/tools/build_single.py                      # tulis ulang dist/ + docs/
```

Tiap ganti bulan, sesuaikan tiga baris di atas `build_ikat.py`: `PERIODE`,
`WEEK_LABELS`, dan `BULAN_PENDEK` (dipakai mencari kolom seperti
`TGT OKT (4 WK)` dan `CASHBACK (RP) OKT`). Sisanya — kolom identitas, kolom
angka, dan tabel strata — dicari sendiri lewat judulnya.

Workbook bentuk "POTENSI" yang lama tetap bisa dibaca:

```bash
python3 web/tools/build_data.py target.xlsx [--monitoring form_monitoring.xlsx]
python3 web/tools/refresh_monitoring.py MONITORING_....xlsx
```

Koordinat outlet disimpan terpisah di `web/koordinat.json` supaya tidak ikut
hilang saat daftar outlet berubah tiap bulan.

## Isi berkas

| Berkas | Isi |
|---|---|
| `index.html` | kerangka halaman |
| `styles.css` | tampilan, termasuk mode gelap dan tata letak HP |
| `app.js` | filter, pencarian, rekap, panel detail, ekspor CSV |
| `data.js` | data hasil ekspor Excel (dibuat otomatis) |
| `tools/build_monitoring.py` | form monitoring resmi (November dst) → `data.js` |
| `tools/build_ikat.py` | workbook "IKAT" (Oktober) → `data.js` |
| `tools/simulasi.py` | sheet "SIMULASI NETT ..." → price list, DOF, bonus |
| `tools/galon.py` | sheet monitoring galon → produk Galon 15L |
| `salesman_outlet.json` | salesman tiap outlet, untuk sheet tanpa kolom salesman |
| `tools/uji_simulasi.py` | uji simulasi web terhadap contoh di sheet simulasi |
| `tools/build_data.py` | workbook "POTENSI" (sampai September) → `data.js` |
| `koordinat.json` | koordinat outlet, lepas dari data bulanan |
| `tools/refresh_monitoring.py` | segarkan `data.js` dari form monitoring mingguan |
| `tools/cashback.py` | tabel strata dan aturan cashback tiap program |
| `tools/uji_cashback.py` | uji tabel strata terhadap form monitoring resmi |
| `tools/build_single.py` | gabung semuanya jadi satu berkas HTML + `docs/index.html` |
