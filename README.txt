ACS Bedside — aplikasi offline (PWA)
=====================================

ID unik aplikasi ini (tidak bertumpang tindih dengan NICAR, SOAP, ICD10, Nadi, VasoRate, Kas):
- Manifest id/start_url : ./?app=acs-bedside
- Nama cache offline    : acs-bedside-v1 (sw.js hanya menghapus cache berawalan "acs-bedside-")
- Kunci penyimpanan     : acsBedside1 (localStorage)
- Repo yang disarankan  : ACS-Bedside  →  https://bruceedbert10.github.io/ACS-Bedside/

1. Unggah ke GitHub
   a. github.com → New repository → nama: ACS-Bedside → Public → Create.
   b. Add file → Upload files → seret SEMUA file dari folder ini sekaligus (jangan dalam subfolder) → Commit.
   c. Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save.
   d. Tunggu 1–2 menit, buka https://bruceedbert10.github.io/ACS-Bedside/

2. Pasang
   - Android (Chrome): ⋮ → Instal aplikasi / Tambahkan ke layar utama → Instal.
   - Windows (Edge): ⋯ → Aplikasi → Instal situs ini sebagai aplikasi → centang Buat pintasan desktop.
   - Windows (Chrome): ikon instal di bilah alamat, atau ⋮ → Transmisikan, simpan, dan bagikan → Instal halaman sebagai aplikasi.
   Setelah dibuka sekali saat online, aplikasi berjalan tanpa internet.

3. Memperbarui
   - Ganti index.html (dan file lain bila berubah) di repo.
   - Naikkan versi di sw.js: acs-bedside-v1 → acs-bedside-v2.
   - Buka aplikasi 1–2 kali saat online agar versi baru terpasang.

4. Catatan data
   Data kasus dan log hanya tersimpan di perangkat/peramban masing-masing.
   Artifact Claude, file offline, dan aplikasi terpasang punya penyimpanan sendiri-sendiri.
