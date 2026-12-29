---
date: 2026-12-24T09:00:00+00:00
title: "basic-generich"
group: "typescript"
sorts: 12
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman basic generics"
---

## General
# TypeScript: Basic Generics

## Pengertian
Generic adalah "variabel tipe", sehingga kode bisa dipakai ulang untuk berbagai tipe. Biasanya ditulis `<T>`.

## Generic Function

```ts
function pasangan<S, T>(a: S, b: T): [S, T] {
  return [a, b];
}
pasangan<string, number>("Budi", 20);
pasangan("Ani", true); // tipe ditebak otomatis
```

## Generic Class

```ts
class Kotak<T> {
  constructor(private isi: T) {}
  ambil(): T {
    return this.isi;
  }
}
const k = new Kotak<number>(10);
```

## Generic Type Alias

```ts
type Bungkus<T> = { nilai: T };
const data: Bungkus<string> = { nilai: "halo" };
```

## Default Type
Dipakai jika tipe tidak ditentukan dan tidak bisa ditebak.

```ts
type Hasil<T = string> = { data: T };
const h: Hasil = { data: "ok" };
```

## Constraint dengan extends
Membatasi tipe yang boleh dipakai.

```ts
function cetak<T extends string | number>(nilai: T): T {
  console.log(nilai);
  return nilai;
}
cetak(true); // Error
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
function bungkusNilai<T>(nilai: T): T {
  return nilai;
}
const hasilTeks = bungkusNilai<string>("Belajar");

###  code snipet 2
function ambilPertama<T>(arr: T[]): T | undefined {
  return arr[0];
}
const angkaPertama = ambilPertama([10, 20, 30]); // T disimpulkan sebagai number

###  code snipet 3
function buatPasangan<K, V>(kunci: K, nilai: V): { kunci: K; nilai: V } {
  return { kunci, nilai };
}

###  code snipet 4
interface Kotak<T> {
  isi: T;
}
const kotakAngka: Kotak<number> = { isi: 99 };

###  code snipet 5
function cetakPanjang<T extends { length: number }>(item: T): number {
  return item.length;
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
- W3Schools. (n.d.). TypeScript Basic Generics. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_basic_generics.php
