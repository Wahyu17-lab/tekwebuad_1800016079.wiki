Pada praktikum kali ini membahas mengenai Navigasi angular pada windows.
1. Membuat Halaman baru
2. Navigasi yang mengarahkan ke halaman baru tersebut , dan kembali ke halaman sebelumnya.

Adapun langkah langkah yang dilakukan sebagai berikut :

1. Kita cari folder projek kita , lalu klik kanan > gitbash lalu maskkan perintah (ng g component pages/praktikum3). Dapat 
   dilihat sebagai gambar sebagai berikut :
    ![prak3 a](https://user-images.githubusercontent.com/62318181/78127230-fb875980-743d-11ea-87e9-a0dda2b98f23.JPG)

2. Setelah berhasil kita buat , kemudian kita cek apakah hasilnya telah sesuai apa belum seperti dibawah ini:
   ![prak 3 b](https://user-images.githubusercontent.com/62318181/78127516-7fd9dc80-743e-11ea-86e3-2d1c804a33c4.JPG)
   ![prak3 c](https://user-images.githubusercontent.com/62318181/78127694-d2b39400-743e-11ea-93c1-5c3915703802.JPG)
   
3. Lalu masuk ke  bagian (app-routing.module.ts).Kemudian kita membuat path baru dengan nama path 'praktikum3' dan 
   component: Praktikum3Component. lalu import seperti gambar dibawah ini.
   ![prak 3 d](https://user-images.githubusercontent.com/62318181/78127997-5b323480-743f-11ea-909c-a9dc0a3a102e.JPG)

4. Lalu kita membuka bagian (app.module.ts) untuk dapat melihat import dan declarations yang kita buat.
   ![prak 3 e](https://user-images.githubusercontent.com/62318181/78128255-cd0a7e00-743f-11ea-8161-5bb614362955.JPG)

5. Kita buka pada bagian (halaman-utama.html) disini kita membuat bagian yang akan kita bikin link. contoh dibawah ini 
   ![prak 3 f](https://user-images.githubusercontent.com/62318181/78128490-3b4f4080-7440-11ea-896d-4c7d49d401a8.JPG)

6. kemudian masuk pada bagian ini tapi masih sama pada langkah sebelumnya hanya saja disini kita menambahkan untuk 
   mengatur tata letak bagian.seperti di bawah ini :
   ![prak 3 f](https://user-images.githubusercontent.com/62318181/78128490-3b4f4080-7440-11ea-896d-4c7d49d401a8.JPG)

7. Pada praktikum3.html ,pada bagian ini terdapat isi dari sebuah link praktikumnya yang dapat di edit.
   ![prak 3 h](https://user-images.githubusercontent.com/62318181/78129114-448cdd00-7441-11ea-9ad7-6be1c1fa9580.JPG)

8. Kemudian setelah semua selesai , masuk cmd lalu cari posisi file projek kemudian masukkan perintah (ng serve).
   ![prak 3 i](https://user-images.githubusercontent.com/62318181/78129325-9d5c7580-7441-11ea-94a5-8b52f6c6fb0a.JPG)

9. Kemudian open new tab pada browser lalu search localhost: 4200 untuk melihat hasil terbaru projek yang kita buat 👍 
   ![praktikum 3i](https://user-images.githubusercontent.com/62318181/78129575-047a2a00-7442-11ea-9c5c-b62e29791c0c.JPG)

10. kemudian setelah selesai , update file projek kalian yang di repository dengan cara di bawah ini:
    ![prak 3 j](https://user-images.githubusercontent.com/62318181/78134700-c03f5780-744a-11ea-83d6-27f7e904b52e.JPG)

11. setelah berhasil maka hasilnya akan seperti dibawah ini : 
    ![prak 3 k](https://user-images.githubusercontent.com/62318181/78134816-ed8c0580-744a-11ea-8a33-80ecf320d5ca.JPG)

