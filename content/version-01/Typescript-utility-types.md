# TypeScript: Utility Types

## Pengertian
Tipe bawaan untuk membuat tipe baru dari tipe yang sudah ada.

```ts
interface User {
  nama: string;
  umur: number;
  kota?: string;
}
```

## Partial, Required, Readonly

```ts
const a: Partial<User> = {}; // semua opsional
const b: Required<User> = { nama: "Ani", umur: 20, kota: "Solo" };
const c: Readonly<User> = { nama: "Budi", umur: 21 };
c.nama = "Edi"; // Error
```

## Pick & Omit

```ts
const d: Pick<User, "nama"> = { nama: "Ani" };   // ambil nama
const e: Omit<User, "umur"> = { nama: "Budi" };  // buang umur
```

## Record
Menentukan tipe key dan value.

```ts
const nilai: Record<string, number> = { Budi: 90 };
```

## Exclude
Membuang tipe dari union.

```ts
type Data = string | number | boolean;
const f: Exclude<Data, string> = true;
```

## ReturnType & Parameters
Mengambil tipe hasil dan tipe parameter sebuah function.

```ts
type Fn = (id: number) => string;
const hasil: ReturnType<Fn> = "ok";
const argumen: Parameters<Fn> = [1];
```

contoh 
interface Tugas {
  judul: string;
  selesai: boolean;
}
const pembaruanTugas: Partial<Tugas> = { selesai: true };

interface Profil {
  nama?: string;
  email?: string;
}
const profilLengkap: Required<Profil> = {
  nama: "Nadia",
  email: "nadia@contoh.com"
};

interface Titik {
  x: number;
  y: number;
}
const titikTetap: Readonly<Titik> = { x: 5, y: 10 };

interface Pengguna {
  id: number;
  nama: string;
  password: string;
}
type PenggunaPublik = Pick<Pengguna, "id" | "nama">;

type TanpaPassword = Omit<Pengguna, "password">;
