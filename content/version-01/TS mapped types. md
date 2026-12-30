---
date: 2026-12-24T09:00:00+07:00
title: "TS mapped types"
group: TypeScript 
sorts: 11
terms: "programing"
owner: Salsa Amanatussaadah 
description: penjelasan TS Mapped Types dalam bahasa Indonesia beserta contoh kode
---

## General
Mapped type membuat tipe baru dengan mengulang setiap properti tipe lama, memakai sintaks [K in keyof T]. Modifier readonly dan ? bisa ditambah (+) atau dihapus (-). Nama properti bisa diubah atau disaring dengan as.

## Attribute
[K in keyof T], readonly, ?, as merupakan fitur utama dari TS mapped types ini

## Example
berikut 5 contoh kode untuk TS mapped types

###  code snipet 1 Mengubah semua properti menjadi boolean
```ts
type Centang<T> = { [K in keyof T]: boolean };

interface Form { nama: string; umur: number }

const valid: Centang<Form> = { nama: true, umur: false };
```

###  code snipet 2 Membuat semua properti opsional
```ts
type Opsional<T> = { [K in keyof T]?: T[K] };

const sebagian: Opsional<{ judul: string; halaman: number }> = {
  judul: "TS Dasar",
};
```

###  code snipet 3 Membuat semua properti readonly
```ts
type Kunci<T> = { readonly [K in keyof T]: T[K] };

const config: Kunci<{ port: number }> = { port: 3000 };
// config.port = 4000; // ERROR
```

###  code snipet 4 Menghapus readonly dan ?
```ts 
type Lengkap<T> = { -readonly [K in keyof T]-?: T[K] };

type Draf = { readonly id?: number };
const d: Lengkap<Draf> = { id: 1 };
d.id = 2;   // boleh
```

###  code snipet 5 Mengganti nama properti (key remapping)
``` ts
type Getter<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

const g: Getter<{ nama: string }> = {
  getNama: () => "Dewi",
};
```

## Security and Privacy
readonly hanya berlaku saat kompilasi, bukan diperuntukkan perlindungan saat program berjalan.

## Technical Summary
Dengan mengulang properti sebuah tipe untuk membentuk tipe baru

## Spesifications
none

## Compability
| Teknologi| keterangan| 
|------|------|
| Utility type| Dasar dari Partial, Required, Readonly|
| Template literal| untuk mengganti nama properti|
| JavaScript| tidak menghasilkan kode|

## Reference
-W3Schools. (n.d.-t). TypeScript mapped types. https://www.w3schools.com/typescript/typescript_mapped_types.php
