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
Dalam TypeScript, Special Types adalah tipe data khusus yang mewakili kondisi pengecekan tipe (type checking) atau nilai non-standar di luar tipe primitif umum (string, number, boolean). Pemahaman special types berkaitan langsung dengan explicit type (menulis anotasi tipe secara eksplisit) dan type inference (penyimpulan tipe otomatis oleh compiler TypeScript)

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
let nilaiFleksibel: any = "TypeScript";
nilaiFleksibel = 2026;
nilaiFleksibel = false;

console.log(nilaiFleksibel);


###  code snipet 2
let dataMasuk: unknown = "special-types";

if (typeof dataMasuk === "string") {
  console.log(dataMasuk.toUpperCase());
}


###  code snipet 3
function gagalTotal(pesan: string): never {
  throw new Error(pesan);
}

type Mode = "baca" | "tulis";

function jalankanMode(mode: Mode): string {
  switch (mode) {
    case "baca":
      return "Mode baca aktif";
    case "tulis":
      return "Mode tulis aktif";
    default:
      const tidakTerjangkau: never = mode;
      return tidakTerjangkau;
  }
}


###  code snipet 4
let tokenAktif: string | null = null;
let catatanTambahan: string | undefined = undefined;

tokenAktif = "tok_12345";
catatanTambahan = "Siap digunakan";

console.log(tokenAktif, catatanTambahan);



###  code snipet 5
// Explicit Type
let namaTopik: string = "TypeScript Special Types";

// Type Inference (disimpulkan sebagai number)
let totalSnippet = 5;

// Type Inference tanpa nilai awal (disimpulkan sebagai any)
let wadahKosong;
wadahKosong = "teks awal";
wadahKosong = 99;

console.log(namaTopik, totalSnippet, wadahKosong);


## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- W3Schools. (n.d.). TypeScript Special Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_special_types.php
- ref 2
- Microsoft. (n.d.). Everyday types — TypeScript Handbook. TypeScript Documentation. https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
(Membahas dasar any, null, undefined, serta type annotations dan type inference.)
