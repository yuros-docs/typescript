---
date: 2026-12-24T09:00:00+07:00
title: "TypeScript Index Signatures"
group: "TypeScript"
sorts: 1
terms: "programming"
owner: Bilqis Nurjasmine
description: "Panduan santai soal cara pakai index signatures di TypeScript buat ngatur tipe objek yang nama propertinya dinamis."
---

## General
Kadang saat ngoding, kita ketemu objek yang isi propertinya dinamis banget—kita belum tahu persis apa saja nama kuncinya dari awal, tapi kita tahu tipe nilainya bakal seragam. Nah, di sinilah **Index Signatures** di TypeScript kepake banget. Fitur ini bikin kita bisa ngasih aturan tipe ke objek yang diakses pakai kurung siku kayak `obj[key]`, misalnya buat nyimpen daftar harga, kamus data, atau konfigurasi dinamis.

Kita bisa pakai kunci bertipe `string` maupun `number`. Serunya lagi, index signature juga bisa digabung sama properti tetap di dalam satu `interface`. Syaratnya cuma satu: tipe nilai properti tetapnya harus cocok sama tipe nilai index signature-nya. Kalau datanya nggak boleh diubah-ubah lagi setelah dibuat, tinggal tambahin `readonly` di depannya.

## Attribute
- **String Index Signature (`[key: string]: T`):** Ngizinin nama properti objek berupa teks bebas asalkan nilainya bertipe `T`.
- **Number Index Signature (`[index: number]: T`):** Bikin objek bisa diakses pakai nomor urut (indeks angka) mirip kayak array.
- **Mixed Properties:** Gabungan antara properti wajib yang udah ketahuan namanya dan properti tambahan yang sifatnya dinamis.
- **Readonly Index Signature (`readonly [key: string]: T`):** Ngunci properti dinamis supaya cuma bisa dibaca dan nggak sengaja ketimpa.

## Example
Ini beberapa contoh kode sederhana buat nyobain index signatures di berbagai kondisi:

### code snipet 1
```typescript
// Nyimpen daftar harga menu kantin yang itemnya bisa nambah kapan aja
interface DaftarMenu {
  [namaMenu: string]: number;
}

const hargaKantin: DaftarMenu = {
  nasiGoreng: 15000,
  esTeh: 5000
};

hargaKantin["mieAyam"] = 12000;
console.log(hargaKantin["nasiGoreng"]);
```

### code snipet 2
```typescript
// Nyatet nomor antrean loket pakai kunci angka
interface AntreanLoket {
  [nomorUrut: number]: string;
}

const antrean: AntreanLoket = {
  1: "Bilqis",
  2: "Raka",
  3: "Dina"
};

console.log(antrean[2]);
```

### code snipet 3
```typescript
// Gabungin properti tetap sama daftar nilai mata kuliah yang dinamis
interface ProfilSiswa {
  nama: string;
  kelas: string;
  [mataPelajaran: string]: string;
}

const siswa: ProfilSiswa = {
  nama: "Bilqis Nurjasmine",
  kelas: "XII RPL",
  pemrogramanWeb: "A",
  basisData: "A"
};
```

### code snipet 4
```typescript
// Pakai readonly biar settingan aplikasi aman dari perubahan nggak sengaja
interface KonfigurasiAplikasi {
  readonly [kunci: string]: string;
}

const envConfig: KonfigurasiAplikasi = {
  appName: "Portal Akademik",
  mode: "production"
};
```

### code snipet 5
```typescript
// Contoh error kalau ada nilai yang tipe datanya melenceng dari aturan
interface StokGudang {
  [kodeBarang: string]: number;
}

const stok: StokGudang = {
  BRG01: 25
  // BRG02: "habis" // Error: teks nggak boleh masuk ke tipe number
};
```

## Security and Privacy
Kalau kamu pakai index signatures buat nampung data dinamis dari input user atau API luar, jangan pakai tipe `any` sebagai nilainya karena itu sama aja kayak matiin fitur pengaman TypeScript. Selain itu, hati-hati juga kalau nama kuncinya diambil langsung dari input user—pastikan kuncinya dicek dulu biar nggak kena celah *prototype pollution* pas objeknya dimodifikasi.

## Technical Summary
Di balik layar, JavaScript sebenarnya selalu ngubah kunci objek jadi `string` pas program jalan, walaupun kita nulisnya pakai angka. TypeScript ngebedain kunci `string` dan `number` pas tahap kompilasi supaya kita nggak ketuker antara logika array dan objek biasa. Begitu dikompilasi jadi JavaScript, semua aturan index signature ini otomatis hilang tanpa ngebebanin performa.

## Spesifications
- **Format Penulisan:** `[identifier: KeyType]: ValueType`
- **Tipe Kunci yang Didukung:** `string`, `number`, `symbol`, atau pola *template literal*.
- **Alternatif Praktis:** Bisa juga pakai utility type `Record<K, T>` kalau struktur kuncinya simpel.
- **Waktu Pengecekan:** Compile-time (sebelum kode dijalankan).

## Compability

| Fitur / Pola | Dukungan Lingkungan | Keterangan |
| :--- | :--- | :--- |
| String & Number Index Signatures | TypeScript 1.0 ke atas | Fitur bawaan inti TypeScript, jalan di semua versi. |
| Readonly Index Signatures | TypeScript 2.0 ke atas | Ngejaga data biar nggak bisa diubah setelah diinisialisasi. |
| Hasil Kompilasi JavaScript | Semua versi ECMAScript | Dihapus bersih pas build, jadi aman di semua browser dan Node.js. |

## Reference
- Refsnes Data. (2026). *TypeScript Index Signatures*. W3Schools. https://www.w3schools.com/typescript/typescript_index_signatures.php
- Microsoft Corporation. (2026). *TypeScript Handbook: Object Types - Index Signatures*. https://www.typescriptlang.org/docs/handbook/2/objects.html
