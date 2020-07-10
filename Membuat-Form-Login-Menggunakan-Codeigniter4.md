Welcome to the FormLogin_Codeigniter4 wiki!
Pertama mendownload codeigniter 4 melalui link github.com/codeigniter4/framework/releases/tag.v4.0.3 seperti dibawah ini 
![1](https://user-images.githubusercontent.com/62319630/86529892-8add5680-bede-11ea-8b38-4dbd0f836410.JPG)
Kemudian ekstrak file tersebut lalu masukan ke xampp/htdocs rename dengan loginc4, seperti dibawah ini
![2](https://user-images.githubusercontent.com/62319630/86529894-8c0e8380-bede-11ea-8073-b0b88169a9b3.JPG)
Selanjutnya mengecek codeigniter apakah sudah terinstal ketikan pada cmd seperti berikut 
![3](https://user-images.githubusercontent.com/62319630/86529895-8ca71a00-bede-11ea-8a44-405f5670a828.JPG)
Lalu cek pada browser dengan link localhost:8080 
![4](https://user-images.githubusercontent.com/62319630/86529896-8d3fb080-bede-11ea-9896-b5ebf8480f02.JPG)
Kemudian membuat database pada phpadmin , membuat database dengan nama codeigniter dan tabel dengan nama user.
Tabel berisikan id sebagai primary key, email, password, firstname, lastname, create_at, dan update_at 
![5](https://user-images.githubusercontent.com/62319630/86529897-8e70dd80-bede-11ea-96c5-701a9a13285e.JPG)
Lalu membuka file app/config/app.php  ubah menjadi public $baseurl=’http://localhost/login/public/’; dan ubah menjadi public $indexpage =’’; seperti berikut
![6](https://user-images.githubusercontent.com/62319630/86529899-8f097400-bede-11ea-80c8-165681d4c586.JPG)
Selanjutnya membuka file app/config/database.php pada public $default , database isi dengan codeigniter yang telah kita buat pada mysql tadi
![7](https://user-images.githubusercontent.com/62319630/86529900-8fa20a80-bede-11ea-9968-5e7650bdeb06.JPG)
Kemudian file env ubah menjadi .env dan pada baris ke-17 hapus # dan ubah menjadi ci_environment = development , seperti berikut 
![8](https://user-images.githubusercontent.com/62319630/86529901-903aa100-bede-11ea-8d98-bc8ca15a8447.JPG)
Lalu membuat file login.php pada folder app/views dengan struktur seperti dibawah ini
![9](https://user-images.githubusercontent.com/62319630/86529902-916bce00-bede-11ea-8107-2c744f52b5fe.JPG)
Lalu membuat file footer.php pada folder app/views/templates seperti struktur berikut
![10](https://user-images.githubusercontent.com/62319630/86529903-92046480-bede-11ea-9e24-814af4090999.JPG) 
Kemudian membuat file header.php pada folder app/views/templates seperti struktur berikut
![11](https://user-images.githubusercontent.com/62319630/86529904-929cfb00-bede-11ea-8de6-28f2f8eb7015.JPG)
Kemudian membuat file wrapper.php pada folder app/views/templates dengan struktur berikut
![12](https://user-images.githubusercontent.com/62319630/86529905-93359180-bede-11ea-9021-4e0bb07d1357.JPG)
Selanjutnya membuat file content.php pada folder app/views/templates seperti struktur berikut
![13](https://user-images.githubusercontent.com/62319630/86529907-93ce2800-bede-11ea-9c7b-ad24e5506b39.JPG)
Kemudian membuat file user.php pada folder app/controllers seperti struktur berikut
![14](https://user-images.githubusercontent.com/62319630/86529909-9466be80-bede-11ea-9927-a6a4390bdc92.JPG)
Selanjutnya membuka file routers.php pada folder app/config  pada baris ke-19 ubah $router -> setdefaultcontroller(‘user’) dan ubah $routers ->get(‘/’, ‘user::index); 
![15](https://user-images.githubusercontent.com/62319630/86529910-94ff5500-bede-11ea-82ca-fdaad17ed533.JPG)
Selanjutnya membuat file register.php pada folder app/views dengan struktur berikut
![16](https://user-images.githubusercontent.com/62319630/86529911-9597eb80-bede-11ea-8bc6-119398399a8b.JPG)
![17](https://user-images.githubusercontent.com/62319630/86529912-96c91880-bede-11ea-820e-532464f4afd8.JPG)
Kemudian pada file user.php membuat function register() dan function regis() seperti struktur berikut
![18](https://user-images.githubusercontent.com/62319630/86529913-9761af00-bede-11ea-9c7b-9c7bfc8ec1a2.JPG)
Selanjutnya membuat function login pada file user.php seperti struktur berikut
![19](https://user-images.githubusercontent.com/62319630/86529914-97fa4580-bede-11ea-93bf-e5274b6a4db9.JPG)
Kemudian menambahkan kode pada file login.php seperti struktur berikut 
![20](https://user-images.githubusercontent.com/62319630/86529915-9892dc00-bede-11ea-8560-79e13019377f.JPG) 
Selanjutnya membuat file m_user pada folder app/models seperti struktur berikut
![21](https://user-images.githubusercontent.com/62319630/86529916-99c40900-bede-11ea-9181-21c014afa142.JPG)
Kemudian membuat file koneksi.php diluar folder untuk mengoneksikan data kedalam mysql dengan kode seperti berikut
![22](https://user-images.githubusercontent.com/62319630/86529917-9a5c9f80-bede-11ea-9fca-3180ae078f68.JPG) 
Selanjutnya membuka browser dengan alamat localhost/loginc4/public/register
Berikut adalah tampilan register
![23](https://user-images.githubusercontent.com/62319630/86529920-9af53600-bede-11ea-81d1-f01f779a1c1b.JPG) 
Dan juga membuka browser dengan alamat localhost/loginc4/public/user
Berikut adalah tampilan login
![24](https://user-images.githubusercontent.com/62319630/86529923-9c266300-bede-11ea-9d34-c0f2b342e231.JPG)
berikut adalah tampilan jika saat melakukan login salah, maka akan muncul alert peringatan
![26](https://user-images.githubusercontent.com/62319630/87110025-46600b00-c290-11ea-86bc-18fa65f3dd95.JPG)
berikut adalah tampilan jika melakukan login benar, akan menuju ke halamanan berhasil.html
![27](https://user-images.githubusercontent.com/62319630/87110031-48c26500-c290-11ea-8ff0-23c89e4a4d33.JPG)

