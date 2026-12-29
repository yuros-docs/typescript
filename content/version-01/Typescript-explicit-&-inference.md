---
date: 2026-12-24T09:00:00+00:00
title: "explicit-&-inference"
group: "typescript"
sorts: 1
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman explicit inference"
---

## General
# TypeScript: Explicit Type & Inference

## Explicit Type
Tipe data ditulis sendiri.

```ts
let nama: string = "Budi";
```

## Type Inference
TypeScript menebak tipe dari nilai awal.

```ts
let skor = 100; // number
skor = "tinggi"; // Error
```

## Kapan Dipakai?
- **Explicit:** parameter function, objek, atau variabel yang belum diberi nilai.
- **Inference:** variabel sederhana yang tipenya sudah jelas.

## Hindari `any`
`any` mematikan pengecekan tipe.

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
let namaBahasa: string = "TypeScript";


###  code snipet 2
let versi: number = 5;
let aktif: boolean = true;


###  code snipet 3
let salam = "Halo Dunia"; // TypeScript menyimpulkan tipe ini sebagai string


###  code snipet 4
let total = 15 + 25; // TypeScript menyimpulkan tipe ini sebagai number


###  code snipet 5
let kotaEksplisit: string = "Tangerang";
let kotaInferensi = "Jakarta"; // otomatis string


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
- W3Schools. (n.d.). TypeScript Explicit and Inference. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_explicit_inference.php
