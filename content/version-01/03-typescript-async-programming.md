---
date: 2026-12-24T09:00:00+07:00.
title: "TypeScript Async Programming"
group: "TypeScript"
sorts: 3
terms: "programming"
owner: Bilqis Nurjasmine
description: "Panduan santai pemrograman asynchronous di TypeScript pakai Promise bertipe generik dan sintaks async/await."
---

## General
Dalam bikin aplikasi web atau backend, kita sering ketemu proses yang butuh waktu tunggu—kayak ngambil data dari API, baca file, atau akses database. TypeScript bikin proses *asynchronous* (jalan di latar belakang tanpa bikin aplikasi macet) jadi jauh lebih aman berkat tipe generik **`Promise<T>`**. Lewat fitur ini, kita bisa mastiin sejak awal tipe data apa yang bakal keluar begitu prosesnya beres.

Biar kodenya nggak ruwet penuh *callback*, kita tinggal pasang kata kunci `async` di depan fungsi dan pakai `await` di dalamnya buat nunggu hasil `Promise`. Alur kodenya jadi enak dibaca dari atas ke bawah kayak kode biasa, tapi editor tetap pintar ngasih saran properti dan ngecek kalau ada tipe data yang salah.

## Attribute
- **`Promise<T>`:** Tipe bawaan buat proses asynchronous yang janji bakal ngembaliin data bertipe `T` kalau sukses.
- **`Promise<void>`:** Dipakai kalau fungsi `async` cuma jalanin tugas (misalnya nyimpen log) tanpa ngembaliin nilai apa-apa.
- **`async` Function:** Penanda fungsi asynchronous yang otomatis ngebungkus nilai kembaliannya ke dalam `Promise`.
- **`await` Operator:** Nahan eksekusi baris berikutnya di dalam fungsi `async` sampai `Promise`-nya selesai diproses.
- **`Promise.all()`:** Cara cepat buat ngejalanin banyak proses asynchronous barengan sekaligus.

## Example
Ini contoh kode simpel buat nerapin proses asynchronous di TypeScript:

### code snipet 1
```typescript
// Bikin fungsi yang ngembaliin Promise berisi string setelah jeda 0.5 detik
function ambilPesanSelamat(): Promise<string> {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Data berhasil dimuat!");
    }, 500);
  });
}

ambilPesanSelamat().then((pesan) => console.log(pesan));
```

### code snipet 2
```typescript
// Pakai async dan await dengan tipe objek yang rapi
interface Pengguna {
  id: number;
  nama: string;
}

async function cariPengguna(id: number): Promise<Pengguna> {
  return { id, nama: "Bilqis Nurjasmine" };
}

async function tampilkan() {
  const user = await cariPengguna(10);
  console.log(user.nama);
}
```

### code snipet 3
```typescript
// Fungsi async tanpa nilai balik pakai Promise<void>
async function simpanLog(aktivitas: string): Promise<void> {
  console.log(`Mencatat aktivitas: ${aktivitas}`);
}

simpanLog("Login berhasil");
```

### code snipet 4
```typescript
// Jalanin dua proses async barengan pakai Promise.all
async function ambilAngka(): Promise<number> {
  return 42;
}

async function ambilTeks(): Promise<string> {
  return "Selesai";
}

async function jalankanSemua() {
  const [angka, teks] = await Promise.all([ambilAngka(), ambilTeks()]);
  console.log(angka, teks);
}
```

### code snipet 5
```typescript
// Nangkep error di proses async/await pakai blok try/catch
async function prosesPembayaran(saldo: number): Promise<string> {
  if (saldo < 50000) {
    throw new Error("Saldo tidak mencukupi");
  }
  return "Pembayaran sukses";
}

async function bayar() {
  try {
    const hasil = await prosesPembayaran(20000);
    console.log(hasil);
  } catch (err) {
    console.error("Gagal memproses transaksi");
  }
}
```

## Security and Privacy
Setiap kali pakai `await` atau `Promise`, biasakan selalu dibungkus `try/catch` atau `.catch()`. Kalau nggak ditangkep, error yang lolos (*unhandled promise rejection*) bisa bikin server Node.js langsung *crash*. Selain itu, data JSON yang ditarik dari API luar tetap wajib divalidasi pas program jalan, karena `Promise<T>` cuma ngecek bentuk tipenya pas tahap ngoding aja.

## Technical Summary
Secara teknis, sebuah `Promise<T>` punya tiga status: *pending* (lagi diproses), *fulfilled* (sukses bawa data bertipe `T`), dan *rejected* (gagal bawa pesan error). Kalau target kompilasi di `tsconfig.json` diset ke ES2017 atau lebih baru, TypeScript bakal mempertahanin sintaks `async/await` secara asli. Tapi kalau targetnya versi jadul kayak ES5, compiler otomatis ngubahnya jadi fungsi generator di belakang layar.

## Spesifications
- **Tipe Generik Utama:** `Promise<T>` (bawaan standar ES2015+).
- **Utility Type Pendukung:** `Awaited<T>` buat ngambil tipe data asli yang ada di dalam bungkusan Promise.
- **Target Kompilasi Ideal:** ES2017 ke atas supaya ringan tanpa kode tambahan.

## Compability

| Fitur Async TypeScript | Target ECMAScript | Keterangan |
| :--- | :--- | :--- |
| `Promise<T>` | ES2015 (ES6) ke atas | Jalan mulus di semua browser modern dan Node.js. |
| `async` / `await` | ES2017 ke atas | Didukung langsung secara native; bisa juga diturunin ke ES5/ES6 kalau butuh. |
| `Awaited<Type>` | TypeScript 4.5 ke atas | Ngebantu ngebuka tipe Promise berlapis secara otomatis. |

## Reference
- Refsnes Data. (2026). *TypeScript Async Programming*. W3Schools. https://www.w3schools.com/typescript/typescript_async.php
- Microsoft Corporation. (2026). *TypeScript Handbook: Asynchronous Programming & Promises*. https://www.typescriptlang.org/docs/
