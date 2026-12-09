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

# Study Case 2

## Sesi 1: Analisis IT-01 dan Bukti N01–N05

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Menganalisis penyebab gangguan PC-A, membedakan masalah DNS dari konektivitas jaringan, serta menentukan tindakan yang aman dan berwenang.

### 1. Prompt yang Digunakan
```text
Now for Study Case 2:

[IT-01 dan bukti N01–N05 sebagaimana diberikan dalam prompt]

Things I noticed:
- PC-A intranet is not working, but PC-B works just fine, this could mean the problem only happens locally in that one device, but there's not enough evidence to say so. At least until the other evidences.
- Evidence 2 (N02) shows that the local connection is working and sending packets perfectly fine, however the user reported that they're unable to access intranet. Seeing Evidence 1 (N01) shows that it might be related to the DNS, though that still remains unconfirmed.
- The nslookup intranet.example.test on Evidence 3 (N03) clearly shows that the problem is most definitely due to the DNS.
- Evidence 4 (N04) only further proves that the problem was indeed due to the DNS. Both devices has the same gateway with DNS being the only different one. I highly suspect that PC-A is using a wrong DNS, which caused this to happen.
- Evidence 5 (N05) shows that the client has never tinkered with DNS or any malware causing this, which means the cause of the DNS suddenly changing remains unconfirmed. Regardless the user must save their work into a local copy first, so they won't lose their work progress.

This is my observation so far, are there any gaps and major mistakes that you can help pointing out?
```

### 2. Respons AI yang Relevan
AI mengidentifikasi bahwa masalah utama PC-A sangat kuat mengarah pada DNS, tetapi sumber konfigurasi DNS yang salah belum diketahui.

Poin utama yang diperoleh:
1. N02 membuktikan PC-A dapat mencapai gateway dan membuat koneksi TCP 443 ke `192.0.2.40`; ini tidak membuktikan DNS atau aplikasi web berfungsi.
2. N03 menunjukkan DNS default PC-A (`10.20.0.99`) mengalami timeout, sedangkan DNS resmi (`10.20.0.53`) berhasil me-resolve `intranet.example.test`.
3. N04 memperkuat diagnosis karena PC-B pada jaringan yang sama menggunakan DNS resmi dan dapat mengakses intranet.
4. N01 menunjukkan anomali konfigurasi DNS PC-A, tetapi belum membuktikan bagaimana `10.20.0.99` ditetapkan.
5. Gangguan router bukan hipotesis utama karena gateway dan koneksi TCP PC-A berhasil serta PC-B pada jaringan yang sama berfungsi.
6. N05 menunjukkan pekerjaan Word belum tersimpan, sehingga menyimpan pekerjaan harus menjadi tindakan awal sebelum perubahan yang berpotensi mengganggu.
7. Restart router atau perubahan DNS tidak boleh dilakukan tanpa persetujuan dan kewenangan sesuai R05.
8. DNS sangat kuat sebagai penyebab langsung kegagalan akses intranet, tetapi akses webmail tetap perlu divalidasi setelah perbaikan.

### 3. Verifikasi Klaim Penting
* **Klaim yang Diverifikasi:** Masalah DNS merupakan penyebab langsung yang kuat untuk kegagalan akses intranet PC-A.
* **Bukti Verifikasi:** N01, N03, N04, dan R07.
* **Keputusan:** **Diterima dengan batasan**
* **Alasan:** PC-A menggunakan DNS yang berbeda dari konfigurasi resmi dan DNS tersebut gagal melakukan resolusi, sementara DNS resmi berhasil dan PC-B dapat mengakses intranet. Namun, sumber konfigurasi `10.20.0.99` belum diketahui.

* **Klaim yang Diverifikasi:** Restart router merupakan langkah pemulihan yang tepat.
* **Bukti Verifikasi:** N02–N04 dan R05.
* **Keputusan:** **Ditolak**
* **Alasan:** Bukti lebih mengarah ke konfigurasi DNS PC-A, sedangkan restart router merupakan tindakan yang berpotensi mengganggu dan membutuhkan otorisasi.


## Sesi 2: Penentuan Tindakan Pemulihan Case 2

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Menyusun langkah pemeriksaan, menentukan urutan tindakan yang aman, dan menetapkan recovery criteria untuk PC-A.

### 1. Prompt yang Digunakan
```text
Based on the evidence for IT-01, create a safe investigation and conditional recovery plan.

The plan must respect R05 and R06, protect the user's unsaved work, identify required permissions, and clearly distinguish between restoring PC-A and proving the overall service is recovered.
```

### 2. Respons AI yang Relevan
AI menyarankan urutan tindakan:
1. Minta pengguna menyimpan pekerjaan terlebih dahulu.
2. Catat baseline PC-A sebelum perubahan, terutama DNS `10.20.0.99`.
3. Minta Client PIC dan IT berwenang menyetujui perubahan.
4. Pulihkan DNS PC-A ke DNS resmi `10.20.0.53`.
5. Uji kembali DNS, intranet, dan webmail bersama pengguna.
6. Jika gagal, hentikan perubahan dan lakukan investigasi lanjutan sesuai SOP.

AI juga membedakan bahwa pemulihan PC-A hanya membuktikan workstation tersebut kembali berfungsi. Ini berbeda dengan Case 1, yang membutuhkan validasi layanan aplikasi dan fungsi bisnis.

### 3. Verifikasi Klaim Penting
* **Klaim yang Diverifikasi:** DNS PC-A dapat dipulihkan ke DNS resmi setelah memperoleh izin.
* **Bukti Verifikasi:** R05, R07, N01, dan N03.
* **Keputusan:** **Diterima**
* **Alasan:** DNS `10.20.0.53` merupakan DNS internal resmi, sedangkan perubahan konfigurasi harus dilakukan oleh pihak berwenang setelah baseline dan izin tersedia.


# Evaluasi Klaim AI

## Sesi 3: Pemeriksaan Akhir Jawaban

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Memeriksa kelengkapan, konsistensi, dan batas kesimpulan jawaban sebelum dikumpulkan.

### 1. Prompt yang Digunakan
```text
Please help me review my completed answer against the simulation rules and evidence.

[Hasil paste draft jawaban sebagaimana mestinya]

Check only for major issues:
- unsupported conclusions
- missing required parts
- incorrect priority or authorization
- evidence being overstated
- unnecessary repetition

Do not focus on small wording or formatting adjustments.
```

### 2. Respons AI yang Relevan
AI menyimpulkan bahwa jawaban sudah mencakup komponen utama yang diminta dan analisis utamanya konsisten dengan pedoman.

Poin penting yang diperiksa:
1. APP-01 dan APP-02 diperlakukan sebagai laporan terkait dan ditautkan ke incident induk.
2. P1 didasarkan pada dampak fungsi bisnis utama dan tidak adanya workaround, bukan semata-mata jumlah pengguna.
3. A01 tidak diperlakukan sebagai bukti root cause.
4. A03 dan A06 digunakan untuk mendukung indikasi connection-pool exhaustion tanpa menyatakan root cause final.
5. `/healthz`, ping gateway, dan TCP 443 tidak dianggap sebagai bukti penuh bahwa layanan bisnis telah pulih.
6. Case 2 memprioritaskan keselamatan pekerjaan pengguna dan otorisasi sebelum perubahan DNS.
7. Keempat klaim AI dievaluasi berdasarkan bukti yang relevan.
8. Recovery criteria dibedakan antara pemulihan workstation dan pemulihan fungsi bisnis portal.
9. Tidak ada perubahan server, aplikasi, router, atau konfigurasi jaringan yang dilakukan tanpa otorisasi.

### 3. Keputusan Akhir
**Diterima.**

Jawaban dianggap cukup lengkap dan batas kesimpulannya sesuai dengan bukti yang tersedia. AI digunakan sebagai alat bantu pemeriksaan dan penyusunan, sedangkan keputusan akhir tetap diperiksa berdasarkan pedoman simulasi dan evidence.

## Sesi 4: Peringkasan Jawaban

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Memangkas jawaban yang repetitif agar tetap memenuhi kebutuhan tugas tanpa menghilangkan analisis, bukti, atau kesimpulan penting.

### 1. Prompt yang Digunakan
```text
[Hasil paste draft jawaban sebagaimana mestinya]

Review my completed answer and help me find which parts can be made more concise, following the given rules:
- Sasaran jawaban sekitar 900–1.300 kata, tidak termasuk transkrip AI. Ini panduan keringkasan, bukan syarat diskualifikasi.
```

### 2. Respons AI yang Relevan
AI menyarankan untuk:
1. Menghapus pengulangan informasi yang sudah tercantum dalam tabel bukti.
2. Memadatkan ringkasan insiden tanpa menghilangkan waktu, dampak, dan indikasi teknis utama.
3. Mempertahankan tabel bukti A01–A06 dan tabel evaluasi AI karena keduanya penting untuk menunjukkan dasar analisis.
4. Memadatkan hipotesis Case 2 dan draft komunikasi.
5. Menghapus penjelasan yang tidak menambah informasi baru.
6. Mempertahankan batas kesimpulan, otorisasi perubahan, dan recovery criteria.

### 3. Keputusan Akhir
**Diterima.**

Jawaban dipersingkat dengan menghapus pengulangan, tetapi bukti, alasan, batas kesimpulan, dan bagian wajib tugas tetap dipertahankan sehingga sesuai dengan sasaran rekomendasi (900-1300).

## Sesi 5: Pembuatan `AI-CHAT.md`

* **Nama Alat AI:** ChatGPT
* **Bagian yang Dibantu:** Menyusun dokumentasi penggunaan AI dalam format `AI-CHAT.md` berdasarkan sesi-sesi AI yang relevan dan hanya mempertahankan interaksi yang penting.

### 1. Prompt yang Digunakan
```text
Based on the important AI interactions from this study case, guide me to creating an AI-CHAT.md file documenting the AI usage.

Only include important sessions that materially contributed to the analysis, reasoning, evidence evaluation, structure, or final answer. Small wording adjustments are excluded.

For each session, use this format:
- Session title
- Nama Alat AI
- Bagian yang Dibantu
- Prompt yang Digunakan
- Respons AI yang Relevan
- Verifikasi Klaim Penting, if applicable

Keep the documentation concise and focused on how AI was used and how its output was verified against the simulation rules and available evidence.
```

### 2. Respons AI yang Relevan
AI menyusun `ai-chat.md` berdasarkan sesi-sesi yang memiliki kontribusi substantif, yaitu:
1. Ringkasan pedoman simulasi.
2. Analisis APP-01 dan APP-02.
3. Penyusunan triage dan incident report.
4. Analisis IT-01 dan bukti N01–N05.
5. Penyusunan rencana investigasi dan pemulihan Case 2.
6. Evaluasi empat klaim AI.
7. Pemeriksaan akhir jawaban.
8. Peringkasan jawaban tanpa menghilangkan informasi penting.

### 3. Verifikasi
Isi `ai-chat.md` diperiksa agar hanya mencatat penggunaan AI yang benar-benar membantu proses analisis dan penyusunan jawaban. Penyesuaian kecil seperti perubahan kata, format, atau penghapusan kalimat repetitif tidak dimasukkan sebagai sesi terpisah.
