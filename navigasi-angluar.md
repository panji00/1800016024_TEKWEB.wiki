Navigasi dan routing
Pada Praktikum hari ini kita membuat halaman Navigation dan Routes agar dapat berpindah atau redirect ke halaman lain. 
1. langkah pertama kita menampilkan tampilan Halaman-utama.html yang pada pertemuan kemarin, lalu menambahkan page pada Halaman-utama.html dengan menambah Home, kelasteori dan praktikum3
![1](https://user-images.githubusercontent.com/62321290/78118849-c70da080-7431-11ea-875e-419748edc3c5.png)
2. lalu membuka file project pada minggu lalu kita buat lalu, kemudian membuat folder baru tersebut yang ingin kita buat
![2](https://user-images.githubusercontent.com/62321290/78119504-bf9ac700-7432-11ea-8d39-48543cc8529b.png)
![3](https://user-images.githubusercontent.com/62321290/78119757-1902f600-7433-11ea-9725-4ed7a82d9bee.png)
3. buka sublime lalu buka app.module.ts lalu copy bagian import yang nanti kita ekspor pada bagian Routing
![4](https://user-images.githubusercontent.com/62321290/78140804-c6d2cc80-7454-11ea-8f3f-5e46bd6486a6.png)
4. kemudian buka app-routing.module.ts kemudian paste import dari app.module.ts beserta tambahan untuk path
path:'home', Component: HomeComponent
![5](https://user-images.githubusercontent.com/62321290/78140817-cafeea00-7454-11ea-871f-896c468f5854.png)
5. setelah itu buka file Halaman-utama.html, lalu hubungkan dengan file home, teori-kelas dan praktikum3 
![6](https://user-images.githubusercontent.com/62321290/78140823-ce927100-7454-11ea-9d08-d4d60749e3cd.png)
6. kemudian lihat hasilnya pada browser pada localhot:4200
![3](https://user-images.githubusercontent.com/62321290/78140841-d2be8e80-7454-11ea-8bf8-28354e656595.png)

