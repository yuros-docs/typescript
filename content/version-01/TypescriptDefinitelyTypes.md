---
date: 2026-12-24T09:00:00+07:00
title: "Definitely.types"
group: "TypeScript"
sorts: 2
terms: "programing"
owner: Salsa Amanatussaadah 
description: Penjelasan TS definitely types dalam bahasa Indonesia beserta contoh kode

---

## General
Banyak paket JavaScript di npm tidak menyertakan tipe. Definitely Typed adalah repositori buatan komunitas yang menyediakan deklarasi tipe tersebut dalam paket bernama @types/<nama-paket>.

## Attribute
fitur utamanya dari TS definitely @types ini ialah types/*, .d.ts, declare module


## Example
berikut 5 contoh kode dari TS definitely types

###  code snipet 1 Tipe untuk Express

'''npm install express
npm install --save-dev @types/express'''

###  code snipet 2 Tipe untuk Lodash

'''npm install lodash
npm install --save-dev @types/lodash'''

###  code snipet 3 Tipe untuk API Node.js

'''npm install --save-dev @types/node
{ "compilerOptions": { "types": ["node"] } }
Catatan: mulai TypeScript 6.0, tipe global seperti Node perlu ditulis di types.''' 

###  code snipet 4 Tipe untuk jQuery

'''npm install jquery
npm install --save-dev @types/jquery'''

###  code snipet 5 Memeriksa apakah paket tipe tersedia
'''npm view @types/cors'''

## Security and Privacy

Paket @types dibuat komunitas. Periksa nama paket agar tidak salah pasang.

## Technical Summary
Deklarasi tipe dipakai saat kompilasi saja.

## Spesifications
Versi @types sebaiknya cocok dengan versi library

## Compability

| Teknologi| keterangan| 
|------|------|
| npm| Dipasang sebagai devDependencies|
| Library Javascript| Jika tersedia paket tipenya|
| Library bertipe bawaan| tidak perlu types|

## Reference

list of reference for documentation compilation, Use APA Style of citation
- W3Schools. (n.d.). TypeScript definitely types.
