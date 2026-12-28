# TypeScript: Type Aliases & Interfaces

## Type Alias
Memberi nama pada sebuah tipe agar bisa dipakai ulang.

```ts
type ID = number;
type Status = "sukses" | "gagal"; // union
```

## Interface
Mendefinisikan bentuk object.

```ts
interface User {
  id: ID;
  nama: string;
}
const user: User = { id: 1, nama: "Budi" };
```

## Extending
Interface baru bisa mewarisi properti interface lain.

```ts
interface Admin extends User {
  level: number;
}
```

## Intersection
Type alias bisa digabung dengan `&`.

```ts
type Member = User & { aktif: boolean };
```

## Declaration Merging
Interface dengan nama sama akan digabung. Type alias tidak bisa.

```ts
interface Buku { judul: string }
interface Buku { harga: number }
// Buku punya judul dan harga
```

## Kapan Dipakai?
- **interface:** bentuk object.
- **type:** union, intersection, dan tipe primitif.

contoh 
type IDPengguna = string | number;
let id: IDPengguna = "USR-01";

type Mahasiswa = {
  nama: string;
  nim: string;
};
const mhs: Mahasiswa = { nama: "Dina", nim: "123456" };

interface Kendaraan {
  merek: string;
  tahun: number;
}
const mobil: Kendaraan = { merek: "Toyota", tahun: 2024 };

interface Hewan {
  nama: string;
}
interface Kucing extends Hewan {
  warnaBulu: string;
}
const kucingSaya: Kucing = { nama: "Mochi", warnaBulu: "Putih" };

type Bernama = { nama: string };
type Berumur = { umur: number };
type Orang = Bernama & Berumur;
const orang: Orang = { nama: "Tari", umur: 20 };
