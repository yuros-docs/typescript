# TypeScript: Explicit Type & Inference

## Explicit Type
Tipe data ditulis sendiri.

```ts
let nama: string = "Budi";
```

## Type Inference
TypeScript menebak tipe dari nilai awal.

```ts
let skor = 100; // number
skor = "tinggi"; // Error
```

## Kapan Dipakai?
- **Explicit:** parameter function, objek, atau variabel yang belum diberi nilai.
- **Inference:** variabel sederhana yang tipenya sudah jelas.

## Hindari `any`
`any` mematikan pengecekan tipe.

contoh 
let namaBahasa: string = "TypeScript";

let versi: number = 5;
let aktif: boolean = true;

let salam = "Halo Dunia"; // TypeScript menyimpulkan tipe ini sebagai string

let total = 15 + 25; // TypeScript menyimpulkan tipe ini sebagai number

let kotaEksplisit: string = "Tangerang";
let kotaInferensi = "Jakarta"; // otomatis string
