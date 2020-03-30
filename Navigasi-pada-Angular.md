Langkah - langkah membuat Navigasi pada Angular:
1. Langkah pertama masuk kedalam folder projek "tekweb1800016049" yang sudah dibuat minggu lalu dengan CMD.
   Kemudian ketikan perintah "ng serve" agar muncul https://localhost:4200.

   ![1](https://user-images.githubusercontent.com/62318886/77914458-264ba380-72c0-11ea-82bd-25daffbd41a3.PNG)

2. Gambar dibawah ini merupakan Halaman Utama dari projek "tekweb1800016049".

  
   ![7](https://user-images.githubusercontent.com/62318886/77914838-b0940780-72c0-11ea-9ece-db878c034811.PNG)

3. Gambar dibawah ini merupakan Source Code dari Halaman Utama diatas.

   ![1 1](https://user-images.githubusercontent.com/62318886/77915573-ea194280-72c1-11ea-9f7c-981cce3ed76e.PNG)

4. Selanjutnya membuat navigasi untuk Praktikum3. Pertama membuat Component terlebih dahulu, dengan perintah 
   "ng g c pages/Praktikum3". Kemudian akan muncul beberapa file.

    ![2](https://user-images.githubusercontent.com/62318886/77918457-1d5dd080-72c6-11ea-9219-ac915cc2bb76.PNG)

5. Kemudian masuk ke file app-routing-module.ts kemudian ketikan "import { Praktikum3Component} from '-/pages
   /praktikum3.componen';
   
   ![3](https://user-images.githubusercontent.com/62318886/77918842-a2e18080-72c6-11ea-819b-5ee8620972b1.PNG)

6. Pada "counst routes" tambahkan :
   
   {path: 'Praktikum3', component: Praktikum3Component},

   ![4](https://user-images.githubusercontent.com/62318886/77919383-4f236700-72c7-11ea-87fa-3b6f832065bd.PNG)

7. Setelah itu agar Praktikum3 bisa ternavigasi kehalaman berikutnya, pada file halaman utama ditambahkan
   "routerLink = '/Praktikum3' " dan pada bagian bawah ditambahkan "<router-outlet></router-outlet> seperti
   gambar dibawah ini.

   
   ![5](https://user-images.githubusercontent.com/62318886/77919916-faccb700-72c7-11ea-99a8-36089883cddb.PNG)

8. Ini merupakan halaman utama yang mana pada Praktikum 3 sudah bisa ternavigasi ke halaman berikutnya dengan 
   munculnya tulisan " praktikum 3 works!"

  ![6](https://user-images.githubusercontent.com/62318886/77920076-3071a000-72c8-11ea-80de-1c8190cf033e.PNG)

