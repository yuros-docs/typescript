---
date: 2026-12-24T09:00:00+00:00
title: "classes"
group: "typescript"
sorts: 11
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman classes"
---

## General
# TypeScript: Classes

## Visibility Modifier
- `public`: bisa diakses dari mana saja (default)
- `private`: hanya di dalam class itu
- `protected`: di class itu dan turunannya

```ts
class Orang {
  constructor(private nama: string) {}

  getNama(): string {
    return this.nama;
  }
}
const o = new Orang("Budi");
console.log(o.getNama()); // Budi
```

## readonly
Properti tidak bisa diubah setelah diisi.

```ts
class Buku {
  constructor(readonly judul: string) {}
}
```

## implements
Class wajib mengikuti bentuk interface.

```ts
interface Bangun {
  luas(): number;
}
class Persegi implements Bangun {
  constructor(protected sisi: number) {}
  luas(): number {
    return this.sisi ** 2;
  }
}
```

## extends & override
Class turunan mewarisi class induk dan bisa mengganti method-nya.

```ts
class Kubus extends Persegi {
  override luas(): number {
    return 6 * super.luas();
  }
}
```

## Abstract Class
Class dasar yang tidak bisa dibuat objeknya secara langsung.

```ts
abstract class Hewan {
  abstract suara(): string;
}
class Kucing extends Hewan {
  suara(): string {
    return "Meong";
  }
}
```

## Attribute
Contain attribute of documentation
## Example

Conain of example of code

###  code snipet 1
class Pengguna {
  nama: string;
  constructor(nama: string) {
    this.nama = nama;
  }
}

###  code snipet 2
class AkunBank {
  public pemilik: string;
  private saldo: number;

###  code snipet 3
constructor(pemilik: string, saldoAwal: number) {
    this.pemilik = pemilik;
    this.saldo = saldoAwal;
  }
  

###  code snipet 4
public cekSaldo(): number {
    return this.saldo;
  }
}

###  code snipet 5
class Produk {
  constructor(public nama: string, private harga: number) {}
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
- W3Schools. (n.d.). TypeScript Classes. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_classes.php
