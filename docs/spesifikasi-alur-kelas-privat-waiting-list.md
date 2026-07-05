# Spesifikasi Implementasi: Alur Kelas Privat → Waiting List

Dokumen ini adalah **acuan implementasi** untuk membangun fitur yang sama di aplikasi baru. Dirancang agar bisa dipakai langsung sebagai prompt atau referensi oleh developer maupun model AI.

**Sumber referensi:** codebase Akademik TAR-Q (CodeIgniter 3) — file terkait tercantum di bagian akhir.

---

## 1. Ringkasan Bisnis

Aplikasi manajemen akademik untuk **kelas privat** (PV Khusus & PV Luar). Admin akademik dapat memindahkan kelas privat yang sedang aktif ke **Waiting List (WL)** agar kelas tersebut bisa diambil ulang oleh pengajar (KPQ) melalui aplikasi terpisah (Civitas).

### Peran

| Peran | Tanggung jawab |
|-------|----------------|
| **Admin Akademik** | Memindahkan kelas ke WL, membuat jadwal baru, mengonfirmasi/menolak pengambilan KPQ |
| **KPQ (Pengajar)** | Mengambil kelas dari WL via aplikasi Civitas (di luar scope UI admin; cukup sediakan API) |

### Prinsip penting

1. **Pindah WL menghapus pengajar, bukan jadwal** — jadwal di-nonaktifkan, tidak dihapus dari database.
2. **Catatan wajib diisi** saat pindah WL karena jadwal lama sudah nonaktif.
3. **Inbox/notifikasi hanya dikirim** saat admin **menyetujui** atau **menolak** pengambilan KPQ — **bukan** saat pindah WL.
4. **Konfirmasi WL membutuhkan jadwal aktif** — admin harus membuat jadwal baru sebelum menyetujui.
5. **Pindah WL ≠ Nonaktifkan kelas** — nonaktifkan mengubah status ke `nonaktif` + catat history, tidak masuk WL.

---

## 2. Model Data

### Tabel `kelas`

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id_kelas` | PK | |
| `tipe_kelas` | string | `"pv khusus"` atau `"pv luar"` |
| `program` | string | Nama program (Tahfidz, Tahsin, Bahasa Arab, dll.) |
| `status` | enum | `"aktif"`, `"nonaktif"`, `"wl"`, `"konfirm"`, `"pending"` |
| `nip` | FK nullable | NIP pengajar/KPQ; `NULL` jika belum ada pengajar |
| `catatan` | text | Detail jadwal & peserta |
| `tempat` | text | Lokasi mengajar |

### Tabel `jadwal`

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id_jadwal` | PK | |
| `id_kelas` | FK | |
| `status` | enum | `"aktif"`, `"nonaktif"` |
| `hari` | string | |
| `jam` | time/string | |
| `id_ruangan` | FK nullable | |

### Tabel `kelas_koor`

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id_kelas` | FK | |
| `id_peserta` | FK | Koordinator kelas |

### Tabel `peserta`

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id_peserta` | PK | |
| `nama_peserta` | string | |
| `no_hp` | string | |
| `id_kelas` | FK | |
| `status` | enum | `"aktif"`, dll. |

### Tabel `kpq`

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `nip` | PK | |
| `nama_kpq` | string | |
| `hp_kpq` | string nullable | |

### Tabel `inbox` (notifikasi ke KPQ)

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | PK | |
| `nip` | FK | Penerima (KPQ) |
| `judul` | string | Nilai tetap: `"Waiting List"` |
| `isi` | text | Pesan notifikasi (boleh mengandung HTML link) |
| `created_at` | datetime | |

### Tabel `history_kelas` (hanya untuk nonaktifkan, bukan WL)

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id_kelas` | FK | |
| `nama_kpq` | string | |
| `tipe` | string | |
| `program` | string | |
| `koordinator` | string | |
| `alamat` | string | |
| `status` | string | `"nonaktif"` |
| `tgl_history` | date | |

---

## 3. State Machine Status Kelas

```
[aktif]
   │
   │  admin: pindah WL
   ▼
[wl] ──────────────────────────────────────┐
   │                                       │
   │  KPQ: ambil kelas (set nip)           │  admin: ubah status
   ▼                                       ▼
[konfirm]                              [pending]
   │                                       │
   │  admin: setujui (+ jadwal aktif ada)    │  admin: ubah status
   ▼                                       ▼
[aktif]                              [wl] atau [nonaktif]

[konfirm]
   │
   │  admin: tolak
   ▼
[wl] + nip = NULL
```

### Tabel transisi

| Dari | Aksi | Ke | Perubahan data |
|------|------|----|----------------|
| `aktif` | Admin pindah WL | `wl` | `nip=NULL`, `catatan` & `tempat` diupdate, semua `jadwal.status=nonaktif` |
| `wl` | KPQ ambil kelas | `konfirm` | `nip` = NIP KPQ |
| `konfirm` | Admin setujui | `aktif` | Kirim inbox ke KPQ |
| `konfirm` | Admin tolak | `wl` | `nip=NULL`, kirim inbox penolakan ke KPQ |
| `wl` | Admin ubah status | `pending` / `nonaktif` | `nip=NULL` |
| `pending` | Admin ubah status | `wl` / `nonaktif` | `nip=NULL` |
| `aktif` | Admin nonaktifkan | `nonaktif` | Insert `history_kelas` (bukan WL) |

---

## 4. Diagram Alur Lengkap

```mermaid
sequenceDiagram
    participant Admin as Admin Akademik
    participant DB as Database
    participant KPQ as KPQ (Civitas)
    participant Inbox as Tabel inbox

    Note over Admin: Menu Kelas Privat Aktif
    Admin->>DB: POST /kelas/pindah-wl
    Note over DB: status=wl, nip=NULL, jadwal nonaktif

    Note over KPQ: Halaman WL di Civitas
    KPQ->>DB: POST /api/wl/ambil-kelas
    Note over DB: status=konfirm, nip=KPQ

    Note over Admin: Halaman WL Privat
    alt Admin setujui (jadwal aktif sudah ada)
        Admin->>DB: GET /wl/konfirm-wl/{id}
        Note over DB: status=aktif
        Admin->>Inbox: INSERT judul="Waiting List" (konfirmasi)
    else Admin tolak
        Admin->>DB: GET /wl/batal-wl/{id}
        Note over DB: status=wl, nip=NULL
        Admin->>Inbox: INSERT judul="Waiting List" (penolakan)
    end
```

---

## 5. Fitur & Spesifikasi Endpoint

### 5.1 Menu Kelas Privat (List)

**Route:** `GET /kelas/pvkhusus/aktif` dan `GET /kelas/pvluar/aktif`

**Query:** kelas dengan `status = "aktif"` dan `tipe_kelas` sesuai tab.

**Kolom tabel:**

| Kolom | Sumber |
|-------|--------|
| Status | `kelas.status` (badge hijau = aktif) |
| Koordinator | `peserta.nama_peserta` via `kelas_koor` |
| No HP | `peserta.no_hp` |
| Program | `kelas.program` |
| Pengajar | `kpq.nama_kpq` via `kelas.nip` |
| Peserta | COUNT peserta aktif di kelas |
| Aksi | Detail, **Pindah WL** |

---

### 5.2 Pindah Ke Waiting List

#### UI: Modal

**Trigger:** Klik tombol "Pindah WL" (badge biru) di baris tabel.

**Isi modal:**

1. **Alert peringatan** (warna kuning):
   > Perhatian! Ketika kelas privat dipindahkan ke waiting list, jadwal dan pengajar dari kelas akan dihapus. Harap mengisi jadwal dan detail peserta pada form catatan.

2. **Form:**
   - Koordinator — readonly, auto-fill nama peserta
   - Catatan — textarea, **wajib**
   - Tempat — textarea, **wajib**

3. **Tombol:** "Pindah WL" (warna warning/kuning)

**Sebelum submit:** Dialog konfirmasi — *"Yakin akan memindahkan kelas ini ke waiting list?"*

**Saat modal dibuka:** Load data kelas via AJAX untuk pre-fill `catatan` dan `tempat` yang sudah ada.

#### Endpoint

```
POST /kelas/pindah-wl
```

**Request body:**

```json
{
  "id_kelas": "string",
  "catatan": "string",
  "tempat": "string"
}
```

**Validasi:**

- `id_kelas` — wajib, kelas harus ada dan `status = "aktif"`
- `catatan` — wajib, tidak boleh kosong
- `tempat` — wajib, tidak boleh kosong

**Logika backend:**

```text
1. UPDATE kelas SET
     status = 'wl',
     nip = NULL,
     catatan = {catatan},
     tempat = {tempat}
   WHERE id_kelas = {id_kelas}

2. UPDATE jadwal SET status = 'nonaktif'
   WHERE id_kelas = {id_kelas}

3. Response sukses: "Berhasil memindahkan ke waiting list"
4. Redirect ke halaman sebelumnya
```

**Tidak dilakukan:** kirim inbox, hapus baris jadwal, ubah status peserta.

**Referensi kode lama:** `Kelas::pindah_wl()` di `application/controllers/Kelas.php`

---

### 5.3 Halaman Waiting List Privat

**Route:** `GET /wl/privat`

**Query:** kelas dengan `status IN ("wl", "konfirm")`, urutkan `status ASC`.

**Kolom tabel:**

| Kolom | Keterangan |
|-------|------------|
| No | Nomor urut |
| Status | Badge: kuning=`wl`, hijau=`konfirm` |
| Tipe | `kelas.tipe_kelas` |
| Koordinator | Nama peserta |
| No HP | |
| Program | |
| Pengajar | Nama KPQ atau `"-"` jika `nip` NULL |
| Peserta | Jumlah peserta aktif |
| Aksi | Detail, Setujui (hijau), Tolak (merah) |

**Aturan tombol Setujui/Tolak:**

- **Aktif** hanya jika kolom Pengajar terisi (`nip` tidak NULL / `nama_kpq` tidak kosong)
- **Disabled (abu-abu)** jika belum ada KPQ yang mengambil

**Referensi kode lama:** `Wl::privat()` di `application/controllers/Wl.php`

---

### 5.4 KPQ Mengambil Kelas WL (API untuk Civitas)

**Endpoint:**

```
POST /api/wl/ambil-kelas
```

**Request:**

```json
{
  "id_kelas": "string",
  "nip": "string"
}
```

**Validasi:**

- Kelas harus berstatus `"wl"`
- `nip` harus KPQ yang valid dan aktif

**Logika:**

```text
UPDATE kelas SET
  nip = {nip},
  status = 'konfirm'
WHERE id_kelas = {id_kelas} AND status = 'wl'
```

**Response sukses:** `{ "message": "Berhasil mengambil kelas waiting list" }`

**Response error:** `{ "message": "Kelas tidak tersedia atau sudah diambil" }`

> Catatan: Di codebase lama, langkah ini dilakukan dari aplikasi Civitas (di luar repo). Endpoint ini perlu dibuat di aplikasi baru.

---

### 5.5 Admin Konfirmasi WL

**Endpoint:**

```
GET /wl/konfirm-wl/{id_kelas}
```

**Dialog konfirmasi:** *"Yakin menyetujui kelas waiting list ini?"*

**Syarat (semua harus terpenuhi):**

1. `kelas.status = "konfirm"`
2. `kelas.nip` tidak NULL (KPQ sudah mengambil)
3. Ada minimal **1 jadwal aktif** untuk `id_kelas` tersebut

**Logika jika syarat terpenuhi:**

```text
1. UPDATE kelas SET status = 'aktif' WHERE id_kelas = {id_kelas}

2. INSERT inbox:
   nip = kelas.nip
   judul = "Waiting List"
   isi = "Kelas waiting list Anda telah dikonfirmasi. Silahkan mengajar kelas {nama_peserta}. Lihat jadwal KBM <a href='kelas'>disini</a>"

3. Flash/response: "Berhasil mengkonfirmasi waiting list"
```

**Jika jadwal belum ada:**

```text
Response error: "Gagal mengkonfirmasi waiting list, Anda harus membuat jadwal terlebih dahulu"
```

**Referensi kode lama:** `Wl::konfirm_wl()` → `Akademik_model::konfirm_wl()`

---

### 5.6 Admin Tolak WL

**Endpoint:**

```
GET /wl/batal-wl/{id_kelas}
```

**Dialog konfirmasi:** *"Yakin tidak menyetujui kelas waiting list ini?"*

**Logika:**

```text
1. Ambil data kelas + nama_peserta (join kelas_koor → peserta)

2. INSERT inbox ke KPQ yang mengambil (kelas.nip):
   judul = "Waiting List"
   isi = "Pengajuan waiting list Anda untuk kelas {nama_peserta} tidak diterima. Lihat waiting list yang lain <a href='kelas/wl'>disini</a>"

3. UPDATE kelas SET status = 'wl', nip = NULL WHERE id_kelas = {id_kelas}

4. Flash/response: "Berhasil membatalkan waiting list"
```

**Referensi kode lama:** `Wl::batal_wl()` → `Akademik_model::batal_wl()`

---

### 5.7 Ubah Status Kelas di WL (Opsional)

**Endpoint:**

```
POST /wl/edit-status-privat
```

**Request:**

```json
{
  "id_kelas": "string",
  "status": "nonaktif" | "pending" | "wl"
}
```

**Logika:**

```text
UPDATE kelas SET status = {status}, nip = NULL WHERE id_kelas = {id_kelas}
```

**Opsi status di UI (tab WL Privat):** `nonaktif`, `pending`

**Opsi status di UI (tab WL Pending):** `nonaktif`, `wl`

---

### 5.8 Tab Waiting List Pending (Opsional)

**Route:** `GET /wl/pending`

**Query:** kelas dengan `status = "pending"`

Tampilan mirip WL Privat, tetapi **tanpa kolom Pengajar** dan **tanpa tombol Setujui/Tolak**.

Admin bisa ubah status via modal ke `wl` atau `nonaktif`.

---

### 5.9 Nonaktifkan Kelas (Bukan WL — untuk perbandingan)

**Endpoint:**

```
POST /kelas/nonaktif-kelas-privat
```

**Request:**

```json
{
  "id_kelas": "string",
  "koor": "string",
  "tgl_history": "date"
}
```

**Logika:**

```text
1. INSERT history_kelas (snapshot data kelas + koordinator + tgl_history)
2. UPDATE kelas SET status = 'nonaktif'
```

**Tidak masuk waiting list.** Jangan dicampur dengan alur WL.

---

## 6. Template Pesan Inbox

| Skenario | Judul | Template isi |
|----------|-------|--------------|
| WL disetujui | `Waiting List` | `Kelas waiting list Anda telah dikonfirmasi. Silahkan mengajar kelas {nama_peserta}. Lihat jadwal KBM <a href='kelas'>disini</a>` |
| WL ditolak | `Waiting List` | `Pengajuan waiting list Anda untuk kelas {nama_peserta} tidak diterima. Lihat waiting list yang lain <a href='kelas/wl'>disini</a>` |

`{nama_peserta}` = nama koordinator dari join `kelas` → `kelas_koor` → `peserta`.

---

## 7. Acceptance Criteria

Gunakan checklist ini untuk verifikasi implementasi:

### Pindah WL

- [ ] Admin melihat daftar kelas privat aktif (PV Khusus & PV Luar)
- [ ] Tombol "Pindah WL" membuka modal dengan alert peringatan
- [ ] Form memvalidasi `catatan` dan `tempat` wajib diisi
- [ ] Dialog konfirmasi muncul sebelum submit
- [ ] Setelah submit: `kelas.status = "wl"`, `kelas.nip = NULL`
- [ ] Setelah submit: semua `jadwal` kelas tersebut `status = "nonaktif"`
- [ ] Kelas hilang dari daftar Kelas Privat Aktif
- [ ] Kelas muncul di halaman WL Privat
- [ ] Tidak ada inbox terkirim saat pindah WL

### Waiting List Privat

- [ ] Halaman WL menampilkan kelas `status = "wl"` dan `"konfirm"`
- [ ] Badge status: kuning untuk `wl`, hijau untuk `konfirm`
- [ ] Kolom Pengajar menampilkan nama KPQ atau `"-"`
- [ ] Tombol Setujui/Tolak disabled jika belum ada pengajar

### KPQ Ambil Kelas

- [ ] API `ambil-kelas` hanya berhasil jika `status = "wl"`
- [ ] Setelah ambil: `status = "konfirm"`, `nip` terisi
- [ ] Tombol Setujui/Tolak di admin menjadi aktif

### Konfirmasi & Tolak

- [ ] Konfirmasi gagal jika belum ada jadwal aktif
- [ ] Konfirmasi sukses: `status = "aktif"`, inbox konfirmasi ke KPQ
- [ ] Tolak: `status = "wl"`, `nip = NULL`, inbox penolakan ke KPQ
- [ ] Dialog konfirmasi muncul sebelum setujui/tolak

### Pemisahan fitur

- [ ] Nonaktifkan kelas tidak masuk WL
- [ ] Pindah WL tidak menulis ke `history_kelas`

---

## 8. Urutan Implementasi (Disarankan)

Implementasi bertahap agar mudah diuji:

| Tahap | Scope | Output |
|-------|-------|--------|
| **1** | Migrasi/model database | Tabel `kelas`, `jadwal`, `kelas_koor`, `peserta`, `kpq`, `inbox` |
| **2** | Halaman Kelas Privat + endpoint `pindah-wl` | Admin bisa pindahkan kelas ke WL |
| **3** | Halaman WL Privat (read-only dulu) | Kelas WL tampil setelah dipindah |
| **4** | API `ambil-kelas` untuk KPQ | Simulasi KPQ mengambil kelas |
| **5** | Endpoint `konfirm-wl` & `batal-wl` + inbox | Admin setujui/tolak + notifikasi |
| **6** | Tab Pending + ubah status (opsional) | Manajemen status tambahan |

---

## 9. Prompt Singkat untuk Model AI

Salin blok di bawah ini jika hanya butuh prompt ringkas:

```text
Implementasikan fitur "Kelas Privat → Waiting List" sesuai spesifikasi di file docs/spesifikasi-alur-kelas-privat-waiting-list.md.

Fokus tahap ini: [isi tahap, mis. "Tahap 2 — halaman kelas privat + endpoint pindah-wl"]

Tech stack: [isi stack Anda]

Ikuti state machine, validasi, dan acceptance criteria di dokumen tersebut.
Jangan menambah fitur di luar scope. Tanyakan jika ada yang ambigu.
```

---

## 10. Referensi File di Codebase Lama

| File | Isi relevan |
|------|-------------|
| `application/controllers/Kelas.php` | `pindah_wl()`, `nonaktif_kelas_privat()`, `get_data_kelas_privat()` |
| `application/controllers/Wl.php` | `privat()`, `pending()`, `konfirm_wl()`, `batal_wl()`, `edit_status_privat()` |
| `application/models/Akademik_model.php` | `konfirm_wl()`, `batal_wl()`, `get_all_kelas_wl()` |
| `application/views/kelas/kelas_privat.php` | Modal Pindah WL, tombol aksi, JavaScript konfirmasi |
| `application/views/wl/wl_privat.php` | Tabel WL, tombol setujui/tolak, modal ubah status |
| `docs/alur-inbox-ke-civitas.md` | Detail inbox & integrasi Civitas |

---

## 11. Perbedaan WL Privat vs WL Reguler

| Aspek | WL Privat | WL Reguler |
|-------|-----------|------------|
| Unit data | Per **kelas** (`kelas.status`) | Per **peserta** (`peserta.status`) |
| Trigger pindah WL | Dari menu Kelas Privat | Dari menu Kelas/Peserta Reguler |
| Konfirmasi admin | Ada (setujui/tolak + inbox) | Tidak ada inbox |
| KPQ ambil kelas | Ya (`status → konfirm`) | Tidak berlaku |

Dokumen ini hanya mencakup **WL Privat**.
