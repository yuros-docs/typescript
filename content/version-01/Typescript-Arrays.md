---
date: 2026-12-24T09:00:00+00:00
title: "arrays"
group: "typescript"
sorts: 3
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman arrays"
---

## General
Di TypeScript, Array digunakan untuk menyimpan kumpulan nilai dengan tipe yang sama atau gabungan tipe tertentu. Kamu bisa menuliskan tipenya secara eksplisit (seperti number[] atau Array<string>) maupun membiarkan TypeScript menyimpulkannya lewat type inference.

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
// 1. Explicit type dengan sintaks []
const buah: string[] = ["Apel", "Jeruk", "Mangga"];


###  code snipet 2
// 2. Explicit type dengan generic Array<T>
const nilai: Array<number> = [80, 90, 95];


###  code snipet 3
// 3. Type inference dari nilai awal
const kota = ["Jakarta", "Bandung", "Surabaya"]; // disimpulkan sebagai string[]
// kota.push(123); // Error: Argument of type 'number' is not assignable to parameter of type 'string'

###  code snipet 4
// 4. Union type pada array
const campuran: (string | number)[] = ["Skor", 100, "Bonus", 25];

###  code snipet 5
// 5. Readonly array
const hari: readonly string[] = ["Senin", "Selasa", "Rabu"];
// hari.push("Kamis"); // Error: Property 'push' does not exist on type 'readonly string[]'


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
- W3Schools. (n.d.). TypeScript Arrays. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_arrays.php
