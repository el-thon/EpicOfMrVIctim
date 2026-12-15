# PR: Sistem HP, Stamina & Mana UI dengan Bleeding Effect

> **Untuk:** teman (pemula Unreal Blueprint)
> **Dari:** pemilik proyek *EpicOfMrVictim*
> **Engine:** Unreal Engine 5.9 · 100% Blueprint · tidak perlu C++
> **Tidak perlu git.** Cara menyerahkan hasil ada di Bagian 9.

---

## 0. Misi

Buat sebuah UI stat dengan **tiga bar** (HP, Stamina, Mana). Setiap bar punya **dua lapis**:

1. **Lapis atas (instan)** — langsung mengikuti nilai saat ini.
2. **Lapis bawah (bleeding)** — tertinggal sebentar, lalu menyusut perlahan mengejar lapis atas.

Tombol debug (keyboard):

| Tombol | Efek | Tombol | Efek |
|---|---|---|---|
| **U** | HP +10 | **J** | HP −10 |
| **O** | Stamina +10 | **K** | Stamina −10 |
| **P** | Mana +10 | **L** | Mana −10 |

Aturan:

- Nilai tidak boleh kurang dari 0 atau lebih dari Max.
- Saat nilai **naik**, kedua lapis langsung naik (tidak ada bleeding).
- Saat nilai **turun**, lapis instan langsung turun; lapis bleeding menyusut belakangan.
- **Dilarang memakai `Event Tick`.** Pakai Timer.
- Semua aset ditaruh di satu folder supaya mudah dipindahkan.

---

## 1. Konsep Dasar

### 1.1 Kenapa dua lapis?

Bayangkan gelas berisi air 100 ml. Kamu minum 30 ml:

- **Lapis instan** = permukaan air yang sebenarnya → langsung 70 ml.
- **Lapis bleeding** = garis bekas air sebelum diminum → masih di 100 ml, lalu perlahan turun ke 70.

Di game (Dark Souls, Elden Ring) efek ini memberi kesan "darah yang terkuras" dan membuat perubahan HP terasa jelas: kamu sempat melihat berapa banyak yang hilang sebelum bar mengejar.

### 1.2 Bleeding = lapis bawah "mengejar" lapis atas

```
nilai target:  100 → 70
lapis instan:  100 → 70   (langsung)
lapis bleeding:100 → 100 → 99 → 96 → 90 → 82 → 75 → 70   (perlahan)
                              ↑ ada jeda dulu, baru menyusut
```

Caranya: simpan dua angka `PercentInstant` dan `PercentBleed`, lalu tiap 0,03 detik:

```
PercentBleed = Interp To(PercentBleed, PercentInstant, 0.03, Kecepatan)
```

`Interp To` mendekatkan nilai secara halus, tidak melompat.

### 1.3 Kenapa Timer, bukan Event Tick?

`Event Tick` berjalan tiap frame di **semua** actor yang memakainya. Untuk animasi bar, 0,03 detik (≈33 kali/detik) sudah cukup halus dan jauh lebih hemat. Timer juga otomatis berhenti saat bar sudah penuh menyusut.

### 1.4 Node yang dipakai (dicek langsung di UE 5.9)

Tabel ini untuk membantumu menemukan node yang benar di menu (nama bisa berbeda dari tebakan):

| Kebutuhan | Nama di editor | Reference internal |
|---|---|---|
| Timer berulang | **Set Timer by Event** | `KismetSystemLibrary.K2_SetTimerDelegate` |
| Hentikan timer | **Clear and Invalidate Timer by Handle** | `KismetSystemLibrary.K2_ClearAndInvalidateTimerHandle` |
| Animasi halus | **FInterp To** | `KismetMathLibrary.FInterpTo` |
| Batasi nilai | **Clamp (Float)** | `KismetMathLibrary.FClamp` |
| Jarak tanpa tanda | **Absolute (Float)** | `KismetMathLibrary.Abs` |
| Set bar | **Set Percent** | `ProgressBar.SetPercent` |
| Warna bar | **Set Fill Color and Opacity** | `ProgressBar.SetFillColorAndOpacity` |
| Pilih tombol | **Switch on String** | `|SwitchString` |
| Nama tombol | **Get Key Display Name** | `KismetInputLibrary.Key_GetDisplayName` |
| Teks → String | **To String (Text)** | `KismetTextLibrary.Conv_TextToString` |
| Fokus keyboard | **Set Keyboard Focus** | `self.SetKeyboardFocus` |
| Mode input | **Set Input Mode Game And UI** | `WidgetBlueprintLibrary.SetInputMode_GameAndUIEx` |
| Ambil pawn | **Get Owning Player Pawn** | `self.GetOwningPlayerPawn` |
| Teks dinamis | **Format Text** | `|FormatText` |
| Cek object | **Is Valid** | `KismetSystemLibrary.IsValid` |
| Cari komponen | **Get Component by Class** | `self.GetComponentByClass` |

### 1.5 Istilah wajib

| Istilah | Arti sederhana |
|---|---|
| **Widget Blueprint** | UI (layar) yang dibuat di Unreal |
| **User Widget** | Class dasar widget buatan sendiri |
| **HUD** | Widget yang selalu tampil di layar |
| **Actor Component** | Potongan logika yang ditempel ke actor (mis. karakter) |
| **Progress Bar** | Widget bar yang punya nilai `Percent` (0–1) |
| **Percent** | Nilai 0 sampai 1 (0,5 = setengah bar) |
| **Clamp** | Membatasi angka agar tidak keluar batas |
| **Interp To** | Mendekatkan nilai secara halus |
| **Event Dispatcher** | "Radio" internal: pengirim/penangkap event |
| **Bind Event** | Mendengarkan radio tersebut |
| **Timer** | Menjalankan sesuatu setelah waktu tertentu / berulang |
| **Enum** | Daftar pilihan bernama |
| **Keyboard Focus** | Widget yang sedang menerima tombol keyboard |

---

## 2. Peta Folder & Aset

Semua aset di satu folder supaya bisa disalin utuh:

```
Content/
└── Systems/
    └── StatSystem_PR/
        ├── Components/
        │   └── BPAC_Stats          (Actor Component: menyimpan HP/Stamina/Mana)
        └── UI/
            ├── WBP_StatBar         (satu bar dua lapis)
            └── WBP_PlayerHUD       (3 bar + tombol debug)
```

| Aset | Tipe (parent class) | Tugas |
|---|---|---|
| `BPAC_Stats` | Actor Component | Menyimpan nilai, membatasi, dan memberi tahu UI |
| `WBP_StatBar` | User Widget | Menampilkan satu bar + animasi bleeding |
| `WBP_PlayerHUD` | User Widget | Menyusun 3 bar dan menangani tombol U/O/P/J/K/L |

---

## 3. Fase 1 — `BPAC_Stats`

### 3.1 Buat komponen

1. Content Browser → masuk `Content/Systems` → buat folder `StatSystem_PR` → di dalamnya `Components` dan `UI`.
2. Di folder `Components`: klik kanan → **Blueprint Class** → **COMMON → Actor Component**.
3. Nama: `BPAC_Stats` → buka.

### 3.2 Variabel

**My Blueprint → Variables → +**

| Nama | Tipe | Default |
|---|---|---|
| `Health` | Float | 100 |
| `MaxHealth` | Float | 100 |
| `Stamina` | Float | 100 |
| `MaxStamina` | Float | 100 |
| `Mana` | Float | 100 |
| `MaxMana` | Float | 100 |

### 3.3 Event Dispatcher

**My Blueprint → Event Dispatchers → +** tiga kali, lalu tambahkan parameter:

| Dispatcher | Parameter |
|---|---|
| `OnHealthChanged` | `NewValue` (Float), `MaxValue` (Float) |
| `OnStaminaChanged` | `NewValue` (Float), `MaxValue` (Float) |
| `OnManaChanged` | `NewValue` (Float), `MaxValue` (Float) |

> Dispatcher dipakai supaya UI tidak perlu mengecek nilai terus-menerus (polling). Saat nilai berubah, komponen "berteriak", UI yang mendengarkan langsung bereaksi.

### 3.4 BeginPlay

```
Event BeginPlay
  → Set Health = MaxHealth
  → Set Stamina = MaxStamina
  → Set Mana = MaxMana
  → Call OnHealthChanged  (NewValue = Health, MaxValue = MaxHealth)
  → Call OnStaminaChanged (NewValue = Stamina, MaxValue = MaxStamina)
  → Call OnManaChanged    (NewValue = Mana, MaxValue = MaxMana)
```

### 3.5 Fungsi `AddHealth`

Buat fungsi baru (**My Blueprint → Functions → +**, nama `AddHealth`, parameter `Amount` Float):

```
AddHealth (Amount)
  → Set Health = Clamp(Health + Amount, 0, MaxHealth)
  → Call OnHealthChanged (NewValue = Health, MaxValue = MaxHealth)
```

Ulangi dengan nama `AddStamina` dan `AddMana` (ganti variabel & dispatcher-nya).

> `Clamp` mencegah HP menjadi −20 atau 130 saat Max 100.

### 3.6 🔍 Cek

- Compile tanpa error.
- `BPAC_Stats` muncul saat kamu klik **+ Add** di Components milik karakter.

---

## 4. Fase 2 — `WBP_StatBar`

Ini bagian inti bleeding effect.

### 4.1 Buat widget

Content Browser → `UI` → klik kanan → **User Interface → Widget Blueprint** → dialog parent class → pilih **`User Widget`** → nama `WBP_StatBar`.

### 4.2 Designer

Buka tab **Designer**, susun:

```
Canvas Panel
└── Overlay   (anchor: fill, offset 0)
    ├── ProgressBar_Bleed     ← lapis BAWAH (harus ditambahkan dulu)
    ├── ProgressBar_Instant   ← lapis ATAS
    └── Text_Value            ← teks "100 / 100"
```

Langkah:

1. Kalau belum ada, drag **Canvas Panel** dari Palette.
2. Drag **Overlay** ke Canvas Panel.
3. Drag **Progress Bar** ke Overlay → rename `ProgressBar_Bleed`.
4. Drag **Progress Bar** lagi → rename `ProgressBar_Instant`.
5. Drag **Text** → rename `Text_Value`.
6. Pilih `ProgressBar_Bleed` → Details:
   - **Percent** = `1.0`
   - **Fill Color and Opacity** = merah gelap (mis. R 0,35 G 0,05 B 0,05 A 1)
7. Pilih `ProgressBar_Instant` → Details:
   - **Percent** = `1.0`
   - **Fill Color and Opacity** = merah terang (mis. R 0,8 G 0,1 B 0,1 A 1)
8. Centang **Is Variable** untuk ketiga widget (ProgressBar_Bleed, ProgressBar_Instant, Text_Value).

> Urutan Overlay penting: anak yang paling akhir digambar paling atas. Bleed harus di bawah, instan di atas.

### 4.3 Variabel

| Nama | Tipe | Default | Fungsi |
|---|---|---|---|
| `PercentInstant` | Float | 1.0 | nilai bar atas |
| `PercentBleed` | Float | 1.0 | nilai bar bawah |
| `BleedTimer` | Timer Handle | — | untuk menghentikan timer |
| `BleedSpeed` | Float | 6.0 | makin besar makin cepat menyusut |
| `BleedDelay` | Float | 0.35 | jeda sebelum mulai menyusut |

### 4.4 Fungsi `UpdateValue(Current, Max)`

Buat fungsi `UpdateValue` dengan parameter `Current` (Float) dan `Max` (Float):

```
UpdateValue (Current, Max)
  → Branch (Max > 0)
      True  → Set PercentTarget = Clamp(Current / Max, 0, 1)
      False → Set PercentTarget = 0
  → Set ProgressBar_Instant.Percent = PercentTarget      (langsung)
  → Set Text_Value.Text = Format Text "{Current} / {Max}"
  → Branch (PercentTarget > PercentBleed)                 (nilai naik?)
      True  → Set PercentBleed = PercentTarget
              → Set ProgressBar_Bleed.Percent = PercentTarget
              → Clear and Invalidate Timer by Handle (BleedTimer)
      False → Branch (PercentBleed > PercentTarget)       (nilai turun?)
                True → Set Timer by Event (StartBleed, BleedDelay, looping = false)
                        → Set BleedTimer = Return Value
                False → (tidak ada perubahan)
```

`PercentTarget` adalah **Local Variable** (Float) di fungsi ini.

> Kenapa pakai `Max > 0`? Supaya tidak membagi dengan nol.

### 4.5 Event `StartBleed` dan `TickBleed`

**StartBleed** (custom event):

```
StartBleed
  → Set Timer by Event (TickBleed, 0.03, looping = true)
  → Set BleedTimer = Return Value
```

**TickBleed** (custom event):

```
TickBleed
  → Set PercentBleed = Interp To (PercentBleed, PercentInstant, 0.03, BleedSpeed)
  → Set ProgressBar_Bleed.Percent = PercentBleed
  → Branch (Abs(PercentBleed - PercentInstant) < 0.005)
      True → Set PercentBleed = PercentInstant
             → Set ProgressBar_Bleed.Percent = PercentInstant
             → Clear and Invalidate Timer by Handle (BleedTimer)
```

> `Abs` = jarak tanpa tanda. Kalau selisihnya sudah sangat kecil, bar dianggap selesai dan timer dimatikan (hemat).

### 4.6 🔍 Cek

- Compile bersih.
- Preview widget (tombol Preview di Designer): bar tampil.

---

## 5. Fase 3 — `WBP_PlayerHUD`

### 5.1 Buat widget

**User Interface → Widget Blueprint** → parent **User Widget** → nama `WBP_PlayerHUD`.

### 5.2 Designer

```
Canvas Panel
└── Vertical Box
    ├── WBP_StatBar   → rename HealthBar
    ├── WBP_StatBar   → rename StaminaBar
    ├── WBP_StatBar   → rename ManaBar
    └── Text          → rename Text_Help   ("U/O/P = tambah, J/K/L = kurang")
```

- Ketiga WBP_StatBar harus **Is Variable**.
- Susun rapi (mis. anchor kiri atas, padding 8).

### 5.3 Variabel

| Nama | Tipe |
|---|---|
| `StatsRef` | `BPAC_Stats` (Object Reference) |

### 5.4 Event Construct

```
Event Construct
  → Get Owning Player
  → Get Controlled Pawn / Get Owning Player Pawn
  → Get Component by Class (Class = BPAC_Stats)
  → Set StatsRef

  → Branch (Is Valid StatsRef)
      True:
        → Bind Event to OnHealthChanged  (Event = HandleHealth)
        → Bind Event to OnStaminaChanged (Event = HandleStamina)
        → Bind Event to OnManaChanged    (Event = HandleMana)

        → HealthBar  → Update Value (StatsRef.Health, StatsRef.MaxHealth)
        → StaminaBar → Update Value (StatsRef.Stamina, StatsRef.MaxStamina)
        → ManaBar    → Update Value (StatsRef.Mana, StatsRef.MaxMana)
        → Set Keyboard Focus (Target: self, New Keyboard Focus: self)
      False:
        → Print String "BPAC_Stats tidak ditemukan di karakter!"
```

**Handler** (custom event):

```
HandleHealth (NewValue, MaxValue)
  → HealthBar → Update Value (NewValue, MaxValue)
```
(sama untuk Stamina dan Mana)

> `Bind Event to OnHealthChanged` bisa ditemukan dari node `StatsRef` → tarik → cari `Bind Event to On Health Changed`. Event yang dipakai harus punya **delegate output** (custom event biasa punya).

### 5.5 🔍 Cek

- Compile bersih.
- Tidak ada `Accessed None` saat PIE (kalau ada, `StatsRef` belum terpasang).

---

## 6. Fase 4 — Tombol Debug

### 6.1 Izinkan widget menerima keyboard

1. Pilih `WBP_PlayerHUD` di Hierarchy → Details → **Is Focusable** = ✅.
2. Di `Event Construct` (lihat 5.4), tambahkan sebelum `Set Keyboard Focus`:
   - `Get Owning Player → Set Input Mode Game and UI`
   - `Get Owning Player → Set Show Mouse Cursor (false)` (opsional)

### 6.2 Override `On Key Down`

Di `WBP_PlayerHUD` → **My Blueprint → Functions → Override** → pilih **On Key Down**.

Node yang muncul punya pin: `Key`, `MyGeometry`, `InKeyEvent`, dan return `Handled` (Boolean).

### 6.3 Bandingkan tombol

```
On Key Down (Key)
  → Key → Get Key Display Name
  → To String (Text)
  → Switch on String
       ├─ "U" → StatsRef → Add Health (10)   → Return (Handled = true)
       ├─ "J" → StatsRef → Add Health (-10)  → Return (Handled = true)
       ├─ "O" → StatsRef → Add Stamina (10)  → Return (Handled = true)
       ├─ "K" → StatsRef → Add Stamina (-10) → Return (Handled = true)
       ├─ "P" → StatsRef → Add Mana (10)     → Return (Handled = true)
       ├─ "L" → StatsRef → Add Mana (-10)    → Return (Handled = true)
       └─ Default → Return (Handled = false)
```

> `Get Key Display Name` untuk huruf menghasilkan teks "U", "O", dst. (Di keyboard AZERTY atau layout lain bisa berbeda; untuk huruf biasa aman.)

### 6.4 Kontrol HUD (tombol interaksi)

| Tombol | Sistem | Aksi | Yang harus terlihat |
|---|---|---|---|
| **U** | HP | +10 | bar naik langsung, tanpa bleeding |
| **J** | HP | −10 | bar instan turun; bar bleeding tertinggal ±0,35 dtk lalu menyusut halus |
| **O** | Stamina | +10 | bar naik langsung |
| **K** | Stamina | −10 | bar bleeding menyusut |
| **P** | Mana | +10 | bar naik langsung |
| **L** | Mana | −10 | bar bleeding menyusut |
| **R** (opsional) | semua | reset ke Max | ketiga bar penuh lagi |

Cara berinteraksi:

1. Klik jendela game dulu agar keyboard masuk ke game.
2. Tombol bekerja jika widget HUD punya **keyboard focus** (`Set Keyboard Focus` di `Construct`).
3. Tekan satu tombol beberapa kali untuk melihat perbedaan naik (langsung) vs turun (bleeding).
4. Jika tidak ada reaksi, lihat bagian Troubleshooting (focus / input mode).

**Opsional `R` (reset):** tambahkan fungsi `ResetStats` di `BPAC_Stats`:

```
ResetStats
  → Set Health  = MaxHealth
  → Set Stamina = MaxStamina
  → Set Mana    = MaxMana
  → Call OnHealthChanged / OnStaminaChanged / OnManaChanged
```

lalu tambahkan case `"R"` di `Switch on String` → `StatsRef → Reset Stats`.

### 6.5 🔍 Cek

- Compile bersih.
- Semua tombol di tabel 6.4 bekerja.
- Tekan J beberapa kali sampai HP 0 → HP berhenti di 0 (tidak negatif).
- Tekan U sampai HP 100 → tidak melebihi Max.

---

## 7. Pasang di Karakter

1. Buka karakter Third Person-mu.
2. **Components → + Add → BPAC_Stats**.
3. **Event BeginPlay**:
   ```
   Create Widget (Class = WBP_PlayerHUD, Owning Player = Get Player Controller (0))
     → Add to Viewport
   ```
4. Compile & Save.

> `Owning Player` penting supaya `Get Owning Player` di widget mengarah ke pemain yang benar (di multiplayer nanti tiap pemain punya HUD sendiri).

---

## 8. Uji Akhir (Definition of Done)

- [ ] HUD tampil dengan 3 bar: HP, Stamina, Mana.
- [ ] Nilai awal 100/100 di semua bar.
- [ ] Tekan **J** → bar HP instan langsung turun; bar bleeding tertinggal ±0,35 detik lalu menyusut halus.
- [ ] Tekan **U** → bar langsung naik tanpa bleeding.
- [ ] **O/K** dan **P/L** bekerja sama.
- [ ] Nilai tidak pernah < 0 atau > Max.
- [ ] Teks nilai ikut berubah.
- [ ] Tidak ada `Event Tick` di widget maupun komponen.
- [ ] Timer bleeding berhenti setelah bar selesai menyusut.
- [ ] Tidak ada error `Accessed None` di Output Log.
- [ ] Folder `StatSystem_PR` bisa dipindahkan ke project lain (Bagian 9).

---

## 9. Menyerahkan Hasil (Tanpa Git)

### Cara A — Migrate (disarankan)

1. Buka project-mu di Unreal.
2. Content Browser → klik kanan folder `StatSystem_PR`.
3. **Asset Actions → Migrate**.
4. Muncul daftar aset yang akan disalin → OK.
5. Pilih folder `Content` project tujuan → OK.
6. Tutup project, kirim hasilnya (atau kirim foldernya).

Keunggulan: semua aset yang dirujuk ikut tersalin, path tetap sama.

### Cara B — Zip folder

1. **Tutup Unreal Editor** (agar file `.uasset` tidak setengah tersimpan).
2. Zip folder `Content/Systems/StatSystem_PR`.
3. Kirim zip-nya.

⚠️ Kalau menyalin manual lewat File Explorer, aset di luar folder (material, tekstur, dll.) tidak ikut. Untuk kasus ini semua aset ada di dalam folder, jadi aman.

### Yang harus kamu serahkan

- [ ] Folder `StatSystem_PR` (lewat Migrate atau zip).
- [ ] Catatan singkat: langkah pemasangan di karakter (Bagian 7).
- [ ] Bukti uji: screenshot HUD + log tanpa error.
- [ ] (Opsional) rekaman singkat saat menekan J/U.

⚠️ Kedua project harus memakai **Unreal Engine versi yang sama** (5.9). Versi berbeda bisa gagal membuka aset.

---

## 10. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| HUD tidak muncul | `Add to Viewport` belum dipanggil | Cek BeginPlay karakter |
| Tombol tidak bereaksi | Widget tidak punya keyboard focus | `Is Focusable` ✅ + `Set Keyboard Focus` |
| Tombol bereaksi tapi salah karakter | Mengambil pawn yang salah | `Get Owning Player → Get Owning Player Pawn` |
| `Accessed None StatsRef` | Komponen belum dipasang | Tambahkan `BPAC_Stats` ke karakter |
| Bar bleeding tidak bergerak | Timer tidak dipasang / nama event salah | Cek `Set Timer by Event` → `TickBleed` |
| Bleeding malah tidak ada jeda | `BleedDelay` = 0 | Isi 0,35 |
| Bar tidak berubah | `Percent` di-set di widget yang salah | Set di `ProgressBar_Instant`, bukan `Text` |
| Lapis bleeding menutupi yang instan | Urutan Overlay terbalik | Bleed dulu, baru Instant |
| Warna bar tidak berubah | Mengubah warna widget lain | Details → Fill Color and Opacity di ProgressBar |
| FPS turun saat bleeding | Memakai Event Tick | Ganti ke timer 0,03 |

---

## 11. Bonus (Opsional)

- **Enum `E_StatType`** (`Health`, `Stamina`, `Mana`) + satu fungsi `ChangeStat(StatType, Amount)` dengan `Switch on E_StatType` agar tidak menulis tiga fungsi mirip.
- **Material bleeding** (gradien merah di ujung bar) alih-alih warna rata.
- **Get Max dari atribut** (lihat Lampiran A).
- **Animasi naik** sedikit berbeda warna (mis. hijau singkat saat heal).

---

## Lampiran A — Referensi Atribut (untuk pemilik proyek, BUKAN PR teman)

Ini catatan untuk sistemmu sendiri nanti. PR teman cukup HP/Stamina/Mana sederhana.

| Atribut | Nama | Menentukan |
|---|---|---|
| VIT | Vitality | Max HP, ketahanan fisik dasar |
| SPI | Spirit | Max Mana / FP (Weapon Skill & Spell) |
| END | Endurance | Max Stamina, Equip Load |
| STR | Strength | Syarat senjata berat, scaling damage fisik berat |
| AGI | Agility | Syarat senjata cepat, scaling senjata lincah, kecepatan casting |
| ARC | Arcane | Damage sihir, kecepatan penumpukan status (Bleed/Burn/Poison) |

Contoh pemetaan yang bisa dipakai:

```
MaxHealth  = BaseHealth  + VIT × 10
MaxMana    = BaseMana    + SPI × 8
MaxStamina = BaseStamina + END × 5
EquipLoad  = 30 + END × 1.5
WeaponDamage = BaseDamage × (1 + STR × 0.04)   (senjata berat)
WeaponDamage = BaseDamage × (1 + AGI × 0.04)   (senjata cepat)
SpellDamage  = BaseSpell  × (1 + ARC × 0.05)
CastSpeed    = 1 + AGI × 0.01
StatusBuildup = BaseBuildup × (1 + ARC × 0.03)
```

Semua angka ini nanti sebaiknya ditaruh di **Data Table / Data Asset**, bukan di-hardcode.

---

## 12. Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-14 | Dokumen PR dibuat: misi, konsep dua lapis, peta aset, Fase 1–4, pemasangan, checklist uji, cara menyerahkan tanpa git, troubleshooting, bonus, dan lampiran atribut. |
| 2026-12-14 | Revisi: tabel node terverifikasi langsung di UE 5.9 lewat MCP (1.4), nama reference internal setiap node, dan bagian **Kontrol HUD** (6.4) berisi semua tombol interaksi + opsional tombol `R` reset. |
