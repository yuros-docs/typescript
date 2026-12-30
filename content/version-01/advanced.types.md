---
date: 2026-12-24T09:00:00+07:00
title: "Advanced.types"
group: TypeScript 
sorts: 8
terms: "programing"
owner: Salsa Amanatussaadah
description: Penjelasan TS Advanced Types dalam bahasa Indonesia beserta contoh kode
---

## General
Advanced Types adalah fitur untuk membentuk tipe yang lebih kompleks dan presisi, antara lain mapped types, conditional types, template literal types, utility types, dan recursive types.

## Attribute
untuk fitur utama nya ialah &, utility types, template literal, recursive type, keyof. untuk ekstensi file nya yaitu .ts

## Example
berikut 5 contoh kode untuk TS Advanced types

###  code snipet 1 Intersection type (gabungan semua properti)
```ts
type Orang = { nama: string };
type Pekerja = { jabatan: string };
type Karyawan = Orang & Pekerja;

const k: Karyawan = { nama: "Sari", jabatan: "Programmer" };
```

###  code snipet 2 Utility types Partial, Pick, Omit
```ts
interface Produk {
  id: number;
  nama: string;
  harga: number;
}

const ubahan: Partial<Produk> = { harga: 5000 };          // semua opsional
const ringkas: Pick<Produk, "id" | "nama"> = { id: 1, nama: "Buku" };
const baru: Omit<Produk, "id"> = { nama: "Pena", harga: 3000 };
```

###  code snipet 3 Record
```ts
type Hari = "senin" | "selasa";
const jadwal: Record<Hari, string> = {
  senin: "Algoritma",
  selasa: "Basis Data",
};
```
###  code snipet 4 Template literal type
```ts
type Warna = "merah" | "biru";
type Ukuran = "kecil" | "besar";
type Varian = `${Warna}-${Ukuran}`;

const v: Varian = "biru-besar";
// const x: Varian = "hijau-kecil"; // ERROR:
```

###  code snipet 5 Recursive type (tipe yang merujuk dirinya sendiri)
```ts
type Folder = {
  nama: string;
  isi: Folder[];
};

const root: Folder = {
  nama: "kuliah",
  isi: [{ nama: "typescript", isi: [] }],
};
```

## Security and Privacy
Utility types seperti Pick dan Omit hanya mengubah tipe. Data sensitif pada objek tidak ikut terhapus saat program berjalan.

## Technical Summary
Tipe baru dibentuk dari tipe lain dan diperiksa saat kompilasi.

## Spesifications
none

## Compability
| Teknologi| keterangan| 
|------|------|
| JavaScript| tipe dihapus saat komplikasi|
| React| berguna untuk membentuk type props|
| Library .d.ts| banyak dipakai di deklarasi tipe|

## Reference
- W3Schools. (n.d.-m). TypeScript advanced types. https://www.w3schools.com/typescript/typescript_advanced_types.php
