---
date: 2026-12-24T09:00:00+07:00
title: "TS conditional"
group: TypeScript 
sorts: 10
terms: "programing"
owner: Salsa Amanatussaadah 
description: Penjelasan TS Conditional Types dalam bahasa Indonesia beserta contoh kode

---

## General
Conditional type adalah tipe yang ditentukan oleh suatu kondisi, mirip operator ternary. Bentuknya T extends U ? X : Y, artinya jika T cocok dengan U maka hasilnya X, jika tidak Y. Kata kunci infer dipakai untuk "menangkap" sebagian tipe. Jika T berupa union, kondisi diterapkan ke tiap anggotanya (distributive).

## Attribute
fitur utama dari TS conditional ini extends, infer, distributive

## Example
berikut 5 contoh kode untuk TS conditional

###  code snipet 1 Kondisi dasar
```ts
type ApakahString<T> = T extends string ? "ya" : "tidak";

const a: ApakahString<"halo"> = "ya";
const b: ApakahString<number> = "tidak";
```

###  code snipet 2 Mengambil tipe elemen array dengan infer
```ts
type Elemen<T> = T extends (infer U)[] ? U : T;

const x: Elemen<number[]> = 10;
const y: Elemen<string> = "bukan array";
```

###  code snipet 3 Mengambil tipe isi Promise (rekursif)
```ts
type Buka<T> = T extends Promise<infer U> ? Buka<U> : T;

const hasil: Buka<Promise<Promise<number>>> = 42;
```

###  code snipet 4 Distributive dan non-distributive
```ts
type KeArray<T> = T extends unknown ? T[] : never;
type KeArraySatu<T> = [T] extends [unknown] ? T[] : never;

type A = KeArray<string | number>;      // string[] | number[]
type B = KeArraySatu<string | number>;  // (string | number)[]

const a: A = ["x", "y"];
const b: B = ["x", 1];
```

###  code snipet 5 Conditional type bawaan
```ts
type Status = "aktif" | "nonaktif" | null;

type TanpaNull = NonNullable<Status>;              // "aktif" | "nonaktif"
type HanyaAktif = Extract<Status, "aktif">;        // "aktif"
type SelainAktif = Exclude<Status, "aktif">;       // "nonaktif" | null
```

## Security and Privacy
Conditional type tidak memvalidasi data saat program berjalan.

## Technical Summary
Berbentuk T extends U ? X : Y dan dihitung saat kompilasi.

## Spesifications
none

## Compability
| Teknologi| keterangan| 
|------|------|
| Generics| selalu dipakai bersamaan dnegan para meter|
| Utility Type| Dasar dari Exclude, Extract, ReturnType|
| JavaScript| tidak menghasilkan kode|

## Reference
- W3Schools. (n.d.-n). TypeScript conditional types. https://www.w3schools.com/typescript/typescript_conditional_types.php
