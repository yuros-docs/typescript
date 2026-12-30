---
date: 2026-12-24T09:00:00+00:00
title: "functions"
group: "typescript"
sorts: 9
terms: "programing"
owner: aniisatushsofiyah
description: "rangkuman functions"
---

## General
Function adalah blok kode yang bisa dipanggil berulang kali. Di TypeScript, tipe parameter (masukan) dan return type (hasil) bisa ditentukan.

## Attribute
| Atribut | Keterangan |
|---|---|
| Judul | TypeScript Functions |
| Kategori | TypeScript |
| Penulis | aniisatushsofiyah |
| Tanggal dibuat | 30 Desember 2026 |
| Versi dokumen | 1.0 |
| Status | Draft |
| Level | Pemula |
| Prasyarat | Tipe data dasar TypeScript |
| Bahasa | Indonesia |

## example 
Setiap snippet berdiri sendiri.

###  code snipet 1 parameter dan return type
function tambah(a: number, b: number): number {
  return a + b;
}

tambah(2, 3); // 5

###  code snipet 2 void
function cetak(pesan: string): void {
  console.log(pesan);
}

###  code snipet 3 optional dan default parameter
function sapa(nama: string, gelar?: string, salam: string = "Halo"): string {
  return `${salam}, ${gelar ?? ""} ${nama}`;
}
sapa("Ani");
sapa("Ani", "Dr.", "Selamat pagi");

###  code snipet 4 named dan rest parameter
function bagi({ a, b }: { a: number; b: number }): number {
  return a / b;
}
function jumlah(...angka: number[]): number {
  return angka.reduce((total, n) => total + n, 0);
}
bagi({ a: 10, b: 2 }); // 5
jumlah(1, 2, 3);       // 6

###  code snipet 5 function type alias
type Operasi = (a: number, b: number) => number;
const kali: Operasi = (a, b) => a * b; // a dan b otomatis number

## Security and Privacy
• Tipe parameter tidak memeriksa data saat program berjalan. Validasi masukan dari pengguna atau API.

• Hindari parameter tanpa tipe karena bisa menjadi any.

• Jangan mencetak data pribadi atau password ke log.

## Technical Summary
none
## Spesifications
none

## Compability
none
## Reference
list of reference for documentation compilation, Use APA Style of citation
- ref 1
- W3Schools. (n.d.). TypeScript Functions. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_functions.php
