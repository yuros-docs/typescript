---
date: 2026-12-24T09:00:00+07:00
title: "Null"
group: TypeScript
sorts: 1
terms: "programing"
owner: Salsa Amanatussaadah
description: Penjelasan TypeScript dalam bahasa Indonesia beserta contoh kode

---

## General
Null berarti nilai yang sengaja dikosongkan, sedangkan undefined berarti nilai yang belum diisi. Dengan opsi strictNullChecks (termasuk dalam strict), keduanya hanya boleh dipakai jika tipenya mengizinkan.

## Attribute
null, undefined, ?., ??,! untuk fitur utama dari TS Null ini.

## Example

berikut 5 contoh kode untuk TypeScript Null

###  code snipet 1 Union dengan null
```ts
let pemenang: string | null = null;
pemenang = "Rani";
```
###  code snipet 2 Optional chaining (?.)
```ts
type Pengguna = { alamat?: { kota: string } };
const u: Pengguna = {};
console.log(u.alamat?.kota);   // undefined, tidak error
```
###  code snipet 3 Nullish coalescing (??)
```ts
function stok(jumlah: number | null) {
  return jumlah ?? 10;
}

stok(0);     // 0 (dengan || hasilnya malah 10)
stok(null);  // 10
```
###  code snipet 4 Pengecekan sebelum dipakai
```ts
function panjang(teks: string | null): number {
  if (teks === null) return 0;
  return teks.length;
}
```
###  code snipet 5 Non-null assertion (!)
```ts
const daftar = [1, 2, 3];
const ketemu = daftar.find((n) => n === 2)!;   // kita yakin nilainya ada
console.log(ketemu.toFixed(0));
Hati-hati: ! hanya membungkam compiler. Jika nilainya ternyata kosong, program tetap bisa error.
```
## Security and Privacy

Tangani nilai kosong dengan benar. ! bisa menyebabkan error saat program berjalan.

## Technical Summary

strictNullChecks membuat nilai kosong harus dinyatakan di tipe.

## Spesifications

?. dan ?? adalah fitur JavaScript modern.

## Compability

| Teknologi| keterangan| 
|------|------|
| TypeScript 6 ke atas| strict aktif secara default|
| Database| Kolom kosong sering bernilai null|
| REST API| Field opsional di cek kembali|


## Reference 
-W3Schools. (n.d.-v). TypeScript null. https://www.w3schools.com/typescript/typescript_null.php
