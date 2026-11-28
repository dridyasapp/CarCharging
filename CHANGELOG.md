# Catatan Update

Semua perubahan aplikasi dicatat di sini. Versi terbaru paling atas.
Setiap rilis baru: naikkan `VERSION` dan tambah baris di `CHANGES` (index.html), ganti `CACHE` di `sw.js`, lalu tulis di file ini.

## v1.2.0 — 2026-11-28
- Versi mandiri untuk GitHub Pages: bisa dipasang di Layar Utama iPhone dan jalan offline
- Data tersimpan di iPhone (localStorage), plus backup/pulihkan lewat file JSON
- Log aktivitas dan catatan update di menu Setelan
- Ikon aplikasi dan manifest PWA

## v1.1.0 — 2026-11-28
- Tombol **Charge sekarang**: isi baterai sekarang, pilih target 80/90/100% atau angka lain
- Jam cabut otomatis (ada label "besok" kalau lewat tengah malam)
- Progres sesi dan perkiraan persen baterai live, diperbarui tiap 10 detik
- Alarm cabut charger ke Kalender iPhone (.ics)

## v1.0.0 — 2026-11-28
- Catat sesi charging: tanggal, jam, baterai awal/akhir, kWh charger, odometer
- Biaya listrik PLN R-3 11.000 VA (Rp1.699,53/kWh) + pajak penerangan, efisiensi charger
- Ringkasan bulanan, biaya per km, grafik 6 bulan
- Tagihan bulanan (PLN pascabayar tgl 20 + tagihan lain), tandai lunas, pengingat Kalender
