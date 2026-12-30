---
date: 2026-12-24T09:00:00+07:00
title: "TS.with react"
group: "TypeScript"
sorts: 6
terms: "programing"
owner: Salsa Amanatussaadah
description: Penjelasan TS with react dalam bahasa Indonesia beserta contoh kode
---

## General
TypeScript membantu memberi tipe pada props, state, event, ref, dan context sehingga kesalahan ketahuan sebelum dijalankan. File komponen berekstensi .tsx.

## Attribute
props, state, event, ref, context kegunaannya ialah menjadi fitur utama dari TS with react ini.

## Example
berikut 5 contoh kode untuk TS with react

###  code snipet 1 Props bertipe
type SapaProps = { nama: string; umur?: number };

export function Sapa({ nama, umur }: SapaProps) {
  return <p>Halo {nama} {umur}</p>;
}

###  code snipet 2 State bertipe
import { useState } from "react";

export function Status() {
  const [status, setStatus] = useState<"diam" | "memuat">("diam");
  return <button onClick={() => setStatus("memuat")}>{status}</button>;
}

###  code snipet 3 Event bertipe
import { useState, type ChangeEvent } from "react";

export function Kolom() {
  const [teks, setTeks] = useState("");
  const ubah = (e: ChangeEvent<HTMLInputElement>) => setTeks(e.target.value);
  return <input value={teks} onChange={ubah} />;
}

###  code snipet 4 Ref bertipe
import { useRef } from "react";

export function Fokus() {
  const ref = useRef<HTMLInputElement>(null);
  return (
    <>
      <input ref={ref} />
      <button onClick={() => ref.current?.focus()}>Fokus</button>
    </>
  );
}

###  code snipet 5
Children
import type { ReactNode } from "react";

export function Kartu({ children }: { children: ReactNode }) {
  return <div className="kartu">{children}</div>;
}

## Security and Privacy
Jangan menaruh rahasia di kode frontend. Hati-hati dengan dangerouslySetInnerHTML.

## Technical Summary
File .tsx diperiksa tipenya lalu dibundel menjadi JavaScript.

## Spesifications

Contain of information about technology spesification

## Compability

| Teknologi| keterangan| 
|------|------|
| vite| Template react-ts|
| Next js| Mendukung TypeScript|
| Browser| Menjalankan JavaScript hasil Build|

## Reference

list of reference for documentation compilation, Use APA Style of citation
- W3Schools 
