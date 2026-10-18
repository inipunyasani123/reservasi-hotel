# Tanjung Lengkung — Pesan kamar di ujung teluk

Penginapan kecil (fiktif) di pesisir timur Lombok. Paradigma **rentang tanggal**: check-in/check-out, ketersediaan dihitung per malam, tarif malam biasa dan akhir pekan.

**Demo live:** https://reservasi-hotel.pintuweb.id

![Tanjung Lengkung — pesan kamar di ujung teluk](public/og.jpg)

> Purwarupa desain. Nama usaha, data, dan harga fiktif. Tidak ada pembayaran dan tidak ada yang dikirim ke server: pemesanan disimpan di `localStorage` peramban. Tanggal dan jam dihitung dalam WIB di peramban; keterisian contoh dibuat stabil per tanggal.

## Fitur

- Sisa unit = malam paling penuh dalam rentang menginap; alasan ditampilkan bila kamar tidak bisa dipesan.
- Malam Jumat dan Sabtu memakai tarif akhir pekan; rincian per jenis malam plus pajak & layanan 21%.
- `/kamar` dan `/kamar/[id]` — foto, fasilitas, kebijakan; tombol pesan membawa `?kamar=`.
- `/pesanan` — pesanan saya, hitung mundur, batas batal gratis 3 hari.

## Halaman

`/` · `/kamar` · `/kamar/[id]` · `/pesanan`

## Teknologi

- Next.js 15.5 (App Router) dan React 19
- Tailwind CSS v4
- JavaScript
- Framer Motion, Lucide (ikon)
- Font: Fraunces, Inter (next/font)
- SEO: metadata per halaman, Open Graph, sitemap.xml, dan robots.txt

## Kredit foto

Sepuluh foto CC0/domain publik (WordPress Photo Directory dan Wikimedia Commons), dipotong 4:3 dan diseragamkan
nadanya. Rincian berkas, tempat tampil, pembuat, tautan sumber, dan lisensi ada di
[public/images/SUMBER.md](public/images/SUMBER.md). Gambar disajikan statis dari `public/_img/` (tanpa Image
Optimization Vercel); setelah mengganti foto jalankan `node scripts/static-images.mjs . --dirs public/images`.

## Menjalankan secara lokal

```bash
npm install
npm run dev
```

Buka http://localhost:3000. Untuk build produksi: `npm run build` lalu `npm start`.

---

Bagian dari koleksi 5 aplikasi reservasi di [PortalReservasi](https://www.pintuweb.id/website-reservasi). Dibuat oleh [PintuWeb](https://www.pintuweb.id), jasa pembuatan website.
