---
date: 2026-12-24T09:00:00+07:00
title: "TS node.js"
group: "TypeScript"
sorts: 5
terms: "programing"
owner: Salsa Amanatussaadah
description: Penjelasan TS Node.js dalam bahasa Indonesia beserta contoh kode.
---

## General
TypeScript membuat aplikasi Node.js lebih aman: error ketahuan lebih awal, autocomplete lebih baik, dan refactoring lebih mudah. Kode ditulis di src/, dikompilasi ke dist/, lalu hasil .js dijalankan di produksi.

## Attribute
@types/node, tsc, tsx, Express ini adalah fitur utama dari TS node.js ini 

## Example
berikut 5 contoh kode untuk TS Node.js

###  code snipet 1 Menyiapkan proyek
npm init -y
npm install --save-dev typescript @types/node
npx tsc --init

###  code snipet 2
 Script npm
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}

###  code snipet 3 Server HTTP sederhana
import { createServer } from "node:http";

const server = createServer((req, res) => {
  res.end(`Kamu membuka ${req.url}`);
});

server.listen(3000);

###  code snipet 4 Route Express bertipe
import express, { Request, Response } from "express";

interface User { id: number; nama: string }

const app = express();
const users: User[] = [{ id: 1, nama: "Ayu" }];

app.get("/users", (_req: Request, res: Response) => {
  res.json(users);
});

###  code snipet 5 Membaca environment variable
function wajibEnv(nama: string): string {
  const nilai = process.env[nama];
  if (!nilai) throw new Error(`${nama} belum diisi`);
  return nilai;
}

const port = Number(process.env.PORT ?? 3000);

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Kode di src/ dikompilasi ke dist/, lalu dijalankan dengan node.

## Spesifications

## Compability

| Teknologi| keterangan| 
|------|------|
| Express| dengan @types/express|
| TypeORM| perlu opsi decorator|
| Node.js.22.18 ke atas| Bisa menjalankan .ts langsung tanpa cek tipe, sintaks tertentu tidak didukung|

## Reference

list of reference for documentation compilation, Use APA Style of citation
- w3school
