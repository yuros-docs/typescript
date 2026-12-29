---
date: 2026-12-24T09:00:00+00:00
title: "tuples"
group: "typescript"
sorts: 4
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman tuples"
---

## General
# TypeScript: Tuples

## Pengertian
Tuple adalah array dengan jumlah elemen dan tipe tiap posisi yang sudah ditentukan.

```ts
let data: [number, boolean, string];
data = [1, true, "Budi"]; // benar
data = [true, "Budi", 1]; // Error: urutan salah
```

## Readonly Tuple
Tuple biasa masih bisa ditambah lewat `push`. Gunakan `readonly` untuk mencegahnya.

```ts
const user: readonly [number, string] = [1, "Budi"];
user.push("baru"); // Error
```

## Named Tuple
Memberi nama pada tiap posisi agar lebih mudah dibaca.

```ts
const titik: [x: number, y: number] = [10, 20];
```

## Destructuring
Isi tuple bisa dipecah menjadi variabel.

```ts
const [x, y] = titik;
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
let koordinat: [string, number] = ["X", 12];


###  code snipet 2
let pengguna: [number, string, boolean] = [1, "Budi", true];



###  code snipet 3
let titikAsal: readonly [number, number] = [0, 0];



###  code snipet 4
let rentang: [number, number?] = [10];
rentang = [10, 20];



###  code snipet 5
let ukuranLayar: [lebar: number, tinggi: number] = [1920, 1080];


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
- W3Schools. (n.d.). TypeScript Tuples. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_tuples.php
