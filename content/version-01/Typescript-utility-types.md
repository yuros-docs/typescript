---
date: 2026-12-24T09:00:00+00:00
title: "utility-types"
group: "typescript"
sorts: 13
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman utility types"
---

## General


## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
interface Tugas {
  judul: string;
  selesai: boolean;
}
const pembaruanTugas: Partial<Tugas> = { selesai: true };

###  code snipet 2
interface Profil {
  nama?: string;
  email?: string;
}
const profilLengkap: Required<Profil> = {
  nama: "Nadia",
  email: "nadia@contoh.com"
};

###  code snipet 3
interface Titik {
  x: number;
  y: number;
}
const titikTetap: Readonly<Titik> = { x: 5, y: 10 };

###  code snipet 4
interface Pengguna {
  id: number;
  nama: string;
  password: string;
}
type PenggunaPublik = Pick<Pengguna, "id" | "nama">;


###  code snipet 5
type TanpaPassword = Omit<Pengguna, "password">;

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
- W3Schools. (n.d.). TypeScript Utility Types. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_utility_types.php
