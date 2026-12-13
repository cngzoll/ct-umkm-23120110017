# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW1, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW1), dan FW1 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW1 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW1, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Builder minuman (ukuran, buah, topping)

#### A. Pemilihan jenis buah dan ukuran

**Input:**
- `idBuah` (teks)
- `idUkuran` (teks)
- Data BUAH
- Data UKURAN

**Output:**
- Pilihan buah dan ukuran yang valid.
- Pesan galat apabila pilihan kosong atau tidak tersedia.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca idBuah dan idUkuran"]
    I --> D1{"Buah dan ukuran valid?"}
    D1 -- "Tidak" --> E["Tampilkan pesan galat"]
    D1 -- "Ya" --> T["Baca daftar pilihan topping"]
    T --> L["Siapkan daftar topping kosong"]
    L --> D2{"Masih ada topping yang belum diperiksa?"}
    D2 -- "Ya" --> D3{"Topping tersedia dan tidak duplikat?"}
    D3 -- "Tidak" --> E
    D3 -- "Ya" --> A["Tambahkan topping ke daftar"]
    A --> D2
    D2 -- "Tidak" --> O["Kembalikan pilihan buah, ukuran, dan topping"]
    O --> X(["Selesai"])
    E --> X
```

**Pseudocode**

```text
PILIH_MINUMAN(idBuah, idUkuran, BUAH, UKURAN)
    JIKA idBuah tidak ada di BUAH ATAU
         idUkuran tidak ada di UKURAN MAKA
        KEMBALIKAN galat "Pilihan buah atau ukuran tidak valid"

    KEMBALIKAN idBuah, idUkuran
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | idBuah kosong | Pesan galat; pilihan tidak disimpan | FW1: jenis buah wajib dipilih |
| K2 | idUkuran tidak tersedia | Pesan galat; pilihan tidak disimpan | FW1: ukuran harus valid |

### B· Pemilihan topping opsional

**Input:**
- Daftar pilihan `idTopping` (daftar teks)
- Data TOPPING

**Output:**
- Daftar topping yang valid, termasuk pilihan tanpa topping.
- Pesan galat apabila topping tidak tersedia atau dipilih dua kali.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca daftar pilihan idTopping"]
    I --> L["Siapkan daftar topping kosong"]
    L --> D1{"Masih ada idTopping yang belum diperiksa?"}
    D1 -- "Ya" --> D2{"idTopping tersedia dan belum dipilih?"}
    D2 -- "Ya" --> A["Tambahkan idTopping ke daftar"]
    A --> D1
    D2 -- "Tidak" --> E["Tampilkan galat: Topping tidak valid atau duplikat"]
    E --> X(["Selesai"])
    D1 -- "Tidak" --> O["Kembalikan daftar topping"]
    O --> X
```

**Pseudocode**

```text
PILIH_TOPPING(daftarPilihan, TOPPING)
    daftarTopping ← []

    UNTUK SETIAP idTopping DALAM daftarPilihan
        JIKA idTopping tidak ada di TOPPING ATAU
             idTopping sudah ada di daftarTopping MAKA
            KEMBALIKAN galat "Topping tidak valid atau duplikat"

        TAMBAHKAN idTopping ke daftarTopping

    KEMBALIKAN daftarTopping
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K3 | Daftar topping kosong | Pesanan tetap valid tanpa topping | FW1: topping bersifat opsional |
| K4 | Topping yang sama dipilih dua kali | Pesan galat; pilihan ditolak | Aturan rancangan: satu pilihan per jenis topping |
| K5 | idTopping tidak tersedia | Pesan galat; pilihan ditolak | FW1: topping harus tersedia |

### FW2· Perhitungan harga pesanan secara otomatis

**Input:**
- `idBuah` (teks)
- `idUkuran` (teks)
- Daftar pilihan `idTopping` (daftar teks)
- `hargaDasar` (angka)
- `hargaTambahan` (angka)
- `hargaTopping` (angka)

**Output:**
- `totalHarga` (angka).
- Pesan galat apabila pilihan atau harga tidak valid.

**Rumus:**

totalHarga = hargaDasar + hargaTambahan + jumlah seluruh hargaTopping

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca pilihan buah, ukuran, dan topping"]
    I --> D1{"Pilihan valid dan seluruh harga bilangan bulat tidak negatif?"}
    D1 -- "Tidak" --> E["Tampilkan galat: Pilihan atau harga tidak valid"]
    E --> X(["Selesai"])
    D1 -- "Ya" --> A["totalHarga = hargaDasar + hargaTambahan"]
    A --> D2{"Masih ada topping yang belum dihitung?"}
    D2 -- "Ya" --> B["totalHarga = totalHarga + hargaTopping"]
    B --> D2
    D2 -- "Tidak" --> O["Tampilkan totalHarga"]
    O --> X
```

**Pseudocode**

```text
HITUNG_HARGA(idBuah, idUkuran, daftarPilihan, BUAH, UKURAN, TOPPING)
    hasilMinuman ← PILIH_MINUMAN(idBuah, idUkuran, BUAH, UKURAN)
    daftarTopping ← PILIH_TOPPING(daftarPilihan, TOPPING)

    JIKA hasilMinuman atau daftarTopping berupa galat MAKA
        KEMBALIKAN galat "Pilihan atau harga tidak valid"

    hargaDasar ← BUAH[idBuah].hargaDasar
    hargaTambahan ← UKURAN[idUkuran].hargaTambahan

    JIKA hargaDasar atau hargaTambahan bukan bilangan bulat
         ATAU bernilai negatif MAKA
        KEMBALIKAN galat "Pilihan atau harga tidak valid"

    UNTUK SETIAP idTopping DALAM daftarTopping
        hargaTopping ← TOPPING[idTopping].hargaTopping
        JIKA hargaTopping bukan bilangan bulat
             ATAU bernilai negatif MAKA
            KEMBALIKAN galat "Pilihan atau harga tidak valid"

    totalHarga ← hargaDasar + hargaTambahan

    UNTUK SETIAP idTopping DALAM daftarTopping
        hargaTopping ← TOPPING[idTopping].hargaTopping
        totalHarga ← totalHarga + hargaTopping

    KEMBALIKAN totalHarga
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K6 | Minuman tanpa topping | Total hanya hargaDasar + hargaTambahan | FW1 dan FW2 |
| K7 | Harga topping negatif | Pesan galat; total tidak dihitung | Aturan validasi harga |
| K8 | Memilih beberapa topping berbeda | Seluruh harga topping dijumlahkan | FW2: perhitungan harga otomatis |
| K9 | Harga tambahan ukuran Rp0 | Pesanan tetap valid | Aturan rancangan: ukuran dasar tanpa biaya tambahan |

### Uji tangan: FW2


Simulasi ini menggunakan harga contoh, bukan harga hasil wawancara atau transaksi nyata.

**Input yang dicoba:**

| Komponen | Pilihan | Harga |
|---|---|---|
| Buah | Mangga (B001) | Rp12.000 |
| Ukuran | Medium (U001) | Rp3.000 |
| Topping 1 | Jelly (T001) | Rp2.000 |
| Topping 2 | Boba (T002) | Rp3.000 |

**Langkah perhitungan:**

| Langkah | Harga komponen | totalHarga |
|---|---:|---:|
| Validasi buah dan ukuran | Valid | - |
| Validasi pilihan topping | Valid | - |
| Validasi seluruh harga | Valid | - |
| Hitung hargaDasar + hargaTambahan | 12000 + 3000 | 15000 |
| Tambahkan hargaTopping Jelly | 2000 | 17000 |
| Tambahkan hargaTopping Boba | 3000 | 20000 |
| Tidak ada topping tersisa | 0 | 20000 |

**Output:** totalHarga = Rp20.000.

Hasil simulasi menunjukkan bahwa algoritma dapat menghitung total harga minuman berdasarkan pilihan buah, ukuran, dan beberapa topping secara otomatis.
