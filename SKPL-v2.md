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
<li>(SKPL-F7) Dapat melakukan pengiriman pesan </li>
<li>(SKPL-F8) Dapat mengubah data diri</li>
<li>(SKPL-F9) Membuat user baru</li>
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
<ol><li>Platform sistem operasi	: Microsoft Windows 7/8/10</li>
<li>Versi sistem operasi	: Windows Server 7/8/10</li>
<li>DBMS			: MySQL</li>
<li>Kerangka kerja		: HTML, CSS, PHP, JavaScript, dan XML</li></ol>

<br>
<h3>3 DESKRIPSI UMUM KEBUTUHAN</h3>
<h4>3.1 Deskripsi Fungsional</h4>
<h5>3.1.1 Use Case Diagram</h5>
<img src="https://cloud.githubusercontent.com/assets/16316048/26069502/44a5814c-39cb-11e7-8f68-1540f111a839.png" />
