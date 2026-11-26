# Jurnal Navy — Buku Catatan Klasik (Navy Edition)

Aplikasi web statis berupa **buku catatan (notebook) klasik** dengan tema Navy Blue & Gold.
Pengguna dapat mengetik catatan bergaris, menulis tangan/menggambar di atas kanvas transparan,
melipat halaman dengan animasi 3D realistis, serta mengekspor halaman sebagai gambar PNG.

## Fitur

- 📝 **Mode Ketik** — textarea bergaris dengan berbagai gaya tulisan (Caveat, Patrick Hand, Kalam, Inter) dan warna tinta.
- ✏️ **Mode Coret / Tulis Tangan** — kanvas bebas dengan pena, stabilo, dan penghapus.
- 📖 **Animasi Lipatan Kertas 3D** — flip halaman realistis dengan intip (peek) halaman lain.
- 🔖 **Daftar Isi & Pencarian** — sidebar berisi daftar halaman dengan pencarian judul/isi.
- 🎤 **Rekam Suara → Catatan** — transkripsi suara (Web Speech API) langsung disisipkan ke catatan.
- 💾 **Penyimpanan Otomatis** — data tersimpan di `localStorage` peramban.
- 📤 **Unduh Halaman** — ekspor halaman aktif menjadi file PNG.

## Menjalankan Secara Lokal

Aplikasi ini adalah situs statis (satu file `index.html`). Cukup buka `index.html` di peramban modern.

Atau jalankan server statis sederhana (opsional):

```powershell
# PowerShell
python -m http.server 8000
```

lalu buka `http://localhost:8000`.

## Deploy ke GitHub Pages

1. Unggah (push) repositori ini ke GitHub.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Source: Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Situs akan tersedia di `https://<username>.github.io/<repo>/`.

> Catatan: Aplikasi menggunakan CDN (Tailwind, Google Fonts, Font Awesome). Koneksi internet diperlukan saat pertama kali dimuat.
> Fitur Rekam Suara menggunakan Web Speech API; didukung penuh di Chrome/Edge/Opera. Peramban lain mungkin tidak mendukung transkripsi.

## Struktur Proyek

```
.
├── index.html   # Aplikasi utuh (HTML + CSS + JS)
├── README.md
├── LICENSE
└── .gitignore
```

## Lisensi

Dirilis di bawah lisensi MIT. Lihat file [LICENSE](LICENSE).
