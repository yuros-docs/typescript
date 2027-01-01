---
date: 2026-12-24T09:00:00+00:00
title: "typescript special types"
group: "typescript"
sorts: 2
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman special types"
---

## General
Special types adalah tipe dengan perilaku khusus di TypeScript:
- any: boleh berisi apa saja, tanpa pengecekan tipe.
- unknown: boleh berisi apa saja, tetapi harus dicek sebelum dipakai.
- never: nilai yang tidak pernah ada.
- undefined: nilai belum diisi.
- null: nilai sengaja dikosongkan.

## Attribute
- any: Menonaktifkan pemeriksaan tipe pada variabel.
- unknown: Alternatif yang lebih aman dari any; harus diperiksa tipenya sebelum digunakan.
- never: Merepresentasikan tipe yang tidak pernah terjadi (misalnya fungsi yang selalu melempar error).
- undefined & null: Merepresentasikan ketiadaan nilai atau objek.

## Example

###  code snipet 1 any
```// Penggunaan any (menghindari pengecekan tipe)
let v: any = true;
v = "string"; // Tidak ada error
Math.round(v); // Tidak ada error saat kompilasi, berisiko saat runtime
```

###  code snipet 2 unknown 
```// Penggunaan unknown (lebih aman)
let w: unknown = 1;
w = "string";
if (typeof w === "string") {
  console.log(w.toUpperCase()); // Aman karena sudah dicek
}
```

###  code snipet 3 never pada function
```// Penggunaan never
function gagal(pesan: string): never {
  throw new Error(pesan);
}
```

###  code snipet 4 never untuk memastikan semua kasus ditangani
```// Penggunaan undefined dan null
let y: undefined = undefined;
let z: null = null;
```

###  code snipet 5 undefined dan null
```// Union dengan null/undefined (jika strictNullChecks aktif)
let namaPengguna: string | null = null;
namaPengguna = "Aniisa";
```
## Security and Privacy
any mematikan pengecekan tipe, jadi kesalahan bisa lolos sampai program berjalan

## Technical Summary
Tipe unknown memaksa pengembang melakukan Type Narrowing (seperti typeof atau instanceof).
Opsi kompiler strictNullChecks sangat memengaruhi perilaku null dan undefined.

## Spesifications
| Tipe | Tersedia sejak | Opsi compiler terkait | Ciri utama |
|---|---|---|---|
| `any` | Versi awal | // Union dengan null/undefined (jika strictNullChecks aktif)
`noImplicitAny` | Pengecekan tipe dimatikan |
| `unknown` | TypeScript 3.0 | Tidak ada opsi khusus | Harus dipersempit sebelum dipakai |
| `never` | TypeScript 2.0 | Tidak ada opsi khusus | Tidak bisa diisi nilai apa pun selain `never` |
| `undefined` | Versi awal | `strictNullChecks` | Nilai belum diisi |
| `null` | Versi awal | `strictNullChecks` | Nilai sengaja dikosongkan |

Opsi `noImplicitAny` dan `strictNullChecks` aktif jika `strict: true` di `tsconfig.json`.

## Spesifications
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| *TypeScript 1.0+* | Kompatibel Penuh (any, null, undefined) | Tipe any sudah tersedia sejak rilis awal TypeScript. |
| *TypeScript 2.0+* | Kompatibel Penuh (never, strictNullChecks) | Memperkenalkan tipe never serta opsi --strictNullChecks untuk keamanan null dan undefined. |
| *TypeScript 3.0+* | Kompatibel Penuh (unknown) | Memperkenalkan tipe unknown sebagai alternatif yang lebih aman dibandingkan any. |
| *JavaScript (ES5 / ES6+)* | Kompatibel Penuh (Compile-time only) | Seluruh anotasi special types akan dihapus saat proses kompilasi ke JavaScript; hanya nilai null dan undefined yang ada di runtime. |
| *Node.js (v14+)* | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JS atau menggunakan runner seperti ts-node, tsx, atau Node.js type-stripping. |
| *Browser Modern (Chrome, Firefox, Safari, Edge)* | Kompatibel Penuh | Browser mengeksekusi hasil kompilasi JavaScript tanpa memerlukan konfigurasi khusus. |
| *Framework Frontend (React, Vue, Angular, Svelte)* | Kompatibel Penuh | Mendukung penuh penggunaan special types, terutama unknown untuk penanganan error dan never untuk exhaustive checking. |
| *Linter (ESLint / TypeScript-ESLint)* | Kompatibel Penuh | Menyediakan aturan khusus seperti @typescript-eslint/no-explicit-any untuk membatasi penggunaan any. |

 ## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 1.0+** | Kompatibel Penuh (`any`, `null`, `undefined`) | Tipe `any` sudah tersedia sejak rilis awal TypeScript. |
| **TypeScript 2.0+** | Kompatibel Penuh (`never`, `strictNullChecks`) | Memperkenalkan tipe `never` serta opsi `--strictNullChecks` untuk keamanan `null` dan `undefined`. |
| **TypeScript 3.0+** | Kompatibel Penuh (`unknown`) | Memperkenalkan tipe `unknown` sebagai alternatif yang lebih aman dibandingkan `any`. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Compile-time only) | Seluruh anotasi *special types* akan dihapus saat proses kompilasi ke JavaScript; hanya nilai `null` dan `undefined` yang ada di *runtime*. |
| **Node.js (v14+)** | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JS atau menggunakan *runner* seperti `ts-node`, `tsx`, atau Node.js *type-stripping*. |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser mengeksekusi hasil kompilasi JavaScript tanpa memerlukan konfigurasi khusus. |
| **Framework Frontend (React, Vue, Angular, Svelte)** | Kompatibel Penuh | Mendukung penuh penggunaan *special types*, terutama `unknown` untuk penanganan *error* dan `never` untuk *exhaustive checking*. |
| **Linter (ESLint / TypeScript-ESLint)** | Kompatibel Penuh | Menyediakan aturan khusus seperti `@typescript-eslint/no-explicit-any` untuk membatasi penggunaan `any`. |

## Reference
- W3Schools. (n.d.). TypeScript Special Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_special_types.php
- Microsoft. (n.d.). Everyday types — TypeScript Handbook. TypeScript Documentation. https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
(Membahas dasar any, null, undefined, serta type annotations dan type inference.)
