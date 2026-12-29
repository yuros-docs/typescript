# TypeScript: keyof

## Pengertian
`keyof` mengambil nama-nama properti dari sebuah tipe object menjadi union type.

```ts
interface Orang {
  nama: string;
  umur: number;
}
type Kunci = keyof Orang; // "nama" | "umur"
```

## Di Function
Mencegah salah ketik nama properti.

```ts
function ambil(orang: Orang, kunci: keyof Orang) {
  return orang[kunci];
}
const budi = { nama: "Budi", umur: 20 };
ambil(budi, "nama");  // benar
ambil(budi, "kota");  // Error
```

## Dengan Index Signature

```ts
type Kamus = { [key: string]: unknown };
type K = keyof Kamus; // string | number
```

contoh 
interface Karyawan {
  nama: string;
  gaji: number;
}
type KunciKaryawan = keyof Karyawan; // "nama" | "gaji"

function ambilProperti<T, K extends keyof T>(objek: T, kunci: K): T[K] {
  return objek[kunci];
}

const data = { judul: "Catatan", jumlah: 3 };
let kunciValid: keyof typeof data = "judul";

type Opsi = "kecil" | "besar";
type LabelOpsi = Record<keyof { kecil: string; besar: string }, string>;

function ubahNilai<T, K extends keyof T>(target: T, kunci: K, nilaiBaru: T[K]): void {
  target[kunci] = nilaiBaru;
}

