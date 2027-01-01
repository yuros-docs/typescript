---
date: 2026-12-24T09:00:00+00:00
title: "typescript casting"
group: "typescript"
sorts: 10
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman casting"
---

## General
Casting (atau Type Assertion) adalah proses menimpa (override) tipe data yang terdeteksi oleh TypeScript pada suatu variabel. Casting tidak mengubah tipe data aktual pada saat runtime, melainkan hanya memberi tahu kompiler bagaimana memperlakukan variabel tersebut.
 TypeScript: Casting

## Attribute
Kata kunci as: Cara paling umum dan direkomendasikan untuk melakukan casting.
Sintaks <>: Cara alternatif dengan kurung sudut (tidak kompatibel dengan file .tsx/React).
Force Casting: Mengubah tipe melalui unknown terlebih dahulu ((x as unknown) as TargetType).

## Example

###  code snipet 1
```// Casting dengan 'as'
let x: unknown = "halo dunia";
console.log((x as string).length);
```

###  code snipet 2
```// Casting dengan <>
let y: unknown = "belajar typescript";
console.log((<string>y).length);
```

###  code snipet 3
```// Casting elemen DOM di browser
const inputEl = document.getElementById("username") as HTMLInputElement;
if (inputEl) {
  console.log(inputEl.value);
}
```

###  code snipet 4
```// Force casting (berisiko jika tidak hati-hati)
let data = "hello";
// let angka = (data as unknown) as number;
```

###  code snipet 5
```// As Const Assertion (membuat nilai menjadi readonly literal)
const arah = ["utara", "selatan"] as const;
```

## Security and Privacy
Casting memaksa kompiler untuk mempercayai pengembang. Jika tipe yang di-cast tidak sesuai dengan data asli saat runtime, aplikasi dapat mengalami crash atau kerentanan logika. Selalu lakukan validasi runtime sebelum casting data eksternal.

## Technical Summary
Type Assertion murni merupakan instruksi bagi kompiler dan dihapus sepenuhnya pada hasil kompilasi JavaScript.
Tidak melakukan konversi data (berbeda dengan Number("123") atau String(123)).

## Spesifications
Bahasa: TypeScript
Operator: as, <Type>
Konstanta Literal: as const

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| *TypeScript 1.0+* | Kompatibel Penuh (<Type>) | Sintaks angle-bracket (<string>x) sudah tersedia sejak rilis awal TypeScript, tetapi tidak bisa digunakan di dalam file .tsx. |
| *TypeScript 1.6+* | Kompatibel Penuh (as) | Memperkenalkan sintaks as (x as string) agar type casting kompatibel dengan sintaks JSX/TSX. |
| *JavaScript (ES5 / ES6+)* | Kompatibel Penuh (Compile-time only) | Seluruh anotasi casting akan dihapus saat proses kompilasi; tidak ada konversi tipe data yang terjadi saat runtime. |
| *React / JSX (.tsx)* | Kompatibel (Hanya as) | Wajib menggunakan sintaks as karena sintaks angle-bracket (<>) bentrok dengan tag elemen

## Reference
- W3Schools. (n.d.). TypeScript Casting. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_casting.php
