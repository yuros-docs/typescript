---
date: 2026-12-24T09:00:00+00:00
title: "typescript basic generich"
group: "typescript"
sorts: 12
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman basic generics"
---

## General
Generics memungkinkan pengembang membuat type variables (variabel tipe, biasanya ditulis <T>) yang dapat digunakan untuk membuat komponen kode yang bekerja pada berbagai tipe data tanpa kehilangan keamanan tipe (type-safety).

## Attribute
Reusability: Satu fungsi atau class dapat melayani banyak tipe data.
Type Safety: Tidak perlu mengorbankan keamanan tipe dengan menggunakan any.
Constraints (extends): Membatasi tipe generic agar hanya menerima tipe tertentu.

## Example

###  code snipet 1
```// Fungsi Generic sederhana
function createPair<S, T>(v1: S, v2: T): [S, T] {
  return [v1, v2];
}
console.log(createPair<string, number>("hello", 42));
```

###  code snipet 2
```// Class Generic
class NamedValue<T> {
  private _value: T | undefined;
  constructor(private name: string) {}
  public setValue(value: T) { this._value = value; }
  public getValue(): T | undefined { return this._value; }
}
```

###  code snipet 3
```// Type Alias dengan Generic
type Wrapped<T> = { value: T };
const wrappedValue: Wrapped<number> = { value: 10 };
```

###  code snipet 4
```// Generic dengan Constraint (extends)
function cetakPanjang<T extends { length: number }>(item: T): number {
  return item.length;
}
cetakPanjang("Halo"); // Valid
```

###  code snipet 5
```// Default Value pada Generic
interface Kotak<T = string> {
  isi: T;
}
const kotakDefault: Kotak = { isi: "Teks" };
```

## Security and Privacy
Generics menggantikan kebutuhan akan tipe any pada kode yang fleksibel, sehingga integritas dan keamanan tipe data tetap terjaga di seluruh alur aplikasi.

## Technical Summary
Tipe generic <T> diinferensi secara otomatis oleh TypeScript saat fungsi dipanggil jika tidak disebutkan secara eksplisit.
Menghasilkan kode JavaScript tanpa overhead tambahan saat runtime.

## Spesifications
Bahasa: TypeScript
Sintaks: <T>, <K, V>, <T extends U>
Konsep: Parametric Polymorphism

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 1.0+** | Kompatibel Penuh | Dukungan dasar *generics* pada fungsi, *interface*, dan *class* sudah tersedia sejak rilis awal TypeScript. |
| **TypeScript 2.3+** | Kompatibel Penuh (Default Type Parameters) | Mendukung nilai *default* untuk parameter tipe generik (misalnya `<T = string>`). |
| **TypeScript 5.0+** | Kompatibel Penuh (`const` Type Parameters) | Memperkenalkan modifier `const` pada parameter tipe generik (`<const T>`) untuk inferensi nilai literal yang lebih akurat. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Compile-time only) | Seluruh sintaks *generics* (`<T>`, `extends`, dll.) akan dihapus sepenuhnya (*type erasure*) saat dikompilasi ke JavaScript. |
| **Node.js (v14+)** | Kompatibel Penuh | Dapat dijalankan setelah proses kompilasi ke JS atau langsung menggunakan *runner* seperti `ts-node`, `tsx`, atau dukungan *type-stripping* bawaan Node.js. |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser hanya mengeksekusi kode JavaScript hasil kompilasi sehingga tidak ada kendala kompatibilitas. |
| **Framework Frontend (React, Vue, Angular, Svelte)** | Kompatibel Penuh | Sangat umum digunakan untuk membuat komponen *reusable*, *custom hooks*, dan *props* yang bersifat dinamis namun tetap *type-safe*. |
| **Linter (ESLint / TypeScript-ESLint)** | Kompatibel Penuh | Mendukung aturan validasi untuk menjaga konsistensi penulisan dan mencegah parameter generik yang tidak terpakai. |

## Reference
- W3Schools. (n.d.). TypeScript Basic Generics. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_basic_generics.php
