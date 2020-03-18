# **Instalasi NodeJS NPM pada Sistem Operasi Windows 10**

### Teknologi NODE.JS
Node.js pertama kali diciptakan dan diperkenalkan oleh Ryan Dahl, pada tahun 2009 sehingga JavaScript bisa digunakan sebagai bahasa pemrograman di sisi server, sekelas dengan PHP, ASP, C#, Ruby dan lain sebagainya.
> ### Apa itu Node.Js?
Node.js adalah perangkat lunak yang didesain untuk mengembangkan aplikasi berbasis web dan ditulis dalam sintaks bahasa pemrograman JavaScript, Node.js ada untuk melengkapi peran JavaScript sehingga bisa juga berlaku sebagai bahasa pemrograman yang berjalan di sisi server, seperti halnya PHP, Ruby, Perl, dan sebagainya. Node.js dapat berjalan di sistem operasi Windows, Mac OS X dan Linux tanpa perlu ada perubahan kode program. Node.js memiliki pustaka server HTTP sendiri sehingga memungkinkan untuk menjalankan server web tanpa menggunakan program server web seperti Apache atau Nginx.
> ### Bagaimana Node.js Bekerja?
Berbeda dengan bahasa pemrograman sisi server pada umumnya yang bersifat blocking, Node.js bersifat non-blocking, sebagaimana halnya JavaScript bekerja. Node.js berjalan dengan basis event (event-driven). Maksud dari Blocking secara sederhana adalah, bahwa suatu kode program akan dijalankan hingga selesai, baru kemudian beralih ke kode program selanjutnya.
  > ### Kelebihan Memakai Node.js
1. Node.js menggunakan bahasa pemrograman JavaScript yang diklaim sebagai bahasa pemrograman yang paling populer dan 
   banyak dikenal oleh masyarakat luas

2. Node.js mampu menangani ribuan koneksi bersamaan dengan penggunaan resource minimum untuk setiap prosesnya

3. Node.js sangat diandalkan terutama untuk membuat aplikasi real-time

4. Node.js adalah project open source, sehingga siapapun dapat melihat struktur 
   kode dan juga dapat berkontribusi untuk pengembangannya

5. Penggunaan JavaScript di sisi server dan juga client meminimalisir ketidakcocokan antar dua sisi lingkungan 
   pemrograman, seperti terkait komunikasi data yang mana menggunakan struktur JSON yang sama di kedua sisi, validasi form 
   yang sama yang dapat dijalankan di sisi server dan client, dan sebagainya.

6. Database NoSQL seperti MongoDB dan CouchDB mendukung langsung Javascript sehingga interfacing dengan database ini akan 
   jauh lebih mudah.

7. Node.js memakai V8 yang selalu mengikuti perkembangan standar ECMAScript (nama standar resmi dari JavaScript, Namun 
   JavaScript yang lebih dikenal dalam implementasinya), sehingga tidak perlu ada kekhawatiran bahwa browser tidak 
   mendukung fitur-fitur di Node.js.

  ### Ekosistem sistem operasi windows 10
Ekosistem pada perangkat ini menggunakan Sistem Operasi Microsoft Windows 10 Home x64  untuk processornya sendiri mengunakan Intel® Core™ i5-8265U quad-core 1,6GHz TurboBoost 3,9GHz.

  ### Langkah-langkah untuk melakukan istalasi NodeJS pada sistem operasi windows10 
1. Download Node.JS Installer pada website resminya di https://nodejs.org/download/

2. Jalankan file msi yang sudah didownload.

3. Ikuti petunjuk dan User Agreement. Dan tunggu sampai installasi selesai

4. Sekarang kalian restart computer kalian agar node js dapat terinstall dengan sempurna

![image](https://user-images.githubusercontent.com/62321699/76937473-71140580-6927-11ea-9764-615c2bf6b7e6.png)

![image](https://user-images.githubusercontent.com/62321699/76937501-7d985e00-6927-11ea-9d7d-20ebfa7d0614.png)

![image](https://user-images.githubusercontent.com/62321699/76937533-89842000-6927-11ea-9f07-1bb9fc116c42.png)

![image](https://user-images.githubusercontent.com/62321699/76937564-9b65c300-6927-11ea-8107-e94cbd2b1867.png)

Untuk memastikan NodeJS sudah terinstal dengan baik dan sudah terdaftar di path (untuk Windows), buka jendela baru terminal atau cmd lalu ketikkan perintah berikut:

node -v

npm -v
![image](https://user-images.githubusercontent.com/62321699/76937096-b71c9980-6926-11ea-8861-22f923a3a069.png)


