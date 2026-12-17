# Standarisasi Coding — Tugas Pengujian & Integrasi

## Deskripsi

Project latihan penerapan standar pengujian (struktur AAA, penamaan `should ... when ...`) dan integrasi kode menggunakan GitHub Actions CI pada modul `User` dan `ShoppingCart`.

## Teknologi

- Node.js v20+
- Jest (unit testing & coverage)
- ESLint (linting)
- Prettier (formatting)
- GitHub Actions (CI)

## Cara Menjalankan

```bash
npm install
npm test
npm run test:coverage
npm run lint
npm run format:check
```

## Struktur Folder

- `src/` — Kode sumber (`User.js`, `ShoppingCart.js`)
- `tests/` — Unit test (`User.test.js`, `ShoppingCart.test.js`)
- `.github/workflows/ci.yml` — Konfigurasi pipeline CI

## Author

- Nama: Bambang Sugiarto
- NIM: E41250518
- Kelas: B — Teknik Informatika, Politeknik Negeri Jember
