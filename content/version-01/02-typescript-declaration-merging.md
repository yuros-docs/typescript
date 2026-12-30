---
date: 2026-12-28T09:00:00+07:00
title: "TypeScript Declaration Merging"
group: "TypeScript"
sorts: 2
terms: "programming"
owner: Bilqis Nurjasmine
description: "Penjelasan santai soal declaration merging di TypeScript buat ngegabungin dua atau lebih deklarasi bernama sama."
---

## General
**Declaration merging** adalah trik pintar dari compiler TypeScript yang otomatis menggabungkan dua atau lebih deklarasi terpisah yang punya nama sama persis menjadi satu kesatuan utuh. Fitur ini kepake banget kalau kita mau nyicil definisi tipe secara bertahap, memecah tipe yang kepanjangan biar rapi, atau nambahin properti baru ke tipe bawaan library pihak ketiga tanpa ngacak-ngacak file aslinya.

Paling sering sih fitur ini dipakai di `interface`—jadi semua properti dari beberapa blok `interface` yang namanya sama bakal dilebur jadi satu. Selain `interface`, penggabungan ini juga bisa jalan di `namespace`, `enum`, *function overloads*, sampai gabungan antara `class` dan `interface` yang namanya kembar. Tapi ingat, fitur ini nggak berlaku buat `type` alias ya.

## Attribute
- **Interface Merging:** Melebur properti dari beberapa blok `interface` bernama sama jadi satu aturan tipe lengkap.
- **Namespace Merging:** Nyatuin fungsi atau variabel yang di-`export` dari beberapa blok `namespace` bernama identik.
- **Enum Merging:** Ngegabungin isi `enum` yang dipisah ke beberapa blok (blok lanjutannya wajib dikasih nilai awal manual).
- **Module Augmentation:** Teknik nambahin tipe baru ke modul/library luar lewat blok `declare module`.

## Example
Ini beberapa contoh gampang buat lihat cara kerja declaration merging:

### code snipet 1
```typescript
// Dua interface 'Mahasiswa' yang terpisah bakal otomatis digabung jadi satu
interface Mahasiswa {
  nim: string;
  nama: string;
}

interface Mahasiswa {
  jurusan: string;
  semester: number;
}

const dataMhs: Mahasiswa = {
  nim: "2026001",
  nama: "Bilqis Nurjasmine",
  jurusan: "Rekayasa Perangkat Lunak",
  semester: 5
};
```

### code snipet 2
```typescript
// Ngegabungin blok enum yang terpisah
enum StatusPesanan {
  Menunggu = 0,
  Diproses = 1
}

enum StatusPesanan {
  Dikirim = 2,
  Selesai = 3
}

console.log(StatusPesanan.Dikirim);
```

### code snipet 3
```typescript
// Ngegabungin namespace (pastikan pakai 'export' biar bisa diakses bareng)
namespace UtilitasTeks {
  export function hurufBesar(teks: string): string {
    return teks.toUpperCase();
  }
}

namespace UtilitasTeks {
  export function hitungKarakter(teks: string): number {
    return teks.length;
  }
}

console.log(UtilitasTeks.hurufBesar("halo"));
```

### code snipet 4
```typescript
// Gabungin interface sama class yang namanya kembar
interface Kendaraan {
  infoSingkat(): string;
}

class Kendaraan {
  constructor(public merk: string) {}
  infoSingkat(): string {
    return `Kendaraan merk ${this.merk}`;
  }
}

const mobil = new Kendaraan("Toyota");
```

### code snipet 5
```typescript
// Function overloads yang digabung jadi satu implementasi akhir
function formatData(input: string): string;
function formatData(input: number): string;
function formatData(input: string | number): string {
  return String(input).trim();
}

console.log(formatData(12345));
```

## Security and Privacy
Pas lagi memperluas tipe bawaan global (misalnya objek `Window` di browser atau `Request` di server), pastikan nama properti tambahanmu nggak bentrok atau menimpa properti bawaan yang udah ada. Kalau sampai ketimpa dengan tipe yang beda, aplikasi bisa salah baca data penting atau muncul bug aneh antar-modul.

## Technical Summary
Compiler TypeScript mengelompokkan setiap deklarasi berdasarkan jenis simbolnya (Type, Value, atau Namespace). Khusus untuk penggabungan interface, kalau ada nama properti biasa yang kembar, tipe datanya wajib sama persis. Tapi kalau yang kembar itu deklarasi fungsi/method, TypeScript bakal nyusunnya sebagai *function overload* dengan urutan deklarasi paling bawah dapet prioritas paling atas.

## Spesifications
- **Yang Bisa Digabung:** `interface`, `namespace`, `enum`, `function` (overload), dan pasangan `class` + `interface`.
- **Yang Nggak Bisa Digabung:** `type` alias dan dua `class` dengan nama sama.
- **Syarat Namespace:** Anggota cuma bisa diakses lintas blok kalau dikasih kata kunci `export`.
- **Efek ke Ukuran File JS:** Nol besar buat interface merging karena langsung dihapus pas kompilasi.

## Compability

| Jenis Merging | Dukungan TypeScript | Keterangan |
| :--- | :--- | :--- |
| Interface Merging | Semua versi TypeScript | Aman dipakai kapan aja dan nggak nambahin ukuran bundle JS. |
| Namespace & Enum Merging | Semua versi TypeScript | Hasil kompilasinya otomatis nyatuin objek JavaScript-nya. |
| Module Augmentation | TypeScript 1.8 ke atas | Cara standar buat nambahin tipe custom ke library seperti Express atau React. |

## Reference
- Refsnes Data. (2026). *TypeScript Declaration Merging*. W3Schools. https://www.w3schools.com/typescript/typescript_declaration_merging.php
- Microsoft Corporation. (2026). *TypeScript Handbook: Declaration Merging*. https://www.typescriptlang.org/docs/handbook/declaration-merging.html
