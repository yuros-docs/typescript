---
date: 2026-12-28T09:00:00+07:00
title: "TypeScript in JavaScript Projects"
group: "TypeScript"
sorts: 5
terms: "programming"
owner: Bilqis Nurjasmine
description: "Cara santai manfaatin pengecekan tipe TypeScript di proyek JavaScript biasa pakai JSDoc dan tsconfig."
---

## General
Punya proyek JavaScript lama tapi pengen dapet perlindungan tipe data ala TypeScript tanpa harus ngubah semua file jadi `.ts`? Bisa banget! TypeScript punya fitur buat ngecek kesalahan tipe langsung di dalam file `.js` biasa, jadi kamu bisa nangkep bug lebih awal tanpa ngerombak sistem build proyek yang udah jalan.

Caranya gampang: tinggal tambahin komentar **`// @ts-check`** di baris paling atas file JavaScript tertentu, atau aktifin opsi `allowJs` dan `checkJs` di `tsconfig.json` biar ngecek satu proyek sekaligus. Buat ngasih tahu tipe data variabel atau parameter fungsi di file `.js`, kita cukup pakai komentar standar **JSDoc** kayak `@type` dan `@param`.

## Attribute
- **`allowJs`:** Ngizinin compiler TypeScript ikut ngebaca file `.js` dan `.jsx` di dalam proyek.
- **`checkJs`:** Nyalain pengecekan error tipe secara otomatis buat semua file JavaScript.
- **`// @ts-check`:** Komentar sakti di baris pertama file `.js` buat nyalain pengecekan TypeScript khusus di file itu aja.
- **`// @ts-nocheck` & `// @ts-ignore`:** Komentar buat nge-skip pengecekan di satu file penuh atau satu baris tertentu aja.
- **Komentar JSDoc (`@type`, `@param`, `@returns`):** Cara nulis anotasi tipe di file `.js` murni tanpa ngerusak sintaks JavaScript.

## Example
Ini contoh simpel gimana cara pakai pengecekan TypeScript di file JavaScript (`.js`) biasa:

### code snipet 1
```javascript
// @ts-check
// Nyalain pengecekan TypeScript langsung di file .js biasa
let jumlahBarang = 10;
// jumlahBarang = "sepuluh"; // Langsung dikasih garis merah error sama editor!
console.log(jumlahBarang);
```

### code snipet 2
```javascript
// @ts-check
// Nentuin tipe variabel pakai komentar JSDoc @type
/** @type {string} */
let namaAplikasi = "Sistem Inventaris";

/** @type {number[]} */
const daftarHarga = [10000, 25000, 50000];
```

### code snipet 3
```javascript
// @ts-check
// Ngasih tahu tipe parameter dan hasil kembalian fungsi pakai JSDoc
/**
 * @param {number} harga
 * @param {number} diskon
 * @returns {number}
 */
function hitungHargaAkhir(harga, diskon) {
  return harga - (harga * diskon);
}

console.log(hitungHargaAkhir(100000, 0.1));
```

### code snipet 4
```javascript
// @ts-check
// Bikin tipe objek custom di file .js pakai @typedef
/**
 * @typedef {Object} Produk
 * @property {number} id
 * @property {string} nama
 */

/** @type {Produk} */
const item = {
  id: 1,
  nama: "Mouse Wireless"
};
```

### code snipet 5
```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
    "noEmit": true
  },
  "include": ["src/**/*.js"]
}
```

## Security and Privacy
Nyalahin `checkJs` di proyek JavaScript lama ngebantu banget buat nemuin potensi error `undefined` atau salah kirim tipe data sebelum kodenya naik ke server produksi. Tapi ingat, jangan keseringan pakai `// @ts-ignore` buat nutupin peringatan merah kalau belum dicek penyebab aslinya, takutnya malah nyembunyiin celah validasi input.

## Technical Summary
Kalau kamu set `"noEmit": true` bareng `allowJs` dan `checkJs`, compiler `tsc` cuma bakal kerja sebagai alat pengecek kode (*type checker*) tanpa ngasilin file output baru. Tag komentar JSDoc diterjemahin langsung ke mesin tipe TypeScript, jadi fitur *autocomplete* dan peringatan bug di VS Code jalan persis kayak lagi ngoding file `.ts`.

## Spesifications
- **File yang Didukung:** `.js`, `.jsx`, `.mjs`, `.cjs`.
- **Perintah Cek Lewat Terminal:** `npx tsc --noEmit`
- **Tag JSDoc yang Sering Dipakai:** `@type`, `@param`, `@returns`, `@typedef`, `@template`.
- **Proses Build:** Nggak butuh alat tambahan apa-apa kalau `noEmit` diaktifin.

## Compability

| Fitur / Konfigurasi | Lingkungan Proyek | Keterangan |
| :--- | :--- | :--- |
| `// @ts-check` | Semua proyek Node.js & Frontend JS | Langsung jalan di VS Code meskipun belum punya file `tsconfig.json`. |
| `allowJs` & `checkJs` | TypeScript 2.3 ke atas | Cocok buat proyek campuran `.js` dan `.ts` yang dicek terpusat. |
| Komentar JSDoc TypeScript | Semua runtime JavaScript | Karena bentuknya cuma komentar, file `.js`-nya tetap bisa langsung jalan di browser/Node.js. |

## Reference
- Refsnes Data. (2026). *TypeScript in JS Projects*. W3Schools. https://www.w3schools.com/typescript/
- Microsoft Corporation. (2026). *TypeScript Handbook: Type Checking JavaScript Files*. https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html
