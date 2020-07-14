Pertama membuat file User_login.php pada folder app/controllers dengan struktur seperti berikut
Dengan Membuat function save(), function update() dan function delete()
![1](https://user-images.githubusercontent.com/62319630/87379667-00ba7f80-c5bb-11ea-9073-8dccc5f24af9.JPG)
![2](https://user-images.githubusercontent.com/62319630/87379673-03b57000-c5bb-11ea-82e7-331381973c0b.JPG)
 
Kemudian menambahkan juga komentar kode seperti pada file User_login.php yang berisi struktur seperti berikut
![3](https://user-images.githubusercontent.com/62319630/87379676-044e0680-c5bb-11ea-913c-6e5f16482b6d.JPG)
![4](https://user-images.githubusercontent.com/62319630/87379678-057f3380-c5bb-11ea-9df9-fe99ca0415bb.JPG)

Selanjutnya membuat file User_model.php pada folder app/models seperti struktur berikut
Dimana data diambil dari tabel user yang ada pada mysql.
Membuat fungsi updateuser untuk mengupdate data ke database, membuat fungsi saveuser untuk menyimpan data ke database, membuat fungsi deleteuser untuk menghapus user berdasarkan id  ke database
![5](https://user-images.githubusercontent.com/62319630/87379680-0617ca00-c5bb-11ea-8dfd-8c7b2a3066ed.JPG)
Kemudian  menambahkan juga komentar kode seperti pada file User_model.php yang berisi struktur seperti berikut
![6](https://user-images.githubusercontent.com/62319630/87379682-06b06080-c5bb-11ea-8b2f-f55747763d9e.JPG)

Selanjutnya membuat file User_view.php pada folder app/views seperti struktur berikut
![7](https://user-images.githubusercontent.com/62319630/87379688-087a2400-c5bb-11ea-8876-a3a8e5d3cdeb.JPG)
![8](https://user-images.githubusercontent.com/62319630/87379691-09ab5100-c5bb-11ea-838b-94474e79184f.JPG)
![9](https://user-images.githubusercontent.com/62319630/87379694-0a43e780-c5bb-11ea-9837-3759e8f3c086.JPG)
![10](https://user-images.githubusercontent.com/62319630/87379697-0c0dab00-c5bb-11ea-97b1-d84d4190e101.JPG)
![11](https://user-images.githubusercontent.com/62319630/87379699-0d3ed800-c5bb-11ea-906d-4e2b28f25c1c.JPG)
![12](https://user-images.githubusercontent.com/62319630/87379704-0e700500-c5bb-11ea-91e9-197ce8a74c86.JPG)
![13](https://user-images.githubusercontent.com/62319630/87379707-0f089b80-c5bb-11ea-8dc6-9644c3b96c0d.JPG)

Selanjutnya pada file login.php yang berada pada folder app/views ubah seperti berikut untuk pemanggilan ke halaman add users
 ![14](https://user-images.githubusercontent.com/62319630/87379709-0fa13200-c5bb-11ea-8fa8-b17641c1114f.JPG)
 
Berikut adalah alur program
Pertama masuk ke halaman register terlebih dahulu
![15](https://user-images.githubusercontent.com/62319630/87379713-116af580-c5bb-11ea-8f7c-d402160f19b4.JPG)
Kemudian setelah register selesai akan mengarah ke halaman login seperti berikut
![16](https://user-images.githubusercontent.com/62319630/87379716-129c2280-c5bb-11ea-8035-8ebbaacfa7fd.JPG) 
Setelah login berhasil akan mengarah ke halaman tampilan daftar users seperti berikut
![17](https://user-images.githubusercontent.com/62319630/87379720-1465e600-c5bb-11ea-803f-1a8992f72df5.JPG) 
Berikut adalah tampilan add users ketika di klik
![18](https://user-images.githubusercontent.com/62319630/87379724-15971300-c5bb-11ea-9608-02e6c30f04f7.JPG) 
Berikut adalah tampilan edit ketika salah satu users ingin di edit
![19](https://user-images.githubusercontent.com/62319630/87379727-162fa980-c5bb-11ea-805c-13bc050b9143.JPG) 
Berikut adalah tampilan hapus ketika salah satu users ingin di hapus akan muncul alert peringatan
![20](https://user-images.githubusercontent.com/62319630/87379728-16c84000-c5bb-11ea-85b6-15630f5e7746.JPG) 
Berikut adalah tampilan ketika sudah menambah user
dimana tombol logout ketika diklik akan mengarah ke halaman awal login
![21](https://user-images.githubusercontent.com/62319630/87379731-17f96d00-c5bb-11ea-9334-3af87f19613d.JPG) 
Berikut adalah data users yang secara otomatis akan tersimpan di mysql
![22](https://user-images.githubusercontent.com/62319630/87379733-18920380-c5bb-11ea-98a6-c6c23e0fc50d.JPG)
