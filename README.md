# Running Shop

Platform e-commerce monorepo untuk katalog dan alur penjualan produk running. Repository ini memisahkan backend API dan aplikasi web dalam workspace terpisah.

## Struktur aplikasi

- `apps/api` — backend NestJS dengan Prisma, autentikasi JWT, validasi request, rate limiting, dan test Jest.
- `apps/web` — frontend Next.js dengan Tailwind CSS.
- `docs` — dokumentasi produk dan desain.
- `scripts` — script pendukung proyek.

## Teknologi

### Backend

- NestJS 11
- TypeScript
- Prisma ORM
- MySQL
- JWT
- Argon2
- Jest dan Supertest

### Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4

## Persyaratan

- Node.js
- npm
- MySQL
- Environment variable sesuai kebutuhan API dan web

## Instalasi

```bash
npm install
```

Salin `.env.example` menjadi file `.env` sesuai konfigurasi lokal. Jangan commit `.env`, password, token, atau credential.

Jika menggunakan database Prisma, jalankan migration sesuai dokumentasi proyek pada folder `apps/api`.

## Perintah utama

Dari root repository:

```bash
npm run lint
npm test
npm run test:e2e
npm run build
```

Development backend:

```bash
npm run start:dev --workspace apps/api
```

Development frontend:

```bash
npm run dev --workspace apps/web
```

Seed database:

```bash
npm run seed --workspace apps/api
```

## Arsitektur singkat

```text
apps/web  -->  apps/api  -->  MySQL
 Next.js       NestJS       Prisma
```

Frontend web berkomunikasi dengan API backend. Backend menangani autentikasi, validasi, business logic, dan akses database melalui Prisma.

## Catatan

Repository ini masih dalam pengembangan. Detail fitur dan keputusan produk tersedia di folder `docs` serta dokumen PRD yang ada di root repository.
