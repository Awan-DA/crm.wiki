## MANUAL UNTUK CRM USERS
*Role: esti.crm, hilda.crm, rania.crm*

### AKSES MENU
CRM Users hanya memiliki akses ke 3 menu utama:
- **Dashboard Harian**
- **CRM Follow-up**
- **TERKIRIM**

### 1. DASHBOARD HARIAN

**Fungsi:** Monitoring performa harian berdasarkan data kemarin

**Cara Menggunakan:**
1. Login dengan akun CRM
2. Dashboard Harian otomatis terbuka (halaman utama)
3. Lihat statistik personal:
   - Total orders yang di-assign kemarin
   - Total revenue dari orders TERKIRIM
   - Jumlah follow-up yang sudah completed

**Informasi yang Ditampilkan:**
- Data hanya menampilkan orders untuk CRM yang login
- Filter otomatis berdasarkan nama CRM
- Revenue dihitung dari orders dengan status TERKIRIM
- Tanggal data: selalu menampilkan data kemarin

### 2. CRM FOLLOW-UP (Menu Utama untuk Bekerja)

**Fungsi:** Melakukan follow-up customer sesuai jadwal

**Cara Menggunakan:**

#### Step 1: Akses Menu
1. Klik menu "CRM Follow-up" di navigation bar
2. Sistem menampilkan orders yang perlu di-follow-up

#### Step 2: Memahami Data
**Data yang Ditampilkan:**
- Orders kemarin (created_date = yesterday)
- Orders TERKIRIM yang memerlukan follow-up
- Filter otomatis sesuai CRM yang login

#### Step 3: Jenis Follow-up

**A. FU RESI (Follow-up Resi)**
- **Untuk:** Orders dengan status PENDING
- **Kapan:** Tersedia untuk orders baru
- **Deadline:** Disabled setelah 1 hari dari created_date
- **Pesan:** "Halo [Nama], pesanan Anda dengan No RESI: [AWB] sedang diproses. Terima kasih!"

**B. FU TERKIRIM (Follow-up Terkirim)**
- **Untuk:** Orders dengan status TERKIRIM
- **Kapan:** Tersedia immediately saat status jadi TERKIRIM
- **Deadline:** Disabled setelah 1 hari dari complete_date
- **Pesan:** "Halo [Nama], pesanan Anda dengan No RESI: [AWB] sudah dikirim. Terima kasih!"

**C. FU RO (Follow-up Repeat Order)**
- **Untuk:** Orders yang sudah complete untuk penawaran ulang
- **Kapan:** ((QTY*7)-2) hari dari complete_date
- **Deadline:** Disabled setelah 2 hari dari jadwal tersedia
- **Pesan:** "Halo [Nama], bagaimana produk yang sudah Anda terima? Kami memiliki penawaran menarik untuk Anda!"

#### Step 4: Melakukan Follow-up
1. **Cari order** yang perlu di-follow-up
2. **Klik tombol follow-up** sesuai jenis (FU RESI/FU TERKIRIM/FU RO)
3. **WhatsApp otomatis terbuka** di tab baru dengan pesan siap kirim
4. **Kirim pesan** di WhatsApp
5. **Sistem otomatis record** bahwa follow-up sudah completed
6. **Kembali ke aplikasi** untuk melanjutkan follow-up lain

#### Step 5: Memahami Status Button
- **Biru/Hijau/Kuning:** Follow-up tersedia dan bisa diklik
- **Merah:** Follow-up sudah terlambat (disabled)
- **Abu-abu + ✓:** Follow-up sudah completed
- **Abu-abu:** Follow-up belum tersedia

### 3. MENU TERKIRIM

**Fungsi:** Focus pada orders yang sudah dikirim untuk follow-up

**Cara Menggunakan:**
1. Klik menu "TERKIRIM"
2. Sistem menampilkan semua orders dengan status TERKIRIM
3. Focus pada FU TERKIRIM dan FU RO
4. Prosedur follow-up sama dengan menu CRM Follow-up

**Keunggulan Menu Ini:**
- Hanya menampilkan orders TERKIRIM
- Quick access untuk customer yang sudah terima barang
- Prioritas follow-up satisfaction dan repeat order

### TIPS UNTUK CRM USERS

#### Workflow Harian yang Disarankan:
1. **Pagi:** Cek Dashboard Harian untuk target hari ini
2. **Siang:** Fokus di menu CRM Follow-up untuk FU RESI
3. **Sore:** Cek menu TERKIRIM untuk FU TERKIRIM dan FU RO

#### Best Practices:
- **Prioritas FU RESI:** Lakukan segera agar tidak disabled
- **FU TERKIRIM:** Lakukan di hari yang sama order TERKIRIM
- **FU RO:** Perhatikan timing ((QTY*7)-2) hari
- **Gunakan Detail button:** Untuk informasi lengkap customer
- **WhatsApp ready:** Pastikan WhatsApp Web sudah login

#### Troubleshooting:
- **Button disabled:** Cek deadline di status follow-up
- **WhatsApp tidak buka:** Allow popup di browser
- **Data tidak muncul:** Logout dan login ulang
