---
date: 2026-12-24T09:00:00+07:00
title: "TypeScript Migration"
group: "TypeScript"
sorts: 6
terms: "programming"
owner: Bilqis Nurjasmine
description: "Panduan santai langkah demi langkah migrasi proyek JavaScript ke TypeScript biar aman dan nggak bikin pusing."
---

## General
Pindahin proyek JavaScript yang udah jadi ke TypeScript itu tujuannya biar kode lebih gampang dirawat, minim bug receh soal tipe data, dan tim lebih pede pas nambah fitur baru. Sebelum mulai, pastikan proyeknya udah diamanin di branch Git terpisah, lalu install paket `typescript` sama definisi tipe library-nya (`@types/*`), dan bikin file `tsconfig.json`.

Kalau proyeknya udah lumayan gede, jangan langsung ubah semua file sekaligus karena bakal kewalahan sama ratusan error sekaligus. Cara paling aman adalah **migrasi bertahap**: aktifin `allowJs: true` supaya file `.js` dan `.ts` bisa hidup berdampingan, lalu ubah ekstensinya satu per satu mulai dari file helper paling sederhana sampai ke bagian inti aplikasi.

## Attribute
- **Persiapan Git & Dependensi:** Bikin branch baru dan install `typescript` plus paket `@types/node` atau `@types` library lain yang dipakai.
- **Setup `tsconfig.json`:** Atur folder asal (`rootDir`), folder hasil kompilasi (`outDir`), dan nyalain `allowJs`.
- **Migrasi Bertahap (Gradual):** Ubah file `.js` ke `.ts` dicicil satu per satu tanpa ganggu kerjaan fitur lain.
- **Migrasi Sekaligus (All-at-Once):** Ubah semua file sekaligus (cocok kalau proyeknya masih kecil).
- **Bantuan Tools Otomatis:** Pakai alat kayak `ts-migrate` atau `TypeStat` buat bantu nambahin anotasi awal secara cepat.

## Example
Ini gambaran langkah praktis dan contoh perubahan kode pas lagi migrasi ke TypeScript:

### code snipet 1
```bash
# Langkah 1: Install TypeScript dan bikin file konfigurasi tsconfig.json
npm install --save-dev typescript @types/node
npx tsc --init
```

### code snipet 2
```json
// Langkah 2: Contoh isi tsconfig.json yang ramah buat masa transisi
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "allowJs": true,
    "esModuleInterop": true,
    "strict": false
  },
  "include": ["src/**/*"]
}
```

### code snipet 3
```typescript
// Langkah 3: Tambahin tipe data setelah ekstensi file diganti dari .js ke .ts
// Versi JS lama: function kaliDua(angka) { return angka * 2; }
// Versi TS baru:
function kaliDua(angka: number): number {
  return angka * 2;
}

console.log(kaliDua(15));
```

### code snipet 4
```typescript
// Ngatasin objek kosong yang propertinya baru diisi belakangan pas migrasi
interface DataPegawai {
  nama?: string;
  divisi?: string;
}

const pegawai: DataPegawai = {};
pegawai.nama = "Bilqis Nurjasmine";
pegawai.divisi = "Engineering";
```

### code snipet 5
```typescript
// Ngerapiin konteks 'this' di dalam callback pakai arrow function
class Penghitung {
  total = 0;

  mulai() {
    setTimeout(() => {
      this.total += 1;
      console.log(this.total);
    }, 300);
  }
}
```

## Security and Privacy
Pas lagi proses migrasi, jangan lupa masukin folder hasil build (kayak `dist/`) ke dalam `.gitignore` biar nggak ikut ke-upload ke repositori secara berantakan. Pastikan juga file *source map* (`.map`) nggak dibuka bebas di server produksi publik supaya kode sumber aslimu nggak gampang diintip orang luar.

## Technical Summary
Selama masa transisi, compiler `tsc` sanggup ngebaca alur `import` lintas ekstensi antara file `.ts` dan `.js`. Biasanya di awal migrasi, opsi `strict` dimatiin dulu sementara biar kode lama tetap bisa jalan lancar. Begitu semua file udah beres pindah ke `.ts`, barulah opsi ketat kayak `noImplicitAny` dan `strictNullChecks` dinyalain satu per satu.

## Spesifications
- **Paket Wajib:** `typescript`, `@types/node` (ditambah `@types/*` sesuai dependensi proyek).
- **Script Build Umum (`package.json`):** `"build": "tsc"` dan `"watch": "tsc --watch"`.
- **Tools Bantu Migrasi:** `ts-migrate` dan `TypeStat`.

## Compability

| Strategi Migrasi | Skala Proyek | Keterangan |
| :--- | :--- | :--- |
| Gradual Migration (`allowJs: true`) | Proyek Menengah – Besar | Paling aman karena tim bisa nyicil pindahin file per modul tanpa bikin aplikasi berhenti. |
| All-at-Once Migration | Proyek Kecil / Baru | Cepat selesai dalam sekali jalan, tapi siap-siap ngeberesin error serentak. |
| Automated Tooling (`ts-migrate`) | Proyek Lama yang Gede | Ngebantu konversi massal otomatis sebelum dirapihin manual. |

## Reference
- Refsnes Data. (2026). *TypeScript Migration Guide*. W3Schools. https://www.w3schools.com/typescript/typescript_migration.php
- Microsoft Corporation. (2026). *TypeScript Handbook: Migrating from JavaScript*. https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html
