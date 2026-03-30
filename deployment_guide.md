# 🚀 Panduan Deployment YAHARBA ke GitHub & Vercel

Gunakan panduan ini untuk mengunggah perubahan terbaru Anda ke GitHub, yang secara otomatis akan memicu pembaruan pada situs Vercel Anda.

## 1. Persiapan Git (Sekali Saja)
Jika Anda belum menginisialisasi Git di folder ini, jalankan perintah berikut di terminal:

```bash
git init
```

## 2. Hubungkan ke GitHub
1. Buat repository Baru di [GitHub](https://github.com/new).
2. Salin URL repository Anda (contoh: `https://github.com/username/yaharba.git`).
3. Hubungkan folder lokal Anda ke GitHub:

```bash
git remote add origin https://github.com/username/yaharba.git
git branch -M main
```

## 3. Simpan & Push Perubahan (Lakukan Setiap Selesai Edit)
Setiap kali Anda ingin memperbarui situs di Vercel, jalankan tiga perintah "Sakti" ini:

```bash
# 1. Tambahkan semua file yang berubah
git add .

# 2. Berikan catatan perubahan (Commit)
git commit -m "Upgrade UI Premium YAHARBA"

# 3. Kirim ke GitHub
git push -u origin main
```

## 4. Sinkronisasi Vercel
Jika Anda sudah menghubungkan repository GitHub ini ke **Vercel**:
- Vercel akan secara otomatis mendeteksi `git push` Anda.
- Proses *Building* akan berjalan (biasanya 1-2 menit).
- Situs Anda akan langsung terupdate dengan tampilan mewah yang baru!

---

> [!TIP]
> **Punya error saat Push?**
> Jika ada pesan error "refusing to merge unrelated histories", gunakan perintah:
> `git pull origin main --allow-unrelated-histories` kemudian push kembali.

> [!IMPORTANT]
> Pastikan semua file seperti `index.html`, `style.css`, dan `script.js` berada di folder utama (root) agar Vercel bisa membacanya dengan benar.
