---
date: 2026-12-28 22:05:00 +0700
title: "TypeScript Get Started"
group: TypeScript
sorts: 70
terms: programming
owner: Agesti Rahmi Gusmita 
description: "Penjelasan TypeScript Get Started dalam bahasa Indonesia beserta contoh kode"
---

## General

Untuk memulai, pasang TypeScript lewat npm sebagai devDependency, buat `tsconfig.json`, tulis file `.ts`, kompilasi dengan `tsc`, lalu jalankan hasilnya dengan Node.js.

## Attribute

| Atribut | Keterangan |
|---|---|
| Materi | TypeScript Get Started |
| Kelompok | TypeScript |
| Fitur utama | npm, `npx tsc`, `tsconfig.json` |
| Sumber | W3Schools |

## Example

### Code snippet 1: Memasang compiler

```bash
npm init -y
npm install --save-dev typescript
npx tsc --version
```

### Code snippet 2: Membuat konfigurasi

```bash
npx tsc --init
```

### Code snippet 3: Program pertama

```ts
function greet(nama: string): string {
  return `Halo, ${nama}`;
}
console.log(greet("Dunia"));
```

### Code snippet 4: Kompilasi dan jalankan

```bash
npx tsc
node build/hello.js
```

### Code snippet 5: Folder sumber dan hasil

```json
{
  "compilerOptions": { "rootDir": "src", "outDir": "build", "strict": true },
  "include": ["src"]
}
```

## Security and Privacy

Pasang TypeScript per proyek agar versinya konsisten.

## Technical Summary

Snippet 4 mengasumsikan `src/hello.ts` dan konfigurasi pada Snippet 5.

## Specifications

Memerlukan Node.js dan npm.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| Windows, macOS, Linux | Didukung |
| VS Code | Dukungan bawaan |
| Node.js | Untuk menjalankan hasil |

## Reference

- [W3Schools: TypeScript Get Started](https://www.w3schools.com/typescript/typescript_getstarted.php)
