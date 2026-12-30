---
date: 2026-12-28 22:05:00 +0700
title: "TypeScript Introduction"
group: TypeScript
sorts: 69
terms: programming
owner: Agesti Rahmi Gusmita 
description: "Penjelasan TypeScript Introduction dalam bahasa Indonesia beserta contoh kode"
---

## General

**TypeScript** adalah perluasan JavaScript dengan tipe statis, dibuat Microsoft pada 2012. Kelebihannya: kesalahan ketahuan lebih awal, dukungan editor lebih baik, dan kode lebih mudah dibaca. Kekurangannya: perlu belajar tambahan dan proses kompilasi.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | TypeScript Introduction |
| Kelompok | TypeScript |
| Fitur utama | tipe statis, compiler, superset JavaScript |
| Sumber | W3Schools |

## Example

### Code snippet 1: Anotasi tipe

```ts
let nama: string = "Ayu";
```

### Code snippet 2: Parameter bertipe

```ts
function tambah(a: number, b: number): number {
  return a + b;
}
// tambah(1, "2"); // ERROR
```

### Code snippet 3: Bentuk objek

```ts
interface Buku {
  judul: string;
  halaman: number;
}
const b: Buku = { judul: "Belajar TS", halaman: 120 };
```

### Code snippet 4: Union type

```ts
let id: number | string = 1;
id = "A-01";
```

### Code snippet 5: Kode JavaScript biasa tetap bisa

```ts
const angka = [1, 2, 3];
const ganda = angka.map((n) => n * 2);
```

## Security and Privacy

Tipe hilang saat program berjalan, jadi data dari luar tetap perlu divalidasi.

## Technical Summary

Kode `.ts` dikompilasi menjadi `.js`.

## Specifications

Superset dari JavaScript.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| Browser | Setelah dikompilasi |
| Node.js | Didukung |
| JavaScript | Bisa dipakai bersama |

## Reference

- [W3Schools: TypeScript Introduction](https://www.w3schools.com/typescript/typescript_intro.php)
