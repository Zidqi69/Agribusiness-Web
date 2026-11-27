# QINU MANAJEMEN — Sistem Manajemen Keuangan Agribisnis

Aplikasi web manajemen keuangan khusus agribisnis (budidaya, hortikultura, peternakan, perikanan, dan perdagangan hasil tani) berbasis **Next.js App Router**, **TypeScript**, **Tailwind CSS**, dan **Supabase (PostgreSQL + RLS)**.

## Fitur Tahap 1 (Pondasi)

- **Sistem Desain 60:30:10** (Putih/netral, Hijau Agribisnis `#14532D`, Aksen Emas Panen `#D97706`) dengan dukungan Mode Terang & Gelap.
- **Skema Database PostgreSQL Lengkap (28 Tabel)** di `supabase/migrations/00001_initial_schema.sql`:
  - Semua nilai nominal menggunakan tipe `NUMERIC` (tanpa float).
  - Dukungan soft delete (`deleted_at`), `created_at`, `updated_at`, `created_by`, indeks performa, trigger otomatis, dan Row Level Security (RLS) di seluruh tabel.
- **Autentikasi Supabase**:
  - Masuk dengan Google (OAuth) sebagai jalur utama.
  - Masuk dan daftar menggunakan Email & Kata Sandi (React Hook Form + Zod).
  - Proteksi rute terpusat melalui `src/proxy.ts` (Next.js 16) + `/auth/callback` + logout aman.

---

## Persiapan & Setup Lokal

### 1. Instalasi Dependensi

```bash
npm install
```

### 2. Konfigurasi Variabel Environment

Salin `.env.example` menjadi `.env.local`:

```bash
cp .env.example .env.local
```

Isi variabel berikut dari dashboard proyek Supabase Anda (**Project Settings > API**):

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### 3. Jalankan Migrasi Database Supabase

1. Buka proyek Supabase Anda -> **SQL Editor**.
2. Salin seluruh isi file `supabase/migrations/00001_initial_schema.sql` lalu jalankan (**Run**).
3. Pastikan seluruh 28 tabel, fungsi helper RLS (`is_business_member`, `has_business_role`), dan trigger telah terbuat tanpa error.

### 4. Aktifkan Google OAuth di Supabase

1. Di Google Cloud Console, buat **OAuth 2.0 Client ID** (Web application).
2. Tambahkan Authorized Redirect URI:
   `https://<YOUR-SUPABASE-PROJECT-REF>.supabase.co/auth/v1/callback`
3. Di dashboard Supabase -> **Authentication > Providers > Google**, aktifkan provider dan masukkan **Client ID** serta **Client Secret**.
4. Di **Authentication > URL Configuration**:
   - **Site URL**: `http://localhost:3000` (atau domain produksi Vercel Anda)
   - **Redirect URLs**: `http://localhost:3000/auth/callback`

### 5. Jalankan Server Pengembangan

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000).

---

## Pengujian & Verifikasi

```bash
npm test        # Menjalankan unit test (Vitest)
npm run lint    # Memeriksa ESLint
npm run build   # Memverifikasi build produksi Next.js
```

## Deploy ke Vercel

1. Hubungkan repositori ke Vercel.
2. Tambahkan variabel environment `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, dan `NEXT_PUBLIC_SITE_URL` (domain Vercel) di Vercel Project Settings.
3. Tambahkan domain Vercel ke **Redirect URLs** Supabase (`https://domain-anda.vercel.app/auth/callback`).
4. Deploy.
