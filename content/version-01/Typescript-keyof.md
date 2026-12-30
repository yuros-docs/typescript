---
date: 2026-12-24T09:00:00+00:00
title: "keyof"
group: "typescript"
sorts: 14
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman keyof"
---

## General
keyof adalah kata kunci (keyword) di TypeScript yang digunakan untuk mengekstrak tipe kunci (key type) dari suatu tipe objek. Operator ini menghasilkan tipe union dari semua nama properti (kunci) yang ada pada objek tersebut.

## Attribute
Explicit Keys: Saat digunakan pada objek dengan kunci yang sudah diketahui, keyof menghasilkan string/number literal union.
Index Signatures: Saat digunakan pada objek dengan index signature, keyof mengembalikan tipe kuncinya (misal string | number).
Keamanan Dinamis: Memastikan akses properti objek secara dinamis tetap aman secara tipe.

## Example

###  code snipet 1
```interface Person {
  name: string;
  age: number;
}
// keyof Person sama dengan tipe: "name" | "age"
function printPersonProperty(person: Person, property: keyof Person) {
  console.log(Mencetak properti ${property}: "${person[property]}");
}
let person = { name: "Aniisa", age: 22 };
printPersonProperty(person, "name");
```

###  code snipet 2
```// Kombinasi keyof dengan Generics
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const nilai = getProperty(person, "age"); // Tipe otomatis: number
```

###  code snipet 3
```// keyof pada index signature
type StringMap = { [key: string]: unknown };
function createStringPair(property: keyof StringMap, value: string): StringMap {
  return { [property]: value };
}
```

###  code snipet 4
```// Menggunakan keyof dengan typeof pada objek literal
const konfigurasi = { host: "localhost", port: 8080 };
type ConfigKey = keyof typeof konfigurasi; // "host" | "port"
```

###  code snipet 5
```// Mencegah akses kunci yang tidak ada
// printPersonProperty(person, "alamat"); // Error: Argument of type '"alamat"' is not assignable to parameter of type 'keyof Person'.
```

## Security and Privacy
- keyof hanya dicek saat kompilasi. Nama property dari pengguna atau API tetap harus divalidasi saat program berjalan.
- Tipe hasil keyof tidak menyembunyikan data. Jangan menganggapnya sebagai pembatas akses.

## Technical Summary
Sering dipadukan dengan typeof (keyof typeof obj) untuk mengambil tipe kunci dari objek JavaScript yang sudah ada tanpa membuat interface baru.
Merupakan fondasi utama dari banyak Utility Types bawaan seperti Pick dan Omit.

## Spesifications
Bahasa: TypeScript
Operator: keyof (Index Type Query Operator)
Pola Umum: <T, K extends keyof T>

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| *TypeScript 2.1+* | Kompatibel Penuh | Operator keyof (index type query) resmi diperkenalkan pada TypeScript versi 2.1. |
| *TypeScript 2.9+* | Kompatibel Penuh (number / symbol) | Memperluas dukungan keyof agar mencakup properti bertipe number dan symbol, tidak hanya string. |
| *TypeScript 4.1+* | Kompatibel Penuh (Template Literal Types) | Dapat dikombinasikan dengan key remapping (as) pada mapped types dan template literal types. |
| *JavaScript (ES5 / ES6+)* | Kompatibel Penuh (Compile-time only) | Operator keyof hanya ada pada saat pengecekan tipe dan dihapus sepenuhnya saat dikompilasi ke JavaScript. |
| *Node.js (v14+)* | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JavaScript atau menggunakan runner seperti ts-node, tsx, dan type-stripping. |
| *Browser Modern (Chrome, Firefox, Safari, Edge)* | Kompatibel Penuh | Browser hanya mengeksekusi hasil kompilasi JavaScript tanpa memerlukan konfigurasi tambahan. |
| *Framework Frontend (React, Vue, Angular, Svelte)* | Kompatibel Penuh | Sangat umum digunakan untuk membuat props dinamis, form handler, serta akses properti objek yang type-safe. |
| *Library Validasi & Utility (Zod, Lodash, dll.)* | Kompatibel Penuh | Mendukung integrasi keyof untuk membatasi akses kunci objek dan skema validasi secara aman. |

## Reference
- W3Schools. (n.d.). TypeScript keyof. Retrieved December 30, 2026, from https://www.w3schools.com/typescript/typescript_keyof.php


