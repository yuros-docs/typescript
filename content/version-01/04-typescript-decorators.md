---
date: 2026-12-28T09:00:00+07:00
title: "TypeScript Decorators"
group: "TypeScript"
sorts: 4
terms: "programming"
owner: Bilqis Nurjasmine
description: "Penjelasan santai soal decorators di TypeScript buat nambahin metadata atau ngatur perilaku class dan method pakai simbol @."
---

## General
**Decorators** adalah fitur unik di TypeScript yang bentuknya kayak label berawalan simbol `@` (misalnya `@Log` atau `@Controller`). Fungsinya buat nempelin informasi tambahan (*metadata*) atau memodifikasi cara kerja sebuah `class`, `method`, `property`, sampai parameter fungsi tanpa harus ngubah isi kode di dalamnya secara berulang-ulang. Fitur ini populer banget di framework kayak Angular dan NestJS.

Supaya decorators gaya lama ini bisa jalan di proyek TypeScript, kita perlu ngaktifin opsi `"experimentalDecorators": true` di file `tsconfig.json`. Kalau library yang dipakai butuh info tipe metadata pas aplikasi jalan (kayak TypeORM), tinggal aktifin juga `"emitDecoratorMetadata": true`.

## Attribute
- **Class Decorator:** Ditempel tepat di atas `class` buat ngamatin atau nambahin fitur ke konstruktor kelas.
- **Method Decorator:** Ditempel di atas fungsi dalam kelas buat nyatet log eksekusi atau ngatur cara kerja method tersebut.
- **Property Decorator:** Ditempel pada properti kelas buat nandain aturan tertentu (misalnya properti wajib diisi).
- **Parameter Decorator:** Ditempel di parameter fungsi buat nandain posisi argumen tertentu.
- **Decorator Factory:** Fungsi pembungkus yang bisa nerima argumen custom sebelum ngembaliin fungsi decorator aslinya.

## Example
Ini beberapa contoh sederhana pemakaian berbagai jenis decorators di TypeScript:

### code snipet 1
```typescript
// Class Decorator simpel buat nyatet pas kelas pertama kali dimuat
function InfoKelas(constructor: Function) {
  console.log(`Kelas berhasil dimuat: ${constructor.name}`);
}

@InfoKelas
class LayananPengguna {
  versi = "1.0";
}
```

### code snipet 2
```typescript
// Decorator Factory yang bisa nerima parameter custom
function LabelPeran(peran: string) {
  return function (constructor: Function) {
    constructor.prototype.peranDefault = peran;
  };
}

@LabelPeran("Administrator")
class AkunSistem {}
```

### code snipet 3
```typescript
// Method Decorator buat nyatet tiap kali method dipanggil
function CatatPanggilan(target: any, namaMethod: string, descriptor: PropertyDescriptor) {
  const fungsiAsli = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`Memanggil method: ${namaMethod}`);
    return fungsiAsli.apply(this, args);
  };
}

class Kalkulator {
  @CatatPanggilan
  tambah(a: number, b: number): number {
    return a + b;
  }
}
```

### code snipet 4
```typescript
// Property Decorator buat nandain properti wajib diisi
function WajibIsi(target: any, namaProperti: string) {
  console.log(`Properti "${namaProperti}" ditandai wajib diisi.`);
}

class FormulirKontak {
  @WajibIsi
  email: string = "";
}
```

### code snipet 5
```typescript
// Parameter Decorator buat ngecek urutan parameter di sebuah method
function CekParam(target: any, namaMethod: string, indeksParam: number) {
  console.log(`Parameter ke-${indeksParam} pada${namaMethod} terdaftar.`);
}

class PesanService {
  kirim(@CekParam tujuan: string) {
    console.log(`Mengirim ke ${tujuan}`);
  }
}
```

## Security and Privacy
Karena decorator bisa ngebungkus dan ngubah alur kerja sebuah method secara diam-diam, pastikan kamu cuma pakai decorator dari library yang jelas dan terpercaya. Selain itu, kalau bikin decorator logging otomatis, jangan cetak semua isi argumen fungsi mentah-mentah ke konsol karena bisa nggak sengaja ngebocorin password atau token rahasia ke file log server.

## Technical Summary
Beda sama anotasi tipe biasa yang hilang pas dikompilasi, decorators beneran ngasilin kode fungsi pembungkus tambahan (seperti helper `__decorate`) di hasil akhir JavaScript-nya. Kalau ada beberapa decorator ditumpuk di satu tempat, ekspresinya dibaca dari atas ke bawah, tapi eksekusi fungsinya jalan dari bawah ke atas.

## Spesifications
- **Setting Wajib (`tsconfig.json`):** `"experimentalDecorators": true`
- **Setting Metadata Tambahan:** `"emitDecoratorMetadata": true` (butuh paket `reflect-metadata`).
- **Area Pemakaian:** Class, Method, Accessor, Property, dan Parameter.
- **Standar Baru:** Mulai TypeScript 5.0+, decorators standar ECMAScript udah didukung langsung tanpa perlu flag eksperimental.

## Compability

| Jenis / Standar Decorator | Dukungan Versi | Keterangan |
| :--- | :--- | :--- |
| Experimental Decorators | TypeScript 1.5 ke atas | Standar yang dipakai di Angular, NestJS, dan TypeORM. |
| ECMAScript Standard Decorators | TypeScript 5.0 ke atas | Ngikutin aturan resmi JavaScript modern tanpa flag tambahan. |
| Emit Decorator Metadata | TypeScript 1.5 ke atas | Butuh library `reflect-metadata` pas aplikasi dijalankan. |

## Reference
- Refsnes Data. (2026). *TypeScript Decorators*. W3Schools. https://www.w3schools.com/typescript/typescript_decorators.php
- Microsoft Corporation. (2026). *TypeScript Handbook: Decorators*. https://www.typescriptlang.org/docs/handbook/decorators.html
