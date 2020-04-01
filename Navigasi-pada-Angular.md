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
   sesuai yang sudah saya tandai
