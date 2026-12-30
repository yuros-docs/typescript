---
date: 2026-12-24T09:00:00+00:00
title: "typescript utility types"
group: "typescript"
sorts: 13
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman utility types"
---

## General
TypeScript menyediakan sejumlah besar Utility Types (Tipe Utilitas) bawaan untuk memudahkan transformasi tipe data yang umum dilakukan. Dengan Utility Types, Anda dapat memodifikasi tipe yang sudah ada tanpa harus menulis ulang definisinya

## Attribute
Partial<T>: Mengubah semua properti menjadi opsional.
Required<T>: Mengubah semua properti menjadi wajib.
Record<K, T>: Mendefinisikan tipe objek dengan kunci spesifik dan nilai bertipe tertentu.
Pick<T, K> & Omit<T, K>: Memilih atau membuang properti tertentu dari suatu tipe.
Readonly<T>: Membuat semua properti tidak dapat diubah.

## Example
###  code snipet 1
```interface Point {
  x: number;
  y: number;
}
// Partial: x dan y menjadi opsional
let pointPart: Partial<Point> = {};
pointPart.x = 10;
```

###  code snipet 2
```interface Car {
  make: string;
  model: string;
  mileage?: number;
}
// Required: mileage menjadi wajib
let myCar: Required<Car> = { make: "Ford", model: "Focus", mileage: 12000 };
```

###  code snipet 3
```// Record: membuat objek key-value
const nameAgeMap: Record<string, number> = {
  "Aniisa": 22,
  "Budi": 25
};
```

###  code snipet 4
```interface Person {
  name: string;
  age: number;
  location?: string;
}
// Omit: menghapus properti age dan location
const bob: Omit<Person, "age" | "location"> = { name: "Bob" };
```

###  code snipet 5
```// Pick: hanya mengambil properti name
const alice: Pick<Person, "name"> = { name: "Alice" };
```

## Security and Privacy
Utility type Omit sangat berguna untuk menghapus data sensitif (seperti password) dari tipe objek User sebelum dikirim ke lapisan frontend atau dikembalikan oleh API.

## Technical Summary
Utility Types bekerja menggunakan Mapped Types dan Conditional Types di balik layar.
Tersedia secara global di seluruh proyek TypeScript tanpa perlu import.

## Spesifications
Bahasa: TypeScript
Daftar Populer: Partial, Required, Readonly, Record, Pick, Omit, Exclude, Extract
Cakupan: Global (Built-in)

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| *TypeScript 2.1+* | Kompatibel (Partial, Readonly, Record, Pick) | Merupakan batch awal utility types berbasis mapped types. |
| *TypeScript 2.8+* | Kompatibel (Exclude, Extract, NonNullable, ReturnType, InstanceType) | Ditambahkan seiring hadirnya fitur conditional types. |
| *TypeScript 3.1 – 3.5+* | Kompatibel (Parameters, ConstructorParameters, Required, Omit) | Required (2.8), Parameters (3.1), dan Omit (3.5) melengkapi manipulasi objek dan fungsi. |
| *TypeScript 4.5+* | Kompatibel Penuh (Awaited) | Memperkenalkan Awaited<Type> untuk mengekstrak tipe hasil dari Promise. |
| *JavaScript (ES5 / ES6+)* | Kompatibel Penuh (Compile-time only) | Seluruh utility types hanya digunakan saat pengecekan tipe dan dihapus sepenuhnya saat dikompilasi ke JavaScript. |
| *Node.js (v14+)* | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JS atau menggunakan runner seperti ts-node, tsx, maupun type-stripping. |
| *Browser Modern (Chrome, Firefox, Safari, Edge)* | Kompatibel Penuh | Browser hanya mengeksekusi output JavaScript hasil kompilasi tanpa memerlukan polyfill. |
| *Framework Frontend (React, Vue, Angular, Svelte)* | Kompatibel Penuh | Sangat umum dipakai, misalnya Partial<Props> untuk optional props atau Omit untuk form state. |
| *Linter (ESLint / TypeScript-ESLint)* | Kompatibel Penuh | Mendukung penuh analisis utility types selama tsconfig.json terkonfigurasi dengan benar. |

## Reference
- W3Schools. (n.d.). TypeScript Utility Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_utility_types.php
