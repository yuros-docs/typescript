---
date: 2026-12-24T09:00:00+07:00
title: TS Type Inference
group: TypeScript 
sorts: 12
terms: "programing"
owner: Salsa Amanatussaadah 
description: Penjelasan TS Type Inference dalam bahasa Indonesia beserta contoh kode

---

## General
Type inference adalah kemampuan TypeScript menebak tipe secara otomatis dari nilai dan konteks, tanpa anotasi. Anotasi manual tetap disarankan untuk parameter fungsi, API publik, tipe yang kompleks, dan array atau objek kosong.

## Attribute
tipe otomatis, contextual typing, as const ini merupakan fitur utama dari kode TS Type Inference

## Example
berikut 5 contoh kode dari TS type inference

###  code snipet 1 Inferensi variabel
```ts
let kota = "Bandung";   // string
let jumlah = 10;        // number
// jumlah = "sepuluh";  // ERROR
```

###  code snipet 2
```ts
Inferensi nilai kembalian fungsi
function tambah(a: number, b: number) {
  return a + b;          // hasil disimpulkan number
}

const total = tambah(2, 3);
```

###  code snipet 3 Contextual typing pada callback
```ts
const buah = ["apel", "mangga"];
const panjang = buah.map((b) => b.length);   // b: string, panjang: number[]
```
###  code snipet 4 Best common type
```ts
const campur = [1, "dua", true];   // (string | number | boolean)[]
```

###  code snipet 5 Inferensi pada objek
```ts
const buku = {
  judul: "Belajar TS",
  penulis: { nama: "Andi" },
};

buku.penulis.nama.toUpperCase();
// buku.tahun;   // ERROR: properti tidak ada
```
## Security and Privacy
Data dari JSON.parse bertipe any, jadi beri tipe unknown lalu validasi.

## Technical Summary
Compiler menyimpulkan tipe dari nilai dan konteks

## Spesifications
none

## Compability
|Teknologi|Keterangan|
|---------|----------|
|VS Code|Tipe hasil inferensi terlihat saat kursor diarahkan|
|Generics|Argumen tipe bisa disimpulkan|
|JavaScript|Inferensi juga membantu file .js di editor|

## Reference
-W3Schools. (n.d.-z). TypeScript type inference. https://www.w3schools.com/typescript/typescript_type_inference.php
