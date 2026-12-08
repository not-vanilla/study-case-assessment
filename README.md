# Answer Sheet

## Study Case 1:

## 1.) Triage APP-01 dan APP-02
| Field | Triage APP-01 | Triage APP-02 |
| :--- | :--- | :--- |
| Kelompok Insiden | Portal Operasional (/api/work-items unavailable) | Portal Operasional (/api/work-items unavailable) |
| Prioritas Sementara | P1/Critical: Karena dari Laporan 1/APP-01, sudah diketahui bahwa ada 14 orang yang mengalami masalah di fitur utama yang tidak dapat diakses. Selain itu, tidak tersedia workaround bagi pengguna untuk melanjutkan produktivitas, ini sudah laporan ini sudah cocok untuk menjadi P1. | P1/Critical (Karena gejala terkait dengan insiden induk) |
| Alasan Dampak/Urgensi | Fitur utama tidak dapat digunakan akibat error, dan tidak memiliki workaround. Bukti tersedia sudah menunjukan bahwa error sudah terjadi didua tempat berbeda dan bukti dari A05 & A06. | Dilaporkan 3 pengguna remote yang terdampak dengan error HTTP 503 pada fungsi /api/work-items. A05 menunjukkan kegagalan yang sama dari lokasi remote. Karena kasus ini tampaknya berkaitan dengan gangguan layanan yang lebih luas pada APP-01, APP-02 tidak diperlakukan sebagai insiden P2 yang terpisah dan mengikuti prioritas P1 dari insiden induk. |
| Owner Tujuan | Lead Support sebagai owner insiden, dan Tim Aplikasi sebagai owner investigasi teknis. | Lead Support sebagai owner insiden, dan Tim Aplikasi sebagai owner investigasi teknis. |
| Status | Sedang Investigasi (Kemungkinan besar escalate P1) | Sedang Investigasi (kemungkinan ditautkan ke insiden induk) |
| Aksi Berikutnya | Segera escalate kepada Lead Support dan Tim Aplikasi yang sedang on-call. Mulai meminta Tim Aplikasi untuk memeriksa kesehatan database (DB), penggunaan koneksi, locks atau query yang lambat, kebocoran koneksi, serta perubahan pada versi 2.4. Terus pantau lalu kumpulkan jumlah pengguna terdampak, dan jangan lakukan perubahan apapun pada server atau aplikasi tanpa izin. | Tautkan APP-02 ke insiden induk, dan lakukan deduplikasi laporan 3 orang kepada APP-01. Lanjutkan investigasi sesuai dengan APP-01 dan konfirmasi jika ada lokasi lain yang terdampak. |
| Waktu Follow-up | Escalate langsung, maksimum 5 menit. Jika melewati batas, follow-up melalui lead ke jalur eskalasi cadangan. Update status kepada client paling lambat 15 menit. | Escalate langsung, maksimum 5 menit. Jika melewati batas, follow-up melalui lead ke jalur eskalasi cadangan. Update status kepada client paling lambat 15 menit. |

## 2.) Incident Report & Draft Eskalasi:**
Incident: Portal Operasional /api/work-items Unavailable
Prioritas Sementara: P1
Status: Investigating (Escalated)
Incident Owner: Lead Support
Technical Owner: Tim Aplikasi On-Call

  **A. Ringkasan Insiden**
  * Pada 09:01 WIB, Portal Operasional mengalami kegagalan pada fungsi daftar pekerjaan melalui GET /api/work-items, dengan respons HTTP 503 (Service Unavailable).
  ```
  09:01:08 GET /api/work-items status=503 request_id=sim-a02 duration_ms=3000
  09:01:08 ERROR request_id=sim-a02 code=DB_POOL_ACQUIRE_TIMEOUT message=No database connection acquired within 3000ms
  ...
  ```

  Keluhan pertama diterima dari Koordinator Unit A pada 09:02 WIB, yang melaporkan bahwa 14 pengguna tertahan dalam memproses pekerjaan. Pada 09:04 WIB, terdapat laporan serupa dari 3 pengguna remote Unit B:

  Berdasarkan bukti yang tersedia, kedua laporan sementara dikelompokkan dalam satu incident karena fungsi bisnis yang sama gagal dari dua lokasi berbeda kantor dan remote.
  ```
  Lokasi kantor: GET /api/work-items status=503
  Lokasi remote: GET /api/work-items status=503
  ```

  Dari bukti yang didapat, indikasi menunjukkan adanya exhaustion pada database connection pool. Namun, penyebab utama dari exhaustion tersebut belum dikonfirmasi.
  ```
  app_db_pool_in_use=30
  app_db_pool_max=30
  app_db_pool_waiters=12
  ```

  **B. Dampak**
  * **Reported**
    - Unit A melaporkan 14 pengguna mengalami error saat proses pekerjaan.
    - Unit B melaporkan 3 pengguna remote mengalami gejala yang sama.
    - Tidak terdapat workaround yang terkonfirmasi.
    - Jumlah pengguna unik belum bisa dipastikan karena daftar pengguna belum tersedia untuk deduplikasi.
  * **Verified**
    - Fungsi utama GET /api/work-items terbukti gagal dengan HTTP 503.
    - Kegagalan dapat direproduksi dari dua lokasi berbeda, yaitu kantor dan remote.
    - Application log menunjukkan DB_POOL_ACQUIRE_TIMEOUT.
    - Database connection pool berada pada kapasitas maksimum dengan 30 koneksi terpakai dari maksimum 30 dan 12 request menunggu.
    - GET /healthz tetap menghasilkan 200, tetapi hal tersebut tidak membuktikan database atau fungsi bisnis telah pulih.
    
  **C. Bukti**
| Kode | Waktu | Bukti | Deskripsi |
| :--- | :--- | :--- | :--- |
| A01 | 08:58 WIB | Release aplikasi v2.4 selesai. | Bukti ini menunjukkan adanya perubahan sebelum gangguan, tetapi belum dibuktikan bahwa v2.4 penyebabnya. |
| A02 | 08:59 WIB | GET /api/work-items menghasilkan status 200. | Ini menunjukkan fungsi masih berhasil saat release. |
| A03 | 09:01 WIB | GET /api/work-items menghasilkan status 503 dan application log mencatat DB_POOL_ACQUIRE_TIMEOUT, dengan koneksi database timeout 3000 ms. | Menunjukkan request tidak memperoleh koneksi database dalam batas waktu 3000 ms. |
| A04 | 09:03 WIB | GET /healthz menghasilkan status 200. | Bukti ini hanya menunjukkan proses aplikasi masih hidup. |
| A05 | 09:05 WIB | GET /api/work-items menghasilkan status 503 dari kantor dan remote. | Menunjukkan kegagalan dapat direproduksi dari dua lokasi berbeda. |
| A06 | 09:05 WIB | app_db_pool_in_use=30, app_db_pool_max=30, dan app_db_pool_waiters=12. | Menunjukkan connection pool sedang mencapai kapasitas maksimum. |
  
  **D. Assessment**
  * **Main Hypothesis:**
    Aplikasi mengalami database connection pool exhaustion sehingga request GET /api/work-items tidak dapat memperoleh koneksi database dalam batas timeout 3000 ms dan menghasilkan HTTP 503.
  * **Alternative Hypothesis:**
    Release v2.4 mungkin memiliki perubahan yang menyebabkan peningkatan penggunaan koneksi database. Hipotesis ini belum dapat dikonfirmasi karena detail perubahan, konfigurasi sebelum/sesudah release, dan data database belum tersedia. Penyebab dasar dari connection pool exhaustion masih perlu diverifikasi, termasuk kemungkinan lainnya seperti database lambat, atau masalah pada koneksi.

  **E. Escalation Request**
  Eskalasi kepada Lead Support dan Tim Aplikasi On-Call. Meminta konfirmasi kesehatan database, connection pool exhaustion, dan dampak dari rilis v2.4. Lanjutkan pengecekan /api/work-items checks dan verifikasi dampak. Tidak melakukan perubahan apapun pada aplikasi/server tanpa izin.

  **F. Recovery Criteria**
  Dianggap sudah recover jika /api/work-items sudah berhasil connect, tidak ada error HTTP 503 atau timeout terulangi, dan client mengonfirmasi bahwa fungsi bisnis bisa digunakan lagi.

  ## 3.) Draft Update Client:
  ```
  Halo, tim support disini. Kami menyadari bahwa Portal Operasional saat ini mengalami gangguan sehingga daftar pekerjaan tidak dapat dibuka. Setelah dilakukan pemeriksaan, gangguan ini diduga berkaitan kepada koneksi aplikasi dengan database, namun penyebab pastinya masih sedang diperiksa oleh tim aplikasi. Kami akan lanjut melakukan pemeriksaan dengan tim terkait. Sebelum kita melakukan langkah yang berpotensi mengganggu pekerjaan, kami akan meminta izin terlebih dahulu untuk mohon menyimpan pekerjaan yang belum tersimpan untuk mencegah kehilangan data. Kami akan terus memberikan informasi lanjutan setelah pemeriksaan selanjutnya.
  ```
