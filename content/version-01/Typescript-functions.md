---
date: 2026-12-31T09:00:00+00:00
title: "typescript functions"
group: "typescript"
sorts: 9
terms: "programing"
owner: "aniisatushsofiyah"
description: "rangkuman functions"
---

## General
Function adalah blok kode yang bisa dipanggil berulang kali. Di TypeScript, tipe parameter (masukan) dan return type (hasil) bisa ditentukan.

## Attribute
| Atribut | Keterangan |
|---|---|
| Judul | TypeScript Functions |
| Kategori | TypeScript |
| Penulis | aniisatushsofiyah |
| Tanggal dibuat | 30 Desember 2026 |
| Versi dokumen | 1.0 |
| Status | Draft |
| Level | Pemula |
| Prasyarat | Tipe data dasar TypeScript |
| Bahasa | Indonesia |

## Example 

###  code snipet 1 parameter dan return type
```function tambah(a: number, b: number): number {
  return a + b;
}
tambah(2, 3); // 5
```

###  code snipet 2 void
```function cetak(pesan: string): void {
  console.log(pesan);
}
```

###  code snipet 3 optional dan default parameter
```function sapa(nama: string, gelar?: string, salam: string = "Halo"): string {
  return `${salam}, ${gelar ?? ""} ${nama}`;
}
sapa("Ani");
sapa("Ani", "Dr.", "Selamat pagi");
```

###  code snipet 4 named dan rest parameter
```function bagi({ a, b }: { a: number; b: number }): number {
  return a / b;
}
function jumlah(...angka: number[]): number {
  return angka.reduce((total, n) => total + n, 0);
}
bagi({ a: 10, b: 2 }); // 5
jumlah(1, 2, 3);       // 6
```

###  code snipet 5 function type alias
```type Operasi = (a: number, b: number) => number;
const kali: Operasi = (a, b) => a * b; // a dan b otomatis number
```

## Technical Summary
Jika return type tidak ditulis, TypeScript akan melakukan inferensi berdasarkan pernyataan return.
Parameter opsional harus selalu diletakkan setelah parameter wajib.

## Spesifications
Bahasa: TypeScript
Fitur Utama: Typed Parameters, Return Types, Function Overloads
Kata Kunci: void, never, =>

## Security and Privacy
- Tipe parameter tidak memeriksa data saat program berjalan. Validasi masukan dari pengguna atau API.
-  Hindari parameter tanpa tipe karena bisa menjadi any.
- Jangan mencetak data pribadi atau password ke log.

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| *TypeScript 1.0+* | Kompatibel Penuh | Mendukung deklarasi fungsi bertipe, return type, optional/default parameters, rest parameters, dan function overloading. |
| *TypeScript 2.0+* | Kompatibel Penuh (this parameter, never) | Menambahkan dukungan pengetikan parameter this secara eksplisit serta tipe kembalian never untuk fungsi yang tidak pernah selesai/selalu melempar error. |
| *TypeScript 3.0+* | Kompatibel Penuh (Tuples in rest params) | Memungkinkan penggunaan tipe tuple pada rest parameters (...args: [string, number]). |
| *JavaScript (ES5 / ES6+)* | Kompatibel Penuh (Compile-time only) | Seluruh anotasi tipe parameter, return type, dan overload signatures akan dihapus saat proses kompilasi; hanya implementasi fungsi JavaScript standar yang tersisa. |
| *Node.js (v14+)* | Kompatibel Penuh | Dapat dijalankan setelah dikompilasi ke JS atau menggunakan runner seperti ts-node, tsx, atau Node.js type-stripping. |
| *Browser Modern (Chrome, Firefox, Safari, Edge)* | Kompatibel Penuh | Browser mengeksekusi hasil kompilasi JavaScript (fungsi reguler maupun arrow functions) tanpa memerlukan konfigurasi khusus. |
| *Framework Frontend (React, Vue, Angular, Svelte)* | Kompatibel Penuh | Digunakan secara luas untuk pengetikan event handlers, callbacks, custom hooks, dan component props yang berupa fungsi. |
| *Linter (ESLint / TypeScript-ESLint)* | Kompatibel Penuh | Mendukung aturan khusus seperti @typescript-eslint/explicit-function-return-type untuk memastikan konsistensi tipe kembalian fungsi. |

## Reference
- W3Schools. (n.d.). TypeScript Functions. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_functions.php
