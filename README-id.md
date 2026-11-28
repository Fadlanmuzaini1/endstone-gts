
#### (Pilih bahasa di bawah / Choose your language below)
[![English](https://img.shields.io/badge/Language-English-blue)](README.md)
[![Bahasa Indonesia](https://img.shields.io/badge/Language-Indonesia-green)](README-id.md)
---

# endstone-gts — Global Trading Station (Pasar Item) untuk Endstone

Marketplace item berbasis GUI untuk Minecraft Bedrock menggunakan [Endstone](https://github.com/EndstoneMC/endstone) 0.11.x.

Menggunakan penyimpanan SQLite, mata uang JWEconomy, dan antarmuka Endstone Forms. **Hanya mendukung item** (belum mendukung Pokémon), tetapi inti sistemnya tidak bergantung pada jenis tertentu (`Listing` → `ItemListing`; kolom `listing_type`; `ListingFactory.register`).

Referensi desain: `Gts-2.6.0-fabric.jar` (hanya sebagai referensi konsep: listing, penjual/harga/waktu berakhir, batas per pemain, kedaluwarsa → pengambilan kembali, riwayat, pajak, daftar larangan). Tidak menggunakan Fabric API.

## Status — baca bagian ini terlebih dahulu

| Bagian | Status |
|---|---|
| Core (database, saga transaksi, pemulihan, pengambilan kembali, kedaluwarsa, pencarian, pagination) | Telah diimplementasikan, 71 pengujian otomatis berhasil (menggunakan simulasi untuk game; tag `endstone.nbt` asli) |
| GUI + perintah | Telah diimplementasikan dan diuji secara menyeluruh menggunakan kelas form pengganti |
| **Belum dijalankan pada server Endstone sungguhan** | Runtime Endstone tidak dapat dimuat di luar server. Penyimpanan/pemulihan Item NBT dan sintaks penggunaan `/gts` dibuat berdasarkan API 0.11 yang terdokumentasi, tetapi masih memerlukan pengujian langsung dari Anda (lihat daftar pengujian di bawah) |
| Adapter JWEconomy | Dibuat berdasarkan source code asli JWEconomy dan telah diuji integrasinya (tanpa server) |

## Instalasi

```bash
pip install endstone-gts
# atau:
pip install dist/endstone_gts-0.1.0-py3-none-any.whl
```

Letakkan file wheel di folder `plugins/` server (Endstone memuat plugin wheel bergaya pip), jalankan server, edit `plugins/gts/config.toml`, lalu jalankan `/gts reload`.

Memerlukan JWEconomy yang sudah dimuat (soft dependency).

## JWEconomy

Terintegrasi dengan API JWEconomy 2.0.x yang sebenarnya (`plugin.economy_api`, coroutine dijalankan melalui `plugin.run_async`):

- Cek saldo → `get_balance`
- Penarikan uang → `remove_balance` (`None` = saldo tidak mencukupi)
- Penambahan uang → `add_balance`

Tidak memerlukan konfigurasi tambahan selain memastikan JWEconomy sudah terinstal. GTS mendeklarasikannya sebagai soft dependency.

Opsi pada `[economy.jweconomy]`:

- `plugin_name` (default `jweconomy`)
- `currency` (kosong = menggunakan mata uang default JWEconomy)
- `timeout_seconds`

Perilaku yang perlu diketahui:

- Timeout atau exception setelah sebuah pemanggilan dikirim akan dianggap sebagai "hasil tidak diketahui". Transaksi akan ditahan untuk pemeriksaan staf (`/gts review`) dan tidak akan dicoba ulang secara sembarangan.
- JWEconomy secara diam-diam membatasi saldo pada nilai `max_balance` miliknya. GTS memeriksa kapasitas saldo terlebih dahulu dan menolak transaksi (serta mencoba kembali nanti) agar uang tidak hilang.
- `remove_balance` milik JWEconomy mengembalikan `0.0` ketika saldo berhasil dikurangi hingga tepat nol. Kondisi ini tetap dianggap berhasil.
- Telah diverifikasi melalui pengujian yang menjalankan GTS menggunakan source code JWEconomy yang sebenarnya (service, repositories, SQLite, cache, dan async loop).

## Perintah dan permission

`/gts` (alias `/market`)

Subperintah:
- `sell`
- `items`
- `listings`
- `history`
- `search <q>`

Permission: `gts.command.use` (semua pemain).

Admin (`gts.command.admin`, op):

- `reload`
- `review`
- `inspect`
- `resolve tx <id> <sold|activate|close|paid|retry>`
- `resolve reclaim <listing id> <delivered|retry>`

## Konfigurasi

File konfigurasi: `plugins/gts/config.toml` (nilai default tersedia di `src/endstone_gts/config.toml`).

Pengaturan yang tersedia:

- `[listing]`
  - `max_active_listings`
  - `minimum_price`
  - `maximum_price`
  - `expiration_hours`
  - `listing_fee`
  - `tax_percent`
  - `banned_items`
  - `strict_item_roundtrip`
  - `allow_lossy_serialization`
- `[display]`
  - `items_per_page`
  - `currency_symbol`
- `[economy]`
  - `provider`
  - binding JWEconomy
- `[database]`
  - `file` (nama file biasa, disimpan di folder plugin)
- `[maintenance]`
  - `sweep_interval_seconds`

## Arsitektur

```text
src/endstone_gts/
  plugin.py            wiring, lifecycle, events, sweep task
  commands/gts.py      dispatch /gts
  ui/                  main, browse, sell, manage, history (forms only)
  config/config.py     konfigurasi tervalidasi
  items/               listing serializer, nbt_codec, validator, inventory
  database/            database (+ migrations), listings, transactions,
                       history, repositories
  economy/             provider (contract), jweconomy (adapter)
  listings/manager.py  browse, cancel, reclaim, expire
  transactions/        manager (sell/buy sagas), recovery (+ AdminResolver)
```

Urutan saat startup:

`config → DB + migrations → economy → recovery → cache count → commands/events → sweep task`

Operasi database berjalan pada server thread (scheduler Endstone hanya menyediakan synchronous task). Query telah menggunakan index dan pagination dengan `LIMIT/OFFSET`, sehingga seluruh tabel tidak perlu dimuat sekaligus.

### Skema database (migration v1)

Tabel `listings`:

`listings(id, listing_type, seller_uuid, seller_name, item_data, item_identifier, display_name, search_text, amount, price, status, reclaim_state, created_at, expires_at, updated_at)`

Status yang tersedia:

`ACTIVE SOLD CANCELLED EXPIRED PROCESSING FAILED`

Nilai `reclaim_state`:

`NONE PENDING(=ITEM_PENDING_RECLAIM) DELIVERING DONE REVIEW`

Tabel `transactions`:

`transactions(transaction_id, kind, listing_id, seller_*, buyer_*, price, fee, item_summary, status, step, payout_state, detail, created_at, completed_at)`

Index tersedia pada:

- `status`
- `seller_uuid`
- `created_at`
- `item_identifier`

Selain itu, terdapat partial UNIQUE index yang memastikan hanya ada satu transaksi BUY yang sedang berlangsung untuk setiap listing.

Riwayat transaksi berasal dari tabel `transactions` ditambah listing yang dibatalkan atau kedaluwarsa.

### Properti item, durability, dan pencegahan exploit perbaikan item

`ItemStack.nbt` milik Endstone hanya menyimpan *user-data tag* dari item tersebut. Durability, enchantment, nama, dan lore dikelola melalui `ItemMeta`.

GTS menyimpan keduanya, memulihkan NBT, lalu secara eksplisit menerapkan kembali metadata yang tidak berhasil dipulihkan oleh NBT.

Saat menjual item, proses round-trip harus menghasilkan durability dan enchantment yang sama persis. Jika tidak, item akan ditolak.

Pengiriman item apa pun yang memiliki data (tools, armor, item enchanted, item bernama, dan sebagainya) dilakukan dengan cara:

1. Menempatkan item pada slot inventaris yang kosong.
2. Membaca kembali item dari inventaris.
3. Membandingkan ID, jumlah, dan metadata secara persis (NBT dibandingkan sebagai subset, sehingga tag tambahan dari game tetap diperbolehkan).

Jika game tidak menyimpan item secara persis, item akan dihapus kembali dan pembelian dibatalkan dengan aman:

- Pembeli mendapatkan refund.
- Listing tetap aktif.
- Item tetap utuh.

Proses yang sama digunakan untuk cancel/expire/reclaim. Dengan demikian, exploit seperti "menjual tools yang sudah rusak, membatalkan listing, lalu mendapatkan tools yang sudah diperbaiki" dapat dicegah.

Informasi berikut ditampilkan pada detail item, konfirmasi penjualan, dan halaman My Listings:

- Durability: `61/1561 (4%)`
- Enchantment (contoh: `Efficiency V`)
- Unbreakable
- Lore

Tombol listing juga menampilkan tag `✦`/persentase.

Perintah `/gts inspect` (admin, dengan memegang item) menampilkan informasi item menurut Endstone serta apakah item tersebut berhasil melewati proses round-trip.

### Ikon

Setiap tombol menu memiliki ikon tersendiri dan setiap tombol listing menampilkan ikon item yang dijual.

Ikon menggunakan jalur tekstur vanilla resource pack (tidak memerlukan resource pack tambahan).

Jalur item berasal dari `data/item_icons.json`, yang dibuat berdasarkan bedrock-samples milik Mojang menggunakan `tools/build_icons.py`.

Mendukung sekitar 2.200 item/blok:

- Blok menampilkan tekstur sisi depan yang datar.
- Item yang tidak dikenal atau berasal dari mod tidak memiliki ikon.

Fitur ini dapat dinonaktifkan melalui:

```toml
[display]
icons = false
```

### Bahasa / Language

Atur `[display] language = "en"` atau `"id"` (Bahasa Indonesia) di `config.toml`, kemudian jalankan `/gts reload`. Perubahan diterapkan secara langsung.

Semua bagian berikut telah diterjemahkan:

- Seluruh form.
- Tombol.
- Pesan untuk pemain.
- Label properti item.
- Balasan perintah.

Nilai yang tidak dikenal akan menggunakan bahasa Inggris sebagai fallback disertai peringatan konfigurasi.

Nama item dan enchantment diambil dari identifier item sehingga tetap menggunakan bahasa Inggris.

Terjemahan disimpan di `src/endstone_gts/i18n.py` (`ID` dict: teks sumber bahasa Inggris → bahasa Indonesia).

Terdapat pengujian yang akan gagal jika ada string `tr()` yang belum diterjemahkan atau kehilangan placeholder.

Diagnostik admin/konsol (`/gts review`, logs) tetap menggunakan bahasa Inggris.

**Item yang diberi nama khusus:**

Bagian Properties juga menampilkan `Item: <vanilla name>` (contoh: `Item: Diamond Pickaxe`) ketika nama khusus item berbeda dari nama item aslinya.

Dengan demikian, label seperti "Free Diamond" tidak dapat menyembunyikan item sebenarnya yang sedang dijual.

### Serialisasi item

Menggunakan:

`ItemStack.type.id/amount/data` + seluruh `ItemStack.nbt` yang dikodekan dengan mempertahankan tipe tag (byte ≠ short ≠ int), serta ItemMeta sebagai fallback.

Sebelum item diambil dari pemain, payload akan dibangun ulang dan diserialisasi kembali. Hasilnya harus identik (`strict_item_roundtrip`).

Jika tidak identik, item akan ditolak daripada mengambil risiko kehilangan data.

Item yang NBT-nya tidak dapat dibaca juga akan ditolak, kecuali jika:

```toml
allow_lossy_serialization = true
```

### Keamanan transaksi (ringkasan)

- Setiap perubahan status menggunakan compare-and-swap:

  `UPDATE … WHERE status = <expected>`

  Pemenang transaksi adalah proses yang berhasil mengubah 1 baris.

- **Pembelian:**

  `claim (ACTIVE→PROCESSING + journal, one DB transaction) → journal WITHDRAWING → withdraw → WITHDRAWN → DELIVERING → give item → listing SOLD/tx COMPLETED → seller payout`

  Proses pembayaran kepada penjual memiliki status CAS tersendiri dan hanya akan dicoba kembali jika dapat dipastikan bahwa pembayaran sebelumnya belum dilakukan.

- **Journal-before-effect:**

  Pencatatan jurnal dilakukan sebelum efek transaksi dijalankan. Dengan demikian, ketika server mengalami crash, sistem selalu memiliki informasi mengenai tahapan transaksi yang sudah dicapai.

  Status yang dapat dipastikan aman akan diselesaikan atau di-rollback secara otomatis.

  Status yang ambigu (`WITHDRAWING`, `DELIVERING`, `REFUNDING`, pembayaran yang sedang berlangsung, atau reclaim yang terhenti) akan menjadi `NEEDS_REVIEW` dan item tetap ditahan.

  Sistem tidak akan melakukan refund atau pengiriman ulang secara otomatis pada kondisi yang tidak pasti.

- **Inventaris penuh:**

  Diperiksa sebelum proses claim dan transaksi uang dimulai. Tidak ada uang yang akan dipotong.

  Cancel/expire tidak pernah menghapus item. Item tetap dapat diambil kembali melalui `My Listings → Reclaim` dan notifikasi ketika pemain bergabung kembali ke server.

- **Listing fee:**

  Hanya dikenakan di dalam proses sell saga dan akan dikembalikan jika item gagal diambil.

## Pengujian

Jalankan:

```bash
pip install pytest && pytest
```

Pengujian ini tidak memerlukan server.

Untuk pengujian langsung pada server, lakukan smoke test berikut:

1. Jual beberapa jenis item:
   - Stack biasa.
   - Stack sebagian (*partial stack*).
   - Item dengan enchantment/nama khusus.
   - Tools yang memiliki damage.
   - Shulker Box yang berisi item.

   Beli masing-masing item menggunakan akun kedua, lalu bandingkan (nama, lore, enchantment, durability, dan isi shulker).

2. Coba membeli menggunakan inventaris pembeli yang penuh → transaksi harus ditolak dan tidak ada uang yang berpindah.

   Batalkan listing ketika inventaris penuh → fitur Reclaim harus tetap berfungsi.

3. Dua pemain menekan BUY pada listing yang sama, lakukan spam BUY, dan putuskan koneksi pemain di tengah proses pembelian.

4. Matikan server menggunakan `kill -9` ketika proses pembelian sedang berlangsung (gunakan ekonomi yang lambat), kemudian nyalakan kembali server dan periksa `/gts review`.

5. Tunggu hingga listing kedaluwarsa (atur `expiration_hours = 1`) → item harus dapat diambil kembali.

   Periksa juga batas listing, biaya listing, dan pajak.

6. Nonaktifkan plugin ekonomi → pembelian harus ditolak dengan aman.

   Periksa juga fitur tab-completion untuk penggunaan `/gts`.

## Tinjauan keamanan

| Risiko | Mitigasi |
|---|---|
| Duplikasi item/uang, pembelian ganda, double-click, race condition | CAS claim + partial unique index; perlindungan transaksi aktif per pemain; telah diverifikasi dengan pengujian race menggunakan 8 thread dan 8 koneksi |
| Kehilangan item saat sell/cancel/expiry | Listing disimpan sebelum item dihapus; slot yang tepat diverifikasi kembali saat penghapusan; pemulihan jika tidak cocok; pemeriksaan round-trip; cancel/expire hanya mengubah status, item diambil melalui reclaim |
| Exploit inventaris penuh | Pemeriksaan kapasitas sebelum transaksi; pengiriman item melakukan rollback terhadap penambahan sebagian; kegagalan berarti tidak ada biaya dan listing tetap ACTIVE |
| Disconnect/crash/restart di tengah transaksi | Step journal + recovery (idempotent, diuji untuk setiap langkah); status ambigu ditahan untuk pemeriksaan |
| Kegagalan ekonomi/database/serialisasi | Kontrak ekonomi tiga kondisi; error database setelah item dihapus akan mengembalikan item; NBT yang tidak dapat dibaca akan ditolak |
| Harga negatif/terlalu besar/bukan bilangan bulat/overflow | Parsing hanya angka, konfigurasi minimum/maksimum, batas keras 10^15, SQL `CHECK(price>0)` |
| SQL injection | Hanya menggunakan parameterized queries; wildcard LIKE di-escape; string ORDER BY menggunakan konstanta |
| Melewati batas jumlah listing | Count + insert dilakukan dalam satu transaksi `BEGIN IMMEDIATE` |
| Pembelian listing sendiri/listing kedaluwarsa/listing yang dibatalkan ketika sedang dijual | Ditegakkan langsung di dalam operasi claim UPDATE |
| Injeksi teks pada form | Teks yang dikontrol pemain disanitasi menggunakan `clean` |

**Keterbatasan yang diketahui:**

Crash yang terjadi dalam jeda beberapa mikrodetik antara pemanggilan inventaris/ekonomi dan penulisan jurnal secara alami akan menghasilkan kondisi ambigu dan harus diperiksa oleh staf.

Hal ini terjadi karena sistem ekonomi tidak menyediakan akses untuk memeriksa ledger transaksi, sehingga GTS tidak dapat menyelesaikan kondisi tersebut secara otomatis.

Form menggunakan tombol ActionForm untuk konfirmasi (bukan MessageForm) guna menghindari ambiguitas terkait indeks tombol.
