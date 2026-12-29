---
date: 2026-12-24T09:00:00+00:00
title: "casting"
group: "typescript"
sorts: 1
terms: "programing"
owner: aniisatushsofiyah
description: "rangkuman special types"
---

## General
# TypeScript: Casting

## Pengertian
Casting memberi tahu TypeScript agar menganggap nilai sebagai tipe tertentu. Data aslinya tidak berubah.

## Menggunakan as

```ts
let x: unknown = "halo";
console.log((x as string).length); // 4
```

## Menggunakan <>
Tidak bisa dipakai di file `.tsx` (React).

```ts
console.log((<string>x).length);
```

## Force Casting
Ubah ke `unknown` dulu. Hati-hati, ini bisa menyembunyikan bug.

```ts
let teks = "halo";
let angka = teks as unknown as number; // isinya tetap teks
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
let nilaiTidakPasti: unknown = "Halo TypeScript";
let panjangTeks: number = (nilaiTidakPasti as string).length;

###  code snipet 2
let inputData: any = "12345";
let teksAngka: string = <string>inputData;

###  code snipet 3
interface Pengguna {
  nama: string;
}
const respons: unknown = { nama: "Rizky" };
const pengguna = respons as Pengguna;

###  code snipet 4
const elemenInput = document.getElementById("username") as HTMLInputElement | null;

###  code snipet 5
let angkaAwal: number = 42;
let paksaString = angkaAwal as unknown as string;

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
- ref 1https://www.w3schools.com/typescript/typescript_casting.php
- ref 2


Jelaskan
