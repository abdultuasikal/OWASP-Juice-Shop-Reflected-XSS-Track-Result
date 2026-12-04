# OWASP-Juice-Shop-Reflected-XSS-Track-Result

Deskripsi: Reflected Cross-Site Scripting (Reflected XSS) adalah kerentanan keamanan web yang terjadi ketika masukan yang dikirimkan pengguna melalui parameter permintaan (seperti parameter URL) dipantulkan dan dirender kembali ke dalam halaman web tanpa validasi, sanitasi, atau pengodean keluaran yang memadai, sehingga memungkinkan eksekusi kode skrip berbahaya di dalam konteks sesi peramban korban. Pada fitur pelacakan hasil (`/#/track-result?id=`) di OWASP Juice Shop, nilai parameter `id` yang disertakan dalam tautan dipantulkan langsung ke bagian tampilan hasil pencarian di halaman sehingga memicu eksekusi JavaScript arbitrer saat korban membuka URL tersebut.

OWASP-Juice-Shop-Track-Result-XSS
Dokumentasi pengujian kerentanan Reflected Cross-Site Scripting (Reflected XSS) pada fitur pelacakan hasil (`/#/track-result?id=`) di OWASP Juice Shop (http://192.168.1.20:3000) menggunakan peramban Firefox dan Burp Suite Professional.

Ringkasan Temuan

- Jenis Kerentanan: Reflected Cross-Site Scripting (Reflected XSS) (CWE-79)
- Tingkat Keparahan Bug Ini: Medium
- Aplikasi Target: OWASP Juice Shop (http://192.168.1.20:3000)
- Rute dan Parameter Terdampak: `/#/track-result?id=`
- Payload Bukti Konsep: `<iframe src="javascript:alert(1)">`
- Perilaku yang Diamati: Pengiriman nilai pada parameter `id` di URL `/#/track-result?id=` dipantulkan langsung pada halaman hasil pencarian dan saat diisi payload `<iframe src="javascript:alert(1)">` memicu eksekusi JavaScript berupa kotak dialog peringatan dengan nilai `1` pada peramban Firefox.

## Tingkat Keparahan (Critical, High, Medium, Low)

- Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
- High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau XSS berdampak tinggi pada sesi administrator maupun pengguna bernilai tinggi.
- Medium: Kerentanan yang memberikan dampak moderat atau memerlukan interaksi maupun kondisi tertentu seperti mengarahkan korban membuka tautan berisi payload Reflected XSS, paparan informasi terbatas, atau kelemahan yang dampaknya bergantung pada kontrol keamanan lain. Bug Reflected XSS pada temuan ini berada pada tingkat Medium.
- Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug Reflected Cross-Site Scripting (Reflected XSS) pada temuan ini diklasifikasikan sebagai Medium karena payload dipantulkan dan dieksekusi di peramban korban melalui tautan khusus `/#/track-result?id=` yang memerlukan interaksi korban untuk membukanya, dengan dampak yang bergantung pada konteks sesi serta kontrol keamanan aplikasi.

## Catatan Teknis dan Rekognisi

- Perilaku Parameter dan Pemantulan Input: Nilai pada parameter `id` di rute `/#/track-result?id=...` langsung dipantulkan ke elemen tampilan halaman di peramban Firefox tanpa penyaringan tag HTML atau atribut berbahaya, sedangkan permintaan HTTP ke jalur dasar `/` pada Repeater mengembalikan kerangka dokumen HTML aplikasi beserta header respons seperti `Access-Control-Allow-Origin: *` dan `X-Recruiting: /#/jobs`.
- Pengamatan Burp Suite Pro: Pencatatan Logger merekam permintaan dan respons HTTP 200 terhadap host `192.168.1.20` pada port `3000` beserta cookie sesi dan preferensi seperti `language`, `welcomebanner_status`, `cookieconsent_status`, dan `continueCode`.
- Pengujian Intruder: Menyiapkan posisi payload pada tab Positions serta daftar payload pada tab Payloads (Simple list, 6 payload) untuk menguji berbagai tag HTML dan ekspresi JavaScript.

## Dampak

- Eksekusi JavaScript Arbitrer dalam Konteks Peramban: Penyerang dapat menyusun tautan berisi payload berbahaya pada parameter `id` di jalur `/#/track-result?id=` dan mengecoh korban untuk mengkliknya, sehingga mengeksekusi JavaScript arbitrer dalam konteks asal aplikasi.
- Risiko Paparan Sesi dan Data Sensitif: Skrip berbahaya yang dijalankan pada sesi peramban korban dapat berupaya membaca data sisi klien yang dapat diakses (seperti token, nilai `continueCode`, atau item penyimpanan lokal) maupun melakukan tindakan tidak sah atas nama pengguna, bergantung pada kontrol keamanan peramban dan atribut cookie.
- Phishing dan Manipulasi Antarmuka Pengguna: Penyerang dapat mengubah konten halaman secara dinamis atau mengelabui pengguna melalui elemen antarmuka dan jendela dialog palsu.

## Log Bukti

- Screenshot_2026-12-04_09_39_11.png: Tampilan halaman Track Result pada OWASP Juice Shop (http://192.168.1.20:3000/#/track-result?id=fe01-f885a0915b79f2a9) di peramban Firefox yang memantulkan nilai parameter `id`.
- Screenshot_2026-12-04_09_39_20.png: Tab Logger pada Burp Suite Professional yang mencatat permintaan dan respons HTTP 200 terhadap `192.168.1.20` beserta header `Access-Control-Allow-Origin` dan `X-Recruiting`.
- Screenshot_2026-12-04_09_39_27.png: Tab Repeater pada Burp Suite Professional yang menampilkan permintaan dan respons HTTP 200 dengan dokumen HTML dasar OWASP Juice Shop.
- Screenshot_2026-12-04_09_39_33.png: Konfigurasi posisi payload pada tab Intruder Burp Suite Professional dengan target http://192.168.1.20:3000.
- Screenshot_2026-12-04_09_39_46.png: Tab Payloads pada Intruder Burp Suite Professional yang dikonfigurasi dengan daftar 6 payload XSS.
- Screenshot_2026-12-04_09_39_50.png: Hasil eksekusi serangan Intruder yang menampilkan seluruh payload mendapatkan respons HTTP 200.
- Screenshot_2026-12-04_09_39_57.png: Dialog Show response in browser pada hasil Intruder untuk payload `<iframe src="javascript:alert(1)">`.
- Screenshot_2026-12-04_09_40_07.png: Tampilan Firefox yang merender payload Reflected XSS pada http://192.168.1.20:3000/#/track-result?id= dengan payload `<iframe src="javascript:alert(1)">` dan memicu kemunculan popup alert `1`.

## Referensi

- Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
- CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) (https://cwe.mitre.org/data/definitions/79.html)
- OWASP Cross Site Scripting Prevention Cheat Sheet (https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- OWASP Web Security Testing Guide: Testing for Reflected Cross Site Scripting (https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/01-Testing_for_Reflected_Cross_Site_Scripting)
- OWASP Top 10:2021 - A03:2021 Injection (Mencakup CWE-79 Cross-site Scripting) (https://owasp.org/Top10/A03_2021-Injection/)
- Dokumentasi OWASP Juice Shop (https://pwning.owasp-juice.shop/)# OWASP-Juice-Shop-Reflected-XSS-Track-Result

Deskripsi: Reflected Cross-Site Scripting (Reflected XSS) adalah kerentanan keamanan web yang terjadi ketika masukan yang dikirimkan pengguna melalui parameter permintaan (seperti parameter URL) dipantulkan dan dirender kembali ke dalam halaman web tanpa validasi, sanitasi, atau pengodean keluaran yang memadai, sehingga memungkinkan eksekusi kode skrip berbahaya di dalam konteks sesi peramban korban. Pada fitur pelacakan hasil (`/#/track-result?id=`) di OWASP Juice Shop, nilai parameter `id` yang disertakan dalam tautan dipantulkan langsung ke bagian tampilan hasil pencarian di halaman sehingga memicu eksekusi JavaScript arbitrer saat korban membuka URL tersebut.

OWASP-Juice-Shop-Track-Result-XSS
Dokumentasi pengujian kerentanan Reflected Cross-Site Scripting (Reflected XSS) pada fitur pelacakan hasil (`/#/track-result?id=`) di OWASP Juice Shop (http://192.168.1.20:3000) menggunakan peramban Firefox dan Burp Suite Professional.

Ringkasan Temuan

- Jenis Kerentanan: Reflected Cross-Site Scripting (Reflected XSS) (CWE-79)
- Tingkat Keparahan Bug Ini: Medium
- Aplikasi Target: OWASP Juice Shop (http://192.168.1.20:3000)
- Rute dan Parameter Terdampak: `/#/track-result?id=`
- Payload Bukti Konsep: `<iframe src="javascript:alert(1)">`
- Perilaku yang Diamati: Pengiriman nilai pada parameter `id` di URL `/#/track-result?id=` dipantulkan langsung pada halaman hasil pencarian dan saat diisi payload `<iframe src="javascript:alert(1)">` memicu eksekusi JavaScript berupa kotak dialog peringatan dengan nilai `1` pada peramban Firefox.

## Tingkat Keparahan (Critical, High, Medium, Low)

- Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
- High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau XSS berdampak tinggi pada sesi administrator maupun pengguna bernilai tinggi.
- Medium: Kerentanan yang memberikan dampak moderat atau memerlukan interaksi maupun kondisi tertentu seperti mengarahkan korban membuka tautan berisi payload Reflected XSS, paparan informasi terbatas, atau kelemahan yang dampaknya bergantung pada kontrol keamanan lain. Bug Reflected XSS pada temuan ini berada pada tingkat Medium.
- Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug Reflected Cross-Site Scripting (Reflected XSS) pada temuan ini diklasifikasikan sebagai Medium karena payload dipantulkan dan dieksekusi di peramban korban melalui tautan khusus `/#/track-result?id=` yang memerlukan interaksi korban untuk membukanya, dengan dampak yang bergantung pada konteks sesi serta kontrol keamanan aplikasi.

## Catatan Teknis dan Rekognisi

- Perilaku Parameter dan Pemantulan Input: Nilai pada parameter `id` di rute `/#/track-result?id=...` langsung dipantulkan ke elemen tampilan halaman di peramban Firefox tanpa penyaringan tag HTML atau atribut berbahaya, sedangkan permintaan HTTP ke jalur dasar `/` pada Repeater mengembalikan kerangka dokumen HTML aplikasi beserta header respons seperti `Access-Control-Allow-Origin: *` dan `X-Recruiting: /#/jobs`.
- Pengamatan Burp Suite Pro: Pencatatan Logger merekam permintaan dan respons HTTP 200 terhadap host `192.168.1.20` pada port `3000` beserta cookie sesi dan preferensi seperti `language`, `welcomebanner_status`, `cookieconsent_status`, dan `continueCode`.
- Pengujian Intruder: Menyiapkan posisi payload pada tab Positions serta daftar payload pada tab Payloads (Simple list, 6 payload) untuk menguji berbagai tag HTML dan ekspresi JavaScript.

## Dampak

- Eksekusi JavaScript Arbitrer dalam Konteks Peramban: Penyerang dapat menyusun tautan berisi payload berbahaya pada parameter `id` di jalur `/#/track-result?id=` dan mengecoh korban untuk mengkliknya, sehingga mengeksekusi JavaScript arbitrer dalam konteks asal aplikasi.
- Risiko Paparan Sesi dan Data Sensitif: Skrip berbahaya yang dijalankan pada sesi peramban korban dapat berupaya membaca data sisi klien yang dapat diakses (seperti token, nilai `continueCode`, atau item penyimpanan lokal) maupun melakukan tindakan tidak sah atas nama pengguna, bergantung pada kontrol keamanan peramban dan atribut cookie.
- Phishing dan Manipulasi Antarmuka Pengguna: Penyerang dapat mengubah konten halaman secara dinamis atau mengelabui pengguna melalui elemen antarmuka dan jendela dialog palsu.

## Log Bukti

- Screenshot_2026-12-04_09_39_11.png: Tampilan halaman Track Result pada OWASP Juice Shop (http://192.168.1.20:3000/#/track-result?id=fe01-f885a0915b79f2a9) di peramban Firefox yang memantulkan nilai parameter `id`.
- Screenshot_2026-12-04_09_39_20.png: Tab Logger pada Burp Suite Professional yang mencatat permintaan dan respons HTTP 200 terhadap `192.168.1.20` beserta header `Access-Control-Allow-Origin` dan `X-Recruiting`.
- Screenshot_2026-12-04_09_39_27.png: Tab Repeater pada Burp Suite Professional yang menampilkan permintaan dan respons HTTP 200 dengan dokumen HTML dasar OWASP Juice Shop.
- Screenshot_2026-12-04_09_39_33.png: Konfigurasi posisi payload pada tab Intruder Burp Suite Professional dengan target http://192.168.1.20:3000.
- Screenshot_2026-12-04_09_39_46.png: Tab Payloads pada Intruder Burp Suite Professional yang dikonfigurasi dengan daftar 6 payload XSS.
- Screenshot_2026-12-04_09_39_50.png: Hasil eksekusi serangan Intruder yang menampilkan seluruh payload mendapatkan respons HTTP 200.
- Screenshot_2026-12-04_09_39_57.png: Dialog Show response in browser pada hasil Intruder untuk payload `<iframe src="javascript:alert(1)">`.
- Screenshot_2026-12-04_09_40_07.png: Tampilan Firefox yang merender payload Reflected XSS pada http://192.168.1.20:3000/#/track-result?id= dengan payload `<iframe src="javascript:alert(1)">` dan memicu kemunculan popup alert `1`.

## Referensi

- Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
- CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) (https://cwe.mitre.org/data/definitions/79.html)
- OWASP Cross Site Scripting Prevention Cheat Sheet (https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- OWASP Web Security Testing Guide: Testing for Reflected Cross Site Scripting (https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/01-Testing_for_Reflected_Cross_Site_Scripting)
- OWASP Top 10:2021 - A03:2021 Injection (Mencakup CWE-79 Cross-site Scripting) (https://owasp.org/Top10/A03_2021-Injection/)
- Dokumentasi OWASP Juice Shop (https://pwning.owasp-juice.shop/)
