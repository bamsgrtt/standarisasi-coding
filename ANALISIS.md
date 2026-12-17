## 1. Identifikasi Masalah

Berdasarkan skenario:

- 15 developer, semua commit langsung ke \`main\`
- Tidak ada CI/CD
- Test coverage 25%
- Bug production setiap minggu

### Masalah Utama

| No  | Masalah                   | Dampak                                      |
| :-- | :------------------------ | :------------------------------------------ |
| 1   | Tidak ada branch strategy | Konflik merge, branch \`main\` sering rusak |
| 2   | Tidak ada code review     | Kode berkualitas rendah masuk               |
| 3   | Tidak ada CI/CD           | Bug tidak terdeteksi sebelum production     |
| 4   | Coverage 25%              | Regresi tidak terdeteksi                    |
| 5   | Tidak ada quality gate    | Tidak ada standar minimum kualitas          |

### Akar Masalah

**Kurangnya standarisasi proses integrasi kode** — seluruh developer bekerja tanpa kontrak yang jelas tentang bagaimana kode diuji, ditinjau, dan digabungkan ke \`main\`.

## 2. Standar yang Harus Diterapkan Pertama

- **Prioritas 1 (Minggu 1–2): Branch Protection + Code Review** — Menghentikan kerusakan langsung pada \`main\` dan mewajibkan minimal 1 reviewer sebelum merge.
- **Prioritas 2 (Minggu 3–4): CI Sederhana** — Menjalankan \`lint\` dan \`test\` otomatis di setiap push/PR untuk deteksi dini.
- **Prioritas 3 (Minggu 5–8): Naikkan Coverage Bertahap** — Menambah cakupan unit test bertahap (+10% per 2 minggu) agar tidak membebani tim sekaligus.
- **Prioritas 4 (Minggu 9–12): Quality Gate + CD** — Mengaktifkan batas minimum coverage di CI dan deployment otomatis ke staging.

## 3. Roadmap 3 Bulan

- **Bulan 1 — Fondasi:** Aktifkan branch protection di \`main\`, terapkan Conventional Commits, wajib PR + 1 reviewer, setup CI dasar (\`lint\` + \`test\`), dan sosialisasi standar ke tim.
- **Bulan 2 — Peningkatan:** Target coverage naik ke 50%, wajib unit test untuk fitur baru, siapkan laporan coverage, terapkan checklist code review, dan refactor modul paling kritis.
- **Bulan 3 — Otomasi Penuh:** Target coverage >= 70%, aktifkan quality gate di CI, deploy otomatis ke staging, lengkapi dokumentasi standar, serta evaluasi bug production.

## 4. Metrik Keberhasilan

| Metrik                  | Baseline      | Target 3 Bulan |
| :---------------------- | :------------ | :------------- |
| Test coverage           | 25%           | >= 70%         |
| Bug production / minggu | ~5            | < 1            |
| Waktu merge PR          | Belum terukur | < 1 hari       |
| Broken \`main\` / bulan | Sering        | 0              |
| Waktu code review       | Belum terukur | < 4 jam        |
