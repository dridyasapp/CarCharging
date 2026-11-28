# Cas UT Premium

Aplikasi web (PWA) untuk iPhone: catat charging **AION UT Premium (60 kWh)** pakai portable charger di rumah dengan listrik **PLN pascabayar 11.000 VA (R-3)**, hitung biayanya, dan ingatkan bayar tagihan.

## Fitur
- **Charge sekarang** — isi baterai sekarang, pilih target %, langsung tahu jam cabut, lama, kWh dan biaya
- **Progres live** — perkiraan persen baterai dan progres sesi
- **Alarm cabut** dan **pengingat tagihan** lewat Kalender iPhone (file .ics)
- **Riwayat** per bulan, total biaya, biaya per km, grafik 6 bulan
- **Tagihan** — PLN pascabayar (jatuh tempo tgl 20) + tagihan lain, tandai lunas
- **Log aktivitas** dan **catatan update** di menu Setelan
- Jalan **offline** setelah dibuka sekali

## Pasang di GitHub Pages
1. Buat repository baru di GitHub (mis. `cas-ut`), **Public**.
2. Upload semua file di folder ini (termasuk folder `icons` dan file `.nojekyll`).
3. Buka **Settings → Pages**. Di *Source* pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
4. Tunggu 1–2 menit. Alamatnya: `https://<username>.github.io/cas-ut/`

## Pasang di iPhone
1. Buka alamat di atas lewat **Safari**.
2. Tekan **Share** → **Add to Home Screen** → **Add**.
3. Selalu buka lewat ikon di Layar Utama.

## Data kamu
- Data tersimpan **di iPhone saja** (tidak ikut ke GitHub), jadi repository boleh publik.
- Rutin tekan **Setelan → Cadangan data → Unduh file backup** dan simpan di Files/iCloud.
  Kalau ganti HP atau data hilang, pakai **Pulihkan dari file**.

## Ubah angka
Semua di menu **Setelan**: tarif PLN per kWh, pajak penerangan (PBJT/PPJ) daerahmu, kapasitas baterai, efisiensi charger, daya portable charger (kW), dan diskon malam 30% (hanya untuk Home Charging PLN yang terdaftar).

## Update aplikasi
Lihat [CHANGELOG.md](CHANGELOG.md). Setiap commit di GitHub juga tercatat di tab **Commits**.
Saat merilis versi baru, ganti `CACHE` di `sw.js` supaya iPhone mengambil versi terbaru.
