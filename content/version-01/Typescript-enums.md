---
date: 2026-12-24T09:00:00+00:00
title: "enums"
group: "typescript"
sorts: 6
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman enums"
---

## General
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

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
enum Arah {
  Utara,
  Timur,
  Selatan,
  Barat
}
let arahJalan: Arah = Arah.Timur; // 1


###  code snipet 2
enum StatusKode {
  Sukses = 200,
  TidakDitemukan = 404,
  KesalahanServer = 500
}

###  code snipet 3
enum Peran {
  Admin = "ADMIN",
  Editor = "EDITOR",
  Pengunjung = "GUEST"
}

###  code snipet 4
const peranAktif: Peran = Peran.Editor;
console.log(peranAktif); // "EDITOR"

###  code snipet 5
enum Level {
  Rendah = 1,
  Tinggi = 2
}
console.log(Level[1]); // "Rendah"

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- W3Schools. (n.d.). TypeScript Enums. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_enums.php
