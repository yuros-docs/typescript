---
date: 2026-12-24T09:00:00+07:00
title: "TypeScript Error Handling"
group: "TypeScript"
sorts: 7
terms: "programming"
owner: Bilqis Nurjasmine
description: "Panduan santai nanganin error di TypeScript pakai try/catch, pengecekan tipe unknown, dan custom error class."
---

## General
Aplikasi yang bagus itu bukan yang nggak pernah kena masalah, tapi yang tahu cara nanganin masalah dengan rapi pas kejadian—misalnya pas koneksi internet putus atau user salah masukin data. Di TypeScript, kita tetap pakai blok `try`, `catch`, dan `finally` kayak di JavaScript, tapi ada aturan pengaman ekstra di bagian `catch`.

Sejak TypeScript versi 4.0, variabel di dalam `catch (error)` otomatis dikasih tipe **`unknown`** (bukan `any` lagi). Jadi kita nggak bisa langsung asal panggil `error.message` sebelum mastiin dulu jenis error-nya pakai pengecekan kayak `instanceof Error`. Kita juga bisa bikin kelas `Error` buatan sendiri (*custom error*) biar gampang ngebedain mana error validasi input dan mana error jaringan.

## Attribute
- **`try / catch / finally`:** Blok utama buat nyoba jalanin kode berisiko, nangkep error kalau gagal, dan beres-beres di bagian akhir.
- **`catch` Bertipe `unknown`:** Aturan pengaman TypeScript 4.0+ biar kita wajib ngecek tipe error dulu sebelum ngakses propertinya.
- **Type Narrowing (`instanceof`):** Cara ngecek apakah error yang ketangkep beneran turunan dari `Error` atau kelas error tertentu.
- **Custom Error Class:** Kelas error bikinan sendiri yang bisa ditambahin info ekstra kayak kode status HTTP atau nama input yang salah.
- **Result Pattern (Discriminated Union):** Gaya balikin objek sukses atau gagal tanpa perlu lempar-lempar `throw Error`.

## Example
Ini beberapa contoh kode simpel buat nanganin error dengan aman di TypeScript:

### code snipet 1
```typescript
// Dasar try/catch dengan pengecekan tipe error 'unknown'
function bagiAngka(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Pembagi tidak boleh nol.");
  }
  return a / b;
}

try {
  console.log(bagiAngka(10, 0));
} catch (error: unknown) {
  if (error instanceof Error) {
    console.error("Terjadi kesalahan:", error.message);
  }
}
```

### code snipet 2
```typescript
// Bikin Custom Error Class khusus buat validasi formulir
class ValidasiError extends Error {
  constructor(pesan: string, public kolom: string) {
    super(pesan);
    this.name = "ValidasiError";
    Object.setPrototypeOf(this, ValidasiError.prototype);
  }
}

function cekEmail(email: string) {
  if (!email.includes("@")) {
    throw new ValidasiError("Format email tidak valid", "email");
  }
}
```

### code snipet 3
```typescript
// Bedain penanganan berdasarkan jenis Custom Error-nya
class KoneksiError extends Error {
  constructor(pesan: string, public kodeStatus: number) {
    super(pesan);
    this.name = "KoneksiError";
    Object.setPrototypeOf(this, KoneksiError.prototype);
  }
}

try {
  throw new KoneksiError("Server tidak merespons", 503);
} catch (err: unknown) {
  if (err instanceof KoneksiError) {
    console.error(`HTTP ${err.kodeStatus}: ${err.message}`);
  } else if (err instanceof Error) {
    console.error(err.message);
  }
}
```

### code snipet 4
```typescript
// Blok finally bakal selalu jalan mau sukses ataupun kena error
function bacaBerkas() {
  try {
    console.log("Membuka berkas...");
    throw new Error("Berkas rusak");
  } catch (err: unknown) {
    if (err instanceof Error) console.error(err.message);
  } finally {
    console.log("Menutup sumber daya berkas.");
  }
}
```

### code snipet 5
```typescript
// Alternatif tanpa throw: balikin objek status sukses atau gagal
type HasilOperasi<T> =
  | { sukses: true; data: T }
  | { sukses: false; pesanError: string };

function ubahKeAngka(teks: string): HasilOperasi<number> {
  const hasil = Number(teks);
  if (Number.isNaN(hasil)) {
    return { sukses: false, pesanError: "Bukan angka yang valid" };
  }
  return { sukses: true, data: hasil };
}
```

## Security and Privacy
Jangan pernah nampilin isi teknis error mentah-mentah (kayak `error.stack`, query database yang gagal, atau lokasi folder server) langsung ke layar user atau respons API publik. Info teknis kayak gitu bisa dimanfaatin orang iseng buat nyari celah keamanan sistem. Cukup simpan log detailnya di server internal, dan kasih pesan yang ramah serta umum aja ke user.

## Technical Summary
Kalau proyekmu dikompilasi ke target JavaScript jadul (ES5), pewarisan kelas `Error` bawaan kadang bikin rantai prototipe (*prototype chain*) terputus sehingga pengecekan `instanceof` gagal. Makanya, baris `Object.setPrototypeOf(this, CustomError.prototype)` di dalam konstruktor penting banget supaya `instanceof` tetap jalan akurat pas aplikasi dieksekusi.

## Spesifications
- **Tipe Default Variabel Catch:** `unknown` (mulai TypeScript 4.0 ke atas lewat opsi `useUnknownInCatchVariables`).
- **Kelas Induk Standar:** `Error` (punya properti bawaan `name`, `message`, dan `stack`).
- **Cara Pengecekan:** Operator `instanceof`, `typeof`, atau fungsi *type guard* buatan sendiri.

## Compability

| Fitur Error Handling | Dukungan Versi | Keterangan |
| :--- | :--- | :--- |
| `useUnknownInCatchVariables` | TypeScript 4.0 ke atas | Otomatis aktif kalau kamu nyalain `"strict": true`. |
| Custom Error Subclassing | ES5 ke atas | Butuh `Object.setPrototypeOf` kalau target kompilasinya ES5. |
| Discriminated Union Result | Semua versi TypeScript | Aman dari risiko *unhandled exception* karena error ditangani sebagai data biasa. |

## Reference
- Refsnes Data. (2026). *TypeScript Error Handling*. W3Schools. https://www.w3schools.com/typescript/typescript_error_handling.php
- Microsoft Corporation. (2026). *TypeScript 4.0 Release Notes: unknown on catch Clause Bindings*. https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-0.html
