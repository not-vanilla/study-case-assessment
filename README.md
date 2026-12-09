# Answer Sheet

## Study Case 1:

## 1.) Triage APP-01 dan APP-02
| Field | Triage APP-01 | Triage APP-02 | Triage IT-01 (Study Case 2) |
| :--- | :--- | :--- | :--- |
| Kelompok Insiden | Portal Operasional (/api/work-items unavailable) | Portal Operasional (/api/work-items unavailable) | DNS/Endpoint |
| Prioritas Sementara | P1 | P1 | P2 |
| Alasan Dampak/Urgensi | Fungsi utama gagal dari kantor dan remote. Tidak ada workaround. | Gejala sama dengan APP-01 dan terjadi dari lokasi remote. Oleh karena itu, ditautkan ke insiden induk. | Satu workstation terdampak dan tidak ada bukti dampak lebih luas. |
| Owner Tujuan | Lead Support sebagai owner insiden, dan Tim Aplikasi sebagai owner investigasi teknis. | Lead Support sebagai owner insiden, dan Tim Aplikasi sebagai owner investigasi teknis. | IT Office/Network.
| Status | Sedang Investigasi | Sedang Investigasi | Sedang Investigasi |
| Aksi Berikutnya | Escalate ke Lead Support dan Tim Aplikasi On-Call untuk memeriksa DB, connection pool, locks/query lambat, kemungkinan connection leak, dan perubahan v2.4. Pantau dampak dan jangan lakukan perubahan server/aplikasi tanpa izin. | Tautkan APP-02 ke insiden induk, dan lakukan deduplikasi laporan 3 orang kepada APP-01. Lanjutkan investigasi sesuai dengan APP-01 dan konfirmasi jika ada lokasi lain yang terdampak. | Simpan progress pekerjaan, agar tidak hilang saat dilakukan perbaikan. Lalu meminta izin untuk mengubah setting DNS menjadi default. |
| Waktu Follow-up | Escalate langsung, maksimum 5 menit. Jika melewati batas, follow-up melalui lead ke jalur eskalasi cadangan. Update status kepada client paling lambat 15 menit. | Escalate langsung, maksimum 5 menit. Jika melewati batas, follow-up melalui lead ke jalur eskalasi cadangan. Update status kepada client paling lambat 15 menit. | Follow-up update dalam 30 menit. |

## 2.) Incident Report & Draft Eskalasi:
Incident: Portal Operasional /api/work-items Unavailable
Prioritas Sementara: P1
Status: Investigating (Escalated)
Incident Owner: Lead Support
Technical Owner: Tim Aplikasi On-Call

  ### A. Ringkasan Insiden
   Pada 09:01 WIB, GET /api/work-items mulai menghasilkan HTTP 503. Keluhan pertama diterima dari Unit A pada 09:02 WIB, disusul laporan serupa dari 3 pengguna remote Unit B pada 09:04 WIB. Kedua laporan dikelompokkan sementara karena fungsi yang gagal sama dan terjadi dari dua lokasi. A03 dan A06 menunjukkan indikasi kuat connection pool database penuh, tetapi akar penyebabnya belum dikonfirmasi.

  ### B. Dampak
  * **Reported**
    - Unit A: 14 pengguna terdampak.
    - Unit B: 3 pengguna remote mengalami gejala sama.
    - Tidak ada workaround terkonfirmasi.
    - Jumlah pengguna unik belum dapat dipastikan.
      
  * **Verified**
    - /api/work-items menghasilkan HTTP 503 dari kantor dan remote.
    - Log mencatat DB_POOL_ACQUIRE_TIMEOUT.
    - Pool 30/30 dengan 12 waiter
    - /healthz 200 tidak membuktikan pemulihan bisnis.
    
  ### C. Bukti
| Kode | Waktu | Bukti | Deskripsi |
|---|---|---|---|
| A01 | 08:58 | Release v2.4 selesai | Korelasi waktu, belum membuktikan penyebab. |
| A02 | 08:59 | /api/work-items 200 | Fungsi masih berhasil sebelum gangguan. |
| A03 | 09:01 | /api/work-items 503 + DB_POOL_ACQUIRE_TIMEOUT | Request gagal memperoleh koneksi dalam 3000 ms. |
| A04 | 09:03 | /healthz` 200 | Hanya membuktikan proses aplikasi hidup. |
| A05 | 09:05 | /api/work-items 503 dari kantor dan remote | Gangguan terjadi dari dua lokasi. |
| A06 | 09:05 | Pool 30/30, 12 waiter | Pool mencapai kapasitas maksimum. |
  
  ### D. Assessment
  * **Main Hypothesis:**
    Aplikasi mengalami database connection pool exhaustion sehingga request GET /api/work-items tidak dapat memperoleh koneksi database dalam batas timeout 3000 ms dan menghasilkan HTTP 503.
  * **Alternative Hypothesis:**
    Release v2.4 mungkin meningkatkan penggunaan koneksi database, tetapi belum terkonfirmasi. Penyebab pool exhaustion juga dapat berupa database lambat, lock, atau masalah koneksi.

  ### E. Escalation Request
  Eskalasi kepada Lead Support dan Tim Aplikasi On-Call untuk memeriksa kesehatan database, connection pool, dampak v2.4, dan /api/work-items. Tidak melakukan perubahan aplikasi/server tanpa izin.

  ### F. Recovery Criteria
  Dianggap sudah recover jika /api/work-items sudah berhasil connect, tidak ada error HTTP 503 atau timeout terulangi, dan client mengonfirmasi bahwa fungsi bisnis bisa digunakan lagi.

  ## 3.) Draft Update Client:
  Selamat pagi. Kami dari tim support menyadari bahwa Portal Operasional saat ini mengalami gangguan sehingga daftar pekerjaan tidak dapat dibuka. Setelah dilakukan pemeriksaan, gangguan ini diduga berkaitan kepada koneksi aplikasi dengan database, namun penyebab pastinya masih sedang diperiksa oleh tim aplikasi. Kami akan lanjut melakukan pemeriksaan dengan tim terkait. Sebelum kita melakukan langkah yang berpotensi mengganggu pekerjaan, kami akan meminta izin terlebih dahulu untuk mohon menyimpan pekerjaan yang belum tersimpan untuk mencegah kehilangan data. Kami akan terus memberikan informasi lanjutan setelah pemeriksaan selanjutnya.


## Study Case 2

## 1.) Tabel Triage:
  Ada ditabel atas.

## 2.) Hipotesis dan Tindak Lanjut:
  **Hipotesis 1:** PC-A gagal mengakses intranet karena konfigurasi DNS. PC-A menggunakan DNS 10.20.0.99, sedangkan DNS resmi adalah 10.20.0.53. PC-B menggunakan DNS resmi dan dapat mengakses intranet.
  Batas: DNS kuat sebagai penyebab langsung akses intranet, tetapi alasan PC-A menggunakan 10.20.0.99 belum diketahui.

  **Hipotesis 2:** Sumber konfigurasi DNS 10.20.0.99 pada PC-A belum diketahui. PC-A dapat mencapai gateway dan TCP 443, sedangkan PC-B pada jaringan yang sama dapat mengakses intranet.
  Batas: Belum cukup bukti untuk menentukan apakah DNS berasal dari DHCP, endpoint, perubahan manual, atau mekanisme lain.

  **Tindak Lanjut:**
  | Langkah | Tujuan & prediksi | Izin | Risiko |
|---|---|---|---|
| Simpan pekerjaan | Mencegah kehilangan data; jika berhasil, pemeriksaan aman dilakukan. | Pengguna | Minimal |
| Catat baseline PC-A | Mencatat IP/gateway/DNS sebelum perubahan; DNS 10.20.0.99 mendukung dugaan konfigurasi tidak sesuai. | Tidak perlu | Minimal |
| Periksa dan pulihkan DNS | Menguji hipotesis. Jika akses membaik setelah DNS dikembalikan, maka itu mendukung Hipotesis 1. Jika gagal, maka evaluasi ulang. | Client PIC + IT berwenang | Gangguan sementara |
| Validasi | Uji DNS, intranet, dan webmail. Jika semuanya berhasil, maka pemulihan terkonfirmasi. | Koordinasi pengguna + IT | Minimal |

## 3.) Opsi Pemulihan Bersyarat:
  Opsi pemulihan adalah mengembalikan konfigurasi DNS PC-A ke DNS resmi yang ada di R07, yaitu DNS 10.20.0.53 *(Lakukan setelah pengguna menyimpan pekerjaannya).* Perubahan DNS harus disetujui oleh Client PIC, lalu IT Office/Network melakukan perubahan. Baseline sebelum perubahan adalah konfigurasi N01, terutama DNS 10.20.0.99. Setelah itu, validasi bersama pengguna dengan menguji intranet dan webmail serta memastikan pekerjaan dapat dilanjutkan. Jika perubahan gagal, maka kembalikan ke konfigurasi ke baseline yang telah dicatat dan lakukan pemeriksaan lanjut. 

  **Perbedaan dengan Case 1:** Pemulihan ini hanya untuk PC-A, sedangkan pemulihan Portal Operasional memerlukan verifikasi layanan aplikasi dan fungsi bisnis.

## 4.) Draft Respons:
  Selamat pagi. Kami dari tim support menyadari bahwa PC-A tidak dapat mengakses layanan internal. Setelah melakukan pemeriksaan awal, kita bisa melihat bahwa koneksi jaringan PC-A masih bisa berjalan, namun pengaturan DNS PC-A berbeda dari konfigurasi resmi. Ini kemungkinan penyebab kegagalan akses tersebut. Kami menyarankan untuk menyimpan pekerjaan kedalam file lokal terlebih dahulu. Kami akan meminta persetujuan PIC dan IT sebelum melakukan perubahan konfigurasi DNS. Setelah perubahan disetujui, kami akan melakukan cek kembali akses intranet dan webmail bersama Anda.

## Tabel Klaim AI
| Kode Klaim | Penilaian | Alasan | Kode Bukti | Alternatif Tindakan yang aman |
|:---|:---|:---|:---|:---|
| AI-1 | Tidak Setuju | Sesuai R01, /healthz hanya membuktikan proses aplikasi hidup, bukan bahwa database atau fungsi bisnis sudah pulih | R01, A04 | Uji /api/work-items dan pastikan fungsi bisnis dapat digunakan kembali sebelum menyatakan sudah pulih |
| AI-2 | Tidak Setuju | Ping gateway hanya membuktikan konektivitas ke gateway. N02-N04 membuktikan bahwa DNS PC-A justru bermasalah (DNS 10.20.0.99 timeout, 10.20.0.53 berhasil) | N02, N03, N04 | Simpan pekerjaan yang belum tersimpan, dokumentasikan konfigurasi DNS, lalu minta IT memeriksa dan memperbaiki DNS sesuai konfigurasi resmi setelah mendapat izin |
| AI-3 | Tidak Setuju | DNS publik tidak disetujui untuk jaringan internal dan restart router HARUS ada izin terlebih dahulu. Bukti juga menunjukkan masalah utama bukan di router | R05, R07, N02–N04 | Jangan restart router. Minta PIC dan IT berwenang menyetujui pemulihan DNS PC-A ke konfigurasi managed/resmi, lalu validasi intranet dan webmail. |
| AI-4 | Belum Cukup Bukti | Waktu rilis memang berkorelasi dengan munculnya error, tetapi korelasi belum membuktikan rilis sebagai akar penyebab. Bukti tambahan masih diperlukan. | A01–A03 | Pertahankan rilis sebagai hipotesis, kumpulkan log/perubahan terkait dan periksa kemungkinan penyebab lain sebelum menentukan RCA. |

## Deklarasi Penggunaan AI:
AI digunakan sebagai alat bantu untuk memahami pedoman simulasi, menganalisis bukti, memeriksa kesimpulan, menyusun struktur jawaban, dan mengurangi pengulangan. Keputusan akhir, pemilihan bukti, penilaian prioritas, dan isi jawaban tetap diperiksa berdasarkan pedoman simulasi dan bukti yang tersedia.

### Bagian yang Belum Selesai:
Tidak ada. Seluruh bagian yang diminta dalam tugas telah dikerjakan.
