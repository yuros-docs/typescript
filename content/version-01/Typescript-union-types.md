# TypeScript: Union Types

## Pengertian
Union type dipakai jika sebuah nilai boleh memiliki lebih dari satu tipe. Tandanya `|` (atau).

```ts
let kode: string | number;
kode = 404;    // benar
kode = "404";  // benar
kode = true;   // Error
```

## Di Function

```ts
function cetak(kode: string | number) {
  console.log(`Kode: ${kode}`);
}
```

## Perlu Cek Tipe
Method khusus satu tipe tidak bisa langsung dipakai.

```ts
function besar(nilai: string | number) {
  if (typeof nilai === "string") {
    console.log(nilai.toUpperCase());

    let kodePos: string | number = "15155";
kodePos = 15155;

  } else {
    console.log(nilai);
  }
}
```

contoh 
Pengecekan dengan `typeof` ini disebut *type narrowing*.

function cetakId(id: string | number): void {
  console.log(`ID: ${id}`);
}

function formatNilai(nilai: string | number): string {
  if (typeof nilai === "number") {
    return nilai.toFixed(2);
  }
  return nilai.trim();
}

const campuran: (string | number)[] = ["Halo", 2026, "TS"];

type Tema = "terang" | "gelap";
let temaDipilih: Tema = "gelap";
