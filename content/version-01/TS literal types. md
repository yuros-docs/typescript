---
date: 2026-12-24T09:00:00+07:00
title: "TS literal types"
group: TypeScript 
sorts: 13
terms: "programing"
owner: Salsa Amanatussaadah 
description: Penjelasan TS literal types dalam bahasa Indonesia beserta contoh kode
---

## General
Literal type membatasi variabel pada nilai yang persis, bukan sekadar string atau number. Jenisnya string, number, boolean, dan template literal. Biasanya digabung dengan union (|).

## Attribute
string, number, boolean, template literal ini merupakan fitur utama dari TS Literal Type
## Example
berikut 5 contoh kode TS literal type

###  code snipet 1 String literal
```ts
type Arah = "utara" | "selatan" | "timur" | "barat";
let arah: Arah = "utara";
// arah = "atas"; // ERROR
```

###  code snipet 2 Numeric literal
```ts
type Dadu = 1 | 2 | 3 | 4 | 5 | 6;

const lempar: Dadu = 4;
// const salah: Dadu = 7; // ERROR
```
###  code snipet 3 Boolean literal
```ts
type Hasil =
  | { sukses: true; data: string }
  | { sukses: false; pesan: string };

function cetak(h: Hasil) {
  console.log(h.sukses ? h.data : h.pesan);
}
```

###  code snipet 4 Parameter fungsi
```ts
function setTema(tema: "terang" | "gelap") {
  console.log(`Tema: ${tema}`);
}

setTema("gelap");
// setTema("biru"); // ERROR
```

###  code snipet 5 Template literal type
```ts
type Satuan = "px" | "rem" | "%";
type UkuranCss = `${number}${Satuan}`;

const lebar: UkuranCss = "100px";
// const tinggi: UkuranCss = "100"; // ERROR
```

## Security and Privacy
Literal type tidak menyaring input pengguna saat program berjalan. 

## Technical Summary
Membatasi variabel pada nilai tertentu, biasanya digabung dengan union.

## Spesifications
Bisa dipertahankan dengan const atau as const.

## Compability
|Teknologi|Keterangan|
|---------|----------|
|Discriminated union|Literal menjadi penanda jenis|
|React|Membatasi pilihan nilai props|
|JavaScript|Nilainya tetap string atau angka biasa|

## Reference
-W3Schools. (n.d.-s). TypeScript literal types. https://www.w3schools.com/typescript/typescript_literal_types.php
