## 1.Pastikan Angular telah terinstall, kemudian buat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah: ng new buku-alamat
Akan muncul “Would you like to add Angular routing?” pilih Y/yes,
Dan muncul “Which stylesheet format would you like to use?” pilih CSS
![image](https://user-images.githubusercontent.com/62319882/79071351-75a0c380-7d05-11ea-9151-8b42aa80f72c.png)

Setelah membuat project baru pada Angular, langkah selanjutnya kita masuk ke buku-alamat dengan perintah cd buku-alamat, lalu tulis perintah ng serve
![1](https://user-images.githubusercontent.com/62319882/79071416-d3cda680-7d05-11ea-9704-bce555818c19.jpg)

Tanda proses ini berhasil muncul informasi Compiled Successfully. Buka browser dan arah kan ke localhost:4200, artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200
![2](https://user-images.githubusercontent.com/62319882/79071455-04154500-7d06-11ea-91bb-7dd345d9ca5f.jpg)

Pastikan isi folder buku-alamat seperti ini :
![3](https://user-images.githubusercontent.com/62319882/79071477-23ac6d80-7d06-11ea-876b-f66bcdd7ea2f.jpg)


## 2. Memasang Template.
Material desain dapat diakses melalui http://material.angular.io. Untuk memasukkan ke dalam project Angular tulis perintah ng add @angular/material
![4](https://user-images.githubusercontent.com/62319882/79071516-57879300-7d06-11ea-8e5a-8c7e2c554048.jpg)

Menerapkan Template ke dalam Aplikasi, dengan langkah :
a. Masuk ke modul komponen Material Desain ke dalam modul app.module.ts
![5](https://user-images.githubusercontent.com/62319882/79071545-91f13000-7d06-11ea-95e8-ce5f70db8bd5.png)

b.Memasukkan komponen desain pada app.component.html, hapus semua isi didalam app.component.html kemudian isikan dengan komponen seperti dibawah ini :
![6](https://user-images.githubusercontent.com/62319882/79071549-974e7a80-7d06-11ea-8cd1-76ab30334a26.png)

## 3. Membuat toolbar.
Untuk membuatnya kita masuk komponen CSS pada file app.component.css dengan kode :
![7](https://user-images.githubusercontent.com/62319882/79071553-9c132e80-7d06-11ea-8ed8-65348d4a6e4c.png)

Selanjutnya untuk komponen Button pada app.module.ts seperti dibawah ini :
![8](https://user-images.githubusercontent.com/62319882/79071633-ff04c580-7d06-11ea-9b62-aebfded2b1cb.png)

Selanjutnya masuk ke app.component.html didalam Toolbar
![9](https://user-images.githubusercontent.com/62319882/79071635-0330e300-7d07-11ea-88a6-491ca45e6010.png)

## 4.Membuat card daftar alamat.
Dalam membuat card daftar alamat komponen yang digunakan adalah card,list,icon,dan button. Pertama, kita masuk kedalam app.module.ts
Tambahkan :
![10](https://user-images.githubusercontent.com/62319882/79071667-2cea0a00-7d07-11ea-9db2-a94f971b5baf.png)
![11](https://user-images.githubusercontent.com/62319882/79071672-2fe4fa80-7d07-11ea-90ee-608003fb3a65.png)

Selanjutnya untuk membuat desain card pada app.component.html, Gambar pada matListAvatar mengarah pada folder src/assets. Maka dari itu perlu menambahkan gambar dan beri nama avatar.png agar gambar dapat muncul sebagai avatar pada list yang dibuat
![12](https://user-images.githubusercontent.com/62319882/79071717-628ef300-7d07-11ea-91ef-034fc2563081.png)

Kemudian masuk pada app.component.css untuk membuat tampilan card memiliki batas 100px dikanan dan kiri serta batas 50px diatas dan bawah
![13](https://user-images.githubusercontent.com/62319882/79071720-6589e380-7d07-11ea-999b-0fc339a1aba5.png)

Hasil akan muncul seperti ini di localhost:4200
![14](https://user-images.githubusercontent.com/62319882/79071744-894d2980-7d07-11ea-8714-9d12ded4ba03.png)

## 5. Membuat List Menu.
Daftar menu yang akan dibuat adalah DETAIL,EDIT,dan DELETE
Pada app.module.ts tambahkan :
![15](https://user-images.githubusercontent.com/62319882/79071785-c9aca780-7d07-11ea-906d-4233dcd0ae1f.png)

![16](https://user-images.githubusercontent.com/62319882/79071787-cca79800-7d07-11ea-8d10-448ec305a7ca.png)

Pada app.component.html tambahkan:
![17](https://user-images.githubusercontent.com/62319882/79071792-d0d3b580-7d07-11ea-8c4b-e3eba709d0ef.png)

Hasil akan muncul seperti ini di localhost:4200
![18](https://user-images.githubusercontent.com/62319882/79071796-d6310000-7d07-11ea-8d8b-6660c67faded.png)

## 6. Dialog Penambahan Alamat.
Dalam aplikasi menggunakan MatDialog untuk menambahkan data baru. Untuk menambahkan dialog langkahnya :
a. Menambahkan modul MatDialog,MatFormField, dan MatInput pada app.module.ts
![19](https://user-images.githubusercontent.com/62319882/79071901-50fa1b00-7d08-11ea-8df1-100a2c228ee1.png)

![20](https://user-images.githubusercontent.com/62319882/79071903-535c7500-7d08-11ea-8ed3-16a93a4e7d81.png)

Selanjutnya membuat Component baru untuk membuat desain dialog, melalui cmd tulis perintah : ng generate component tambah-alamat

![21](https://user-images.githubusercontent.com/62319882/79071906-57889280-7d08-11ea-9228-ff4f79ac0849.jpg)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts, kode baru tersebut adalah :
![22](https://user-images.githubusercontent.com/62319882/79072061-2fe5fa00-7d09-11ea-9534-7c0d0530a454.png)

![23](https://user-images.githubusercontent.com/62319882/79072064-32e0ea80-7d09-11ea-8e0d-9f4255f2fee9.png)

Karena komponen baru tersebut akan tampil sebagai Dialog maka perlu menambahkan komponen atribut EntryComponents yang ada di app.module.ts
![24](https://user-images.githubusercontent.com/62319882/79072068-36747180-7d09-11ea-8f43-0033ed9055f8.png)

b. Membuat desain HTML baru untuk tambah alamat baru. Pada file tambah-alamat.component.html  dibuatkan kode HTML seperti ini :
![25](https://user-images.githubusercontent.com/62319882/79072120-83f0de80-7d09-11ea-94f3-14348d7cfd1a.png)
![26](https://user-images.githubusercontent.com/62319882/79072122-86ebcf00-7d09-11ea-9d8d-3b4d6221717e.png)

c. Menambahkan perintah untuk menampilkan dialog pada app.component.ts
![27](https://user-images.githubusercontent.com/62319882/79072125-8a7f5600-7d09-11ea-82b5-6ed06f10cee2.png)
![28](https://user-images.githubusercontent.com/62319882/79072128-8eab7380-7d09-11ea-86e2-720bfac9f202.png)

d. Selanjutnya masuk ke file app.component.html. Tambahkan perintah ![29](https://user-images.githubusercontent.com/62319882/79072182-d3cfa580-7d09-11ea-8209-f401860d9bfc.png)
seperti dibawah ini : 
![30](https://user-images.githubusercontent.com/62319882/79072189-d7632c80-7d09-11ea-96e9-b2463f89f9f6.png)

Hasilnya sebagai berikut:
![31](https://user-images.githubusercontent.com/62319882/79072205-f497fb00-7d09-11ea-8034-8af46bd39b35.png)

## 7. Dialog Detail Alamat.Buat komponen baru dengan menuliskan perintah di cmd : ng generate component detail-alamat, dan pastikan file detail-alamat sudah di berhasil dibuat
a. Lalu, tambah kode HTML di detail-alamat.component.html
![32](https://user-images.githubusercontent.com/62319882/79072311-9ae40080-7d0a-11ea-802e-c1eef151b51a.png)

b. Tambahkan pula komponen DetailAlamatComponent pada EntryComponents dalam app.module.ts
![33](https://user-images.githubusercontent.com/62319882/79072316-9e778780-7d0a-11ea-954e-be164852d6cd.png)
![34](https://user-images.githubusercontent.com/62319882/79072320-a20b0e80-7d0a-11ea-9c8a-b2d4e18145b8.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu
![35](https://user-images.githubusercontent.com/62319882/79072324-a6372c00-7d0a-11ea-8c66-f17b1a685ea0.png)

Hasilnya seperti ini :
![36](https://user-images.githubusercontent.com/62319882/79072326-a9321c80-7d0a-11ea-9ec6-9976259b330b.png)

c. Membuat Dialog Konfirmasi Hapus Data.Buat kmoponen dialog-konfirmasi menggunakan perintah berikut ini di cmd : ng g c dialog-konfirmasi
Kemudian tambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts
![37](https://user-images.githubusercontent.com/62319882/79072393-00d08800-7d0b-11ea-85ce-498e01a124b0.png)
![38](https://user-images.githubusercontent.com/62319882/79072397-04640f00-7d0b-11ea-9b9c-0ea8e54dc2d9.png)
![39](https://user-images.githubusercontent.com/62319882/79072399-07f79600-7d0b-11ea-892d-91f5b67affbb.png)

Lalu tambahkan komponen Dialog-KonfirmasiComponents pada app.component.ts
![40](https://user-images.githubusercontent.com/62319882/79072449-442af680-7d0b-11ea-90ea-6fd857da44eb.png)
![41](https://user-images.githubusercontent.com/62319882/79072450-48571400-7d0b-11ea-8428-66fd7af4422e.png)

Dan tambahkan kode HTML dialog-konfirmasi.html  sebagai berikut :
![42](https://user-images.githubusercontent.com/62319882/79072454-4b520480-7d0b-11ea-8240-0ec53b8c3d96.png)

Dan menambahkan fungsi konfirmasi()
 Pada dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya,Hapus!
![43](https://user-images.githubusercontent.com/62319882/79072508-83f1de00-7d0b-11ea-9e93-489034a5d6e2.png)

Hasilnya sebagai berikut :
![44](https://user-images.githubusercontent.com/62319882/79072509-86ecce80-7d0b-11ea-9184-2b54e3a3ed39.png)

## 8. Membuat API menggunakan Codeigniter.
Download file API dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP.Ubah nama folder menjadi rest-api. Dan pastikan isi folder rest-api sebagai berikut :
![45](https://user-images.githubusercontent.com/62319882/79072553-c7e4e300-7d0b-11ea-8bc5-8f31c8b246e4.png)

## 9. Mengatur Koneksi HTPP Angular.
a. Pertama, perlu memasang modul HTTP pada app.module.ts seperti ini :
![46](https://user-images.githubusercontent.com/62319882/79072578-f793eb00-7d0b-11ea-9fb2-9180f0edcd16.png)
![47](https://user-images.githubusercontent.com/62319882/79072580-fb277200-7d0b-11ea-9f77-11a7a192fcf6.png)

b. Kemudian membuat api.service.ts dengan menjalankan perintah berikut di cmd :
![48](https://user-images.githubusercontent.com/62319882/79072585-037fad00-7d0c-11ea-8e74-0b036e6ce716.jpg)

c. Lalu tambahkan kode berikut ini pada file api.service.ts
![49](https://user-images.githubusercontent.com/62319882/79072676-7b4dd780-7d0c-11ea-9de9-43a364fa2fd4.png)

Setelah itu membuat fungsi pada ap.service.ts seperti ini:
![50](https://user-images.githubusercontent.com/62319882/79072677-7f79f500-7d0c-11ea-8b87-e44aa3e75cc2.png)

d. Lalu memanggil data pada server melalui komponen app.component.ts, tambahkan:
![51](https://user-images.githubusercontent.com/62319882/79072726-be0faf80-7d0c-11ea-9f69-7454acc9998d.png)

Jalankan aplikasi Angular dan periksa halaman console pada browser. Perhatikan pada bagian Network->Status atau localhost/rest-api/index.php/api/status
![52](https://user-images.githubusercontent.com/62319882/79072728-c23bcd00-7d0c-11ea-9c12-f249f8fe39b9.jpg)

Gambar diatas menunjukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik.

## 10. Menampilkan Data Server.
a. Pertama, membuat Mysql database pada aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin.Buatlah database baru dengan nama buku_alamat
![53](https://user-images.githubusercontent.com/62319882/79113601-71c77c80-7dab-11ea-829f-1576f6f307c6.jpg)

Buatlah data sample dengan mengeksekusi kode sql berikut:
![54](https://user-images.githubusercontent.com/62319882/79113606-755b0380-7dab-11ea-9fa3-16150422a6dc.jpg)

b. Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter.Buka file aplication/config/database.php dan isikan buku_alamat pada atribut database
![55](https://user-images.githubusercontent.com/62319882/79113613-78ee8a80-7dab-11ea-9f3c-a60a38b661f8.png)

## 11. Menampilkan Data pada Aplikasi Angular
a. Pertama, update file api.service.ts sehingga menjadi seperti kode :
![56](https://user-images.githubusercontent.com/62319882/79113771-daaef480-7dab-11ea-88fc-5a30c1beba4e.png)

b. Kedua, update file app.components.ts
![57](https://user-images.githubusercontent.com/62319882/79113776-dda9e500-7dab-11ea-9906-b11a65322fcd.png)

c. Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tersedia dengan memeriksa Network pada Browser
![58](https://user-images.githubusercontent.com/62319882/79113782-e1d60280-7dab-11ea-846b-eb471e9a0f62.jpg)

d. Ketiga update file app.component.html sehingga seperti :
![59](https://user-images.githubusercontent.com/62319882/79113929-2c577f00-7dac-11ea-9032-430bfd4dd9c2.png)

## 12. Menambah Data Baru.
a. Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti :
![60](https://user-images.githubusercontent.com/62319882/79113936-311c3300-7dac-11ea-9d6b-44cd28b7e6c3.png)

b. Kedua, buka file tambah-alamat.components.ts.Sesuaikan kode terhadap penambahan kode 
![61](https://user-images.githubusercontent.com/62319882/79113948-35e0e700-7dac-11ea-8ae7-8ec55b2d7454.png)

c. Ketiga, buka file tambah-alamat.component.html dan sesuaikan kode berikut:
![62](https://user-images.githubusercontent.com/62319882/79114018-66c11c00-7dac-11ea-995c-a28d4c91463c.png)
![63](https://user-images.githubusercontent.com/62319882/79114028-6aed3980-7dac-11ea-8b6d-571c5d3d1874.png)

d. Keempat, tambahkan modul Form pada app.module.ts.Buka file tersebut dan sesuaikan kode :
![64](https://user-images.githubusercontent.com/62319882/79114080-91ab7000-7dac-11ea-9666-73268d1a9ded.png)
![65](https://user-images.githubusercontent.com/62319882/79114085-94a66080-7dac-11ea-83fa-e5c31ba13130.png)

## 13. Membuat List Daftar Alamat Otomatis Diperbarui
Buka file app.component.ts dan sesuaikan kode menjadi :
![66](https://user-images.githubusercontent.com/62319882/79114192-d931fc00-7dac-11ea-87f1-4b2a72711b50.png)

## 14. Menambahkan Data Baru
a. Pertama, buka kembali file api.service.ts dan sesuaikan kode hingga menjadi seperti ini :
![67](https://user-images.githubusercontent.com/62319882/79114195-dc2cec80-7dac-11ea-9e8f-f12c14408f33.png)

b. Kedua, buka file tambah-alamat.componen.ts sesuaikan kode terhadap penambahan kode berikut:
![68](https://user-images.githubusercontent.com/62319882/79114203-dfc07380-7dac-11ea-9a81-6afbe99b747e.png)

c. Ketiga, buka file tambah-alamat.component.html dan sesuaikan hingga kode menjadi :
![69](https://user-images.githubusercontent.com/62319882/79114265-0bdbf480-7dad-11ea-9c84-63e952a62fd1.png)
![70](https://user-images.githubusercontent.com/62319882/79114274-11393f00-7dad-11ea-9ac1-fe9b28b755d8.png)

d. Keempat, tambahkan modul Form pada app.module.ts.Buka file tersebut dan tambahkan :
![71](https://user-images.githubusercontent.com/62319882/79114332-37f77580-7dad-11ea-8477-b063fb81cad2.png)
![72](https://user-images.githubusercontent.com/62319882/79114335-3af26600-7dad-11ea-8616-08adfd9b1aaa.png)

e. Kelima, buka aplikasi app.component.ts tambahkan kode komponen buatAlamat()
![73](https://user-images.githubusercontent.com/62319882/79114519-af2d0980-7dad-11ea-8a43-c5c7fe5193d2.png)

## 15. Menampilkan Data
a. Pertama, sesuaikan trigger pada tombol yang membuka dialog detail pada file app.component.html
![74](https://user-images.githubusercontent.com/62319882/79114527-b2c09080-7dad-11ea-9294-35ad3c343141.png)

b. Kedua, buka file app.component.ts sesuaikan kode dengan kode:
![75](https://user-images.githubusercontent.com/62319882/79114534-b5bb8100-7dad-11ea-9151-29a71f762fa7.png)

c. Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi :
![76](https://user-images.githubusercontent.com/62319882/79114644-fd420d00-7dad-11ea-96d6-a3b9a967d7b4.png)

d. Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi :
![77](https://user-images.githubusercontent.com/62319882/79114649-00d59400-7dae-11ea-9996-357bd9be2418.png)

## 16. Memperbarui Data
a. Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog dilengkapi dengan parameter item (editAlamat(item)
![78](https://user-images.githubusercontent.com/62319882/79114783-5f027700-7dae-11ea-9f98-553d80873902.png)

b. Kedua, sesuikan kode app.components.ts sehingga fungsi untuk menampilkan dialog fofmulir menjadi seperti ini :
![79](https://user-images.githubusercontent.com/62319882/79114790-6295fe00-7dae-11ea-831a-32241f172c6c.png)

c. Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti:
![80](https://user-images.githubusercontent.com/62319882/79114796-66298500-7dae-11ea-9292-1d339711f582.png)

d. Sesuaikan kode app.component.ts menjadi seperti :
![81](https://user-images.githubusercontent.com/62319882/79114803-69247580-7dae-11ea-8030-c9395d7bd491.png)

## 17. Menghapus Data
Untuk menambahkan fungsi penghapus data, perlu melalukan modifikasi pada app.component.ts sesuaikan kode sehingga menjadi:
![82](https://user-images.githubusercontent.com/62319882/79114987-e7811780-7dae-11ea-956b-001b06391548.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan parameter id data :
![83](https://user-images.githubusercontent.com/62319882/79114994-ea7c0800-7dae-11ea-8fdc-858dfe3a9f00.png)

## 18. Mendistibusikan Aplikasi ke Website
Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut di cmd ng build –base-href ./
Perintah tersebut akan menciptakan folder dist pada proyek angular. Folder tersebut pindahkan ke htdocs dan ubah nama menjadi buku-alamat. Dan pastikan isi folder sebagai berikut :
![84](https://user-images.githubusercontent.com/62319882/79115002-ed76f880-7dae-11ea-9e54-6da6f4220f74.png)

Jika sudah akses melalui browser dengan alamat localhost/buku-alamat
![85](https://user-images.githubusercontent.com/62319882/79115080-1dbe9700-7daf-11ea-9bbe-3d106f34b638.png)

## Eror yang di temukan
1. Pada saat pembuatan detail-alamat, terjadi eror
![86](https://user-images.githubusercontent.com/62319882/79115223-7d1ca700-7daf-11ea-92a6-ba647461ca35.jpg)
Setelah di cek ternyata penempatan sintaks ada yang salah

2. Alert Ya,Hapus! Pada menu DELETE tidak muncul ternyata harus ditambah kode HTML lagi seperti pada app.component.html
![87](https://user-images.githubusercontent.com/62319882/79115229-8148c480-7daf-11ea-9726-453625931fab.jpg)

3. Pada saat pembuatan database muncul eror
![88](https://user-images.githubusercontent.com/62319882/79115234-8574e200-7daf-11ea-8f94-e373d263c187.jpg)
Ternyata gara-gara di awal pembuatan database saya salah memberikan nama tabel kemudian saya buat database ulang dengan isi yg sama, namun malah muncul eror ternyata jika ada kesamaan isi id pada database tidak dapat diinput/akan muncul eror seperti gambar diatas, Atasi eror tersebut dengan DROP database lama.