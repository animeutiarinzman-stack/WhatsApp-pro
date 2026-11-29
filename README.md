# TOKODON BADAK PRO

Starter Android dashboard bertema hitam untuk keamanan kampanye dan kepatuhan WhatsApp.

## Isi
- Login admin demo (bukan autentikasi produksi).
- Dashboard ringkasan.
- Menu persetujuan kontak, daftar blokir, template, audit & laporan.
- Indikator status Meta Cloud API.
- GitHub Actions workflow untuk membangun APK debug.

## Bangun APK dari HP
1. Upload seluruh isi folder proyek ini ke repository GitHub, termasuk folder tersembunyi `.github`.
2. Buka tab Actions pada repository.
3. Pilih workflow `Build TOKODON BADAK PRO APK` dan tekan Run workflow.
4. Setelah sukses, unduh artifact `TOKODON-BADAK-PRO-APK`.

## Peringatan penting
Hasil build adalah prototipe UI. Login menerima username/password apa pun yang tidak kosong dan tidak boleh dipakai untuk melindungi data nyata. Belum ada backend, database, impor kontak, atau pengiriman pesan.
Sebelum produksi, implementasikan autentikasi server yang aman, penyimpanan data terenkripsi, audit log, webhook, kontrol akses, dan integrasi WhatsApp Business Platform resmi.
Gunakan hanya daftar penerima yang memberi persetujuan, hormati opt-out, gunakan template sesuai aturan Meta, serta patuhi batas dan kebijakan platform. Tidak ada cara yang dapat menjamin akun kebal blokir.
