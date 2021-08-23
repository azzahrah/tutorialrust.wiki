Type data slice adalah tipe data pointer yang mengacu alamat ke string atau array, type data slice tidak didefinisikan secara khusus tetapi hanya mengacu ke block memory yang ada pada string atay array, sebagai contoh:

```
fn main(){
   let nama=String::from("Lilis Sugijanti");
   let data1=&nama[0..5];
   //statement diatas adalah mengambil data dari variabel nama dimulai dari index ke 0 sampai index ke 5, 5-0=5, jadi total data yang diambil adalah    sebanyak 5, sehingga data yang diambil adalah kata Lilis
   println!("data1 = {}",data1);
   
   let data2=&nama[1..10];//mengambil kata Lilis Sugi
   println!("data2 = {}",data2);
    
}
```


cara mebangbil data yang diawali dari index pertama (0) hinggal x maka penulisannya bisa seperti ini

```
  let data3=&nama[..10]; //mengabil data dari index ke 0 sampai 10, 10-0=10 charcter
  let data4=&nama[..]; //mengambil semua data
```