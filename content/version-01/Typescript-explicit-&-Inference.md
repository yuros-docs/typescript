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
