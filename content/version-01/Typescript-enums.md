---
date: 2026-12-24T09:00:00+00:00
title: "typescript enums"
group: "typescript"
sorts: 6
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman enums"
---

## General
Enum adalah kelas khusus di TypeScript yang merepresentasikan sekelompok konstanta (variabel yang tidak dapat diubah). Enum terbagi menjadi dua jenis utama: Numeric Enum dan String Enum.

## Attribute
- Numeric Enums: Secara otomatis diberi nilai angka mulai dari 0 dan bertambah satu (auto-increment).
- String Enums: Setiap anggota harus diinisialisasi dengan nilai string literal secara eksplisit.
- Keterbacaan: Menggantikan magic numbers atau magic strings dengan nama yang deskriptif.

## Example

###  code snipet 1
```// Numeric Enum (Default mulai dari 0)
enum ArahMataAngin {
  Utara,
  Timur,
  Selatan,
  Barat
}
let arahSekarang = ArahMataAngin.Utara; // 0
```

###  code snipet 2
```// Numeric Enum dengan nilai awal kustom
enum StatusCode {
  NotFound = 404,
  Success = 200,
  Accepted = 202,
  BadRequest = 400
}
console.log(StatusCode.Success); // 200
```

###  code snipet 3
```// String Enum
enum Warna {
  Merah = "RED",
  Hijau = "GREEN",
  Biru = "BLUE"
}
let warnaFavorit: Warna = Warna.Biru;
```

###  code snipet 4
```// Enum sebagai parameter fungsi
function tanganiStatus(status: StatusCode) {
  if (status === StatusCode.Success) {
    console.log("Permintaan berhasil!");
  }
}
```

###  code snipet 5
```// Const Enum (optimasi ukuran kode JS)
const enum Role {
  Admin = "ADMIN",
  User = "USER"
}
let peran = Role.Admin;
```

## Security and Privacy
Menggunakan Enum untuk peran pengguna (roles) atau kode status mencegah kesalahan ketik (typo) dalam pemeriksaan hak akses (authorization) yang dapat menyebabkan celah keamanan.

## Technical Summary
Berbeda dengan fitur TypeScript lainnya yang dihapus saat kompilasi, Enum menghasilkan objek JavaScript aktual saat runtime (kecuali const enum).
Numeric Enum mendukung reverse mapping (mendapatkan nama kunci dari nilainya).

## Spesifications
Bahasa: TypeScript
Jenis Enum: Numeric, String, Heterogeneous, Const Enum
Output JS: Objek IIFE (Immediately Invoked Function Expression)

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 0.8+** | Kompatibel Penuh | Mendukung *numeric enums* dan *const enums* sejak versi awal pengembangan TypeScript. |
| **TypeScript 2.4+** | Kompatibel Penuh | Memperkenalkan dukungan untuk *string enums* yang nilainya lebih mudah dibaca saat *debugging*. |
| **JavaScript (ES5 / ES6+)** | Kompatibel Penuh (Dengan *Runtime Overhead*) | Berbeda dengan tipe lain, *regular enum* dikompilasi menjadi objek JavaScript (IIFE) di *runtime*. `const enum` akan dihapus dan nilainya langsung di-*inline*. |
| **Node.js (v14+)** | Kompatibel Penuh (Perlu Kompilasi) | Dapat dijalankan setelah dikompilasi ke JS. Pada mode *type-stripping* bawaan Node.js terbaru, *regular enum* tidak didukung secara langsung tanpa *transpiler* seperti `tsc`, `ts-node`, atau `tsx`. |
| **Babel / SWC / esbuild** | Kompatibel Terbatas | Mendukung *regular enum*, namun memiliki batasan pada *const enum* dan *cross-file enum* saat kompilasi per-file (`isolatedModules: true`). |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser mengeksekusi hasil kompilasi objek JavaScript tanpa memerlukan konfigurasi tambahan. |
| **Framework Frontend (React, Vue, Angular, Svelte)** | Kompatibel Penuh | Dapat digunakan langsung untuk manajemen *state*, status UI, atau *routing* di seluruh *framework* modern. |
| **Linter (ESLint / TypeScript-ESLint)** | Kompatibel Penuh | Menyediakan aturan khusus seperti `@typescript-eslint/no-duplicate-enum-values` dan `prefer-literal-enum-member`. |

## Reference
- W3Schools. (n.d.). TypeScript Enums. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_enums.php
