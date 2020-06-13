## Welcome to the Adelia Putri wiki!

### Yuk Simak
 **_Gimana sih buat Pemograman menggunakan HTML dan PHP dengan metode POST?_**

Sebelumnya kita kenalan dulu nih apa sih PHP 

**1. PHP (Pemberi Harapan Palsu)  ?**

     Aitssss jangan salah mengartikan dulu yaa... PHP disini artinya bukan Pemberi Harapan Palsu yang kalian kira, hehe....

**PHP** adalah singkatan dari "PHP: Hypertext Prepocessor", yaitu bahasa pemrograman yang digunakan secara luas untuk penanganan pembuatan dan pengembangan sebuah situs web dan bisa digunakan bersamaan dengan HTML. PHP diciptakan oleh Rasmus Lerdorf pertama kali tahun 1994. Pada awalnya PHP adalah singkatan dari "Personal Home Page Tools". Selanjutnya diganti menjadi FI ("Forms Interpreter"). Sejak versi 3.0, nama bahasa ini diubah menjadi "PHP: Hypertext Prepocessor" dengan singkatannya "PHP". PHP versi terbaru adalah versi ke-5.

PHP banyak diaplikasikan untuk pembuatan program-program seperti sistem informasi  klinik, rumah sakit, akademik, keuangan, manajemen aset, manajemen bengkel dan lain-lain. Dapat dikatakan bahwa program aplikasi yang dulunya hanya dapat dikerjakan untuk desktop aplikasi, PHP sudah dapat mengerjakannya.Penerapan PHP saat ini juga banyak ditemukan pada proyek-proyek pemerintah seperti e-budgetting, e-procurement, e-goverment dan e e lainnya. Website Ubaya ini juga dibuat menggunakan PHP.

PHP juga dapat dilihat sebagai pilihan lain dari ASP.NET/C#/VB.NET Microsoft, ColdFusion Macromedia, JSP/Java Sun Microsystems, dan CGI/Perl. Contoh aplikasi lain yang lebih kompleks berupa CMS yang dibangun menggunakan PHP adalah Wordpress, Mambo, Joomla, Postnuke, Xaraya, dan lain-lain.


**2. Beberapa Script PHP yang mudah untuk di coba**

Untuk membuat /  menulis script PHP dapat menggunakan editor teks umum, seperti Notepad , Notepad++, dll atau
editor khusus seperti phpEdit, Dreamweaver, dll. Pada praktikum ini menggunakan editor
Notepad++. Tuliskan kode berikut ini, dan simpan kedalam file berekstensi .php.


    <?php  
    //menampilkan ke browser 
    echo "Assalamu'alaikum... " ; 
    ?>


### Langkah Membuat Pemograman sederhana PHP Dan HTML

Hal pertama yang diperlukan adalah :
1. Memiliki Sofware atau editor untuk menulis scriptnya. Disini saya menggunakan app Notepad++.
2. Aplikasi XAMPP. XAMPP digunakan agar file yang berekstensi.php dapat dijalankan melalui webserver

LATIHAN 1 

1. Buat Folder baru yang berada di dalam **C:\xampp\htdocs** . Misalkan Nama Foldernya yang dibuat adalah test. File **.PHP** ataupun **.HTML** yang telah dibuat dapat kita simpan kedalam folder (test) tersebut. 

![test](https://user-images.githubusercontent.com/62319506/84572668-da3fd380-adc5-11ea-94ba-068928c10b2c.JPG)

2. Buatlah Design tampilan yang akan dibuat menggunakan HTML dan PHP. contohnya jika kita akan membuat tampilan seperti gambar dibawah ini yang merupakan Tugas atau Latihan 1 pada matkul Teknologi Web Lanjut

![latihan](https://user-images.githubusercontent.com/62319506/84572658-ceeca800-adc5-11ea-86c2-02d4f8b93ea0.JPG)
G A M B A R 

3. Untuk memulainya, Buka Notepad++. Kemudian buatlah script PHP Dan HTML yang berada dalam satu file dan Simpan dengan ekstensi .php. 

Berikut adalah script yang dapat digunakan untuk mendapatkan tampilan seperti tugas atau contoh gambar diatas


G A M B A R LATIHAN 1

4. Jika File telah berhasil dibuat dan simpan. Selanjutnya kita coba untuk melihat tampilan Program atau Web tang telah dibuat Melalui WEB SERVER dengan cara mengaktifkan terlebih dahulu apk XAMPP 

![(2)](https://user-images.githubusercontent.com/62319506/84572659-d0b66b80-adc5-11ea-8386-2db302e91dd3.JPG)


Kemudian Tuliskan alamat berikut **http://localhost/test(folder)/latihan1(namafile).php** pada web server yang digunakan. Disini saya menggunakan GOOLE CHROME untuk mengakses Program yang telah dibuat

![TAMPILAN LATIHAN](https://user-images.githubusercontent.com/62319506/84572653-c85e3080-adc5-11ea-8127-c9c0fced5c2e.JPG)

LATIHAN 2

1. Untuk Latihan Ke-2 ini kita _tidak perlu membuat folder baru_ lagi didalam **C:\xampp\htdocs**. File yang telah dibuat dapat dimasukkan atau diletakkan dalam folder yang sama untuk file Latihan 1.

2. Selanjutnya Buatlah Design tampilan yang akan dibuat menggunakan HTML dan PHP. contohnya jika kita akan membuat tampilan seperti gambar dibawah ini yang merupakan Tugas atau Latihan 2 pada matkul Teknologi Web Lanjut. Sebenarnya tampilan Latihan 1 dan Latihan 2 tidak jauh berbeda. 

- Jika pada Latihan 1 kita hanya memiliki 1 file dan output yang dihasilkan masih berada pada satu halaman
- Akan tetapi pada Tugas atau Latihan 2 kita membuat 2 file yang berbeda dimana untuk menginputkan data filenya di pisahkan dengan file outputnya, begitu juga dengan tampilan pada web servernya, halaman menginputkan data berbeda dengan halaman hasil atau output. 
G A M B A R 

3. Baiklah Langsung kita Coba saja membuatnya. Silahkan Tuliskan Script dibawah ini dan beri nama formmhs.php 
G A M B A R S


Selanjutnya membuat file baru dengan nama mhs.php . file ini akan di panggil atau di link dari file formmhs.php dengan menggunakan script 

          action="mhs.php">

script diatas berfungsi untuk memanggil file yang dituju ketika file pertama di submit. file mhs.php yang akan dibuat akan menampilkan output dari penginputan file formmhs.php yang telah dibuat sebelumnya.

G A M B A R 



