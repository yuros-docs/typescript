---
date: 2026-12-24T09:00:00+00:00
title: "typescript arrays"
group: "typescript"
sorts: 3
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman arrays"
---

## General
Di TypeScript, Array digunakan untuk menyimpan kumpulan nilai dengan tipe yang sama atau gabungan tipe tertentu. Kamu bisa menuliskan tipenya secara eksplisit (seperti number[] atau Array<string>) maupun membiarkan TypeScript menyimpulkannya lewat type inference.

## Attribute 
- Sintaks Tipe Array: Menggunakan tipe[] atau Array<tipe>.
- readonly: Kata kunci untuk mencegah array diubah (dimutasi) isinya setelah dibuat.
- Inferensi Array: TypeScript dapat menebak tipe array dari elemen awalnya

## Example

###  code snipet 1
```// 1. Explicit type dengan sintaks []
const buah: string[] = ["Apel", "Jeruk", "Mangga"];
```

###  code snipet 2
```// 2. Explicit type dengan generic Array<T>
const nilai: Array<number> = [80, 90, 95];
```

###  code snipet 3
```// 3. Type inference dari nilai awal
const kota = ["Jakarta", "Bandung", "Surabaya"]; // disimpulkan sebagai string[]
// kota.push(123); // Error: Argument of type 'number' is not assignable to parameter of type 'string
```

###  code snipet 4
```// 4. Union type pada array
const campuran: (string | number)[] = ["Skor", 100, "Bonus", 25];
```

###  code snipet 5
```// 5. Readonly array
const hari: readonly string[] = ["Senin", "Selasa", "Rabu"];
// hari.push("Kamis"); // Error: Property 'push' does not exist on type 'readonly string[]
```
## Security and Privacy
Penggunaan readonly pada array membantu menjaga integritas data dan mencegah mutasi yang tidak disengaja (side effects) yang dapat merusak state aplikasi.

## Technical Summary 
- Tipe readonly string[] akan dihapus saat kompilasi ke JavaScript; proteksi mutasi hanya berlaku saat compile-time (untuk proteksi runtime gunakan Object.freeze()).
- Mendukung seluruh metode bawaan array JavaScript seperti map, filter, dan reduce dengan dukungan type-safety penuh.

## Spesifications 
Bahasa: TypeScript
Struktur Data: Typed Array (Homogen / Union)
Immutability: Keyword readonly

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 2.1+** | Kompatibel Penuh (`Partial`, `Readonly`, `Pick`, `Record`) | Mendukung penerapan *utility types* dasar seperti `Readonly<T[]>` dan `Record<string, T[]>` untuk struktur array. |
| **TypeScript 2.8+** | Kompatibel Penuh (`Exclude`, `Extract`, `NonNullable`, `ReturnType`) | Mendukung manipulasi dan penyaringan tipe elemen di dalam array (contoh: `Exclude<T, null>[]`). |
| **TypeScript 3.4+** | Kompatibel Penuh (`readonly T[]`, `as const`) | Memperkenalkan sintaks *shorthand* `readonly T[]` sebagai padanan `ReadonlyArray<T>`. |
| **TypeScript 3.5+** | Kompatibel Penuh (`Omit`) | Memungkinkan penggunaan `Omit<Obj, Key>[]` untuk array of objects. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Compile-time only) | Seluruh *utility types* akan dihapus saat proses kompilasi ke JavaScript; yang tersisa hanya struktur *Array* standar JavaScript. |
| **Node.js (v14+)** | Kompatibel Penuh | Dapat dieksekusi setelah dikompilasi ke JS atau langsung

## Reference
- W3Schools. (n.d.). TypeScript Arrays. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_arrays.php
