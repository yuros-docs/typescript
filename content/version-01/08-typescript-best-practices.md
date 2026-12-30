---
date: 2026-12-24T09:00:00+07:00
title: "TypeScript Best Practices"
group: "TypeScript"
sorts: 8
terms: "programming"
owner: Bilqis Nurjasmine
description: "Kumpulan tips dan kebiasaan baik ngoding TypeScript biar kodenya rapi, aman, dan nggak bikin pusing di kemudian hari."
---

## General
Ngebiasain praktik terbaik (*best practices*) dari awal bikin pengalaman ngoding TypeScript jauh lebih nyaman dan nggak terasa ribet. Aturan emas nomor satu: selalu nyalain **`"strict": true`** di file `tsconfig.json`. Dengan mode ini, TypeScript bakal bantu jagain kode kita dari jebakan nilai `null`, `undefined`, atau variabel tanpa tipe yang sering bikin error pas aplikasi jalan.

Selain itu, kita nggak perlu nulis tipe data di setiap baris kalau TypeScript udah otomatis tahu tipenya (*type inference*)—cukup tulis tipe secara jelas di parameter fungsi dan hasil kembaliannya aja. Biasain juga buat ngehindarin pemakaian tipe `any` (ganti pakai `unknown` kalau datanya belum pasti), manfaatin *union types* serta *utility types* bawaan, dan jaga data penting tetap `readonly`.

## Attribute
- **Nyalain Strict Mode (`"strict": true`):** Aktifin semua pengaman inti TypeScript biar bug ketangkep sejak tahap ngetik kode.
- **Pinter Bagi Tugas Inference vs Explicit:** Biarin TypeScript nebak tipe variabel lokal yang udah jelas, tapi tulis tipe secara eksplisit di parameter & output fungsi.
- **Anti Tipe `any`:** Ganti `any` dengan tipe spesifik, generics, atau `unknown` yang dicek dulu sebelum dipakai.
- **Jaga Data Tetap `readonly`:** Cegah perubahan data yang nggak disengaja pada objek maupun array.
- **Manfaatin Utility & Union Types:** Pakai `Pick`, `Omit`, `Partial`, dan tipe pilihan literal biar nggak nulis ulang definisi interface yang mirip-mirip.

## Example
Ini beberapa contoh penerapan kebiasaan baik dalam ngoding TypeScript:

### code snipet 1
```typescript
// Biarin variabel lokal ditebak otomatis, tapi tulis tipe jelas di fungsi
const batasMaksimal = 100; // Otomatis kebaca sebagai number

function hitungDiskon(harga: number, persen: number): number {
  return harga - (harga * persen) / 100;
}
```

### code snipet 2
```typescript
// Pakai 'unknown' plus pengecekan tipe daripada asal pakai 'any'
function prosesTeks(input: unknown): string {
  if (typeof input === "string") {
    return input.trim().toUpperCase();
  }
  return "";
}
```

### code snipet 3
```typescript
// Pakai Literal Union Types buat ngebatesin pilihan nilai yang sah
type PeranPengguna = "admin" | "editor" | "pengunjung";

function cekAkses(peran: PeranPengguna): boolean {
  return peran === "admin" || peran === "editor";
}
```

### code snipet 4
```typescript
// Pakai readonly biar data konfigurasi nggak berubah di tengah jalan
interface Konfigurasi {
  readonly host: string;
  readonly port: number;
}

const server: Konfigurasi = {
  host: "localhost",
  port: 8080
};
```

### code snipet 5
```typescript
// Pakai Utility Types (Pick & Partial) biar nggak duplikat kode interface
interface Artikel {
  id: number;
  judul: string;
  konten: string;
  penulis: string;
}

type RingkasanArtikel = Pick<Artikel, "id" | "judul">;
type PembaruanArtikel = Partial<Artikel>;
```

## Security and Privacy
Disiplin ngaktifin `strictNullChecks` (bagian dari mode `strict`) ngebantu nutup salah satu penyebab *crash* paling sering di aplikasi web, yaitu error baca properti dari nilai `undefined` atau `null`. Ngebatesin nilai pakai literal union dan `readonly` juga bikin data hak akses user lebih aman dari modifikasi nggak sah di dalam alur program.

## Technical Summary
Inti dari praktik terbaik TypeScript adalah mindahin pendeteksian bug dari waktu jalan (*runtime*) ke waktu ngoding/kompilasi (*compile-time*) tanpa bikin file JavaScript akhirnya jadi gemuk. Semua pengecekan ketat kayak `readonly`, union types, dan utility types bakal dibersihin total pas kompilasi sehingga hasil kode JS-nya tetap cepat dan ringan.

## Spesifications
- **Konfigurasi Wajib (`tsconfig.json`):** `"strict": true`, `"forceConsistentCasingInFileNames": true`, `"skipLibCheck": true`.
- **Tools Pendukung Kerapian Kode:** ESLint (`@typescript-eslint`) dan Prettier.
- **Gaya Penamaan Standar:** `PascalCase` untuk interface, type, enum, dan class; `camelCase` untuk variabel dan fungsi.

## Compability

| Praktik / Opsi Konfigurasi | Dukungan Ekosistem | Keterangan |
| :--- | :--- | :--- |
| `"strict": true` | TypeScript 2.3 ke atas | Wajib banget dinyalain buat semua proyek TypeScript baru. |
| Utility Types (`Pick`, `Omit`, `Partial`) | TypeScript 2.1 – 3.5 ke atas | Udah built-in secara global tanpa perlu install apa-apa lagi. |
| `as const` Assertions | TypeScript 3.4 ke atas | Cara singkat buat ngunci isi objek atau array jadi literal `readonly`. |

## Reference
- Refsnes Data. (2026). *TypeScript Best Practices*. W3Schools. https://www.w3schools.com/typescript/typescript_best_practices.php
- Microsoft Corporation. (2026). *TypeScript Handbook: Do's and Don'ts*. https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html
