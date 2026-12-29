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
// Explicit type: any
let data: any = "Halo TypeScript";
data = 100;       // Valid, tidak ada error
data = true;      // Valid, tidak ada error

// Tidak ada peringatan saat memanggil properti/method yang mungkin tidak ada
// data.methodYangTidakAda(); // Bisa menyebabkan error saat runtime


###  code snipet 2
let input: unknown = "Belajar TypeScript";

// input.toUpperCase(); // Error! Tidak bisa langsung digunakan

if (typeof input === "string") {
  // Aman digunakan setelah type narrowing
  console.log(input.toUpperCase()); // Output: BELAJAR TYPESCRIPT
}


###  code snipet 3
// Explicit return type: never
function throwError(message: string): never {
  throw new Error(message);
}

// Type Inference: variabel di dalam kondisi yang mustahil
function checkValue(x: string | number) {
  if (typeof x === "string") {
    return x.length;
  } else if (typeof x === "number") {
    return x.toFixed(2);
  } else {
    // TypeScript otomatis menyimpulkan x bertipe 'never'
    const unreachable: never = x;
    return unreachable;
  }
}


###  code snipet 4
// Explicit type
let kosong: null = null;
let belumAda: undefined = undefined;

// Sering digunakan bersama Union Type
let namaUser: string | null = null;
namaUser = "Aniisa";


###  code snipet 5
// Explicit Type (tipe ditulis langsung)
let greeting: string = "Selamat pagi";

// Type Inference (TypeScript menebak tipenya sebagai 'number')
let score = 95;
// score = "seratus"; // Error! Type 'string' is not assignable to type 'number'

// Hati-hati: variabel tanpa nilai awal dan tanpa anotasi akan diinferensi sebagai 'any'
let bebas;
bebas = "teks";
bebas = 123;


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
