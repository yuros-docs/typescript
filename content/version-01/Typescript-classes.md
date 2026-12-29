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

contoh 
class Pengguna {
  nama: string;
  constructor(nama: string) {
    this.nama = nama;
  }
}

class AkunBank {
  public pemilik: string;
  private saldo: number;

  constructor(pemilik: string, saldoAwal: number) {
    this.pemilik = pemilik;
    this.saldo = saldoAwal;
  }

  public cekSaldo(): number {
    return this.saldo;
  }
}

class Produk {
  constructor(public nama: string, private harga: number) {}
}

class Hewan {
  suara(): string {
    return "...";
  }
}
class Anjing extends Hewan {
  suara(): string {
    return "Guk!";
  }
}

interface Bentuk {
  luas(): number;
}
class Persegi implements Bentuk {
  constructor(private sisi: number) {}
  luas(): number {
    return this.sisi * this.sisi;
  }
}
