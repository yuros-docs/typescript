---
date: 2026-12-24T09:00:00+00:00
title: "typescript aliases & interfaces"
group: "typescript"
sorts: 7
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman aliases interfaces"
---
 
## General
TypeScript memungkinkan pembuatan definisi tipe kustom yang dapat digunakan kembali melalui Type Aliases (type) dan Interfaces (interface). Keduanya membantu menjaga konsistensi struktur data di seluruh aplikasi.

## Attribute
Type Alias: Dapat digunakan untuk tipe primitif, union, tuple, dan objek.
Interface: Dirancang khusus untuk mendefinisikan struktur objek dan mendukung pewarisan (inheritance) dengan extends.
Declaration Merging: interface dapat digabungkan jika dideklarasikan ulang dengan nama yang sama, sedangkan type tidak bisa.

## Example

###  code snipet 1
```// Type Alias untuk tipe primitif
type ID = string | number;
let userId: ID = "USR-01";
```

###  code snipet 2
```// Interface untuk objek
interface PersegiPanjang {
  tinggi: number;
  lebar: number;
}
const kotak: PersegiPanjang = { tinggi: 20, lebar: 10 };
```

###  code snipet 3
```// Pewarisan (Extending) Interface
interface KotakBerwarna extends PersegiPanjang {
  warna: string;
}
const kotakMerah: KotakBerwarna = { tinggi: 10, lebar: 10, warna: "merah" };
```

###  code snipet 4
```// Type Alias untuk objek dengan intersection (&)
type Hewan = { nama: string };
type Kucing = Hewan & { suara: string };
const kucingSaya: Kucing = { nama: "Milo", suara: "Meong" };
```

###  code snipet 5
```// Declaration Merging pada Interface
interface Pengguna {
  nama: string;
}
interface Pengguna {
  email: string;
}
const p: Pengguna = { nama: "Aniisa", email: "aniisa@contoh.com" };
```

## Security and Privacy
Penggunaan interface atau type sebagai kontrak data memastikan tidak ada data sensitif atau properti tak dikenal yang lolos ke lapisan logika bisnis atau dikirim ke client tanpa sengaja.

## Technical Summary
- Baik type maupun interface bersifat zero-cost abstraction (dihapus seluruhnya saat dikompilasi ke JavaScript).
- Disarankan menggunakan interface untuk kontrak API/OOP dan type untuk union atau utility types.

## Spesifications
Bahasa: TypeScript
Kata Kunci: type, interface, extends
Paradigma: Contract-based Programming

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 1.0+** | Kompatibel Penuh (`interface`) | `interface` sudah tersedia sejak rilis awal TypeScript untuk mendefinisikan struktur objek. |
| **TypeScript 1.4+** | Kompatibel Penuh (`type`) | Memperkenalkan *Type Aliases* (`type`) untuk memberi nama pada tipe data primitif, *union*, *tuple*, maupun objek. |
| **TypeScript 2.0–4.x+** | Kompatibel Penuh | Mendukung fitur lanjutan seperti *discriminated unions*, *mapped types*, *conditional types*, dan *recursive type aliases*. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Compile-time only) | Seluruh deklarasi `type` dan `interface` dihapus sepenuhnya saat kompilasi ke JavaScript sehingga tidak membebani ukuran file *runtime*. |
| **Node.js (v14+)** | Kompatibel Penuh | Dapat digunakan setelah dikompilasi ke JS atau dijalankan langsung melalui *runner* seperti `ts-node`, `tsx`, atau Node.js *type-stripping*. |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser hanya mengeksekusi hasil kompilasi JavaScript tanpa memerlukan konfigurasi khusus. |
| **Framework Frontend (React, Vue, Angular, Svelte)** | Kompatibel Penuh | Digunakan secara luas untuk mendefinisikan tipe *props*, *state*, *model data

## Reference
- W3Schools. (n.d.). TypeScript Aliases and Interfaces. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_aliases_and_interfaces.php

