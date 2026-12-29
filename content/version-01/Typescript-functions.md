---
date: 2026-12-24T09:00:00+00:00
title: "functions"
group: "typescript"
sorts: 9
terms: "programing"
owner: aniisatushsofiyah
description: "rangkuman functions"
---

## General
# TypeScript: Functions

## Return Type
Tipe data nilai yang dikembalikan fungsi ditulis setelah tanda kurung parameter. Jika tidak ditulis, TypeScript akan menebaknya otomatis (*inference*).

```ts
function getTime(): number {
  return new Date().getTime();
}
```

## Void Return Type
Gunakan `void` untuk fungsi yang tidak mengembalikan nilai apa pun.

```ts
function printHello(): void {
  console.log("Hello!");
}
```

## Parameters
Parameter fungsi diberi tipe seperti variabel biasa. Jika tidak ditulis, tipenya bawaannya adalah `any`.

```ts
function multiply(a: number, b: number) {
  return a * b;
}
```

## Optional Parameters
Gunakan tanda `?` agar parameter boleh tidak diisi saat fungsi dipanggil.

```ts
function add(a: number, b: number, c?: number) {
  return a + b + (c || 0);
}
```

## Default Parameters
Nilai bawaan ditulis setelah anotasi tipe. Tipe juga bisa ditebak otomatis dari nilai bawaannya.

```ts
function pow(value: number, exponent: number = 10) {
  return value ** exponent;
}
```

## Named Parameters
Menggunakan objek (*destructuring*) dengan tipe yang ditentukan pada setiap propertinya.

```ts
function divide({ dividend, divisor }: { dividend: number; divisor: number }) {
  return dividend / divisor;
}
```

## Rest Parameters
Menampung sisa argumen sebagai *array*, sehingga tipenya harus berupa *array*.

```ts
function addAll(a: number, b: number, ...rest: number[]) {
  return a + b + rest.reduce((p, c) => p + c, 0);
}
```

## Type Alias
Tipe fungsi dapat dipisahkan menggunakan `type` (mirip sintaks *arrow function*), sehingga tipe parameter bisa otomatis mengikuti.

```ts
type Negate = (value: number) => number;

const negateFunction: Negate = (value) => value * -1;
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
function tambah(a: number, b: number): number {
  return a + b;
}

###  code snipet 2
function sapa(nama: string): void {
  console.log(`Halo, ${nama}!`);
}

###  code snipet 3
function perkenalkan(nama: string, gelar?: string): string {
  return gelar ? `${nama}, ${gelar}` : nama;
}

###  code snipet 4
function hitungDiskon(harga: number, diskon: number = 0.1): number {
  return harga - harga * diskon;
}

###  code snipet 5
type OperasiHitung = (x: number, y: number) => number;
const kali: OperasiHitung = (x, y) => x * y;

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
- W3Schools. (n.d.). TypeScript Functions. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_functions.php
