# praktikum02Mandiri

A. Tujuan
Membuat Form HTML.

B. Alat
• Komputer/Laptop
• VS Code
• Gitlab/Github

C. Teori

Disini kita belajar penggunaan atribut Form yang digunakan untuk
mengumpulkan data/informasi dari pengguna. Data akan diproses di Server
dengan Aplikasi Web. Form merupakan wadah yang berisi berbagai elemen isian,
seperti kotak teks, pilihan radio, checkbox, dan daftar pilihan, yang nilainya
dikirim ke server ketika tombol submit ditekan.

D. Laporan Praktikum (Terbimbing)
Praktikum terbimbing membuat halaman pemesanan pizza dari Black Goose
Bistro. Berikut tampilan referensi yang harus dibuat:

Form pada gambar dibagi menjadi dua kelompok yang ditandai dengan
kotak berjudul. Kelompok pertama, "Your information", berisi kolom Name,
2
Address, Phone, dan Email yang berupa input teks, serta kotak Delivery
instructions yang berupa textarea karena instruksi pengantaran bisa terdiri dari
beberapa baris. Kelompok ini dibuat dengan elemen <fieldset> yang judulnya
ditulis di dalam <legend>, sehingga bagian-bagian isian terlihat terkelompok
secara visual.
Kelompok kedua, "Design your dream pizza", berisi pilihan jenis pizza
berupa radio button (Classic white, Multigrain, Cheese, Gluten). Radio button
dipakai karena pengguna hanya boleh memilih satu jenis pizza. Bagian topping
memakai checkbox, karena pengguna boleh memilih lebih dari satu topping.
Bagian terakhir adalah Quantity yang berupa input untuk jumlah pesanan.
Pada screenshot referensi, seluruh label checkbox topping tertulis "Red
sauce". Ini kemungkinan merupakan kesalahan penulisan pada contoh, karena
setiap topping seharusnya memiliki label yang berbeda. Hal ini perlu diperhatikan
saat membuat kode agar setiap checkbox memiliki value dan label yang sesuai.

E. Laporan Mandiri

Membuat folder praktikummandiri02 di dalam folder htdocs XAMPP untuk
menyimpan dua file HTML, yaitu halaman pemesanan dan halaman hasil. Dengan
cara ini, kedua halaman dapat dibuka melalui alamat localhost pada browser.

Kode dimulai dengan <h1> bertuliskan "FORM PEMESANAN PRODUK"
yang dibuat rata tengah dengan text-align: center. Form kemudian dibuka dengan
action="hasil.html" dan method="POST", sehingga data akan dikirim ke
hasil.html. Di dalam form, tabel dibuat tanpa border dengan lebar 100% untuk
mengatur tata letak. Kolom kiri berisi tabel kecil dengan border="4" yang
berfungsi sebagai bingkai gambar produk. Gambar placeholder.png diletakkan di
tengah sel dengan ukuran 150 x 150 piksel. Tombol "Upload Picture"
menggunakan type="button", sehingga tombol ini tidak mengirim form ketika
ditekan.

Bagian kanan tabel berisi form isian. Judul produk menggunakan input
type="text" dengan id dan name bernilai "title" serta nilai awal "MacBook Air
E800". Deskripsi menggunakan textarea dengan 4 baris dan 38 kolom. Isi awal
textarea menggunakan kode &#10; untuk membuat baris baru, sehingga tahun,
model, dan kondisi barang tampil di baris terpisah. Nomor akun juga berupa input
teks dengan nilai awal "123-456-789-0". Setiap label dihubungkan ke isiannya
melalui atribut for.

Pilihan bank dibuat menggunakan <select> dengan empat <option>, yaitu
HSBC, BCA, Mandiri, dan BNI. Opsi HSBC diberi atribut selected, sehingga
HSBC menjadi pilihan awal saat halaman dibuka. Nama pemilik rekening
menggunakan input teks dengan nilai awal "Name Here".

Jumlah orang dalam transaksi dibuat dengan <select> yang berisi pilihan 1,
2, dan 3. Di bawahnya terdapat catatan dalam elemen <small> yang menjelaskan
bahwa untuk transaksi tiga orang, pengguna harus memilih angka 3. Opsi
pengiriman dibuat dengan dua checkbox yang memiliki name="send_options[]".
Kedua checkbox sama-sama diberi atribut checked, sehingga kedua pilihan sudah
tercentang saat halaman dibuka. Nomor ponsel dibuat dengan input teks yang
sudah berisi contoh nomor.

Input email menggunakan input type="text" dengan id dan name bernilai
"email_address", dan sudah berisi dua contoh alamat email. Tombol "Generate
Nabr Link" berada di baris paling bawah dengan colspan="2" agar memenuhi dua
kolom tabel dan rata tengah. Tombol dibuat dengan type="submit" dan diberi style
latar hijau, teks putih, serta huruf tebal. Ketika tombol ditekan, seluruh data form
akan dikirim ke hasil.html.
Hasil tampilan halaman pemesanan menunjukkan bahwa seluruh isian sudah
tersusun rapi dalam tabel. Gambar produk tampil sebagai ikon rusak karena file

Halaman hasil.html dibuat dengan susunan yang mirip dengan halaman
pemesanan, tetapi tidak lagi berisi input. Setiap baris tabel menampilkan label
yang ditebalkan dengan <strong> di kolom kiri dan nilainya di kolom kanan.


Pada bagian pengiriman, dua checkbox ditampilkan dengan atribut checked
dan disabled. Atribut checked membuat kotak tercentang, sedangkan disabled
mencegah pengguna mengubahnya. Tombol "Pay using QuikLink" berupa
type="submit" dengan warna hijau yang sama seperti halaman sebelumnya.
Perlu dicatat bahwa nilai pada halaman hasil ditulis langsung di dalam kode
HTML, bukan diambil dari form pemesanan. Karena itu, data seperti Total
Amount, Payment Type, dan Account Holder hanya berupa teks tetap. Untuk
benar-benar menampilkan data yang diinput pengguna, diperlukan pemrosesan di
sisi server, misalnya dengan PHP.

Pada hasil tampilan terlihat bahwa halaman hasil memuat seluruh data
pemesanan dalam bentuk teks. Checkbox pengiriman berwarna abu-abu karena
bersifat disabled. Gambar produk masih tampil sebagai ikon rusak karena
placeholder belum tersedia.


Praktikum ini memberikan pemahaman mendalam mengenai pembuatan
form HTML. Struktur dasar HTML adalah fondasi halaman web, tabel merapikan
tata letak, dan elemen form (<input>, <textarea>, <select>) dipakai untuk
mengumpulkan data pemesanan dari pengguna. Ketiganya dipakai bersama agar
form pemesanan rapi, mudah diisi, dan datanya terkumpul dengan benar.

F. Kesimpulan

Persamaan
• Semuanya ditulis dengan tag HTML dan harus berada di dalam struktur
dokumen dasar (<html>, <head>, <body>).
• Elemen form (<input>, <textarea>, <select>) sama-sama berada di dalam
<form>, dan nilainya dikirim lewat atribut name.
• Tabel dan elemen form sama-sama bertujuan merapikan tampilan dan
memudahkan pengguna.
Perbedaan
• Struktur dasar HTML berfungsi sebagai kerangka dan fondasi halaman,
sifatnya statis.
• Tabel mengatur tata letak label dan kolom isian, sifatnya hanya tampilan.
• Elemen form mengumpulkan data dari pengguna, sifatnya interaktif.
Perbedaan antar elemen form
• <input>: isian satu baris (nama, email, nomor telepon, checkbox, radio).
• <textarea>: isian teks panjang beberapa baris (alamat, catatan pesanan).
• <select>: pilihan dari daftar dropdown (ukuran pizza, metode pembayaran).
