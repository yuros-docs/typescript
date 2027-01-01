---
date: 2026-12-24T09:00:00+00:00
title: "typescript explicit & inference"
group: "typescript"
sorts: 1
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman explicit inference"
---

## General
Dalam TypeScript, terdapat dua cara utama untuk menetapkan tipe data pada variabel: secara Eksplisit (Explicit) dan melalui Inferensi (Inference). Tipe eksplisit berarti pengembang menuliskan tipe data secara manual, sedangkan inferensi berarti TypeScript secara otomatis menebak tipe data berdasarkan nilai awal yang diberikan pada variabel tersebut.

## Attribute
Eksplisit (Explicit): Memberikan kejelasan tinggi dan memudahkan pembacaan kode, namun membutuhkan penulisan ekstra.
Inferensi (Type Inference): Membuat kode lebih ringkas, namun bergantung pada nilai inisialisasi awal.
Static Typing: Kedua metode ini diperiksa pada saat kompilasi (compile-time).

## Example

###  code snipet 1 explicit type
```// Tipe Eksplisit (Explicit)
let namaLengkap: string = "Aniisa";
let umur: number = 22;
let aktif: boolean = true
```

###  code snipet 2 type inference
```// Tipe Inferensi (Inference)
let kota = "Tangerang"; // TypeScript otomatis menganggap ini bertipe string
let tahun = 2026; // Otomatis bertipe number
```

###  code snipet 3 parameter dan return type pada function
```// Kesalahan tipe pada inferensi
let skor = 100;
// skor = "seratus"; // Error: Type 'string' is not assignable to type 'number
```

###  code snipet 4 error karena tipe tidak cocok
```// Inferensi pada nilai kembalian fungsi (return type)
function tambah(a: number, b: number) {
  return a + b; // Otomatis dianggap mengembalikan number
}
```

###  code snipet 5 inference menghasilkan any
```// Explicit lebih disarankan saat variabel tidak langsung diberi nilai
let statusPekerjaan: string;
statusPekerjaan = "Selesai"
```

## Security and Privacy
1. any mematikan pengecekan tipe, jadi kesalahan bisa lolos sampai program berjalan.
2. Anotasi tipe tidak memvalidasi data dari luar (API, form, file). Periksa isinya saat program berjalan, misalnya dengan type guard.
3. Tipe bukan pengaman data pribadi. Data sensitif tetap perlu kontrol akses dan enkripsi.

## Technical Summary
1.Pengecekan tipe terjadi saat kompilasi. Anotasi tipe dihapus pada hasil JavaScript.
2. Gunakan inference untuk variabel yang langsung diberi nilai dan tipenya sudah jelas.

## Spesifications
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
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 1.0+** | Kompatibel Penuh | Anotasi tipe eksplisit dan *type inference* dasar sudah tersedia sejak rilis awal TypeScript. |
| **TypeScript 4.0+ / 5.x** | Kompatibel Penuh (Peningkatan) | Mendukung inferensi tipe yang lebih cerdas, termasuk untuk *const type parameters* dan ekspresi kompleks. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Compile-time only) | Seluruh anotasi tipe eksplisit akan dihapus saat kompilasi ke JavaScript; tidak ada *overhead* di sisi *runtime*. |
| **Node.js (v14+)** | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JS, atau langsung melalui *runner* seperti `ts-node`, `tsx`, maupun fitur *type-stripping*. |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser hanya mengeksekusi hasil kompilasi JavaScript tanpa memerlukan dukungan tambahan. |
| **Framework Frontend (React, Vue, Angular, Svelte)** | Kompatibel Penuh | Mendukung penuh inferensi tipe pada *props*, *state*, dan *hooks* maupun anotasi eksplisit untuk kontrak data yang ketat. |
| **Linter (ESLint / TypeScript-ESLint)** | Kompatibel Penuh | Tersedia aturan seperti `@typescript-eslint/no-inferrable-types` untuk menjaga kode tetap bersih dari anotasi eksplisit yang tidak perlu. |
| **Bundler (Vite, Webpack, esbuild)** | Kompatibel Penuh | Mendukung penghapusan anotasi tipe (*type stripping*) secara cepat saat proses *build* aplikasi. |

## Reference
- W3Schools. (n.d.). TypeScript Explicit and Inference. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_explicit_inference.php
- Microsoft. (n.d.). Everyday types — TypeScript Handbook. TypeScript Documentation. https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
