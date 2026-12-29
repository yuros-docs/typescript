# TypeScript: Basic Generics

## Pengertian
Generic adalah "variabel tipe", sehingga kode bisa dipakai ulang untuk berbagai tipe. Biasanya ditulis `<T>`.

## Generic Function

```ts
function pasangan<S, T>(a: S, b: T): [S, T] {
  return [a, b];
}
pasangan<string, number>("Budi", 20);
pasangan("Ani", true); // tipe ditebak otomatis
```

## Generic Class

```ts
class Kotak<T> {
  constructor(private isi: T) {}
  ambil(): T {
    return this.isi;
  }
}
const k = new Kotak<number>(10);
```

## Generic Type Alias

```ts
type Bungkus<T> = { nilai: T };
const data: Bungkus<string> = { nilai: "halo" };
```

## Default Type
Dipakai jika tipe tidak ditentukan dan tidak bisa ditebak.

```ts
type Hasil<T = string> = { data: T };
const h: Hasil = { data: "ok" };
```

## Constraint dengan extends
Membatasi tipe yang boleh dipakai.

```ts
function cetak<T extends string | number>(nilai: T): T {
  console.log(nilai);
  return nilai;
}
cetak(true); // Error
```

contoh 
function bungkusNilai<T>(nilai: T): T {
  return nilai;
}
const hasilTeks = bungkusNilai<string>("Belajar");

function ambilPertama<T>(arr: T[]): T | undefined {
  return arr[0];
}
const angkaPertama = ambilPertama([10, 20, 30]); // T disimpulkan sebagai number

function buatPasangan<K, V>(kunci: K, nilai: V): { kunci: K; nilai: V } {
  return { kunci, nilai };
}

interface Kotak<T> {
  isi: T;
}
const kotakAngka: Kotak<number> = { isi: 99 };

function cetakPanjang<T extends { length: number }>(item: T): number {
  return item.length;
}
