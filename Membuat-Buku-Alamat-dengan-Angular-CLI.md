**Langkah - langkah Membuat Buku Alamat dengan Angular CLI :**

**A. Melakukan Instalasi Angular Terlebih Dahulu.**

**B. Memulai Angular.**

   1. Membuat project baru Angular dengan menggunakan perintah "ng new buku-alamat1".
   2. Memasang Template, pada project ini menggunakan Material Desain sebagai framework UI. Untuk mengintegrasikan MD 
      kedalam project Angular dengan menggunakan perintah "ng add @angular/material".
       
      ![a](https://user-images.githubusercontent.com/62318886/78671792-f3ca2800-7909-11ea-95f7-2d1d086e041a.PNG)

**C. Menerapkan Template dalam Aplikasi**
   
   1. Memasukkan modul komponen material kedalam modul app.module.ts.

      ![b](https://user-images.githubusercontent.com/62318886/78677994-95ee0e00-7912-11ea-967e-3abd48259cc6.PNG)

   2. Memasukkaan komponen desain pada app.component.html.

      ![c](https://user-images.githubusercontent.com/62318886/78678971-d601c080-7913-11ea-94fb-209ea9021ce1.PNG)

**D. Membuat Toolbar**

   1. Menambahkan CSS pada file app.component.css seperti gambar dibawah ini.

      ![d](https://user-images.githubusercontent.com/62318886/78680400-9fc54080-7915-11ea-901b-84b76b171ae1.PNG)
   2. Gambar dibawah ini merupakan hasil dari source code diatas.

      ![e](https://user-images.githubusercontent.com/62318886/78680415-a653b800-7915-11ea-8555-5d9de30afdf9.PNG)

**E. Membuat Card Daftar Alamat**

   1. Memasukkan komponen card, list, dan icon kedalam app.module.ts.

      ![f](https://user-images.githubusercontent.com/62318886/78681076-79ec6b80-7916-11ea-9a53-539f16c15b0f.PNG)

   2. Kemudian membuat desain card pada app.component.html.

      ![g](https://user-images.githubusercontent.com/62318886/78681097-7e188900-7916-11ea-80f3-556f688fe659.PNG)

   3. Setelah itu menambahkan source code dibawah ini kedalam app.component.css.

      ![h](https://user-images.githubusercontent.com/62318886/78681109-8375d380-7916-11ea-8af4-cae20460978d.PNG)

   4. Gambar dibawah ini tampilan pada daftar alamat.
 
      ![i](https://user-images.githubusercontent.com/62318886/78681128-88d31e00-7916-11ea-9e79-28a6bffe9b9b.PNG)

**F. Membuat List Menu**

   1. Menambahkan source code dibawah ini pada app.module.ts.

      ![j](https://user-images.githubusercontent.com/62318886/78682567-59251580-7918-11ea-93aa-bef31a22e6ea.PNG)

   2. Kemudian menambahkan juga source code dibawah ini pada app.component.html.

      ![k](https://user-images.githubusercontent.com/62318886/78682570-59bdac00-7918-11ea-92ee-c19ea55c4a00.PNG)

   3. Dan gambar dibawah ini merupakan hasil dari list menu.

      ![l](https://user-images.githubusercontent.com/62318886/78682566-59251580-7918-11ea-9076-6915e3ff8733.PNG)

**G. Membuat Penambah Alamat**

   1. Mengimport module MatDialog, MatFrom, dan MatInput pada app.modul.ts.

      ![m](https://user-images.githubusercontent.com/62318886/78684091-47447200-791a-11ea-93f3-791b598d3f4e.PNG)

   2. Kemudian membuat komponen tambah alamat dengan menggunakan perintah "ng g c tambah-alamat1".

      ![n](https://user-images.githubusercontent.com/62318886/78684098-48759f00-791a-11ea-993c-4d88cad4f582.PNG)

   3. Saat komponen tambah alamat dibuat maka pada sistem angular otomatis akan muncul code "import
      {TambahAlamat1Component } from'./tambah-alamat/tambah-alamat.component';" dan pada declarations juga muncul kode 
      TambahAlamat1Component. 
   4. Memasukan source code entryComponent:[TambahAlamat1Component] pada @ngModule.

      ![o](https://user-images.githubusercontent.com/62318886/78684115-4ca1bc80-791a-11ea-8094-f561f27b6f11.PNG)

   5. Kemudian menambahkan source code dibawah ini kedalam tambah-alamat.html.

      ![p](https://user-images.githubusercontent.com/62318886/78684149-54616100-791a-11ea-97db-44a0659884d8.PNG)

   6. Menambahkan source code "import {MatDialog, MatDialog, MAT_DIALOG_DATA} from '@angular/material/dialog';"
      dan source code buatAlamat().

      ![q](https://user-images.githubusercontent.com/62318886/78684160-575c5180-791a-11ea-919e-d4318699b185.PNG)

   7. Memanggil fungsi tambahAlamat() menggunakan perintah "(click)="tambahAlamat()"" pada file app.component.html.

      ![r](https://user-images.githubusercontent.com/62318886/78684178-5e835f80-791a-11ea-92d0-39f90322ea6c.PNG)

   8. Dan ini adalah hasil dari Tambah Alamat.

      ![s](https://user-images.githubusercontent.com/62318886/78684193-63481380-791a-11ea-9920-ff6d7d6b3750.PNG)

**H. Membuat Detail Alamat**

   1. Membuat komponen detail-alamat dengan menggunakan perintah "ng g c detail-alamat1".

      ![t](https://user-images.githubusercontent.com/62318886/78736599-bc926000-7977-11ea-8f2c-69719b5f09aa.PNG)

   2. Menambahkan source code dibawah ini dalam detail-alamat1.component.html.

      ![u](https://user-images.githubusercontent.com/62318886/78686844-b7a0c280-791d-11ea-9242-c83fdf8ec680.PNG)

   3. Menambahkan source code "import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';" dan 
      source code detailAlamat().

      ![v](https://user-images.githubusercontent.com/62318886/78687575-7fe64a80-791e-11ea-9f29-fde2ab15684b.PNG)

   4. Memanggil fungsi detailAlamat() menggunakan perintah "(click)="detailAlamat"" pada file app.component.html.

      ![w](https://user-images.githubusercontent.com/62318886/78686895-c38c8480-791d-11ea-92fc-517d1a0ced5d.PNG)

   5. Gambar dibawah ini merupakan hasil dari Dialog Detail Alamat.

      ![x](https://user-images.githubusercontent.com/62318886/78686906-c7200b80-791d-11ea-986b-7376c7017717.PNG)

**I. Membuat Dialog Konfirmasi Hapus Data**

   1. Membuat komponen dialog-konfirmasi dengan menggunakan perintah " ng g c dialog-konfirmasi1"

      ![y](https://user-images.githubusercontent.com/62318886/78736668-ee0b2b80-7977-11ea-9562-afb5f4f3230e.PNG)

   2. Menambahkan source code  "import {DialogKonfirmasi1Component} from './dialog-konfimasi/dialog-konfimasi.component';" 
      dan source code konfirmasiHapus().

      ![z](https://user-images.githubusercontent.com/62318886/78687741-b1f7ac80-791e-11ea-8616-70c05cf40acd.PNG)

   3. Menambahkan source code dibawah ini dalam dialog-konfimasi1.html.

      ![z1](https://user-images.githubusercontent.com/62318886/78687753-b623ca00-791e-11ea-9f61-3d37399ca907.PNG)

   4. Memasukkan fungsi konfirmasi() kedalam dialaog-konfirmasi1.ts seperti gambar dibawah ini.

      ![z2](https://user-images.githubusercontent.com/62318886/78687765-b91eba80-791e-11ea-989d-f3f1dcf49829.PNG)
 
   5. Memanggil fungsi konfirmasiHapus().

      ![z3](https://user-images.githubusercontent.com/62318886/78689203-43b3e980-7920-11ea-9381-dd864d0ec6aa.PNG)

   6. Dan ini merupakan hasil dati konfirmasi hapus.

      ![z4](https://user-images.githubusercontent.com/62318886/78689373-76f67880-7920-11ea-9463-21eaf3d414aa.PNG)

**J. Membuat API menggunakan Codeigniter**

   1. Melakukan instalasi codeigniter, langkah pertama mengunduh file dari repositori github https://github.com/faridsurya
      /restapi_codeigniter. Kemudian mengekstrak file tersebut dan dipindah di c:xampp/htdocs dan ubah nama folder menjadi 
      rest-api. 

      ![1 1](https://user-images.githubusercontent.com/62318886/78736767-2874c880-7978-11ea-9255-8f3e2c0b9121.PNG)

      Ini merupakan isi dari folder rest-api tersebut.

      ![1 2](https://user-images.githubusercontent.com/62318886/78736898-77226280-7978-11ea-8bbd-8bf97707c853.PNG)

**K. Mengatur Koneksi HTTP Angular**

   1. Memasang modul HTTP pada app.module.ts seperti gambar dibawah ini:

      ![1](https://user-images.githubusercontent.com/62318886/78737032-cb2d4700-7978-11ea-8139-509be2b5f0d2.PNG)

   2. Membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. Dari menjalankan perintah tersebut 
      menghasilkan dua file yaitu api.service.spec.ts dan api.service.ts.

      ![2](https://user-images.githubusercontent.com/62318886/78737040-cf596480-7978-11ea-9d0c-95524d533d64.PNG)

   3. Menanmbahkan kode berikut ini kedalam file api.service.ts.

      ![3](https://user-images.githubusercontent.com/62318886/78737050-d5e7dc00-7978-11ea-91c9-358eeae0443e.PNG)

   4. Kemudian mengimport ApiService dan menambahkan kode getData() pada file app.component.ts.

      ![11](https://user-images.githubusercontent.com/62318886/78775535-9218c500-79c0-11ea-9bbf-9ec1bb33c412.PNG)

   5. Menajalankan aplikasi Angular dan memeriksa halaman console pada browser dan fokus pada bagian Network.

      ![5](https://user-images.githubusercontent.com/62318886/78737063-dda78080-7978-11ea-9ff3-5aa50db8ee3a.PNG)

**L. Menampilkan Data Server**

   1. Menyedian data pada Api, langkah pertama membuat Mysql database menggunakan phpmyadmin memulai browser alamat localhost/phpmyadmin, dan membuat database dengan nama buku-alamat1 yang didalamnya terdapat tabel alamat.

      ![6](https://user-images.githubusercontent.com/62318886/78757138-35a8ac00-79a6-11ea-813b-18b49d2ca00b.PNG)

   2. Kemudian memasukan data kedalam tabel, maka hasilnya akan seperti ini:

      ![7](https://user-images.githubusercontent.com/62318886/78757151-3a6d6000-79a6-11ea-979d-998cb29f8d27.PNG)

   3. Membuka file pada rest-api/application/config/database.php dan mengisikan buku-alamat1 pada atribut database.

      ![8](https://user-images.githubusercontent.com/62318886/78757517-d26b4980-79a6-11ea-9ea6-b8edd08fef16.PNG)

   4. Berikutnya membuka file rest-api/application/Api.php dan samakan dengan kode berikut:

      ![9](https://user-images.githubusercontent.com/62318886/78757530-d72ffd80-79a6-11ea-94fb-5c533d78d6d5.PNG)

   5. Menampilkan data pada aplikasi angular, membuka file api.service.ts dan update file sehingga menjadi seperti kode berikut:

      ![10](https://user-images.githubusercontent.com/62318886/78757538-dac38480-79a6-11ea-83d5-56a9a6dabbc3.PNG)

   6. Mengganti getData() menjadi kode dibawah ini pada file app.component.ts

      ![11](https://user-images.githubusercontent.com/62318886/78757549-df883880-79a6-11ea-9df8-dd53e8791195.PNG)

   7. Selanjutnya menjalankan aplikasi angular dan memerikas apakah data alamat tadi sudah tersedia dengan memeriksa Network pada Browser.
      ![12](https://user-images.githubusercontent.com/62318886/78757869-5fae9e00-79a7-11ea-8391-944aa32a5032.PNG)
   8. Mengupdate file app.component.html sehingga seperti kode berikut ini:

      ![13](https://user-images.githubusercontent.com/62318886/78757563-e4e58300-79a6-11ea-9a7a-98e7b816f635.PNG) 

   9. Gambar di bawah ini merupakan contoh tampilan data yang diambil dati server dan  yang disudah diperbarui otomatis.

      ![14](https://user-images.githubusercontent.com/62318886/78757571-e7e07380-79a6-11ea-93f4-3d980961c470.PNG)

**M. Menampilkan Data**
   
   1. Menyesuaiakan trigger pada tombol yang membuka dialog detail data pada app.component.html
   2. Membuka file app.component.ts dan menyesuaikan kode berikut ini:
   3. Memperbarui kode pada file detail-alamat1.ts seperti gambar berikut ini:
   4. Memyesuaikan kode berikut pada file detail-alamat1.component.html.
   5. Gambar dibawah ini merupakan hasil dari menampilkan data.

**N. Memperbarui Data**

   1. Langkah pertama, membuka file app.component.html dan menambahkan kode berikut ini:
   2. Menambahkan kode pada bagian editAlamat(data) di file app.component.ts.
   3. Menyesuaikan kode berikut pada file tambah-alamat.component.ts.
   4. Menyesuaikan kode berikut pada file app.component.ts.
   5. Ini merupakan hasil dari Memperbarui Data yang akan muncul secara otomatis.

**O. Menghapus Data**
   
   1. Menambahkan fungsi penghapus data pada app.component.ts menyesuaikan gambar berikut ini.
   2. Kemudian menambahkan perintah hapus pada tombol yang sudah dilengkapi dengan parameter id data.
   3. Gambar dibawah ini merupakan hasil dari konfirmasi hapus.