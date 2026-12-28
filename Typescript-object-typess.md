# TypeScript: Object Types

## Object Type
Tipe tiap properti object bisa ditentukan sendiri.

```ts
const mhs: { nama: string; umur: number } = {
  nama: "Budi",
  umur: 20
};
```

## Type Inference
TypeScript bisa menebak tipe properti dari nilainya.

```ts
const buku = { judul: "Belajar TS" };
buku.judul = "Belajar JS"; // boleh
buku.judul = 10; // Error
```

## Optional Property
Tanda `?` berarti properti boleh tidak diisi.

```ts
const user: { nama: string; umur?: number } = {
  nama: "Ani"
};
```

## Index Signature
Dipakai jika nama properti belum diketahui, tetapi tipe nilainya sudah pasti.

```ts
const nilai: { [nama: string]: number } = {};
nilai.Budi = 90; // boleh
nilai.Ani = "A"; // Error
```

Bisa juga ditulis `Record<string, number>`.


contoh 
const buku: { judul: string; halaman: number } = {
  judul: "Dasar TypeScript",
  halaman: 150
};

const profil: { nama: string; bio?: string } = {
  nama: "Siti"
};

const produk = { id: 101, nama: "Keyboard", tersedia: true };

const konfigurasi: { readonly port: number } = { port: 3000 };

const skorPemain: { [nama: string]: number } = {
  Andi: 50,
  Rina: 75
};
