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
Dalam TypeScript, Special Types adalah tipe data khusus yang tidak merujuk pada satu jenis nilai konkret seperti string, number, atau boolean, melainkan mewakili kondisi tertentu dalam sistem pengecekan tipe (type checking). 

## Attribute
none

## Example
Setiap snippet berdiri sendiri.

###  code snipet 1 explicit type
let nama: string = "Ani";
let umur: number = 21;
let aktif: boolean = true;
let hobi: string[] = ["membaca", "menulis"];

console.log(nilaiAcak);


###  code snipet 2 type inference
let kota = "Jakarta";    // string
let nilai = 90;          // number
let angka = [1, 2, 3];   // number[]


###  code snipet 3 parameter dan return type pada function
function tambah(a: number, b: number): number {
  return a + b;
}

###  code snipet 4 error karena tipe tidak cocok
let skor = 80;       // number
skor = "delapan";    // Error: string tidak bisa dimasukkan ke number

namaPengguna = "Aniisa";
console.log(dataKosong, statusAwal, namaPengguna);


###  code snipet 5 inference menghasilkan any
interface User {
  nama: string;
}

const mentah = JSON.parse('{"nama":"Ani"}');        // any
const user: User = JSON.parse('{"nama":"Ani"}');    // dianggap User, isinya tidak diperiksa


## Security and Privacy
1. any mematikan pengecekan tipe, jadi kesalahan bisa lolos sampai program berjalan.

2. Anotasi tipe tidak memvalidasi data dari luar (API, form, file). Periksa isinya saat program berjalan, misalnya dengan type guard.

3. Tipe bukan pengaman data pribadi. Data sensitif tetap perlu kontrol akses dan enkripsi.

## Technical Summary
1.Pengecekan tipe terjadi saat kompilasi. Anotasi tipe dihapus pada hasil JavaScript.

2. Gunakan inference untuk variabel yang langsung diberi nilai dan tipenya sudah jelas.


## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | TypeScript |
| Ekstensi file | `.ts`, `.tsx` |
| Sintaks explicit type | `let nama: string = "Ani";` |
| Sintaks type inference | `let nama = "Ani";` |
| Sintaks function | `function f(a: number): number` |
| Waktu pengecekan tipe | Saat kompilasi |
| Compiler | `tsc` |
| File konfigurasi | `tsconfig.json` |
| Opsi terkait | `strict`, `noImplicitAny` |
| Batasan | `noImplicitAny` tidak melaporkan `any` dari `JSON.parse` |


## Compability
none

## Reference
list of reference for documentation compilation, Use APA Style of citation
- ref 1
- W3Schools. (n.d.). TypeScript Explicit and Inference. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_explicit_inference.php
- ref 2
- Microsoft. (n.d.). Everyday types — TypeScript Handbook. TypeScript Documentation. https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
