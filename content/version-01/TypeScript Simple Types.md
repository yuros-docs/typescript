---
date: 2026-12-28 22:05:00 +0700
title: "TypeScript Simple Types"
group: TypeScript
sorts: 71
terms: programming
owner: Agesti Rahmi Gusmita 
description: "Penjelasan TypeScript Simple Types dalam bahasa Indonesia beserta contoh kode"
---

## General

**Simple types** adalah tipe primitif dasar: `boolean`, `number`, `string`, `bigint`, dan `symbol`. Tipe yang lebih kompleks dibangun dari tipe ini.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | TypeScript Simple Types |
| Kelompok | TypeScript |
| Fitur utama | `boolean`, `number`, `string`, `bigint`, `symbol` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Boolean

```ts
let aktif: boolean = true;
let selesai = false; // disimpulkan boolean
```

### Code snippet 2: Number

```ts
let desimal: number = 10;
let hex: number = 0xff;
let biner: number = 0b1010;
let oktal: number = 0o17;
```

### Code snippet 3: String

```ts
let nama: string = "Rani";
let sapa: string = `Halo ${nama}`;
```

### Code snippet 4: BigInt (target ES2020 ke atas)

```ts
const besar: bigint = 9007199254740993n;
const hasil = besar + 1n;
```

### Code snippet 5: Symbol

```ts
const kunci: symbol = Symbol("id");
const data = { [kunci]: 1 };
```

## Security and Privacy

`number` tidak presisi untuk bilangan bulat di atas 2^53 - 1. Gunakan `bigint`.

## Technical Summary

Gunakan huruf kecil (`string`, bukan `String`).

## Specifications

Mengikuti tipe primitif JavaScript.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| JavaScript | Sama dengan primitifnya |
| ES2020 ke atas | Untuk `bigint` |
| JSON | Tidak mendukung `bigint` dan `symbol` secara langsung |

## Reference

- [W3Schools: TypeScript Simple Types](https://www.w3schools.com/typescript/typescript_simple_types.php)
