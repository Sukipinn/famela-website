# Akif Sendal - Website Katalog Sandal

Website katalog sandal minimalis dengan desain modern, dominan hitam-putih, dan fully responsive.

## 🚀 Fitur

- Landing page dengan hero section
- Katalog produk dengan filter kategori
- Detail produk (modal)
- Integrasi WhatsApp untuk pemesanan
- Form kontak
- Responsive design (mobile-first)
- Section About

## 📋 Cara Menggunakan

### 1. Ganti Nomor WhatsApp

Buka file `index.html` dan cari baris:
```javascript
const WA_NUMBER = "6281234567890";
```

Ganti dengan nomor WhatsApp bisnis Anda (format internasional tanpa tanda +).
Contoh: `"628123456789"` untuk nomor 0812-3456-789

### 2. Ganti Gambar Produk (Opsional)

Produk saat ini menggunakan gambar placeholder dari Unsplash. Untuk menggunakan gambar produk Anda sendiri:

1. Siapkan folder `images/` di direktori project
2. Upload gambar produk Anda
3. Update array `products` di `index.html`, ganti URL di bagian `images`

### 3. Edit Data Produk

Edit array `products` di `index.html` untuk menambah/mengubah produk:

```javascript
{
  id: "akf-004",
  name: "Nama Produk",
  price: 150000,
  short: "Deskripsi singkat",
  desc: "Deskripsi lengkap produk",
  material: "Bahan produk",
  colors: ["Hitam", "Cokelat"],
  sizes: ["39","40","41"],
  images: ["url-gambar-1.jpg", "url-gambar-2.jpg"],
  category: "leather" // atau "rubber"
}
```

## 🌐 Deploy ke Vercel (via GitHub)

### Langkah 1: Setup Git Repository

```bash
# Inisialisasi git
git init

# Tambahkan semua file
git add .

# Commit pertama
git commit -m "Initial commit - Akif Sendal website"
```

### Langkah 2: Push ke GitHub

1. Buka [GitHub](https://github.com) dan login
2. Klik tombol **+** di pojok kanan atas → **New repository**
3. Beri nama repository (contoh: `akif-sendal`)
4. Jangan centang "Initialize with README" (karena sudah ada)
5. Klik **Create repository**

Kemudian di terminal:

```bash
# Tambahkan remote GitHub (ganti USERNAME dan REPO_NAME)
git remote add origin https://github.com/USERNAME/REPO_NAME.git

# Push ke GitHub
git branch -M main
git push -u origin main
```

### Langkah 3: Deploy ke Vercel

#### Opsi A: Via Website (Paling Mudah)

1. Buka [vercel.com](https://vercel.com)
2. Klik **Sign Up** dan pilih **Continue with GitHub**
3. Setelah login, klik **Add New...** → **Project**
4. Pilih repository `akif-sendal` dari daftar
5. Vercel akan otomatis detect sebagai static site
6. Klik **Deploy**
7. Tunggu beberapa detik, website Anda sudah online! 🎉

#### Opsi B: Via Vercel CLI (Advanced)

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Deploy ke production
vercel --prod
```

### Langkah 4: Auto-Deploy

Setelah terkoneksi dengan GitHub, setiap kali Anda push perubahan ke repository:

```bash
git add .
git commit -m "Update produk baru"
git push
```

Vercel akan **otomatis deploy ulang** website Anda dalam hitungan detik!

## 📱 Custom Domain (Opsional)

Setelah deploy, Anda akan dapat URL seperti `akif-sendal.vercel.app`.

Untuk menggunakan domain sendiri (contoh: `akifsendal.com`):

1. Beli domain di provider (Niagahoster, IDCloudhost, Namecheap, dll)
2. Di dashboard Vercel, pilih project Anda
3. Klik tab **Settings** → **Domains**
4. Tambahkan domain Anda
5. Update DNS di provider domain sesuai instruksi Vercel

## 🛠️ Teknologi

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- WhatsApp Business API (wa.me)

## 📝 Catatan Produksi

Untuk performa optimal di production:

1. **Build Tailwind CSS**: Gunakan Tailwind CLI untuk purge CSS yang tidak dipakai
2. **Optimasi Gambar**: Gunakan format WebP/AVIF, ukuran minimal 2000px
3. **WhatsApp Business API**: Pertimbangkan upgrade ke WhatsApp Business API untuk tracking
4. **Analytics**: Tambahkan Google Analytics atau Vercel Analytics

## 📞 Support

Untuk pertanyaan atau bantuan, hubungi via WhatsApp atau email.

---

**Selamat berjualan! 🎉**
