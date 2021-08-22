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


 Mendefinisikan variabel
variabel dirust bisa bersifat bisa diubah dan tidak, silahkan lihat contoh dibawah ini

```
1. let nama =String::new();
   variabel nama tidak bisa diubah
2. let mut alamat=String::new();
  bariabel alamat bisa diubah karena ditambahi keyword mut setelah keyword let

#Type variable

**String**
let keterangan=String::new();
```
mendefinisikan string di rus dengan memangil String::new();

** Angka **

```
let umur =u32;

```

Secara default variabel dirust bersifat **immutable** (Tidak bisa diubah), ini adalah salah satu metode pengamanan terkait dengan
akses data secara bersamaan, anda akan paham jika sudah masuk ke bagian thread di rust

# Mencoba untuk mengubah variabel immutable


```
fn main() {
    println!("Hello, world!");
    let x =10;
    println!("Nilai x = {}",x);
    x=20;
    println!("Nilai x setelah diubah = {}",x);
}
```

pada contoh diatas, jika dijalankan akan terjadi error karena mengubah bariable x yang bersifat immutable dua kali,
maka akan akan muncul pesan error 
```
x=20;
  |     ^^^^ cannot assign twice to immutable variable
```