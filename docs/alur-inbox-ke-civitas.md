# Analisis Project & Alur Inbox ke Civitas

Dokumen ini merangkum struktur project **Akademik TAR-Q** dan alur komunikasi dari sistem admin ke portal **Civitas** (`https://civitas.tar-q.com`) melalui tabel database `inbox`.

---

## Ringkasan Project

| Aspek | Keterangan |
|-------|------------|
| Framework | CodeIgniter 3 (PHP) |
| Peran aplikasi ini | **Admin Akademik** — staff dengan level `akademik` mengelola kelas, waiting list, badal, peserta, dan laporan |
| Portal Civitas | Aplikasi terpisah untuk KPQ (pengajar); hanya direferensikan sebagai URL eksternal |
| Integrasi inbox | **Tidak ada API/push notification** — inbox ditulis ke database bersama, dibaca oleh Civitas (di luar repo ini) |

### Modul utama

| Controller | Fungsi |
|------------|--------|
| `Login.php` | Autentikasi admin akademik |
| `Home.php` | Dashboard |
| `Kelas.php` | Manajemen kelas reguler/privat, jadwal, input badal |
| `Wl.php` | Manajemen waiting list (konfirmasi/batal) |
| `Badal.php` | Konfirmasi pengajuan badal dari KPQ |
| `Peserta.php` | Data peserta |
| `Laporan.php` | Laporan rekap KBM (termasuk teks WhatsApp dengan link Civitas) |
| `Other.php` | Utilitas lain |

### Model inti

- `Akademik_model.php` — logika bisnis akademik, **satu-satunya tempat penulisan inbox**
- `Main_model.php` — CRUD generik

---

## Arsitektur Alur Inbox → Civitas

```
┌─────────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  KPQ (via Civitas)  │────▶│   Database MySQL     │◀────│  Admin Akademik │
│  Ajukan WL / Badal  │     │  kelas, kbm, inbox   │     │  Konfirmasi/    │
└─────────────────────┘     └──────────┬───────────┘     │  Tolak          │
                                       │                  └─────────────────┘
                                       │ INSERT inbox
                                       │ (status = off)
                                       ▼
                            ┌──────────────────────┐
                            │  Portal Civitas      │
                            │  (repo terpisah)     │
                            │  SELECT inbox        │
                            │  WHERE nip = KPQ     │
                            └──────────────────────┘
```

**Catatan penting:** Repo ini hanya melakukan `INSERT` ke tabel `inbox`. Tidak ada kode `SELECT` inbox, webhook, job queue, atau cron. Penyampaian ke UI Civitas diasumsikan terjadi di aplikasi Civitas yang membaca database yang sama.

---

## Fungsi Inti Penulisan Inbox

Semua inbox ditulis melalui satu fungsi:

**File:** `application/models/Akademik_model.php`

```php
public function add_inbox($nip, $judul, $inbox)
{
    $note = [
        "judul"     => $judul,
        "inbox"     => $inbox,
        "status"    => "off",
        "tgl_inbox" => date("Y-m-d H:i:s"),
        "nip"       => $nip
    ];
    $this->db->insert("inbox", $note);
}
```

### Struktur data inbox (inferensi)

| Kolom | Nilai | Keterangan |
|-------|-------|------------|
| `judul` | `"Waiting List"` atau `"Badal"` | Subjek/judul notifikasi |
| `inbox` | Teks HTML | Isi pesan (bisa berisi tag `<a>`) |
| `status` | Selalu `"off"` saat dibuat | Kemungkinan artinya belum dibaca di Civitas |
| `tgl_inbox` | Timestamp saat ini | Waktu pembuatan |
| `nip` | NIP KPQ penerima | Identitas pengajar penerima |

---

## 1. Kapan Saja Inbox Dikirim?

Inbox **hanya** dibuat saat admin akademik mengambil aksi konfirmasi atau penolakan. Tidak ada inbox otomatis (cron/event/background job).

### A. Waiting List (WL) Privat

| # | Aksi Admin | Route | Controller | Model | Syarat |
|---|------------|-------|------------|-------|--------|
| 1 | **Setujui WL** | `GET wl/konfirm_wl/{id_kelas}` | `Wl::konfirm_wl()` | `konfirm_wl()` | Kelas punya jadwal aktif (`jadwal != 0`) dan sudah ada KPQ yang mengambil (`nama_kpq != ''`) |
| 2 | **Tolak WL** | `GET wl/batal_wl/{id_kelas}` | `Wl::batal_wl()` | `batal_wl()` | Kelas sudah punya KPQ yang mengambil |

**UI trigger:** `application/views/wl/wl_privat.php` (tombol hijau = setujui, merah = tolak)

**Efek samping selain inbox:**

- Setujui → `kelas.status` diubah menjadi `"aktif"`
- Tolak → `kelas.status` kembali `"wl"`, `kelas.nip` di-`NULL`

> WL Reguler tidak memiliki tombol konfirmasi/tolak yang memicu inbox.

### B. Badal (Penggantian Mengajar)

| # | Aksi Admin | Route | Controller | Model | Syarat |
|---|------------|-------|------------|-------|--------|
| 3 | **Setujui badal** | `GET badal/konfirm_badal/{id_kbm}` | `Badal::konfirm_badal()` | `konfirm_badal()` | Status badal = `"konfirm"` |
| 3b | *(alternatif route yang sama)* | `GET kelas/konfirm_badal/{id}` | `Kelas::konfirm_badal()` | `konfirm_badal()` | Sama |
| 4 | **Tolak badal** | `GET badal/delete_badal_by_id_kbm/{id_kbm}` | `Badal::delete_badal_by_id_kbm()` | `delete_badal_by_id_kbm()` | Status badal = `"konfirm"` |

**UI trigger:** `application/views/badal/konfirmasi.php` (tombol hanya muncul jika `$jadwal['status'] == 'konfirm'`)

**Efek samping selain inbox:**

- Setujui → `kbm_badal.status` diubah menjadi `"on"`; **2 inbox** dikirim (ke pengajar asli dan pengganti)
- Tolak → baris `kbm` dihapus (detail lengkap di bagian [Perlakuan Data Saat Badal Ditolak](#perlakuan-data-saat-badal-ditolak-admin))

### Konteks sebelum inbox (tidak membuat inbox)

Langkah berikut terjadi **sebelum** admin konfirmasi, biasanya dari sisi Civitas:

1. **Badal:** KPQ mengajukan badal → data masuk ke tabel `kbm` + `kbm_badal` dengan `status = "konfirm"` (`Akademik_model::add_badal()`)
2. **Waiting list:** KPQ mengambil kelas WL → `kelas` mendapat `nip` dan status menunggu konfirmasi admin

---

## 2. Apa Judul Inbox?

Hanya **dua judul** yang pernah digunakan. Tidak ada file konstanta atau template terpisah — semuanya hardcoded.

| Judul (`judul`) | Digunakan pada |
|-----------------|----------------|
| `"Waiting List"` | Konfirmasi WL disetujui |
| `"Waiting List"` | Konfirmasi WL ditolak |
| `"Badal"` | Badal disetujui (ke pengajar asli) |
| `"Badal"` | Badal disetujui (ke pengajar pengganti) |
| `"Badal"` | Badal ditolak |

---

## 3. Apa Isi Inbox?

Semua isi ditulis inline di `Akademik_model.php`. Format tanggal: `d-M-Y` (contoh: `04-Jul-2026`).

### 3.1 Waiting List — Disetujui

**Penerima:** NIP KPQ yang mengambil kelas (`$kelas['nip']`)

**Template:**

```
Kelas waiting list Anda telah dikonfirmasi. Silahkan mengajar kelas {nama_peserta}. Lihat jadwal KBM <a href='kelas'>disini</a>
```

**Variabel dinamis:**

| Variabel | Sumber |
|----------|--------|
| `{nama_peserta}` | Join `kelas` → `kelas_koor` → `peserta` |

---

### 3.2 Waiting List — Ditolak

**Penerima:** NIP KPQ yang mengambil kelas (`$kelas['nip']`)

**Template:**

```
Pengajuan waiting list Anda untuk kelas {nama_peserta} tidak diterima. Lihat waiting list yang lain <a href='kelas/wl'>disini</a>
```

---

### 3.3 Badal — Disetujui (Pesan ke Pengajar Asli)

**Penerima:** NIP pengajar asli (`$badal['nip']` dari tabel `kbm`)

**Template:**

```
Pengajuan badal Anda disetujui. Kelas {peserta} pada {hari} {tgl} Pukul {jam} akan dibadal oleh {kpq_badal}
```

**Variabel dinamis** (dari view `jadwal_badal`):

| Variabel | Contoh |
|----------|--------|
| `{peserta}` | Nama koordinator kelas |
| `{hari}` | Senin, Selasa, ... |
| `{tgl}` | `04-Jul-2026` |
| `{jam}` | Jam KBM |
| `{kpq_badal}` | Nama KPQ pengganti |

---

### 3.4 Badal — Disetujui (Pesan ke Pengajar Pengganti)

**Penerima:** NIP pengganti (`$badal['nip_badal']` dari tabel `kbm_badal`)

**Template:**

```
Silahkan membadal {kpq} untuk kelas {peserta} pada {hari} {tgl} Pukul {jam}. Lihat jadwal badal <a href='kelas/badal'>disini</a>
```

| Variabel | Keterangan |
|----------|------------|
| `{kpq}` | Nama pengajar asli |
| `{peserta}`, `{hari}`, `{tgl}`, `{jam}` | Sama seperti pesan #3.3 |

---

### 3.5 Badal — Ditolak

**Penerima:** NIP pengajar asli (`$badal['nip']` dari tabel `kbm`)

**Template:**

```
Pengajuan badal Anda untuk kelas {peserta} pada {hari} {tgl} Pukul {jam} tidak disetujui. Silahkan menghubungi bagian akademik
```

---

## Tabel Ringkas Semua Skenario Inbox

| # | Skenario | Judul | Penerima (NIP) | Link di isi |
|---|----------|-------|----------------|-------------|
| 1 | WL disetujui | Waiting List | KPQ pengambil WL | `kelas` |
| 2 | WL ditolak | Waiting List | KPQ pengambil WL | `kelas/wl` |
| 3 | Badal disetujui | Badal | Pengajar asli | — |
| 4 | Badal disetujui | Badal | Pengajar pengganti | `kelas/badal` |
| 5 | Badal ditolak | Badal | Pengajar asli | — |

**Total:** 5 skenario, **6 pesan inbox** (skenario badal disetujui mengirim 2 pesan sekaligus).

---

## Diagram Alur Lengkap

### Alur Waiting List

```mermaid
sequenceDiagram
    participant KPQ as KPQ (Civitas)
    participant DB as Database
    participant Admin as Admin Akademik
    participant Inbox as Tabel inbox

    KPQ->>DB: Ambil kelas waiting list (set nip)
    Admin->>DB: Buka halaman WL Privat
    alt Setujui (jadwal sudah ada)
        Admin->>DB: kelas.status = aktif
        Admin->>Inbox: INSERT judul="Waiting List" (konfirmasi)
    else Tolak
        Admin->>DB: kelas.status = wl, nip = NULL
        Admin->>Inbox: INSERT judul="Waiting List" (penolakan)
    end
    Note over Inbox,KPQ: Civitas membaca inbox by nip
```

### Alur Badal

```mermaid
sequenceDiagram
    participant KPQ as KPQ (Civitas)
    participant DB as Database
    participant Admin as Admin Akademik
    participant Inbox as Tabel inbox

    KPQ->>DB: Ajukan badal (kbm + kbm_badal, status=konfirm)
    Admin->>DB: Buka halaman Konfirmasi Badal
    alt Setujui
        Admin->>Inbox: INSERT ke pengajar asli (judul="Badal")
        Admin->>Inbox: INSERT ke pengganti (judul="Badal")
        Admin->>DB: kbm_badal.status = on
    else Tolak
        Admin->>Inbox: INSERT ke pengajar asli (judul="Badal")
        Admin->>DB: DELETE kbm
    end
    Note over Inbox,KPQ: Civitas membaca inbox by nip
```

---

## Perlakuan Data Saat Badal Ditolak Admin

Penolakan badal diproses lewat route `GET badal/delete_badal_by_id_kbm/{id_kbm}` → `Badal::delete_badal_by_id_kbm()` → `Akademik_model::delete_badal_by_id_kbm()`.

**File:** `application/models/Akademik_model.php`

```php
public function delete_badal_by_id_kbm($id)
{
    $this->db->from("kbm");
    $this->db->where("id_kbm", $id);
    $badal = $this->db->get()->row_array();

    $inbox = "Pengajuan badal Anda untuk kelas {$badal['peserta']} pada {$badal['hari']} "
           . date('d-M-Y', strtotime($badal['tgl'])) . " Pukul {$badal['jam']} tidak disetujui. "
           . "Silahkan menghubungi bagian akademik";

    $this->add_inbox($badal['nip'], "Badal", $inbox);

    $this->db->where("id_kbm", $id);
    $this->db->delete("kbm");
}
```

### Data saat badal direquest (sebelum admin bertindak)

Saat KPQ mengajukan badal (`Akademik_model::add_badal()`), sistem menulis **2 baris**:

| Tabel | Isi penting |
|-------|-------------|
| `kbm` | Jadwal KBM dengan `keterangan = "badal"`, `nip` = pengajar asli, tanggal/jam/kelas |
| `kbm_badal` | `status = "konfirm"`, `nip_badal` = pengganti, `catatan`, `rekap = 0` |

Pengajuan ini muncul di halaman **Konfirmasi Badal** karena query `get_konfirmasi_badal()` mengambil view `jadwal_badal` dengan kondisi `status <> "on"`.

### Urutan proses saat admin menolak

```mermaid
flowchart TD
    A[Admin klik tolak di Konfirmasi Badal] --> B[Baca data dari tabel kbm]
    B --> C[Kirim inbox ke pengajar asli]
    C --> D[DELETE baris kbm]
    D --> E[Selesai — tidak ada update lain di kode PHP]
```

| Langkah | Aksi | Keterangan |
|-------|------|------------|
| 1 | Baca `kbm` | Data diambil **sebelum** dihapus, untuk isi inbox |
| 2 | Insert `inbox` | Hanya ke **pengajar asli** (`$badal['nip']`); pengganti **tidak** dapat inbox |
| 3 | Delete `kbm` | Hard delete — baris pengajuan badal dihapus permanen |

Tidak ada langkah lain: tidak ada soft delete, tidak ada kolom status `"ditolak"`, dan tidak ada perubahan ke tabel `kelas` / `jadwal`.

### Perbandingan: ditolak vs disetujui

| Aspek | Ditolak | Disetujui (`konfirm_badal`) |
|-------|---------|------------------------------|
| Tabel `kbm` | **Dihapus** | **Tetap ada** |
| Tabel `kbm_badal` | Tidak di-update/dihapus di kode PHP | `status` → `"on"` |
| Inbox pengajar asli | Ya (penolakan) | Ya (persetujuan) |
| Inbox pengganti | Tidak | Ya |
| Muncul di Jadwal Badal | Tidak | Ya (`status = "on"`) |
| Data `kelas` / `jadwal` | Tidak berubah | Tidak berubah |

### Dampak setelah ditolak

**Yang hilang / tidak terlihat lagi**

- Pengajuan badal hilang dari daftar **Konfirmasi Badal** (karena baris `kbm` sudah tidak ada; view `jadwal_badal` ikut tidak menampilkan entri tersebut).
- Badal tidak masuk **Jadwal Badal** (hanya menampilkan `status = "on"`).
- Tidak masuk rekap badal yang sudah disetujui.

**Yang tidak berubah**

- Data `kelas`, `jadwal`, dan `peserta` tetap utuh.
- Pengajar asli **tetap bertanggung jawab** mengajar sesuai jadwal asli — tidak ada pengganti resmi.

**Yang ditambahkan**

- Satu baris baru di tabel `inbox` untuk pengajar asli (judul `"Badal"`, isi pesan penolakan).

**Kemungkinan pengajuan ulang**

Setelah `kbm` dihapus, pengecekan duplikat di `Kelas::add_badal()` tidak lagi menemukan baris lama:

```php
$data = $this->Main_model->get_one("kbm", [
    "tgl" => $tgl,
    "nip" => $id,
    "id_jadwal" => $id_jadwal
]);
```

KPQ **bisa mengajukan badal lagi** untuk slot tanggal/jadwal yang sama.

### Catatan teknis: tabel `kbm_badal`

Kode PHP **hanya** menghapus `kbm`. Baris `kbm_badal` **tidak** dihapus atau di-update secara eksplisit.

- Jika database punya **foreign key CASCADE** dari `kbm_badal` → `kbm`, baris `kbm_badal` ikut terhapus otomatis.
- Jika **tidak** ada CASCADE, bisa tersisa **orphan record** di `kbm_badal` (meski tidak tampil di UI karena view `jadwal_badal` bergantung pada `kbm`).

Skema database lengkap tidak ada di repo ini — perilaku `kbm_badal` saat penolakan perlu dicek langsung di MySQL (constraint dan definisi view `jadwal_badal`).

### Ringkas

Penolakan badal = **hard delete pengajuan** (`kbm` dihapus) + **notifikasi inbox ke pengajar asli**. Tidak ada status `"ditolak"` — datanya dianggap dibatalkan/hilang. Kelas dan jadwal asli tidak disentuh; pengganti tidak dinotifikasi.

---

## Referensi Civitas Lain (Bukan Inbox)

Beberapa referensi ke Civitas **tidak** melalui tabel inbox:

| Lokasi | Penggunaan |
|--------|------------|
| `application/controllers/Laporan.php` | Teks WhatsApp reminder rekap KBM dengan URL `https://civitas.tar-q.com` |
| `application/views/kelas/kelas_privat.php` | Opsi sumber referral "Civitas Tar-Q" pada form peserta |

---

## File Kode Penting

| File | Peran |
|------|-------|
| `application/models/Akademik_model.php` | `add_inbox()`, `konfirm_wl()`, `batal_wl()`, `konfirm_badal()`, `delete_badal_by_id_kbm()` |
| `application/controllers/Wl.php` | Endpoint konfirmasi/batal waiting list |
| `application/controllers/Badal.php` | Endpoint konfirmasi/tolak badal |
| `application/controllers/Kelas.php` | Route alternatif `konfirm_badal` |
| `application/views/wl/wl_privat.php` | Tombol UI waiting list |
| `application/views/badal/konfirmasi.php` | Tombol UI badal |

---

## Kesimpulan

1. **Kapan inbox dikirim:** Hanya saat admin akademik menyetujui atau menolak **waiting list privat** atau **pengajuan badal** — secara sinkron lewat HTTP request, bukan background job.
2. **Judul inbox:** Hanya dua nilai — `"Waiting List"` dan `"Badal"`.
3. **Isi inbox:** Teks bahasa Indonesia dengan data dinamis (nama peserta, jadwal, nama KPQ) dan link relatif ke halaman Civitas (`kelas`, `kelas/wl`, `kelas/badal`).
4. **Badal ditolak:** Baris `kbm` dihapus (hard delete), inbox dikirim ke pengajar asli saja; `kelas`/`jadwal` tidak berubah; KPQ bisa mengajukan ulang.

Untuk mengetahui bagaimana inbox **ditampilkan** atau **ditandai sudah dibaca** di Civitas, perlu dianalisis repo aplikasi Civitas atau skema database lengkap tabel `inbox`.
