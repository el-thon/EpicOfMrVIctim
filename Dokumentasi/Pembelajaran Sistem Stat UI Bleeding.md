# Pembelajaran Sistem Stat UI Bleeding

## 1. Konsep Dasar

HUD menampilkan HP merah, Stamina hijau, dan Mana biru. Setiap bar punya isi instan dan isi bleeding yang lebih gelap. Saat nilai turun, isi instan langsung mengikuti angka baru dan isi bleeding menyusul. Saat pulih, kedua lapisan langsung mengikuti nilai yang baru. Kontrol debug dipakai untuk mencoba perilaku ini di level `Basic`.

## 2. Alasan Pemilihan Node

- `Clamp (Float)` membatasi stat ke rentang 0 sampai nilai maksimum dalam `BPAC_Stats`. `Safe Divide` menangani maksimum nol saat widget mengubah angka menjadi persentase.
- `Call On…Changed` dijalankan sesudah node `Set`. HUD mendaftar dengan `Bind Event` dan membaca nilai awal satu kali. Perubahan selanjutnya diterima lewat dispatcher.
- `Set Timer by Function Name` menjalankan `TickBleed` setelah jeda awal. `FInterp To` mendekatkan isi bawah ke isi atas. Timer dibatalkan saat target tercapai atau ketika stat naik.
- `IMC_StatDebug` memproses tombol melalui Enhanced Input pada karakter yang sedang dimainkan. HUD bersifat pasif terhadap fokus dan hit test mouse, sehingga mekanisme kamera tetap memakai jalur `IA_Look` proyek.

## 3. Alur Logika

1. `BPAC_Stats.BeginPlay` mengisi Health, Stamina, dan Mana dari nilai maksimumnya. Karakter menjalankan `EnsureStatHUD` saat `BeginPlay` dan saat `Restarted` bila kontrol sudah tersedia. Validasi pemain lokal dan `StatHUDRef` mencegah pembuatan HUD ganda.
2. `MrVictim_BP_C` memasukkan referensi komponen ke `WBP_PlayerHUD.StatsRef` sebelum `Add to Viewport`. Di `Construct`, HUD mengikat tiga dispatcher, mengatur warna, dan membaca nilai awal. Referensi komponen tersedia sebelum widget mulai menggunakannya.
3. Event Enhanced Input dari `IA_DebugHealth`, `IA_DebugStamina`, atau `IA_DebugMana` meneruskan `Action Value` sebesar +10 atau −10 ke fungsi `Add…` di komponen. Pin putih menjalankan `Set` lalu `Call On…Changed`. Pin hijau membawa nilai baru dan maksimum ke handler HUD, lalu ke `WBP_StatBar.UpdateValue`.
4. `UpdateBleedForChange` membandingkan target dengan nilai instan sebelumnya. Penurunan menjadwalkan timer. Kenaikan menghentikan timer dan menjalankan `SetBleedValue`. Setelah itu `UpdateValue` mengubah bar instan dan teks; timer memakai target terakhir yang sudah disimpan.
5. Di `TickBleed`, saat jarak hasil interpolasi ke target di bawah `0.005`, widget langsung menyamakan kedua lapisan dan menghapus timer yang dimiliki bar tersebut.

## 4. Catatan Performa Low-Spec

Pembacaan stat dan pembaruan teks terjadi saat ada event. Hanya bar yang sedang mengejar nilai target memakai timer, dengan interval `0.03` detik dan `Max Once Per Frame`. Tidak ada logika `Event Tick` untuk sistem ini. Proyek tetap memakai konfigurasi renderer yang sudah ada. Pengukuran performa di perangkat target GT 640 dan i5-3470 masih perlu dilakukan.

## 5. Langkah Praktis dan Nilai Default

| Aset | Lokasi dan pengaturan |
|---|---|
| `BPAC_Stats` | `Content/Systems/StatSystem_PR/Components`. Nilai dan maksimum awal ketiga stat `100`. |
| `WBP_StatBar` | `Content/Systems/StatSystem_PR/UI`. Overlay berurutan `ProgressBar_Bleed`, `ProgressBar_Instant`, lalu `Text_Value`. Latar bar instan transparan. Teks di tengah dengan font `14`. Nilai awal kedua persentase `1.0`, `BleedDelay = 0.35`, `BleedSpeed = 6.0`, interval timer `0.03` detik. |
| `WBP_PlayerHUD` | `Content/Systems/StatSystem_PR/UI`. Vertical Box di `(24, 54)` dengan ukuran desain `310 × 182`, berisi label, tiga bar, dan bantuan tombol. Lapisan instan dan bleeding yang lebih gelap masing-masing disetel oleh `SetBarColors` saat Construct. |
| `IMC_StatDebug` dan `IA_DebugHealth`, `IA_DebugStamina`, `IA_DebugMana` | `Content/Systems/StatSystem_PR/Input`. Aksi Axis1D dengan trigger `Pressed`. Modifier di mapping memberi +10 atau −10. Context punya prioritas `1` dan dipasang terpisah dari mapping locomotion. |
| `MrVictim_BP_C` | `Content/Systems/FIKIFOW_TPS_Soulslike/KarakterLokal`. Komponen `BPAC_Stats` terpasang. Fungsi `EnsureStatHUD` membuat dan menyimpan satu HUD serta memasang context debug untuk pemain lokal. |

Di level `Basic`, klik **Play** dan beri fokus ke area permainan bila diperlukan. Gunakan **J/K/L** untuk mengurangi HP/Stamina/Mana dan **I/O/P** untuk menambahnya. **U** tetap menambah HP sesuai dokumen PR.

## 6. Troubleshooting

| Gejala | Cek |
|---|---|
| HUD tidak tampil atau bar tidak merespons | Periksa `StatHUDRef` pada karakter serta `StatsRef` yang diset sebelum `Add to Viewport`. |
| Toolbar menerima tombol, tetapi stat tidak berubah | Fokuskan area permainan. Cek `IMC_StatDebug` ditambahkan pada Enhanced Input Local Player Subsystem. |
| Ujung bleeding tertutup warna abu-abu saat preview | Cek alpha `Background Image` pada `ProgressBar_Instant` sudah 0. Di Designer, pakai Bleed `1.0` dan Instant `0.7` untuk tes sesaat, lalu kembalikan keduanya ke `1.0`. |
| Teks tidak muat | Pastikan `Text_Value` memakai font 14 dan slot Overlay rata tengah, serta bar punya ruang dalam Vertical Box. |
| Kamera menunggu drag | Cek fokus viewport. HUD stat tidak mengatur ulang mode input, tidak mengambil fokus keyboard, dan tidak menangkap hit test mouse. |

## 7. Checklist Definition of Done

- [x] `BPAC_Stats`, `WBP_StatBar`, `WBP_PlayerHUD`, dan karakter dikompilasi serta disimpan.
- [x] PIE level `Basic` menampilkan tiga stat dengan nilai awal `100 / 100`, label yang muat di bar, dan warna merah, hijau, serta biru.
- [x] `J/K/L` menurunkan tiap stat ke 90. `I/O/P` mengembalikannya ke 100, dan `U` tetap mengisi HP. Batas HP 0 dan 100 diuji dengan input berulang.
- [x] Lapisan bawah tertinggal saat nilai turun, menyusul, lalu timer berhenti. Pemulihan langsung menyamakan kedua lapisan.
- [x] Jalur `IA_Look` asli masih mengubah rotasi kamera ketika menerima input. HUD tidak mengambil fokus keyboard.
- [ ] Validasi resolusi PIE tepat `1280 × 720` dan performa minimal 30 FPS pada perangkat target. Pemeriksaan otomatis dilakukan di viewport tertanam `1526 × 870`.

## Catatan Perubahan

- 2026-12-20 — Menyelesaikan implementasi Bagian 3–7: komponen stat, bar dua lapis, HUD, enam kontrol sesuai PR, alias I untuk HP, dan pemasangan pada karakter. Memperbaiki `Accessed None` dengan pemberian referensi komponen sebelum HUD ditampilkan. Input debug dipindah ke Enhanced Input setelah uji fokus menunjukkan widget bisa kehilangan input saat pengguna kembali ke viewport. Font nilai disesuaikan ke 14 dan ketiga stat diberi warna berbeda.
