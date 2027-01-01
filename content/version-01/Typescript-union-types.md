---
date: 2026-12-24T09:00:00+00:00
title: "typescript union types"
group: "typescript"
sorts: 8
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman union types"
---

## General
Union Types digunakan ketika suatu nilai dapat berupa lebih dari satu tipe data. Ini ditulis dengan menggabungkan beberapa tipe menggunakan simbol pipa (|), yang dapat dibaca sebagai "ATAU" (OR).

## Attribute
- Fleksibilitas Terkontrol: Memungkinkan satu variabel menerima misalnya string | number.
- Literal Unions: Membatasi nilai hanya pada beberapa string atau angka tertentu.
- Type Narrowing: Mengharuskan pengecekan tipe sebelum memanggil metode khusus milik salah satu tipe.

## Example

###  code snipet 1
```// Union dasar pada parameter fungsi
function cetakKodeStatus(code: string | number) {
  console.log(`Kode status Anda adalah ${code}.`);
}
cetakKodeStatus(404);
cetakKodeStatus("404");
```

###  code snipet 2
```// Type Narrowing dengan typeof
function formatPesan(nilai: string | number) {
  if (typeof nilai === "string") {
    return nilai.toUpperCase();
  }
  return nilai.toFixed(2);
}
```

###  code snipet 3
```// String Literal Union Types
type Tema = "terang" | "gelap" | "sistem";
let temaAktif: Tema = "gelap";
```

###  code snipet 4
```// Array dengan Union Types
let campuran: (string | number)[] = ["Halo", 123, "Dunia"];
```

###  code snipet 5
```// Discriminated Union
type Hasil =
  | { sukses: true; data: string }
  | { sukses: false; error: string };
  ```

## Security and Privacy
Union Types mencegah penggunaan nilai yang tidak valid di seluruh sistem, terutama Literal Unions yang dapat membatasi input pengguna atau parameter API ke nilai yang sudah diizinkan (allow-listing).

## Technical Summary
- Anda hanya dapat mengakses properti atau metode yang dimiliki bersama oleh semua anggota dalam union sebelum melakukan narrowing.
- Discriminated Unions adalah pola yang sangat kuat untuk manajemen state yang bebas bug.

## Spesifications
Bahasa: TypeScript
Operator: | (Pipe / Union Operator)
Teknik Terkait: Type Guards, Type Narrowing

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 1.4+** | Kompatibel Penuh | Fitur *Union Types* (`|`) pertama kali diperkenalkan pada TypeScript versi 1.4. |
| **TypeScript 2.0+** | Kompatibel Penuh (Discriminated Unions) | Menambahkan dukungan *Discriminated Unions* dan *control flow analysis* untuk *type narrowing* yang lebih cerdas. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Compile-time only) | Seluruh anotasi *Union Types* akan dihapus saat proses kompilasi ke JavaScript sehingga tidak memengaruhi ukuran *bundle* maupun performa *runtime*. |
| **Node.js (v14+)** | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JavaScript atau melalui *runner* seperti `ts-node`, `tsx`, dan fitur *type-stripping* pada Node.js modern. |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser hanya mengeksekusi hasil kompilasi JavaScript tanpa memerlukan *polyfill* tambahan. |
| **Framework Frontend (React, Vue, Angular, Svelte)** | Kompatibel Penuh | Sangat umum digunakan untuk mendefinisikan variasi *props*, *state* (misalnya `'loading' | 'success' | 'error'`), dan respons API. |
| **Library Validasi (Zod, Yup, Valibot)** | Kompatibel Penuh | Mendukung pembuatan skema *union* dan *discriminated union* untuk memvalidasi tipe data secara aman saat *runtime*. |
| **Linter (ESLint / TypeScript-ESLint)** | Kompatibel Penuh | Mendukung aturan seperti `@typescript-eslint/no-redundant-type-constituents` untuk mendeteksi tipe yang mubazir dalam *union*. |

## Reference
- W3Schools. (n.d.). TypeScript Union Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_union_types.php
