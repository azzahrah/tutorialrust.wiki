Selamat datang di tutorial bahasa pemrograman Rust
# Struktur program

```
use std::io;
fun main(){
   println!("Helo World");
}
```
diatas adalah contoh program rust, sekilas mirip bahasa pemrograman c dan c++, 
**Penjelasan**
pada baris pertama melakukan import library std::io pada contoh diatas library ini digunakan untuk mencetak text berupa println!("Helo World");
pada bari kedua, membuat function dengan keyword **fun** kemudian diikuti dengan nama fungsi 


# Mendefinisikan variabel
variabel dirust bisa bersifat bisa diubah dan tidak, silahkan lihat contoh dibawah ini

```
1. let nama =String::new();
   variabel nama tidak bisa diubah
2. let mut alamat=String::new();
  bariabel alamat bisa diubah karena ditambahi keyword mut setelah keyword let
