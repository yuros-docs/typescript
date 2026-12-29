---
date: 2026-12-24T09:00:00+07:00
title: "5 uptades"
group: "TypeSricpt"
sorts: 3
terms: "programing"
owner: Salsa Amanatussadah
description: Penjelasan TS 5 updates dalam bahasa Indonesia beserta contoh kode

---

## General
TypeScript 5.x menambah fitur dan penyempurnaan agar pengecekan tipe lebih ketat sekaligus lebih luwes. Halaman W3Schools menyoroti template literal types, index signature berpola, dan private field. Snippet 3–5 adalah tambahan di luar halaman tersebut.

## Atributte
template literal, private field, const type parameter, decorator, NoInfer
## Example
berikut 5 contoh kode untuk TS 5 updates 

###  code snipet 1 Index signature berpola
type Header = {
  [kunci: `x-${string}`]: string;
};

const h: Header = { "x-token": "abc" };

###  code snipet 2 Private field bawaan JavaScript (#)
class Dompet {
  #saldo = 0;
  isi(n: number) { this.#saldo += n; }
  lihat() { return this.#saldo; }
}

###  code snipet 3 const type parameter (TS 5.0)
function daftarkan<const T extends readonly string[]>(x: T): T {
  return x;
}

const r = daftarkan(["a", "b"]);   // readonly ["a", "b"]

###  code snipet 4 Decorator standar (TS 5.0)
function catat<This, A extends unknown[], R>(
  fn: (this: This, ...args: A) => R,
  ctx: ClassMethodDecoratorContext
) {
  return function (this: This, ...args: A): R {
    console.log(`Memanggil ${String(ctx.name)}`);
    return fn.apply(this, args);
  };
}

class Salam {
  @catat
  halo() { return "halo"; }
}

###  code snipet 5 NoInfer (TS 5.4)
function pilih<T extends string>(opsi: T[], bawaan: NoInfer<T>) {
  return opsi.includes(bawaan) ? bawaan : opsi[0];
}

pilih(["merah", "hijau"], "merah");
// pilih(["merah", "hijau"], "biru"); // ERROR

## Security and Privacy

Private field # tertutup dari luar class saat berjalan, berbeda dengan kata kunci private.

## Technical Summary
Rangkaian versi 5.x menambah fitur tipe dan sintaks.

## Spesifications
const type parameter dan decorator standar sejak 5.0, NoInfer sejak 5.4.

## Compability

| Teknologi| keterangan| 
|------|------|
| TypeScript 5.4 ke atas| semua contoh di sini didukung|
| TypeScript 6-7| versi lebih baru, pengaturan bawaan berbeda|
| Decorator lama| Berbeda dengan experimentalDecorators|

## Reference

list of reference for documentation compilation, Use APA Style of citation
- W3Schools. (n.d.). TypeScript 5 updates.
