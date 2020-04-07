**Langkah - langkah Membuat Buku Alamat dengan Angular CLI :**

**A. Melakukan Instalasi Angular Terlebih Dahulu.**

**B. Memulai Angular.**

   1. Membuat project baru Angular dengan menggunakan perintah "ng new buku-alamat1".
   2. Memasang Template, pada project ini menggunakan Material Desain sebagai framework UI. Untuk mengintegrasikan MD 
      kedalam project Angular dengan menggunakan perintah "ng add @angular/material".
       
      ![a](https://user-images.githubusercontent.com/62318886/78671792-f3ca2800-7909-11ea-95f7-2d1d086e041a.PNG)

**C. Menerapkan Template dalam Aplikasi**

    1. Memasukan modul komponen Material kedalam modul app.module.ts.

       ![b](https://user-images.githubusercontent.com/62318886/78671831-00e71700-790a-11ea-8a64-fc3e8b9aae7d.PNG)

    2. Memasukkan komponen desain pada app.component.html.
       
       ![c](https://user-images.githubusercontent.com/62318886/78671895-18be9b00-790a-11ea-8fdd-79eb0ef6dcbc.PNG)

**D. Membuat Toolbar**

    1. Menambahkan CSS pada file app.component.css seperti gambar dibawah ini:

       ![d](https://user-images.githubusercontent.com/62318886/78671945-26742080-790a-11ea-8971-c6e8ac55ae75.PNG)

    2. Gambar dibawah ini merupakan hasil dari source code diatas:

      ![e](https://user-images.githubusercontent.com/62318886/78671964-312eb580-790a-11ea-8123-4ef6f9e7dbf3.PNG)

**E. Membuat Card Daftar Alamat**

   Card Daftar Alamat ini digunakan untuk menampilkan data alamat. 

    1. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts.



    2. Kemudian membuat desain card pada app.component.html.



    3. Setelah itu menambahkan source code dibawah ini kedalam app.component.css



    4. Gambar dibawah ini tampilan pada Daftar Alamat.



**F. Membuat List Menu**

    1. Menambahkan source code dibawah ini pada app.module.ts



    2. Kemudian menambahkan juga source kode dibawah ini pada app.component.html.



    3. Dan gambar dibawah ini merupakan hasil dari list menu.


**G. Membuat Penambah Alamat**

     1. Mengimport modul MatDialog, MatForm, dan MatInput pada app.module.ts.



     2. Kemudian membuat component tambah alamat dengan menggunakan perintah "ng g c tambah-alamat1".



     3. Saat component tambah alamat dibuat, maka pada sistem Angular otomatis akan muncul kode "import { 
          TambahAlamat1Component } from './tambah-alamat/tambah-alamat.component';" dan pada declarations juga muncul 
          source code TambahAlamatComponent. 

     4. Memasukan source code entryComponent:[TambahAlamat1Component] pada @ngModule.



     5. Kemudian menambahkan source code dibawah ini kedalam tambah-alamat.component.html



     6. Menambahkan source code "import {MatDialog, MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';" 
          dan source code buatAlamat().



     7. Memanggil fungsi tambahAlamat() menggunakan perintah "(click)="tambahAlamat()"" pada file app.component.html



     8. Dan ini adalah hasil dari Tambah Alamat.



**H. Membuat Dialog Detail Alamat**

     1. Membuat component detail-alamat dengan menggunakan perintah "ng g c detail-alamat1".



     2. Menambahkan source code dibawah ini di dalam detail-alamat1.component.html



     3. Menambahkan source code "import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';" 
          dan source code detailAlamat().



     4. Memanggil fungsi detailAlamat() menggunakan perintah "(click)="detailAlamat()"" pada file app.component.html




     5. Gambar dibawah ini merupakan hasil dari Dialog Detail Alamat.



**I. Membuat Dialog Konfirmasi Hapus Data**

     1. Membuat component dialog-konfirmasi dengan menggunakan perintah "ng g c dialog-konfirmasi1".



     2. Menambahkan source code "import {DialogKonfirmasiComponent} from './dialog-konfirmasi/dialog-
        konfirmasi.component';"  dan source code konfirmasiHapus().



     3. Kemudian menambahkan source code dibawah ini di dalam detail-alamat1.component.html.



     4. Memasukan fungsi konfirmasi() kedalam dialog-konfirmasi.ts seperti dibawah ini:



     e. Gambar dibawah ini merupakan hasil dialog konfirmasi hapus data.