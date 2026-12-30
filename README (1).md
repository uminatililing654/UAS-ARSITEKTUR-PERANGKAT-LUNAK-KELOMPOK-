# Sistem Perpustakaan Digital

Rancangan arsitektur sistem perpustakaan digital untuk UAS berbasis proyek **Arsitektur Perangkat Lunak (ITR23001)**, Program Studi S1 Informatika, Fakultas Ilmu Komputer, Universitas Mega Buana Palopo, 2026/2027.

Dosen pengampu: Abdul Malik, S.Kom., M.Cs.

> **Status:** rancangan konseptual. Belum ada prototipe, kode program, maupun pengukuran. Angka performa dan beban adalah target asumsi.

## Fitur yang Dirancang

- Login anggota dan petugas
- Pencarian buku berdasarkan judul, pengarang, dan kategori
- Pemeriksaan keanggotaan, ketersediaan eksemplar, dan batas pinjam
- Peminjaman, pengembalian, dan riwayat
- Notifikasi peminjaman dan pengingat jatuh tempo lewat email
- Laporan untuk pustakawan

Di luar cakupan: pembayaran denda, pembacaan e-book, dan implementasi produksi.

## Arsitektur

**Modular monolith** berbasis client-server, dengan notifikasi **event-driven** melalui message broker dan **transactional outbox**.

```mermaid
flowchart LR
    U[Anggota, Pustakawan, Administrator] --> W[Web Client<br/>React]
    W -->|HTTPS REST| A[Backend API<br/>NestJS]
    A -->|SQL| D[(PostgreSQL)]
    R[Outbox Relay] -->|polling| D
    R -->|publish event| B[[RabbitMQ]]
    B --> N[Notification Worker]
    N -->|HTTPS| E[Email Provider<br/>eksternal]
```

Validasi peminjaman berjalan sinkron dalam satu transaksi agar konsisten. Email berjalan asinkron agar gangguannya tidak menggagalkan peminjaman.

## Teknologi yang Diusulkan

| Lapisan | Teknologi |
|---|---|
| Web | React |
| Backend dan worker | Node.js, NestJS, TypeScript |
| Database | PostgreSQL |
| Message broker | RabbitMQ |
| Web server dan deployment | Nginx, Docker Compose |

## API dan Event

| Endpoint | Fungsi |
|---|---|
| `POST /api/auth/login` | Login |
| `GET /api/books` | Cari buku |
| `POST /api/loans` | Pinjam buku (dengan `requestId`) |
| `POST /api/loans/{id}/return` | Kembalikan buku |
| `GET /api/members/me/loans` | Riwayat peminjaman |
| `GET /api/reports/{type}` | Laporan |

Event asinkron: `BookBorrowed`, `BookReturned`, `DueDateApproaching`.

## Target Kualitas

| Atribut | Target |
|---|---|
| Reliability | 0 peminjaman ganda pada 1.000 uji konkuren |
| Security | 100% akses ke riwayat orang lain ditolak dan dicatat |
| Availability | Email mati 1 jam: peminjaman tetap jalan, tidak ada event hilang |
| Performance | 95% permintaan peminjaman selesai maksimal 3 detik |
| Scalability | 500 pengguna bersamaan: p95 maksimal 3 detik, galat di bawah 1% |
| Modifiability | Menambah kanal WhatsApp maksimal 3 hari kerja tanpa mengubah modul Loan |

## Keputusan Arsitektur (ADR)

| ID | Keputusan | Status |
|---|---|---|
| ADR-01 | Modular monolith | Accepted |
| ADR-02 | Transaksi peminjaman sinkron dan atomik | Accepted |
| ADR-03 | Notifikasi asinkron dengan transactional outbox | Accepted |
| ADR-04 | PostgreSQL sebagai satu database | Accepted |
| ADR-05 | Sesi server dan otorisasi di API Layer | Accepted |
| ADR-06 | API stateless dengan beberapa instance | Accepted |

## Isi Repositori

- `SAD_Perpustakaan_Digital_Kelompok09_RPL_3.docx`: dokumen arsitektur lengkap
- `02_Architecture_Diagrams/`: sumber diagram (Mermaid dan Graphviz)
- `03_Architecture_Decision_Records/`: berkas ADR terpisah

## Keterbatasan dan Pengembangan

- Database tunggal, serta satu load balancer dan satu server, masih menjadi titik kegagalan.
- Prioritas berikutnya: uji konkurensi dan otorisasi, uji beban, backup dan replika database, lalu pemantauan antrean.
- Pengembangan lanjutan: PoC alur peminjaman, kanal WhatsApp, dan pipeline CI/CD.

## Tim: Kelompok 9

| Nama | NIM | Peran utama |
|---|---|---|
| Uminati | IK2411011 | Koordinator, strategi dan desain arsitektur |
| Lilis | IK2411012 | Analisis kebutuhan dan atribut kualitas |
| Lisa Kelly | IK2411010 | ADR, runtime, deployment, dan keamanan |
| Nur Aisyah Masdin | IK2411014 | Evaluasi, risiko, trade-off, dan keterlacakan |

## Pengungkapan Penggunaan AI

Claude (Anthropic) digunakan untuk membantu penyusunan dokumen, diagram, dan evaluasi konseptual. Rinciannya ada pada bagian *Pengungkapan Penggunaan AI* di dokumen SAD.
