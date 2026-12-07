# Sugar Check! — Versi User (Basis v47-v34 • Gemini Otomatis via Server)

Versi ini dibangun dari basis `sugar-check-vscode-v47-pro-ui-v34` khusus untuk **pengguna umum (user)**:
- Tombol **API Gemini** dan modal input API Key dihilangkan dari tampilan antarmuka sehingga header Gulu AI bersih dan user tidak perlu memasukkan API Key sendiri.
- Seluruh perbaikan UI/UX mobile dari `v34` tetap dipertahankan.
- Koneksi **Gulu AI + Gemini** otomatis berjalan melalui server proxy (`/api/gulu`) dengan `process.env.GEMINI_API_KEY`, tanpa menanam (*hardcode*) API Key apa pun di kode sehingga aman di-push ke GitHub.

## 1. Deploy ke Vercel (Rekomendasi)
1. Upload / push seluruh isi folder ini ke repository GitHub kamu.
2. Import repository tersebut di [vercel.com](https://vercel.com).
3. Masuk ke **Settings -> Environment Variables** di proyek Vercel kamu, lalu tambahkan:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** *(API Key Gemini dari Google AI Studio — format `AIzaSy...`)*
   - *(Opsional)* **Name:** `GEMINI_MODEL`, **Value:** `gemini-2.5-flash`
4. Klik **Deploy** / **Redeploy**. Setelah aktif, badge Gulu AI otomatis menampilkan **Gemini Aktif** untuk semua user.

## 2. Jika Frontend di GitHub Pages & Backend di Vercel
1. Tetap deploy proyek ini ke Vercel seperti langkah 1 agar `/api/gulu` dan `/api/health` aktif.
2. Buka `app.js` baris ke-9, isi `GULU_PUBLIC_API_BASE` dengan URL Vercel kamu (tanpa `/` di akhir):
   ```js
   const GULU_PUBLIC_API_BASE = 'https://nama-project-kamu.vercel.app';
   ```
3. Push `app.js` ke repository GitHub Pages kamu.

## 3. Tes Lokal di Laptop (VS Code)
1. Buat file `.env` (otomatis diabaikan `.gitignore`) dari contoh `.env.example`, lalu isi `GEMINI_API_KEY`.
2. Jalankan `node server.js` di terminal dan buka `http://localhost:8000`.
