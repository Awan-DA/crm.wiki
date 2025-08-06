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
https://crmautomation-nabawiherbal.replit.app/
```

### Kredensial Login

**CRM Users:**
- Username: `esti.crm` | Password: `*******`
- Username: `hilda.crm` | Password: `*******`
- Username: `rania.crm` | Password: `*******`

**Admin:**
- Username: `*******` | Password: `******`

**Superadmin:**
- Username: `*********` | Password: `******`

### Cara Login
1. Buka halaman aplikasi
2. Masukkan username dan password sesuai role
3. Klik tombol "Login"
4. Sistem akan redirect sesuai role user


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