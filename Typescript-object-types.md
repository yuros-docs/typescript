---
date: 2026-12-24T09:00:00+00:00
title: "object-types"
group: "typescript"
sorts: 5
terms: "programing"
owner: "aniisatushsofiyah
description: "rangkuman object types"
---

## General
# TypeScript: Object Types

## Object Type
Tipe tiap properti object bisa ditentukan sendiri.

```ts
const mhs: { nama: string; umur: number } = {
  nama: "Budi",
  umur: 20
};
```

## Type Inference
TypeScript bisa menebak tipe properti dari nilainya.

```ts
const buku = { judul: "Belajar TS" };
buku.judul = "Belajar JS"; // boleh
buku.judul = 10; // Error
```

## Optional Property
Tanda `?` berarti properti boleh tidak diisi.

```ts
const user: { nama: string; umur?: number } = {
  nama: "Ani"
};
```

## Index Signature
Dipakai jika nama properti belum diketahui, tetapi tipe nilainya sudah pasti.

```ts
const nilai: { [nama: string]: number } = {};
nilai.Budi = 90; // boleh
nilai.Ani = "A"; // Error
```

Bisa juga ditulis `Record<string, number>`.


## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
const buku: { judul: string; halaman: number } = {
  judul: "Dasar TypeScript",
  halaman: 150
};


###  code snipet 2
const profil: { nama: string; bio?: string } = {
  nama: "Siti"
};


###  code snipet 3
const produk = { id: 101, nama: "Keyboard", tersedia: true };


###  code snipet 4
const konfigurasi: { readonly port: number } = { port: 3000 };


###  code snipet 5
const skorPemain: { [nama: string]: number } = {
  Andi: 50,
  Rina: 75
};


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
- W3Schools. (n.d.). TypeScript Object Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_object_types.php
