# Salvio — Pharmaceutical POS & Distribution (Combined)

Monorepo gabungan dua generasi project **Salvio** (POS & distribusi farmasi, PHP tanpa framework + MySQL).
Riwayat git kedua repo asli dipertahankan utuh melalui merge `--allow-unrelated-histories`
(setelah penulisan ulang jalur dengan `git filter-repo`), sehingga `git log --follow` tetap berfungsi.

## Struktur

| Folder | Asal | Keterangan |
|---|---|---|
| `salvio2/` | [underdoux/Salvio2](https://github.com/underdoux/Salvio2) | **POS & Pharmaceutical Distribution Management System** — PHP 7.4+, MVC-like. Branch `main` (migrations terstruktur 001–022, helpers, settings/monitoring, 2FA, security testing) dan branch `master` (struktur lebih baru: `public/`, `services/`, `routes/`, BPOM scraper, notification templates) digabung keduanya di sini. |
| `salvio3/` | [underdoux/Salvio3](https://github.com/underdoux/Salvio3) | **Pharmaceutical POS & Inventory Management** — MVC ringkas (core/, controllers/, models/, views/), installer web (`install.php`), BPOM scraper (cURL + DOMDocument), komisi global/kategori/produk, profit sharing investor, email & WhatsApp notification. |

## Perbandingan singkat

| Aspek | `salvio2/` | `salvio3/` |
|---|---|---|
| Skema DB | 24 file migration inkremental | 1 file `schema.sql` |
| BPOM | branch master: scraper + tabel BPOM | scraper + auto-fill form produk |
| Notifikasi | helper + tabel + templates (master) | email + WhatsApp (config + User/Auth) |
| Entry point | `public/index.php` | `index.php` di akar |
| Ukuran | ±113 file PHP / 22 ribu baris | ±45 file PHP / 6 ribu baris |

## Instalasi

Lihat `salvio2/INSTALL.md` + `salvio2/INSTALL_WINDOWS.md`, atau `salvio3/README.md`.
Butuh PHP 7.4+ (salvio2) / PHP 8.0+ disarankan (salvio3), MySQL 5.7+, Apache dengan mod_rewrite.

## Catatan keamanan

- Kredensial database tidak di-commit (`config/database.local.php` untuk salvio2, `config/database.php` salvio3 default lokal).
- File debug (`phpinfo.php`, `test_session.php`, `session_cookie_info.php`) dan log runtime sengaja tidak dihapus dari riwayat; jangan dipasang di server produksi.
- `install.php` (salvio3) membuat user default `admin` dengan password `admin123` — ganti segera setelah instalasi.
