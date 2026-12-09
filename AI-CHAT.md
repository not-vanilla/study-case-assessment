# Study Case 1

## Sesi 1: Ringkasan Pedoman Simulasi

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Meringkas pedoman simulasi, menentukan prioritas insiden, memahami pembagian peran, batas kewenangan, metode pengujian, serta batas kesimpulan yang dapat dibuat berdasarkan bukti.

### 1. Prompt yang Digunakan
```text
Okay, so I have a study case I need to do.

Firstly, the case itself:

[Pedoman simulasi R01–R08 sebagaimana diberikan dalam prompt]

Could you help me summarize this into something easier to remember?
```

### 2. Respons AI yang Relevan
AI membuat ringkasan tentang Pedoman Simulasi.

Poin utama yang diperoleh:
1. /healthz ≠ business service is healthy.
2. P1 = widespread business impact + no confirmed workaround.
3. Don't wait for root cause before escalating P1.
4. Intern investigates/documents; authorized teams make infrastructure changes.
5. Don't make configuration changes without authorization.
6. Ping ≠ application works; TCP 443 ≠ business function works.
7. Keep related tickets and link them to the parent incident.
8. State only what your evidence actually proves.

### 3. Verifikasi Klaim Penting
* **Klaim yang Diverifikasi:** `GET /healthz` tidak membuktikan fungsi bisnis portal berjalan.
* **Bukti Verifikasi:** Pedoman R01 menyatakan `/healthz` hanya memeriksa proses aplikasi.
* **Keputusan:** **Diterima**
* **Alasan:** Sesuai dengan aturan R01.


## Sesi 2: Analisis APP-01 dan APP-02

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Memeriksa triage awal, hubungan APP-01 dan APP-02, interpretasi bukti A01–A06, serta membedakan fakta, indikasi kuat, dan hipotesis.

### 1. Prompt yang Digunakan
```text
Noted, here is the first Study Case:

[APP-01, APP-02, dan bukti A01–A06 sebagaimana diberikan dalam prompt]

Things I noticed:
- Both tickets have zero workarounds, or at least none confirmed.
- It appears the higher priority should be ticket 1 (APP01), because the immediate impact hits more people in comparison to ticket 2 (APP02).
- However, I believe the underlying problem are probably the same between the two tickets, although this remains unconfirmed.

Checking the evidence shows:
- A shown in Evidence 1 to 3 (A01-A03), v2.4 was successfully released at 08:58. Evidence logs showed that a request worked successfully on 08:59 before eventually starting to fail on 09:01, showing 503 and ms=3000, which is likely a timeout. V2.4 is not confirmed yet to be the culprit.
- Going back to R01 from earlier, it stated that /healthz only checks if a process is alive, not the database or business transactions, so Evidence 4 (A04) did not confirm if the database is alive.
- Evidence 5 (A05) shows that the error occured on two different locations, the Office and Remote, which means the problem seemed to be application sided because a device issue wouldn't have shown the same error across different places. It also proves from earlier that Ticket 2 (APP02) is suffering the same problem as Ticket 1 (APP01).
- And lastly, Evidence 6 (A06) shows that the problem is most likely caused by the fact that the application had reached its max connection capacity.

From my finding, I want you to double check if I made any major mistake, gaps, or false assumptions. Thank you.
```

### 2. Respons AI yang Relevan
AI menilai analisis pengguna sebagian besar benar, tetapi memperbaiki beberapa bagian penting.

Poin utama yang diperoleh:
1. APP-01 dan APP-02 sebaiknya diperlakukan sebagai laporan yang kemungkinan terkait dengan satu incident induk.
2. A05 memperkuat bahwa gangguan terjadi dari lokasi kantor dan remote, sehingga masalah tidak terlihat sebagai gangguan satu perangkat saja.
3. Prioritas P1 lebih kuat berdasarkan tidak tersedianya fungsi bisnis utama, dampak lintas lokasi, dan tidak adanya workaround terkonfirmasi; bukan hanya karena APP-01 memiliki lebih banyak pengguna.
4. A03 secara eksplisit menunjukkan `DB_POOL_ACQUIRE_TIMEOUT`, sehingga tidak perlu hanya menyimpulkan timeout dari durasi 3000 ms.
5. A01 menunjukkan korelasi waktu antara rilis v2.4 dan gangguan, tetapi belum membuktikan bahwa v2.4 adalah penyebab.
6. A06 menunjukkan kondisi connection pool penuh (`30/30`) dengan 12 request menunggu.
7. A06 mendukung kesimpulan bahwa immediate failure condition berkaitan dengan database connection-pool exhaustion, tetapi belum membuktikan root cause dari pool yang penuh.
8. `/healthz = 200` hanya membuktikan proses aplikasi hidup.
9. Kesimpulan harus dibagi menjadi fakta terkonfirmasi, strong inference, dan hipotesis yang belum terkonfirmasi.

### 3. Verifikasi Klaim Penting
* **Klaim yang Diverifikasi:** A06 menunjukkan connection pool aplikasi mencapai kapasitas maksimum.
* **Bukti Verifikasi:** `app_db_pool_in_use=30`, `app_db_pool_max=30`, dan `app_db_pool_waiters=12`.
* **Keputusan:** **Diterima dengan batasan**
* **Alasan:** Data tersebut sangat mendukung adanya connection-pool exhaustion, tetapi belum membuktikan penyebab pool menjadi penuh.

* **Klaim yang Diverifikasi:** Rilis v2.4 menyebabkan gangguan.
* **Bukti Verifikasi:** A01 menunjukkan rilis selesai 08:58, sedangkan A02 masih berhasil 08:59 dan A03 mulai gagal 09:01.
* **Keputusan:** **Ditolak**
* **Alasan:** A01 hanya menunjukkan korelasi waktu, bukan hubungan sebab-akibat.


## Sesi 3: Struktur Jawaban Incident Triage dan Report

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Menentukan struktur jawaban untuk triage, incident report, draft eskalasi, dan update klien berdasarkan pertanyaan studi kasus.

### 1. Prompt yang Digunakan
```text
So here are some given questions:
1. Buat triage APP-01 dan APP-02: kelompok insiden, prioritas sementara beserta alasan dampak/urgensi, owner tujuan, status, aksi berikutnya, dan waktu follow-up.
2. Buat satu incident report sekaligus draft eskalasi: awal gangguan teramati, dampak dilaporkan vs terverifikasi, minimal tiga bukti dengan kode/waktu, hipotesis utama dan satu alternatif, data tambahan yang diperlukan, tim tujuan, serta permintaan spesifik. Sertakan tindakan awal aman, penanggung jawab follow-up, langkah jika belum ada acknowledgment, dan syarat menyatakan pulih/selesai. Tidak perlu RCA final atau deployment.
3. Buat satu draft update klien sekitar 60–100 kata: akui dampak, jelaskan tindakan/eskalasi, ketidakpastian ETA, dan waktu update berikutnya. Jangan dikirim sungguhan.

Is there anything I need to know before I answer these? Like structure, etc.
```

### 2. Respons AI yang Relevan
AI menyarankan struktur sederhana yang langsung mengikuti pertanyaan.

Poin utama yang diperoleh:
1. Triage sebaiknya dibuat dalam satu tabel dengan kolom kelompok, prioritas, alasan, owner, status, aksi berikutnya, dan follow-up.
2. APP-01 dan APP-02 dapat dipertahankan sebagai tiket terpisah tetapi ditautkan ke satu incident induk.
3. Incident report tidak perlu terlalu panjang; cukup menggunakan bagian ringkasan, dampak, bukti, assessment, eskalasi/tindakan, dan recovery criteria.
4. Dampak harus dibedakan antara jumlah yang dilaporkan dan jumlah yang benar-benar terverifikasi.
5. Bukti utama yang relevan adalah A03, A04, A05, dan A06; A01 dapat digunakan sebagai korelasi waktu.
6. Hipotesis utama adalah application database connection-pool exhaustion.
7. Hipotesis alternatif dapat berupa perubahan perilaku database connection setelah rilis v2.4, tetapi belum terkonfirmasi.
8. Data tambahan yang dibutuhkan antara lain kesehatan database, slow query/lock, connection metrics, konfigurasi pool sebelum/sesudah rilis, dan log aplikasi.
9. Tindakan awal harus aman dan sesuai kewenangan; tidak boleh melakukan perubahan konfigurasi atau deployment tanpa otorisasi.
10. Untuk P1, acknowledgment harus ditunggu maksimal 5 menit; jika tidak ada, eskalasi melalui lead support. Update klien diberikan maksimal setiap 15 menit.
11. Recovery tidak boleh dinyatakan hanya karena `/healthz` berhasil; `/api/work-items` dan fungsi bisnis harus kembali berjalan dan pemulihan bisnis perlu dikonfirmasi.

### 3. Verifikasi Klaim Penting
* **Klaim yang Diverifikasi:** Jumlah 14 pengguna APP-01 + 3 pengguna APP-02 belum boleh disebut sebagai 17 pengguna unik terverifikasi.
* **Bukti Verifikasi:** Kedua tiket menyatakan jumlah pengguna belum diverifikasi/dideduplikasi.
* **Keputusan:** **Diterima**
* **Alasan:** Jumlah tersebut adalah reported impact, bukan verified unique impact.

* **Klaim yang Diverifikasi:** Recovery tidak cukup dibuktikan dengan `/healthz = 200`.
* **Bukti Verifikasi:** R01 menyatakan `/healthz` hanya liveness proses.
* **Keputusan:** **Diterima**
* **Alasan:** Pemulihan perlu dibuktikan melalui fungsi bisnis `/api/work-items` dan konfirmasi penggunaan bisnis.
