---
date: 2026-12-24T09:00:00+00:00
title: "typescript classes"
group: "typescript"
sorts: 11
terms: "programing"
owner: "aniisatushshofiyah"
description: "rangkuman classes"
---

## General
TypeScript menambahkan dukungan tipe data dan visibility modifiers (access modifiers) pada sintaks Class JavaScript. Ini memungkinkan penerapan prinsip Pemrograman Berorientasi Objek (OOP) yang lebih aman dan terstruktur.

## Attribute
public: (Default) Anggota class dapat diakses dari mana saja.
private: Hanya dapat diakses dari dalam class itu sendiri.
protected: Dapat diakses dari dalam class dan class turunannya (subclass).
readonly: Properti tidak dapat diubah setelah inisialisasi.

## Example

###  code snipet 1
```// Class dasar dengan access modifiers
class Person {
  private name: string;

  public constructor(name: string) {
    this.name = name;
  }

  public getName(): string {
    return this.name;
  }
}
const person = new Person("Aniisa");
console.log(person.getName());
```

###  code snipet 2
```// Parameter Properties (shorthand)
class Produk {
  constructor(public nama: string, private harga: number) {}
}
```

###  code snipet 3
```// Inheritance (Pewarisan) dengan extends
class Hewan {
  constructor(public nama: string) {}
  bergerak() { console.log(`${this.nama} bergerak`); }
}
class Burung extends Hewan {
  terbang() { console.log(`${this.nama} terbang`); }
}
```
  
###  code snipet 4
```// Implements Interface
interface Bentuk {
  getLuas: () => number;
}
class Persegi implements Bentuk {
  constructor(private sisi: number) {}
  getLuas(): number { return this.sisi * this.sisi; }
}
```

###  code snipet 5
```// Abstract Class
abstract class Kendaraan {
  abstract jalan(): void;
}
```

## Security and Privacy
Access modifiers seperti private dan protected menerapkan enkapsulasi data untuk mencegah manipulasi state internal objek dari luar class secara tidak sah.

## Technical Summary
- Keyword private di TypeScript bersifat compile-time, sedangkan fitur #privateField di JavaScript modern memberikan enkapsulasi runtime yang sesungguhnya.
- Mendukung kata kunci override untuk memastikan metode pada subclass benar-benar menimpa metode di parent class.

## Spesifications
Bahasa: TypeScript
Paradigma: Object-Oriented Programming (OOP)
Modifier: public, private, protected, readonly, abstract

## Compability
| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **TypeScript 1.0+** | Kompatibel Penuh | Mendukung deklarasi `class`, `constructor`, `extends`, serta *access modifiers* (`public`, `private`, `protected`). |
| **TypeScript 3.8+** | Kompatibel Penuh (`#private`) | Mendukung sintaks ECMAScript *private fields* (`#field`) sebagai proteksi di tingkat *runtime*. |
| **TypeScript 4.3+** | Kompatibel Penuh (`override`) | Memperkenalkan *keyword* `override` untuk memastikan keamanan saat menimpa metode dari kelas induk. |
| **JavaScript (ES6 / ES2015+)** | Kompatibel Penuh | Dikompilasi langsung menjadi `class` JavaScript native dengan tetap menghapus anotasi tipe dan *access modifiers* TypeScript. |
| **JavaScript (ES5)** | Kompatibel (Dengan Transpilasi) | Compiler TypeScript akan mengubah `class` menjadi fungsi konstruktor berbasis *prototype* (`function ClassName() {}`). |
| **Node.js (v6+ / LTS)** | Kompatibel Penuh | Mendukung penuh hasil kompilasi kelas ES6+ maupun eksekusi langsung melalui *runner* seperti `ts-node`, `tsx`, atau Node.js *type-stripping*. |
| **Browser Modern (Chrome, Firefox, Safari, Edge)** | Kompatibel Penuh | Browser modern menjalankan sintaks `class` hasil kompilasi JavaScript tanpa memerlukan *polyfill*. |
| **Framework & Library (Angular, NestJS, React)** | Kompatibel Penuh | Menjadi fondasi utama pada Angular dan NestJS (termasuk *Decorators* & *Dependency Injection*), serta didukung pada *Error Boundaries* atau komponen kelas React. |

## Reference
- W3Schools. (n.d.). TypeScript Classes. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/typescript/typescript_classes.php
