# TypeScript: Functions

## Parameter & Return Type

```ts
function kali(a: number, b: number): number {
  return a * b;
}
```

## void
Untuk function yang tidak mengembalikan nilai.

```ts
function halo(): void {
  console.log("Halo!");
}
```

## Optional & Default Parameter

```ts
function sapa(nama?: string) {}
function pangkat(angka: number, n: number = 2) {
  return angka ** n;
}
```

## Named Parameter

```ts
function bagi({ a, b }: { a: number; b: number }) {
  return a / b;
}
```

## Rest Parameter
Menerima banyak argumen sebagai array.

```ts
function total(...angka: number[]) {
  return angka.reduce((x, y) => x + y, 0);
}
```

## Function Type Alias

```ts
type Negatif = (nilai: number) => number;
const balik: Negatif = (nilai) => -nilai;
```

contoh 
function tambah(a: number, b: number): number {
  return a + b;
}

function sapa(nama: string): void {
  console.log(`Halo, ${nama}!`);
}

function perkenalkan(nama: string, gelar?: string): string {
  return gelar ? `${nama}, ${gelar}` : nama;
}

function hitungDiskon(harga: number, diskon: number = 0.1): number {
  return harga - harga * diskon;
}

type OperasiHitung = (x: number, y: number) => number;
const kali: OperasiHitung = (x, y) => x * y;
