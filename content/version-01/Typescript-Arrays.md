# TypeScript: Special Types

## any
Mematikan pengecekan tipe. Pakai seperlunya.

```ts
let a: any = true;
a = "teks"; // boleh
```

## unknown
Bisa berisi apa saja, tetapi tipenya harus diperjelas sebelum dipakai. Lebih aman daripada `any`.

```ts
let u: unknown = "halo";
if (typeof u === "string") {
  console.log(u.toUpperCase());
}
```

## never
Untuk nilai yang tidak pernah ada, misalnya function yang selalu melempar error.

```ts
function gagal(pesan: string): never {
  throw new Error(pesan);
}
```

## undefined & null
- `undefined`: belum diberi nilai.
- `null`: sengaja dikosongkan.

Jika `strictNullChecks` aktif, keduanya tidak bisa asal dimasukkan ke tipe lain.

```ts
let nama: string | null = null;
```

contoh 
let dataBebas: any = 100;
dataBebas = "sekarang jadi teks";

let masukan: unknown = "Belajar TS";
if (typeof masukan === "string") {
  console.log(masukan.toUpperCase());
}

function lemparError(pesan: string): never {
  throw new Error(pesan);
}

let nilaiKosong: undefined = undefined;

let dataNull: null = null;

