---
date: 2026-12-24T09:00:00+00:00
title: "union-types"
group: "typescript"
sorts: 8
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman special types"
---

## General
# TypeScript: Union Types

## Pengertian
Union type dipakai jika sebuah nilai boleh memiliki lebih dari satu tipe. Tandanya `|` (atau).

```ts
let kode: string | number;
kode = 404;    // benar
kode = "404";  // benar
kode = true;   // Error
```

## Di Function

```ts
function cetak(kode: string | number) {
  console.log(`Kode: ${kode}`);
}
```

## Perlu Cek Tipe
Method khusus satu tipe tidak bisa langsung dipakai.

```ts
function besar(nilai: string | number) {
  if (typeof nilai === "string") {
    console.log(nilai.toUpperCase());

    let kodePos: string | number = "15155";
kodePos = 15155;

  } else {
    console.log(nilai);
  }
}
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
none

###  code snipet 2
none

###  code snipet 3
none 

###  code snipet 4
none

###  code snipet 5
none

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
- W3Schools. (n.d.). TypeScript Union Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_union_types.php



