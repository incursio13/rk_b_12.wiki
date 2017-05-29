<div align="center">
<h1>DOKUMEN SPESIFIKASI KEBUTUHAN PERANGKAT LUNAK</h1>

<h4>Sistem Informasi Barang Hilang</h4>
<br>
Dipersiapkan oleh: Kelompok 12<br>
5114100036 Muhamad Hendri Febriansyah<br>
5114100153 Andreas Galang<br>
5113100048 Tomson Pangaribuan<br>
<br>
<h2>Jurusan Teknik Informatika - Institut Teknologi Sepuluh Nopember<br>
Kampus ITS Keputih Sukolilo Surabaya<br></h2>
</div>
<br>
<h3>1 PENDAHULUAN</h3>
<h4>1.1 Tujuan Penulisan Dokumen</h4>
<p>Dokumen berikut merupakan dokumen SKPL (Spesifikasi Kebutuhan Perangkat Lunak) atau SRS (Software Requirements Specification) yang memiliki tujuan untuk memberikan penjelasan terkait rancangan perangkat lunak dalam manajemen sistem informasi TCari di Surabaya. Dalam dokumen ini terdapat beberapa penjelasan seperti penjelasan umum, spesifikasi fungsi, dan segala hal menyangkut perangkat lunak sistem informasi ini. Dokumen ini akan digunakan sebagai pemandu dalam pengembangan perangkat lunak sebagai bahan evaluasi baik pada saat proses maupun akhir dalam pengembangannya. Dengan adanya dokumen ini, diharapkan pengembangan perangkat lunak akan lebih terarah dan juga terfokus sehingga hasil dari pengembangan perangkat lunak akan menghasilkan suatu perangkat lunak yang lebih baik dan dapat mengurangi kesalahan-kesalahan yang mungkin dapat terjadi.</p>

<h4>1.2 Lingkup Masalah</h4>
<p>Perangkat lunak yang dirancang dalam dokumen ini merupakan suatu Sistem Informasi untuk Teknik Informatika ITS. Perangkat lunak ini berfungsi untuk menangani mengenai barang-barang hilang dan yang ditemukan di lingkungan Teknik Informatika ITS dan juga untuk membantu mencari barang hilang di lingkungan Teknik Informatika ITS. Sistem ini dapat melakukan beberapa hal sebagai berikut:</p>
<ol>
<li>Menampung informasi barang-barang hilang atau temuan di lingkungan Teknik Informatika ITS.
<li>Menjadi media penghubung antara si penemu barang dan si pencari barang yang dimana kedua belah pilhak dapat saling berkomunikasi via message.
<li>Menjadi media pemberitahuan yang dapat diakses dimana saja dan tidak terikat oleh waktu atau individu yang menggunakan.
</ol>

<h4>1.3 Definisi dan Istilah</h4>
Berikut adalah daftar definisi dan istilah penting yang digunakan dalam dokumen SKPL ini:<br>
<ul>
<li>SRS : Software Requirements Specification</li>
<li>SKPL : Spesifikasi Kebutuhan Perangkat Lunak, Dokumen hasil analisis yang berisi spesifikasi kebutuhan perangkat lunak.</li>
<li>IEEE : Institute of Electrical and Electronics Engineering, Standar internasional untuk pengembangan dan perancangan produk.</li>
<li>ANSI : American National Standard Institute, Lembaga Standardisasi Amerika.</li>
<li>TBD : To Be Defined</li>
<li>LAN : Local Area Network</li>
</ul>

<h4>1.4 Aturan Penamaan dan Penomoran</h4>
<p>Penulisan dokumen SKPL ini menggunakan berbagai macam aturan penamaan dan penomoran yang berbeda-beda untuk beberapa bagian tertentu. Aturan penamaan dan penomoran yang digunakan berdasarkan hal/bagian tersebut adalah seperti yang tercantum pada Tabel 1 berikut ini.</p>
<table >
<tr>
  <th> Hal/Bagian </th>
  <th>Aturan Penomoran/Penamaan</th>
</tr>
<tr>
  <td>Kebutuhan Fungsional</td>
  <td>SKPL-FXX : Menunjukkan kebutuhan fungsional ke-XX</td>
</tr>
<tr>
  <td>Kebutuhan Non Fungsional</td>
  <td>SKPL-NFXX : Menunjukkan kebutuhan non fungsional ke-XX</td>
</tr>
<tr>
  <td>Ringkasan kebutuhan fungsional</td>
  <td>SKPL-Fxxx dimana xxx adalah tiga digit bilangan bulat dimulai dari 000</td>
</tr>
<tr>
  <td>Ringkasan kebutuhan non-fungsional</td>
  <td>SKPL-NFxxx dimana xxx adalah tiga digit bilangan bulat dimulai dari 000</td>
</tr>
</table>

<h4>1.5 Referensi</h4>
Dokumen-dokumen yang digunakan sebagai referensi dalam pembuatan SKPL ini adalah sebagai berikut :<br>
<ul>
<li>Dokumen Software Requirement Spesification (SRS) – IEEE tahun 1999 oleh Karl E. Wiegers.</li>
<li>Software Engineering, Aparctitioner’s Approach 5th edition, Roger S Pressman, Mc Graw Hill, 2001.</li>
<li>Panduan Penggunaan dan Pengisian Spesifikasi Perangkat Lunak (SKPL), Jurusan Teknik Informatika, Institut Teknoogi Bandung, 2000.</li>
<li>Panduan Pengisian Spesifikasi Perangkat Lunak (SKPL) Beroriantasi Proses, Jurusan Teknik Informatika, Institut Teknologi Bandung</li>
</ul>

<h4>1.6 Ikhtisar Dokumen</h4>
Dokumen ini secara garis besar terdiri dari tiga bab dengan perincian sebagai berikut:
<ul>
<li>Bab 1 Pendahuluan, merupakan pengantar dokumen SKPL ini yang berisi tujuan penulisan dokumen, lingkup masalah, juga memuat definisi dan istilah yang digunakan serta deskripsi umum dokumen yang merupakan ikhtisar dokumen SKPL.</li>
<li>Bab 2 Deskripsi Global Perangkat Lunak, mendefinisikan perspektif produk perangkat lunak serta asumsi dan ketergantungan yang digunakan dalam pengembangan Sistem Informasi Lapangan . </li>
<li>Bab 3 Deskripsi Rinci Kebutuhan, mendeskripsikan kebutuhan khusus bagi Sistem Informasi Lapangan, yang meliputi kebutuhan antarmuka eksternal, kebutuhan fungsionalitas, kebutuhan performansi, batasan perancangan, atribut sistem perangkat lunak, dan kebutuhan lain dari Sistem Informasi Lapangan</li>
</ul>
<br>
<h3>2 DESKRIPSI UMUM PERANGKAT LUNAK</h3>
<h4>2.1 Deskripsi Umum Sistem</h4>
<p>Sistem Informasi TCari merupakan suatu perangkat lunak berbasis website yang menampung informasi mengenai barang-barang hilang dan yang ditemukan di lingkungan Teknik Informatika ITS. Sistem Informasi ini ditujukan bagi semua warga di Teknik Informatika ITS baik dosen, karyawan, maupun mahasiswa. Perangkat lunak ini nantinya akan memberikan informasi terkait barang-barang yang ditemukan di lingkungan Teknik Informatika ITS seperti STNK, handphone, flashdisk, buku binder, dan barang berharga lainnya. Selain itu, aplikasi ini juga dapat membantu warga yang ingin mencari barang miliknya yang hilang dilingkungan Teknik Informatika ITS. Di dalam sistem ini, hanya terdapat 1 pengguna yaitu user. Terdapat beberapa fitur di dalam sistem informasi ini yang bisa digunakan oleh user yaitu tolong carikan, cari barang hilang, message,akun pengguna dan tell admin.</p>
<p>Sistem perangkat lunak ini dibangun dengan memiliki bagian utama untuk user. Dari sisi user, sistem menyediakan berbagai macam fasilitas untuk mempermudah penggunaan dan lebih cepat dalam mengakses informasi tentang barang-barang hilang dan barang yang ditemukan di lingkungan Teknik Informatika ITS seperti mengelola Informasi barang temuan, mengelola informasi barang hilang, melakukan pengiriman pesan, mengubah data diri serta melihat contact admin
</p>

<h4>2.2 Fungsi Produk</h4>
Perangkat Lunak SI TCari ini mempunyai beberapa fungsi utama, antara lain :
<ol>
<li>(SKPL-F1) Dapat melihat informasi barang hilang</li>
<li>(SKPL-F2) Dapat menambah informasi barang hilang</li>
<li>(SKPL-F3) Dapat mengubah informasi barang hilang</li>
<li>(SKPL-F4) Dapat melihat informasi barang temuan </li>
<li>(SKPL-F5) Dapat menambah informasi barang temuan</li>
<li>(SKPL-F6) Dapat mengubah informasi barang temuan </li>
<li>(SKPL-F7) Dapat mengirimkan pesan </li>
<li>(SKPL-F8) Dapat membaca pesan</li>
<li>(SKPL-F9) Dapat menghapus pesan</li>
<li>(SKPL-F10) Dapat mengubah data diri</li>
<li>(SKPL-F11) Dapat Membuat user baru</li>
</ol>

<h4>2.3 Karakteristik Pengguna</h4>
Karakteristik pengguna dari Sistem Informasi TCari ini dijabarkan dalam table berikut :
<table >
<tr>
  <th>Kategori Pengguna</th>
  <th>Tugas</th>
  <th>Hak Akses ke aplikasi</th>
  <th>Kemampuan yang harus dimiliki</th>
</tr>
<tr>
  <td>User</td>
  <td>Mengelola Sistem Informasi</td>
  <td><ul>
    <li>Mengelola informasi barang temuan</li>
    <li>Mengelola informasi barang hilang</li>
    <li>Melakukan pengiriman pesan</li>
    <li>Mengubah data diri</li>
  </ul></td>
  <td><ul>
    <li>Harus bisa mengoperasikan komputer</li>
    <li>Harus bisa mengakses internet</li>
    <li>Harus bisa mengoperasikan web</li>
    <li>Harus Bisa Memanajemen Database</li>
  </ul></td>
</tr>
<tr>
  <td>Admin</td>
  <td>Mengelola Sistem Informasi</td>
  <td><ul>
    <li>Mengelola informasi barang temuan</li>
    <li>Mengelola informasi barang hilang</li>
    <li>Melakukan pengiriman pesan</li>
    <li>Mengubah data diri</li>
    <li>Membuat user baru</li>
  </ul></td>
  <td><ul>
    <li>Harus bisa mengoperasikan komputer</li>
    <li>Harus bisa mengakses internet</li>
    <li>Harus bisa mengoperasikan web</li>
    <li>Harus Bisa Memanajemen Database</li>
  </ul></td>
</tr>
</table>

<h4>2.4 Batasan</h4>
Pengembangan Sistem Informasi TCari ini memiliki keterbatasan-keterbatasan yaitu sebagai berikut  :
<ol>
<li>Sistem Informasi TCari dibuat dengan menggunakan bahasa HTML dengan perpaduan CSS, PHP, JavaScript, dan XML.</li>
<li>Antarmuka hanya berupa tampilan menu sederhana dan laman web untuk user.</li>
<li>Keterbatasan dari sisi perangkat keras yang digunakan, contohnya kapasitas storage yang terbatas, dan input hanya berupa text dan angka, serta beberapa karakter. </li>
<li>Software pendukung yang digunakan adalah Sublime text 3, SQLyog, PHPMyAdmin, dan XAMPP.</li></ol>


<h4>2.5 Lingkungan Operasi</h4>
Aplikasi Sistem Informasi TCari ini akan berfungi dengan spesifikasi :
<ol><li>Platform sistem operasi : Microsoft Windows 7/8/10</li>
<li>Versi sistem operasi  : Windows Server 7/8/10</li>
<li>DBMS      : MySQL</li>
<li>Kerangka kerja    : HTML, CSS, PHP, JavaScript, dan XML</li></ol>

<br>
<h3>3 DESKRIPSI UMUM KEBUTUHAN</h3>
<h4>3.1 Deskripsi Fungsional</h4>
<h4>3.1.1 Use Case Diagram</h4>
<img src="https://cloud.githubusercontent.com/assets/16316048/26559933/f5a2ba2a-44dc-11e7-9f0d-b27f0a2e0935.png" />

<h4>3.1.2. Fungsi 1: Melihat Informasi Barang Hilang</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-001</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Melihat Informasi Barang Hilang</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini termasuk perluasan dari Use Case Mengelola Informasi Barang Hilang dimana use case ini berguna untuk melihat suatu informasi terkait barang yang hilang</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data sudah tersedia dalam database</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman utama sistem informasi TCari</li>
    <li>Sistem menampilkan pilihan menu yang dapat dilakukan di laman utama sistem informasi TCari</li>
    <li>Pengguna memilih pilihan Tolong Temukan</li>
    <li>Sistem menampilkan informasi barang hilang yang ada di database.</li></ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>  3a. Pengguna memasukkan kata kunci pencarian dalam kolom pencarian </td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Pengguna sudah memiliki akun yang terdaftar didalam database pada sistem</td>
  </tr>
</table>

<h4>3.1.3 Fungsi 2: Menambah Informasi Barang Hilang</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-002</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Menambah Informasi Barang Hilang</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini termasuk perluasan dari Use Case Mengelola Informasi Barang  Hilang dimana use case ini berguna untuk menambah informasi barang barang hilang ke dalam database</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data barang belum ada di database barang</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol></li>Pengguna masuk ke halaman Tambah Barang Hilang</li>
</li>Sistem menampilkan form Tambah Informasi Barang Hilang </li>
</li>Pengguna mengisi form yang ditampilkan dengan beberapa inputan baru dan mengirimkan kembali ke sistem.</li>
</li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman Tolong Temukan.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Terjadi perekaman data barang ke dalam database</td>
  </tr>
</table>

<h4>3.1.4 Fungsi 3: Mengubah Informasi Barang Hilang</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-003</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mengubah Informasi Barang Hilang</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini termasuk perluasan dari Use Case Mengelola Informasi Barang  Hilang dimana use case ini berguna untuk mengubah informasi barang hilang yang ada di database</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data ada di database barang</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Barang Hilang</li>
<li>Sistem menampilkan halaman Barang Hilang </li>
<li>Pengguna memilih data barang yang ingin diubah</li>
<li>Sistem menampilkan data barang yang dipilih</li>
<li>Pengguna mengisi form yang ditampilkan dengan beberapa inputan baru dan mengirimkan kembali ke sistem.</li>
<li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman Barang Hilang.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Terjadi perekaman data barang yang sudah diubah ke dalam database</td>
  </tr>
</table>

<h4>3.1.5 Fungsi 4: Melihat Informasi Barang Temuan</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-004</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Melihat Informasi Barang Temuan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Usecase ini berguna untuk melihat informasi barang temuan yang ada di database</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data sudah tersedia dalam database</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman utama sistem informasi TCari</li>
<li>Sistem menampilkan pilihan menu yang dapat dilakukan di laman utama sistem informasi TCari</li>
<li>Pengguna memilih pilihan Cari Barang Hilang</li>
<li>Sistem menampilkan informasi barang hilang yang ada di database.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>3a. Pengguna memasukkan kata kunci pencarian dalam kolom pencarian</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Data ditampilkan kepada pengguna</td>
  </tr>
</table>

<h4>3.1.6 Fungsi 5: Menambah Informasi Barang Temuan</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-005</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Menambah Informasi Barang Temuan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini termasuk perluasan dari Use Case Mengelola Informasi Barang  Temuan dimana use case ini berguna untuk menambah informasi barang temuan ke dalam database</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data barang belum ada di database barang</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Tambah Barang Temuan</li>
<li>Sistem menampilkan form Tambah Informasi Barang Temuan </li>
<li>Pengguna mengisi form yang ditampilkan dengan beberapa inputan baru dan mengirimkan kembali ke sistem.</li>
<li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman Cari Barang Hilang.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Terjadi perekaman data barang ke dalam database</td>
  </tr>
</table>

<h4>3.1.7 Fungsi 6: Mengubah Informasi Barang Temuan</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-006</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mengubah Informasi Barang Temuan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini termasuk perluasan dari Use Case Mengelola Informasi Barang  Temuan dimana use case ini berguna untuk menambah informasi barang temuan ke dalam database</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data ada di database barang</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Barang Temuan</li>
<li>Sistem menampilkan halaman Barang Temuan</li>
<li>Pengguna memilih barang yang datanya hendak diubah</li>
<li>Pengguna mengisi form yang ditampilkan dengan beberapa inputan baru dan mengirimkan kembali ke sistem.</li>
<li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman Barang Temuan.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Terjadi perekaman data barang yang sudah diubah ke dalam database</td>
  </tr>
</table>

<h4>3.1.8 Fungsi 7: Mengirimkan Pesan</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-007</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mengirimkan Pesan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini memungkinkan pengguna untuk mengirimkan pesan kepada pengguna lainnya</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Ada pesan yang ingin dikirim</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Kirim Pesan</li>
<li>Pengguna mengisi form yang ditampilkan dengan pesan dan pengguna yang dituju dan mengirimkan kembali ke sistem.</li>
<li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman Pesan.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>&emsp;1.b. Pengguna memilih pesan yang akan dibalas<br>
      &emsp;1.c. Pengguna barang memilih detail barang<br>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Pesan terkirim kepada pengguna yang dituju</td>
  </tr>
</table>

<h4>3.1.8 Fungsi 8: Membaca Pesan</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-008</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Membaca Pesan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini memungkinkan pengguna untuk membaca pesan yang masuk</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Ada pesan yang telah diterima</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Pesan</li>
<li>Sistem menampilkan halaman Pesan</li>
<li>Pengguna memilih halaman Pesan Masuk</li>
<li>Pengguna memilih pesan yang akan dibaca.</li>
<li>Sistem menampilkan isi pesan.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Data ditampilkan kepada pengguna</td>
  </tr>
</table>

<h4>3.1.8 Fungsi 9: Menghapus Pesan</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-008</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Menghapus Pesan</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini memungkinkan pengguna untuk menghapus pesan</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Memilih pesan yang akan dihapus</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Pesan</li>
<li>Sistem menampilkan halaman Pesan</li>
<li>Pengguna memilih halaman Pesan Masuk</li>
<li>Pengguna memilih pesan yang akan dihapus.</li>
<li>Sistem menghapus pesan yang ada di database.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>3a. Pengguna memilih halaman Pesan Terkirim</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Pesan yang dipilih sudah terhapus</td>
  </tr>
</table>

<h4>3.1.10 Fungsi 10: Mengubah Data Diri</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-009</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Mengubah Data Diri</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini memungkinkan pengguna untuk mengubah data diri pengguna</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>User<br>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data pengguna ada di dalam database</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman Profil</li>
<li>Sistem menampilkan halaman Profil</li>
<li>Pengguna memilih pilihan Update Profil</li>
<li>Pengguna mengisi form yang ditampilkan dengan data pengguna dan mengirimkan kembali ke sistem.</li>
<li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman Profil.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Terjadi perekaman data pengguna ke database</td>
  </tr>
</table>

<h4>3.1.11 Fungsi 11: Membuat User Baru</h4>
<table>
  <tr>
    <td>Kode</td>
    <td>UC-010</td>
  </tr>
  <tr>
    <td>Nama Use Case</td>
    <td>Membuat User Baru</td>
  </tr>
  <tr>
    <td>Deskripsi</td>
    <td>Use Case ini memungkinkan admin untuk menambah user baru</td>
  </tr>
  <tr>
    <td>Aktor</td>
    <td>Admin</td>
  </tr>
  
  <tr>
    <td>Kondisi Awal</td>
    <td>Data pengguna ada belum tercatat pada database</td>
  </tr>
  <tr>
    <td>Alur Normal:</td>
    <td>
      <ol><li>Pengguna masuk ke halaman tambah user</li>
<li>Sistem menampilkan halaman tambah user</li>
<li>Pengguna mengisi form yang ditampilkan dengan data pengguna dan mengirimkan kembali ke sistem.</li>
<li>Sistem menambahkan data ke dalam database dan sistem mengembalikan ke halaman home.</li>
</ol>
    </td>
  </tr>
  <tr>
    <td>Alur Alternatif:</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Kondisi Akhir</td>
    <td>Terjadi perekaman data pengguna ke database</td>
  </tr>
</table>