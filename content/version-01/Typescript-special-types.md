---
date: 2026-12-24T09:00:00+00:00
title: "specia-types"
group: "typescript"
sorts: 2
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman special types"
---

## General
Special types adalah tipe dengan perilaku khusus di TypeScript:

• any: boleh berisi apa saja, tanpa pengecekan tipe.

• unknown: boleh berisi apa saja, tetapi harus dicek sebelum dipakai.

• never: nilai yang tidak pernah ada.

• undefined: nilai belum diisi.

• null: nilai sengaja dikosongkan.

## Attribute
none
## Example

Conain of example of code

###  code snipet 1 any
let data: any = "halo";
data = 10;
data = true; // tidak ada error

###  code snipet 2 unknown 
let input: unknown = "halo";

if (typeof input === "string") {
  console.log(input.toUpperCase());
}

###  code snipet 3 never pada function
function gagal(pesan: string): never {
  throw new Error(pesan);
}

###  code snipet 4 never untuk memastikan semua kasus ditangani
type Bentuk = "persegi" | "lingkaran";

function cek(bentuk: Bentuk): string {
  switch (bentuk) {
    case "persegi":
      return "4 sisi";
    case "lingkaran":
      return "tanpa sudut";
    default: {
      const sisa: never = bentuk;
      return sisa;
    }
  }
}


###  code snipet 5 undefined dan null
function sapa(nama?: string | null): string {
  return "Halo, " + (nama ?? "teman");
}

sapa();      // "Halo, teman"
sapa(null);  // "Halo, teman"
sapa("Ani"); // "Halo, Ani"


## Security and Privacy
any mematikan pengecekan tipe, jadi kesalahan bisa lolos sampai program berjalan

## Technical Summary
none

## Specifications

| Tipe | Tersedia sejak | Opsi compiler terkait | Ciri utama |
|---|---|---|---|
| `any` | Versi awal | `noImplicitAny` | Pengecekan tipe dimatikan |
| `unknown` | TypeScript 3.0 | Tidak ada opsi khusus | Harus dipersempit sebelum dipakai |
| `never` | TypeScript 2.0 | Tidak ada opsi khusus | Tidak bisa diisi nilai apa pun selain `never` |
| `undefined` | Versi awal | `strictNullChecks` | Nilai belum diisi |
| `null` | Versi awal | `strictNullChecks` | Nilai sengaja dikosongkan |

Opsi `noImplicitAny` dan `strictNullChecks` aktif jika `strict: true` di `tsconfig.json`.

## Compability
none

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- W3Schools. (n.d.). TypeScript Special Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_special_types.php
- ref 2
- Microsoft. (n.d.). Everyday types — TypeScript Handbook. TypeScript Documentation. https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
(Membahas dasar any, null, undefined, serta type annotations dan type inference.)
