---
date: 2026-12-24T09:00:00+07:00
title: "TS configuration"
group: "TypeScript"
sorts: 4
terms: "programing"
owner: Salsa Amanatussaadah
description: Penjelasan TS configuration dalam bahasa Indonesia beserta contoh kode

---

## General
tsconfig.json adalah pusat pengaturan proyek TypeScript. Bagian pentingnya: compilerOptions (cara kompilasi), include dan exclude (file yang diproses atau dilewati), files (daftar file tertentu), extends (mewarisi konfigurasi lain), dan references (proyek multi-paket).

## Attribute
untuk fitur utama dari TS configuration ini adalah compilerOptions, include, exclude, extends, references. dan untuk ekstensi file nya itu .ts

## Example
berikut 5 contoh kode untuk TS configuration 

###  code snipet 1 Konfigurasi dasar
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true
  }
}

###  code snipet 2 Folder sumber dan hasil
{
  "compilerOptions": { "rootDir": "./src", "outDir": "./dist" },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}

###  code snipet 3 Mewarisi konfigurasi
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": { "outDir": "./build" }
}

###  code snipet 4 Opsi pengecekan tambahan
{
  "compilerOptions": {
    "noUnusedLocals": true,
    "noImplicitReturns": true,
    "noUncheckedIndexedAccess": true
  }
}

###  code snipet 5 Alias path
{
  "compilerOptions": {
    "paths": { "@/*": ["./src/*"] }
  }
}

## Security and Privacy
sebaiknya jangan untuk menyimpan rahasia di tsconfig.json. Aktifkan strict

## Technical Summary
Compiler membaca tsconfig.json untuk menentukan cara kompilasi.

## Spesifications
File berformat JSON dan boleh berisi komentar.

## Compability

| Teknologi| keterangan| 
|------|------|
| Node.js| module: NodeNext|
| Bundler(vote)| moduleResolution: bundler|

## Reference

list of reference for documentation compilation, Use APA Style of citation
- w3school
