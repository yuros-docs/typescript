---
date: 2026-12-24T09:00:00+00:00
title: "casting"
group: "typescript"
sorts: 10
terms: "programing"
owner: aniisatushsofiyah
description: "rangkuman casting"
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
none

###  code snipet 2
none

###  code snipet 3
none

###  code snipet 4
none
###  code snipet 5
none

## Security and Privacy
none

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- W3Schools. (n.d.). TypeScript Casting. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_casting.php
