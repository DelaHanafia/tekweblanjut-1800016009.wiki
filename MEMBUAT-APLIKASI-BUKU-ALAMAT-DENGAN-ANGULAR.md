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




