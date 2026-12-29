---
date: 2026-12-24T09:00:00+00:00
title: "Aliases-&-interfaces"
group: "typescript"
sorts: 7
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman aliases interfaces"
---

## General
# TypeScript: Type Aliases & Interfaces

## Type Alias
Memberi nama pada sebuah tipe agar bisa dipakai ulang.

```ts
type ID = number;
type Status = "sukses" | "gagal"; // union
```

## Interface
Mendefinisikan bentuk object.

```ts
interface User {
  id: ID;
  nama: string;
}
const user: User = { id: 1, nama: "Budi" };
```

## Extending
Interface baru bisa mewarisi properti interface lain.

```ts
interface Admin extends User {
  level: number;
}
```

## Intersection
Type alias bisa digabung dengan `&`.

```ts
type Member = User & { aktif: boolean };
```

## Declaration Merging
Interface dengan nama sama akan digabung. Type alias tidak bisa.

```ts
interface Buku { judul: string }
interface Buku { harga: number }
// Buku punya judul dan harga
```

## Kapan Dipakai?
- **interface:** bentuk object.
- **type:** union, intersection, dan tipe primitif.

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
type IDPengguna = string | number;
let id: IDPengguna = "USR-01";

###  code snipet 2
type Mahasiswa = {
  nama: string;
  nim: string;
};
const mhs: Mahasiswa = { nama: "Dina", nim: "123456" };

###  code snipet 3
interface Kendaraan {
  merek: string;
  tahun: number;
}
const mobil: Kendaraan = { merek: "Toyota", tahun: 2024 };

###  code snipet 4
interface Hewan {
  nama: string;
}
interface Kucing extends Hewan {
  warnaBulu: string;
}
const kucingSaya: Kucing = { nama: "Mochi", warnaBulu: "Putih" };

###  code snipet 5
type Bernama = { nama: string };
type Berumur = { umur: number };
type Orang = Bernama & Berumur;
const orang: Orang = { nama: "Tari", umur: 20 };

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
- W3Schools. (n.d.). TypeScript Aliases and Interfaces. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_aliases_and_interfaces.php

