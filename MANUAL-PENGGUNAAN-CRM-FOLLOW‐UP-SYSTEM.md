# MANUAL PENGGUNAAN CRM FOLLOW-UP SYSTEM

## DAFTAR ISI
1. [Login & Akses System](#login--akses-system)
2. [Manual untuk CRM Users](#manual-untuk-crm-users)
3. [Manual untuk Admin](#manual-untuk-admin)
4. [Manual untuk Superadmin](#manual-untuk-superadmin)
5. [FAQ & Troubleshooting](#faq--troubleshooting)

---

## LOGIN & AKSES SYSTEM

### URL Aplikasi
```
https://[your-replit-domain].replit.app/
```

### Kredensial Login

**CRM Users:**
- Username: `esti.crm` | Password: `Esti#258`
- Username: `hilda.crm` | Password: `Hilda@147`
- Username: `rania.crm` | Password: `Rania*369`

**Admin:**
- Username: `admin` | Password: `Admin#852`

**Superadmin:**
- Username: `superadmin` | Password: `Super@963`

### Cara Login
1. Buka halaman aplikasi
2. Masukkan username dan password sesuai role
3. Klik tombol "Login"
4. Sistem akan redirect sesuai role user

---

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

---

## MANUAL UNTUK ADMIN
*Role: admin*

### AKSES MENU
Admin memiliki akses ke semua menu kecuali user management:
- **Dashboard**
- **Dashboard Harian**
- **Data View**
- **CRM Follow-up**
- **TERKIRIM**
- **Detail Follow-up**

### 1. DASHBOARD (Main Dashboard)

**Fungsi:** Overview performa sistem dan revenue keseluruhan

**Cara Menggunakan:**
1. Login dengan akun admin
2. Dashboard utama menampilkan data semua CRM
3. Gunakan filter date range untuk analisis periode tertentu

**Informasi yang Ditampilkan:**
- Total orders semua CRM
- Total revenue keseluruhan dari orders TERKIRIM
- Chart revenue dan performance
- Statistik per CRM
- Filter date range tersedia

### 2. DASHBOARD HARIAN

**Fungsi:** Monitoring harian semua tim CRM

**Cara Menggunakan:**
1. Klik menu "Dashboard Harian"
2. Lihat performa semua CRM untuk data kemarin
3. Evaluasi target completion per CRM

**Informasi yang Ditampilkan:**
- Data kemarin untuk semua CRM
- Perbandingan performa antar CRM
- Follow-up completion rate per CRM

### 3. DATA VIEW

**Fungsi:** Browse dan search semua orders untuk analisis

**Cara Menggunakan:**

#### Filtering Data:
1. **Search:** Customer ID, nama, atau No RESI
2. **Filter CRM:** Pilih CRM tertentu atau "Semua"
3. **Filter Status:** PENDING, TERKIRIM, GAGAL
4. **Date Range:** Pilih periode analisis

#### Export Data:
- Download data dalam format CSV/Excel (jika tersedia)
- Filter data sebelum export untuk hasil spesifik

**Kegunaan:**
- Audit data orders
- Analisis performa per periode
- Pencarian order spesifik
- Laporan untuk management

### 4. CRM FOLLOW-UP (Monitoring Mode)

**Fungsi:** Supervisi aktivitas follow-up semua CRM

**Cara Menggunakan:**
1. Akses menu CRM Follow-up
2. Lihat aktivitas follow-up semua CRM (tidak filter by user)
3. Monitor completion rate dan timing

**Yang Bisa Dilakukan:**
- Lihat semua orders yang perlu follow-up
- Check completion status per CRM
- Identify bottleneck atau orders terlambat
- Evaluasi workload distribution

### 5. MENU TERKIRIM (Supervisory)

**Fungsi:** Monitor orders TERKIRIM dari semua CRM

**Informasi yang Didapat:**
- Semua orders TERKIRIM dari semua CRM
- Status follow-up FU TERKIRIM dan FU RO
- Performance tracking delivery follow-up

### 6. DETAIL FOLLOW-UP (Analisis Mendalam)

**Fungsi:** Analisis detail aktivitas follow-up untuk evaluasi performance

**Cara Menggunakan:**

#### Navigation:
1. Klik menu "Detail Follow-up"
2. Sistem menampilkan follow-up records dari orders kemarin

#### Filtering:
1. **Search:** Cari by customer/order
2. **Filter CRM:** Pilih CRM tertentu
3. **Filter Jenis:** FU RESI, FU TERKIRIM, FU RO

#### Statistics Dashboard:
- **Total Follow-ups:** Jumlah total follow-up kemarin
- **Completed:** Jumlah yang sudah selesai

#### Detail Analysis:
1. **Click customer Detail:** Lihat customer info lengkap
2. **Follow-up Timeline:** Track aktivitas follow-up
3. **Performance Metrics:** Completion rate per CRM

**Kegunaan untuk Admin:**
- Evaluasi performance CRM individual
- Identify training needs
- Monitor compliance terhadap SOP follow-up
- Laporan harian untuk management

### ANALISIS YANG BISA DILAKUKAN ADMIN

#### 1. Performance Analysis:
- **Revenue Tracking:** Monitor pencapaian revenue target
- **Completion Rate:** Bandingkan performance antar CRM
- **Timeline Compliance:** Check follow-up deadline adherence

#### 2. Operational Monitoring:
- **Workload Distribution:** Pastikan beban kerja seimbang
- **Quality Control:** Check pesan follow-up quality
- **Customer Response:** Monitor customer feedback

#### 3. Reporting:
- **Daily Reports:** Performance harian per CRM
- **Weekly Analysis:** Trend dan pattern identification
- **Monthly Review:** Overall performance evaluation

---

## MANUAL UNTUK SUPERADMIN
*Role: superadmin*

### AKSES MENU
Superadmin memiliki akses ke SEMUA fitur sistem + management functions:
- **Semua menu Admin**
- **User Management**
- **System Administration**
- **Database Management**
- **Advanced Configuration**

### 1. SEMUA FITUR ADMIN
Superadmin dapat menggunakan semua fitur yang tersedia untuk Admin (lihat bagian Manual untuk Admin di atas).

### 2. USER MANAGEMENT

**Fungsi:** Kelola user accounts dan permissions

**Cara Menggunakan:**
1. Access user management interface
2. Create, edit, atau delete user accounts
3. Assign roles (CRM, Admin, Superadmin)
4. Reset passwords jika diperlukan

**User Roles Management:**
- **CRM:** Limited access, hanya untuk follow-up activities
- **Admin:** Monitoring dan analysis, tidak bisa user management
- **Superadmin:** Full system access

### 3. SYSTEM ADMINISTRATION

**Database Operations:**
- **Reset Database:** Clear semua data (HATI-HATI!)
- **Backup Database:** Create backup sebelum changes
- **Data Migration:** Import/export data
- **Cleanup Operations:** Remove old/invalid data

**System Configuration:**
- **Scheduler Settings:** Ubah interval sync data
- **Google Sheets Integration:** Update service account
- **Performance Tuning:** Optimize database queries
- **Security Settings:** Update access controls

### 4. ADVANCED ANALYTICS

**Deep System Analysis:**
- **System Performance:** Monitor server resources
- **Data Quality:** Check data integrity
- **Error Logging:** Review system errors
- **Usage Patterns:** Analyze user behavior

**Business Intelligence:**
- **Advanced Reports:** Custom reporting
- **Trend Analysis:** Long-term pattern identification
- **Predictive Analytics:** Future performance prediction
- **ROI Analysis:** Return on investment tracking

### 5. TROUBLESHOOTING & MAINTENANCE

**System Health Monitoring:**
- **Database Performance:** Check query performance
- **Memory Usage:** Monitor server resources
- **Error Rates:** Track system errors
- **User Activity:** Monitor user sessions

**Maintenance Tasks:**
- **Regular Backups:** Schedule automated backups
- **Performance Optimization:** Tune system performance
- **Security Updates:** Apply security patches
- **Data Cleanup:** Remove obsolete data

### CRITICAL OPERATIONS (HANYA SUPERADMIN)

#### ⚠️ DANGER ZONE - Operasi Berbahaya:

**1. Database Reset:**
- **PERINGATAN:** Akan menghapus SEMUA data
- **Kapan menggunakan:** Hanya saat migration atau testing
- **Backup required:** WAJIB backup sebelum reset

**2. User Account Management:**
- **Create Admin:** Hanya jika diperlukan
- **Delete Users:** Pastikan tidak sedang active
- **Role Changes:** Verify permissions impact

**3. System Configuration:**
- **Scheduler Changes:** Bisa impact data sync
- **Database Settings:** Bisa cause performance issues
- **Security Settings:** Bisa lock out users

### BEST PRACTICES UNTUK SUPERADMIN

#### Daily Tasks:
1. **Monitor System Health:** Check logs dan performance
2. **Review User Activity:** Ensure normal operations
3. **Backup Verification:** Confirm backups are working

#### Weekly Tasks:
1. **Performance Review:** Analyze system performance
2. **Security Audit:** Check for security issues
3. **Data Quality Check:** Verify data integrity

#### Monthly Tasks:
1. **System Maintenance:** Apply updates dan patches
2. **Capacity Planning:** Plan for growth
3. **Security Review:** Comprehensive security audit

---

## FAQ & TROUBLESHOOTING

### UMUM (Semua Users)

**Q: Login gagal terus**
A: 
- Pastikan username dan password benar (case-sensitive)
- Clear browser cache dan cookies
- Coba browser lain
- Contact admin jika masih bermasalah

**Q: Halaman loading lambat**
A:
- Check koneksi internet
- Refresh halaman (F5)
- Clear browser cache
- Contact admin jika persistent

**Q: Data tidak update**
A:
- Data sync setiap 5 menit dari Google Sheets
- Tunggu beberapa menit untuk update otomatis
- Refresh halaman untuk data terbaru

### CRM USERS

**Q: WhatsApp tidak terbuka saat klik follow-up**
A:
- Allow popup di browser settings
- Pastikan WhatsApp Web sudah login
- Coba disable popup blocker
- Gunakan Chrome atau Firefox

**Q: Button follow-up disabled (abu-abu)**
A:
- Check deadline follow-up:
  - FU RESI: 1 hari dari created_date
  - FU TERKIRIM: 1 hari dari complete_date
  - FU RO: 2 hari dari scheduled date
- Follow-up sudah completed
- Order belum memenuhi syarat

**Q: Data orders kosong**
A:
- Data CRM filter by user login
- Kemarin mungkin tidak ada assignment
- Check dengan admin untuk verifikasi

**Q: Pesan WhatsApp tidak sesuai**
A:
- Sistem otomatis generate message
- Pastikan data AWB/RESI tersedia
- Contact admin jika ada error message

### ADMIN

**Q: Chart/grafik tidak muncul**
A:
- Refresh halaman
- Check browser JavaScript enabled
- Clear cache dan cookies
- Try different browser

**Q: Export data gagal**
A:
- Data terlalu besar, gunakan filter
- Check browser download permissions
- Try smaller date range
- Contact superadmin if persistent

**Q: Filter tidak bekerja**
A:
- Clear filter dan coba lagi
- Check format date (DD/MM/YYYY)
- Refresh halaman
- Logout dan login kembali

### SUPERADMIN

**Q: Database operation gagal**
A:
- Check database connection
- Verify backup before operation
- Check disk space
- Review error logs

**Q: User management error**
A:
- Check user session conflicts
- Verify role permissions
- Review system logs
- Restart application if needed

### EMERGENCY CONTACTS

**System Down:**
- Contact: IT Support
- Email: [your-it-email]
- Phone: [emergency-phone]

**Data Issues:**
- Contact: Database Admin
- Email: [db-admin-email]

**Business Issues:**
- Contact: Business Manager
- Email: [business-email]

---

## APPENDIX

### Keyboard Shortcuts
- **Ctrl + R:** Refresh page
- **Ctrl + F:** Search in page
- **Ctrl + Shift + R:** Hard refresh (clear cache)

### Browser Requirements
- **Recommended:** Chrome, Firefox, Safari latest version
- **JavaScript:** Must be enabled
- **Cookies:** Must be enabled
- **Popup Blocker:** Disable for WhatsApp integration

### Mobile Access
- **Responsive:** Works on mobile devices
- **WhatsApp:** Better experience on mobile
- **Touch:** Touch-friendly interface

### System Specifications
- **Data Sync:** Every 5 minutes from Google Sheets
- **Session Timeout:** 24 hours
- **Database:** PostgreSQL with automatic backup
- **Security:** SSL encryption, role-based access

---

**Version:** 1.0  
**Last Updated:** August 6, 2025  
**Document Owner:** System Administrator  
**Review Schedule:** Monthly