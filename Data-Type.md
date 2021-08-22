Bahasa pemrograman Rust adalah static, artinya variable harus didefinisikan typenya agar compiler mengetahui apa yang harus dilakukan dengan variable tersebut

```
fun main(){
  let x=10; //compiler otomatis mengarahkan ke u32
  let y:u32;
  let nama=String::new();
}
```

# <span style="color:blue">data type *scalar* </span>.

**type integer **
```
Length	Signed	Unsigned
8-bit	i8	u8
16-bit	i16	u16
32-bit	i32	u32
64-bit	i64	u64
128-bit	i128	u128
arch	isize	usize
```

# data type float

rust memiliki 2 data type float, yang kin f32 dan f64 secara

```
fun main(){
  let angka:f32=100.0;
  let nomor:f64=900.00; 
}
```

# data type boolean

```
fun main(){
  let sukses:bool=true;
  let sukses=false;
}
```

# data type Tupl

data type tupl adalah tipe data group, yang memungkinan menyimpan berbagaimacam data type dalam satu variable

```
fun main(){
    let group:(u32,f64,bool)=(10,20.5,true);
    println!("u32={}, f64={}, bool={}",group.0,gropu.1,group2);
}
```