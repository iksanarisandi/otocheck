# OtoCheck Makassar — Landing Page Jasa Inspeksi Mobil

Landing page satu file (`index.html`) bertema **neo brutalism** — border hitam
tebal, hard shadow tanpa blur, palet blok (kuning/lime/pink/cyan/oranye) di atas
latar krem, tipografi Archivo Black + Space Grotesk.
Dibuat dengan HTML murni + Tailwind CSS (CDN) + Font Awesome, tanpa build step.

## Cara melihat

Buka `index.html` langsung di browser, atau jalankan:

```powershell
Start-Process index.html
```

> Catatan: halaman memuat Tailwind, Font Awesome, dan font dari CDN,
> jadi butuh koneksi internet saat dibuka. Untuk produksi, pertimbangkan
> meng-compile Tailwind agar mandiri & lebih cepat.

## Yang WAJIB diganti sebelum publish

Semua di dalam `index.html`:

| Bagian | Cara ganti |
|---|---|
| **Nomor WhatsApp** | Ubah satu baris `WA_NUMBER` di blok `<script>` paling bawah (format `62812xxxxxxx`, tanpa `+`). Semua tombol otomatis ikut. Ganti juga tampilan `0812-3456-7890` di footer. |
| **Nama brand** | Search-replace `OtoCheck` (muncul di navbar, title, footer, dll). |
| **Harga paket** | Cari `Rp 150.000`, `Rp 350.000`, `Rp 550.000` + detail fitur tiap paket. |
| **Testimoni** | Bagian `<section id="testimoni">` — ganti dengan testimoni asli (nama, kota, kutipan). |
| **Jam operasional & area** | Footer (`08.00–17.00 WITA`, daftar area layanan). |
| **Statistik hero** | `data-count="500"`, `4.9`, `100` — sesuaikan dengan data asli. |

## Ganti warna tema (opsional)

Palet brutalism didefinisikan sebagai CSS variables di `<style>` bagian atas
`index.html`:

```css
:root {
  --ink: #111111;   /* warna border & teks hitam */
  --paper: #FEF6E4;  /* latar krem halaman */
  --yellow: #FFD02F;
  --lime: #B8F135;
  --pink: #FF90E8;
  --cyan: #7DE1FF;
  --orange: #FF6B35;
}
```

Cukup ubah nilai variable — semua kartu, tombol, chip, dan shadow ikut berubah.
Kelas utilitas brutalism (`.brutal`, `.shadow-b`, `.press`, `.chip`, `.bg-yellow`,
dll.) ada di blok `<style>` yang sama.

## Deploy cepat

- **Netlify Drop**: tarik folder ini ke <https://app.netlify.com/drop>.
- **GitHub Pages / Vercel**: push repo, aktifkan static hosting.
- **cPanel hosting**: upload `index.html` ke folder `public_html`.
