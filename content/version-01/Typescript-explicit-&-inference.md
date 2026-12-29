---
date: 2026-12-24T09:00:00+00:00
title: "explicit-&-inference"
group: "typescript"
sorts: 1
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman explicit inference"
---

## General
Dalam TypeScript, Special Types adalah tipe data khusus yang tidak merujuk pada satu jenis nilai konkret seperti string, number, atau boolean, melainkan mewakili kondisi tertentu dalam sistem pengecekan tipe (type checking). 

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
let nilaiAcak: any = "Halo TypeScript";
nilaiAcak = 42;
nilaiAcak = true;

console.log(nilaiAcak);


###  code snipet 2
let masukan: unknown = "Belajar TypeScript";

if (typeof masukan === "string") {
  console.log(masukan.toUpperCase());
}


###  code snipet 3
function hentikanProses(pesan: string): never {
  throw new Error(pesan);
}

type Bentuk = "persegi" | "lingkaran";

function hitungLuas(bentuk: Bentuk): number {
  switch (bentuk) {
    case "persegi":
      return 16;
    case "lingkaran":
      return 78.5;
    default:
      const tidakTerduga: never = bentuk;
      return tidakTerduga;
  }
}


###  code snipet 4
let dataKosong: null = null;
let statusAwal: undefined = undefined;
let namaPengguna: string | null = null;

namaPengguna = "Aniisa";
console.log(dataKosong, statusAwal, namaPengguna);


###  code snipet 5
// Explicit Type
let judulModul: string = "Special Types";

// Type Inference (otomatis disimpulkan sebagai number)
let jumlahSnippet = 5;

// Type Inference pada variabel tanpa nilai awal (disimpulkan sebagai any)
let nilaiSementara;
nilaiSementara = "teks";
nilaiSementara = 100;

console.log(judulModul, jumlahSnippet, nilaiSementara);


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
- W3Schools. (n.d.). TypeScript Explicit and Inference. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_explicit_inference.php
- ref 2
- Microsoft. (n.d.). Everyday types — TypeScript Handbook. TypeScript Documentation. https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
