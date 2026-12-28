# TypeScript: Enums

## Pengertian
Enum adalah kumpulan nilai konstan yang diberi nama.

## Numeric Enum
Secara default, nilainya mulai dari `0` lalu bertambah 1.

```ts
enum Arah { Utara, Timur, Selatan, Barat }
console.log(Arah.Utara); // 0
```

## Mengatur Nilai Awal

```ts
enum Level { Mudah = 1, Sedang, Sulit }
console.log(Level.Sulit); // 3
```

## Mengatur Semua Nilai

```ts
enum Status { Sukses = 200, TidakDitemukan = 404 }
```

## String Enum
Nilainya berupa teks sehingga lebih mudah dibaca.

```ts
enum Warna {
  Merah = "MERAH",
  Biru = "BIRU"
}
let warna: Warna = Warna.Merah; // benar
warna = "BIRU"; // Error
```

Sebaiknya jangan mencampur nilai angka dan teks dalam satu enum.

contoh 
enum Arah {
  Utara,
  Timur,
  Selatan,
  Barat
}
let arahJalan: Arah = Arah.Timur; // 1

enum StatusKode {
  Sukses = 200,
  TidakDitemukan = 404,
  KesalahanServer = 500
}

enum Peran {
  Admin = "ADMIN",
  Editor = "EDITOR",
  Pengunjung = "GUEST"
}

const peranAktif: Peran = Peran.Editor;
console.log(peranAktif); // "EDITOR"

enum Level {
  Rendah = 1,
  Tinggi = 2
}
console.log(Level[1]); // "Rendah"
