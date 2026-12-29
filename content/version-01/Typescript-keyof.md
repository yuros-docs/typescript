---
date: 2026-12-24T09:00:00+00:00
title: "keyof"
group: "typescript"
sorts: 14
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman keyof"
---

## General
---
date: 2026-12-24T09:00:00+00:00
title: "specia-types"
group: "typescript"
sorts: 1
terms: "programing"
owner: aniisatushsofiyah
description: "rangkuman special types"
---

## General


## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
interface Karyawan {
  nama: string;
  gaji: number;
}
type KunciKaryawan = keyof Karyawan; // "nama" | "gaji"

###  code snipet 2
function ambilProperti<T, K extends keyof T>(objek: T, kunci: K): T[K] {
  return objek[kunci];
}

###  code snipet 3
const data = { judul: "Catatan", jumlah: 3 };
let kunciValid: keyof typeof data = "judul";

###  code snipet 4
type Opsi = "kecil" | "besar";
type LabelOpsi = Record<keyof { kecil: string; besar: string }, string>;

###  code snipet 5
function ubahNilai<T, K extends keyof T>(target: T, kunci: K, nilaiBaru: T[K]): void {
  target[kunci] = nilaiBaru;
}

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
- ref 2


Jelaskan

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1

###  code snipet 2

###  code snipet 3

###  code snipet 4

###  code snipet 5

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
- W3Schools. (n.d.). TypeScript Keyof. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_keyof.php
