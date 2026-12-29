# TypeScript: Casting

## Pengertian
Casting memberi tahu TypeScript agar menganggap nilai sebagai tipe tertentu. Data aslinya tidak berubah.

## Menggunakan as

```ts
let x: unknown = "halo";
console.log((x as string).length); // 4
```

## Menggunakan <>
Tidak bisa dipakai di file `.tsx` (React).

```ts
console.log((<string>x).length);
```

## Force Casting
Ubah ke `unknown` dulu. Hati-hati, ini bisa menyembunyikan bug.

```ts
let teks = "halo";
let angka = teks as unknown as number; // isinya tetap teks
```

contoh 
let nilaiTidakPasti: unknown = "Halo TypeScript";
let panjangTeks: number = (nilaiTidakPasti as string).length;

let inputData: any = "12345";
let teksAngka: string = <string>inputData;

interface Pengguna {
  nama: string;
}
const respons: unknown = { nama: "Rizky" };
const pengguna = respons as Pengguna;

const elemenInput = document.getElementById("username") as HTMLInputElement | null;

let angkaAwal: number = 42;
let paksaString = angkaAwal as unknown as string;
