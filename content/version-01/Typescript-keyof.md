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
keyof adalah operator untuk mengambil nama-nama property dari sebuah tipe object. Hasilnya berupa union, yaitu pilihan "ini atau itu"

## Attribute
none

## Example
none

###  code snipet 1
interface Karyawan {
  nama: string;
  gaji: number;
}
type KunciKaryawan = keyof Karyawan; // "nama" | "gaji"

###  code snipet 2
function ambilProperti<T, K extends keyof T>(objek: T, kunci: K): T[K] {
  return objek[kunci];
}

###  code snipet 3
const data = { judul: "Catatan", jumlah: 3 };
let kunciValid: keyof typeof data = "judul";

###  code snipet 4
type Opsi = "kecil" | "besar";
type LabelOpsi = Record<keyof { kecil: string; besar: string }, string>;

###  code snipet 5
function ubahNilai<T, K extends keyof T>(target: T, kunci: K, nilaiBaru: T[K]): void {
  target[kunci] = nilaiBaru;
}

## Security and Privacy
• keyof hanya dicek saat kompilasi. Nama property dari pengguna atau API tetap harus divalidasi saat program berjalan.
• Tipe hasil keyof tidak menyembunyikan data. Jangan menganggapnya sebagai pembatas akses.

## Technical Summary
none

## Spesifications
none

## Compability
none

## Reference
- ref 1
- W3Schools. (n.d.). TypeScript keyof. Retrieved December 30, 2026, from https://www.w3schools.com/typescript/typescript_keyof.php


