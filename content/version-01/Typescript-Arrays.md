---
date: 2026-12-24T09:00:00+00:00
title: "arrays"
group: "typescript"
sorts: 3
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman special types"
---

## General
# TypeScript: Special Types

## any
Mematikan pengecekan tipe. Pakai seperlunya.

```ts
let a: any = true;
a = "teks"; // boleh
```

## unknown
Bisa berisi apa saja, tetapi tipenya harus diperjelas sebelum dipakai. Lebih aman daripada `any`.

```ts
let u: unknown = "halo";
if (typeof u === "string") {
  console.log(u.toUpperCase());
}
```

## never
Untuk nilai yang tidak pernah ada, misalnya function yang selalu melempar error.

```ts
function gagal(pesan: string): never {
  throw new Error(pesan);
}
```

## undefined & null
- `undefined`: belum diberi nilai.
- `null`: sengaja dikosongkan.

Jika `strictNullChecks` aktif, keduanya tidak bisa asal dimasukkan ke tipe lain.

```ts
let nama: string | null = null;
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
let dataBebas: any = 100;
dataBebas = "sekarang jadi teks";

###  code snipet 2
let masukan: unknown = "Belajar TS";
if (typeof masukan === "string") {

###  code snipet 3
console.log(masukan.toUpperCase());
}


###  code snipet 4
function lemparError(pesan: string): never {
  throw new Error(pesan);
}

###  code snipet 5
let nilaiKosong: undefined = undefined;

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
