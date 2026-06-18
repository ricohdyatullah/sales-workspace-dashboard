# SAAS Preview — Sales Workspace Dashboard

Project scaffold (Vite + React + Tailwind v4) yang membungkus komponen `sales_workspace_dashboard.tsx` jadi project yang bisa di-build dan di-deploy.

## Menjalankan secara lokal

```bash
npm install
npm run dev
```

Buka `http://localhost:5173`.

## Build production (untuk cek sebelum deploy)

```bash
npm run build
npm run preview
```

## Cara push ke repo GitHub yang sudah ada (SSAS-UI-DESIGN-PREVIEW)

Dari folder ini, jalankan:

```bash
git init
git remote add origin https://github.com/ricohdyatullah/SSAS-UI-DESIGN-PREVIEW.git
git add .
git commit -m "Add Vite+React+Tailwind project scaffold"
git branch -M main
git pull origin main --allow-unrelated-histories
git push -u origin main
```

Kalau ada conflict saat `pull` (karena README.md lama bertabrakan), selesaikan manual lalu commit lagi sebelum push.

## Deploy ke Vercel

1. Login ke vercel.com pakai akun GitHub yang sama.
2. Klik "Add New Project" -> pilih repo `SSAS-UI-DESIGN-PREVIEW`.
3. Vercel akan auto-detect framework sebagai Vite. Build command `npm run build`, output directory `dist` (biasanya sudah otomatis benar).
4. Klik Deploy.

## Dependency yang dipakai

- `react` 19, `react-dom` 19
- `lucide-react` -- icon set
- `recharts` -- chart di Dashboard Overview
- `tailwindcss` v4 + `@tailwindcss/vite` -- styling

## Catatan

- File asli `sales_workspace_dashboard.tsx` punya ekstensi `.tsx` tapi isinya tidak memakai TypeScript sungguhan (tidak ada type annotation). Karena itu project ini di-scaffold sebagai React murni (`.jsx`), bukan template `react-ts`, supaya tidak kena error `noImplicitAny` dari TypeScript strict mode.
- Class seperti `animate-in`, `fade-in`, `slide-in-from-bottom-4` berasal dari plugin `tailwindcss-animate`, yang TIDAK di-install di sini. Tanpa plugin itu, class tersebut tidak error, tapi juga tidak menghasilkan animasi apa pun (efek transisi akan diam/instan). Kalau animasinya penting untuk preview, tambahkan plugin-nya.
