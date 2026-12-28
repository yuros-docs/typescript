# TypeScript: Tuples

## Pengertian
Tuple adalah array dengan jumlah elemen dan tipe tiap posisi yang sudah ditentukan.

```ts
let data: [number, boolean, string];
data = [1, true, "Budi"]; // benar
data = [true, "Budi", 1]; // Error: urutan salah
```

## Readonly Tuple
Tuple biasa masih bisa ditambah lewat `push`. Gunakan `readonly` untuk mencegahnya.

```ts
const user: readonly [number, string] = [1, "Budi"];
user.push("baru"); // Error
```

## Named Tuple
Memberi nama pada tiap posisi agar lebih mudah dibaca.

```ts
const titik: [x: number, y: number] = [10, 20];
```

## Destructuring
Isi tuple bisa dipecah menjadi variabel.

```ts
const [x, y] = titik;
```

contoh 
let koordinat: [string, number] = ["X", 12];

let pengguna: [number, string, boolean] = [1, "Budi", true];

let titikAsal: readonly [number, number] = [0, 0];

let rentang: [number, number?] = [10];
rentang = [10, 20];

let ukuranLayar: [lebar: number, tinggi: number] = [1920, 1080];
