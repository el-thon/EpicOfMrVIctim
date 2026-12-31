# Pembelajaran Sistem Stat UI Bleeding (v2 — Self-Contained Component & Multiplayer)

> **Status:** HUD dan replikasi Stamina terverifikasi di PIE satu pemain dan Host + Client. Regenerasi Stamina (M2) sudah terpasang di `BPAC_Stats`.

SKIP DAN SKROL KE MILESTONE 2 UNTUK USER GIT ELTHON.
---

## Penerapan pada branch `HP_MN_STA_Bleeding`

Branch ini membuat HUD lokal melalui `MrVictim_BP_C.EnsureStatHUD`, lalu meneruskan `BPAC_Stats` ke `WBP_PlayerHUD.StatsRef`. Stamina memakai `RepNotify` dan `OnRep_Stamina` untuk memperbarui HUD. `IA_DebugStamina` memanggil `SRV_AddStamina`, sehingga pengurangan debug di client memakai jalur server yang sama dengan dodge dan sprint. HP dan Mana tetap memakai jalur pada branch HP. Bagian fondasi M1 di bawah mencatat implementasi v2 terdahulu yang memasang HUD melalui komponen.

Nama Input Action pada branch ini adalah `IA_Dodge`, `IA_Sprint`, dan `IA_Walk`. Alur biaya dan konfigurasi M2/M3 di bawah berlaku pada `Content/Systems/StatSystem_PR`.

## CARA MEMBACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah yang harus kamu buat di editor |
| 🔍 **CEK** | Verifikasi hasil sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja, **tidak perlu dikerjakan** |
| 🧩 **RENCANA** | Belum ada; akan dibuat nanti |
| ⚠️ **PERLU DIUBAH** | Aset/nilai yang sudah ada tapi harus diubah |
| ⛔ **JANGAN DULU** | Bagian yang sengaja ditunda |

### Peta Milestone

| Milestone | Isi | Status | Aksi sekarang |
|---|---|---|---|
| **M1** | Stat HP/Stamina/Mana + UI bleeding + multiplayer | HUD dan replikasi Stamina diuji saat M2 | ℹ️ referensi |
| **M2** | **Stamina regeneration** yang bisa diskalakan | ✅ terpasang dan diuji | 🔍 lihat hasil di M2.8 |
| **M3** | Sambungkan stamina ke dodge/roll/sprint TPS | Dodge pertama dan full sprint terpasang dan diuji | Biaya chain roll masih terbuka |

> **M2.6** menjelaskan pengaturan dan alur Blueprint yang terpasang. **M2.8** mencatat hasil uji.

## 1. Konsep Dasar

Pada **v2**, seluruh sistem Stat & HUD Bleeding dirombak agar **100% terisolasi (self-contained)** di dalam komponen **`BPAC_Stats`**. Tujuannya agar:
- **`MrVictim_BP_C` (sistem TPS)** tetap bersih — cukup **tambahkan komponen `BPAC_Stats`** saja tanpa menumpuk node HUD, dispatcher, atau input debug di Event Graph karakter.
- **Mendukung Multiplayer (`FIKIFOW_OnlineCoop_SoulsLike`)** — setiap pemain memiliki instance `BPAC_Stats` masing-masing dengan nilai stat yang **server-authoritative** dan direplikasi otomatis lewat `RepNotify`, serta HUD **hanya** dibuat untuk pemain lokal (*owning client*).

Hasil akhir yang bisa dilihat:
- Begitu `MrVictim_BP_C` di-spawn di PIE (1 pemain maupun 2 pemain Host + Client), HUD HP (merah), Stamina (hijau), dan Mana (biru) otomatis muncul hanya di layar pemain lokal masing-masing.
- Saat stat berkurang, bar instan langsung turun dan bar bleeding yang lebih gelap menyusul setelah jeda.
- Saat stat pulih, kedua lapisan langsung mengikuti nilai baru.

## 2. Alasan Pemilihan Node ("The Why")

- **`Component Replicates = true` + variabel `RepNotify` (`Health`, `Stamina`, `Mana`):**
  Menjadikan **Server** sebagai satu-satunya sumber kebenaran (*single source of truth*). Saat server mengubah nilai stat, Unreal otomatis mengirim nilai baru ke client dan memanggil fungsi `OnRep_Health`, `OnRep_Stamina`, atau `OnRep_Mana` di client. Jika hanya pakai variabel biasa tanpa replikasi, stat di client tidak akan pernah berubah saat diuji di multiplayer.
- **Custom Event `Run on Server` (`SRV_AddHealth`, `SRV_AddStamina`, `SRV_AddMana`):**
  Input debug berasal dari client/pemain lokal. Dengan mengirim permintaan perubahan lewat RPC `Run on Server (Reliable)`, perubahan stat tetap aman secara arsitektur `FIKIFOW_OnlineCoop_SoulsLike` (tidak desync antara Host dan Client).
- **`IsLocallyControlled` sebelum membuat `WBP_PlayerHUD`:**
  Di multiplayer, setiap pemain juga memiliki *simulated proxy* karakter pemain lain di dunianya. Tanpa cek `IsLocallyControlled`, HUD milik pemain lain akan ikut ter-spawn dan menumpuk di layar kita.
- **`Set Timer by Function Name` (`TickBleed`) + `FInterp To` di `WBP_StatBar`:**
  Tidak memakai `Event Tick`. Hanya bar yang sedang mengejar nilai target yang menyalakan timer (`0.03` detik), lalu timer dihentikan otomatis saat jarak ke target `< 0.005`.
- **`Enable Input` pada `Owner` (hanya untuk `IMC_StatDebug`):**
  Agar input debug tetap terpisah dari sistem TPS `MrVictim_BP_C` dan tidak mengganggu `Move_IA`, `Look_IA`, `Jump_IA`, `Dodge_IA`, `Sprint_IA`, `IA_Walk`, maupun `BPAC_LockOn`.

## 3. Alur Logika (Flow)

1. **Inisialisasi (`BPAC_Stats.BeginPlay`):**
   - Pin putih → `Switch Has Authority` → cabang **Authority**: isi `Health = MaxHealth`, `Stamina = MaxStamina`, `Mana = MaxMana` (memicu `OnRep_*` di server & client).
   - Cabang paralel (semua mesin) → panggil fungsi **`EnsureStatHUD`**:
     - `Get Owner` → `Cast To Pawn` → cek **`Is Locally Controlled`**.
     - Jika `false` → berhenti (jangan buat HUD untuk karakter pemain lain).
     - Jika `true` → cek `Is Valid (StatHUDRef)`:
       - Bila belum valid: `Create Widget (WBP_PlayerHUD)` → set `StatsRef = Self` → simpan ke `StatHUDRef` → `Add to Viewport`.
       - Bila `IMC_StatDebug` belum dipasang: ambil `Get Controller` → `Cast To PlayerController` → `Enhanced Input Local Player Subsystem` → `Add Mapping Context (IMC_StatDebug, Priority = 1)`.
   - *Catatan multiplayer:* jika pada `BeginPlay` referensi `Controller` belum siap (karena timing possession), jadwalkan ulang `EnsureStatHUD` satu kali dengan `Set Timer by Function Name` (`0.1` detik, non-looping) sampai `Get Controller` valid.
2. **Perubahan Stat (Server-Authoritative):**
   - Input debug (mis. `J/K/L` untuk −10, `I/O/P` atau `U` untuk +10) memanggil `SRV_AddHealth` / `SRV_AddStamina` / `SRV_AddMana` di server.
   - Server menjalankan `Clamp (Float)` dari `0` sampai `Max*`, lalu `Set` variabel `RepNotify` tersebut.
3. **Sinkronisasi ke HUD (`OnRep_*` → Event Dispatcher):**
   - `OnRep_Health` memanggil `Call OnHealthChanged (Health, MaxHealth)`.
   - `OnRep_Stamina` memanggil `Call OnStaminaChanged (Stamina, MaxStamina)`.
   - `OnRep_Mana` memanggil `Call OnManaChanged (Mana, MaxMana)`.
   - `WBP_PlayerHUD` yang sudah mengikat ketiga dispatcher pada `Construct` langsung meneruskan nilai ke `WBP_StatBar.UpdateValue`.
4. **Animasi Bleeding (`WBP_StatBar`):**
   - `UpdateBleedForChange` membandingkan nilai baru dengan nilai instan sebelumnya.
   - Jika turun → menjadwalkan `TickBleed` setelah `BleedDelay = 0.35`.
   - Jika naik → membatalkan timer dan menyamakan `ProgressBar_Bleed` ke nilai baru.
   - Di `TickBleed`, `FInterp To` (`BleedSpeed = 6.0`) mengejar target. Saat selisih `< 0.005`, kedua bar disamakan dan timer dihapus.

## 4. Catatan Performa Low-Spec

- **Tanpa `Event Tick`** di `BPAC_Stats`, `WBP_PlayerHUD`, maupun `WBP_StatBar`.
- Pembaruan teks & bar bersifat **event-driven** (hanya jalan saat `OnRep_*` atau timer bleeding aktif).
- Timer bleeding hanya aktif saat bar sedang turun, dengan interval `0.03` detik.
- Tidak mengaktifkan fitur renderer terlarang (Lumen, Nanite, VSM, dll.). Aman untuk target i5-3470 / GT 640 (1280×720, ≥30 FPS).

## 5. Langkah Praktis & Nilai Default (Manual di Unreal Editor)

### A. Aset yang dipakai (sudah ada di repo)

| Aset | Path | Peran |
|---|---|---|
| `BPAC_Stats` | `Content/Systems/StatSystem_PR/Components/BPAC_Stats` | Komponen utama (stat + replikasi + buat HUD + pasang `IMC_StatDebug`) |
| `WBP_PlayerHUD` | `Content/Systems/StatSystem_PR/UI/WBP_PlayerHUD` | Container HUD 3 bar (HP merah, Stamina hijau, Mana biru) |
| `WBP_StatBar` | `Content/Systems/StatSystem_PR/UI/WBP_StatBar` | Bar dua lapis (`ProgressBar_Bleed`, `ProgressBar_Instant`, `Text_Value`) |
| `IMC_StatDebug` | `Content/Systems/StatSystem_PR/Input/IMC_StatDebug` | Mapping context debug prioritas `1` |
| `IA_DebugHealth` / `IA_DebugStamina` / `IA_DebugMana` | `Content/Systems/StatSystem_PR/Input/` | Input action debug Axis1D (+10 / −10) |
| `MrVictim_BP_C` | `Content/Systems/FIKIFOW_TPS_Soulslike/KarakterLokal/MrVictim_BP_C` | **Hanya** ditambah komponen `BPAC_Stats` (tanpa ubah graph TPS) |

### B. Perubahan di `BPAC_Stats`

1. Buka `BPAC_Stats` → **Class Defaults** → centang **`Component Replicates`**.
2. Ubah variabel **`Health`**, **`Stamina`**, **`Mana`** (default `100.0`):
   - **Replication** → pilih **`RepNotify`**.
   - Unreal otomatis membuat fungsi `OnRep_Health`, `OnRep_Stamina`, `OnRep_Mana`.
   - Di dalam masing-masing `OnRep_*`, panggil:
     - `Call OnHealthChanged` (`Health`, `MaxHealth`)
     - `Call OnStaminaChanged` (`Stamina`, `MaxStamina`)
     - `Call OnManaChanged` (`Mana`, `MaxMana`)
3. Tambahkan 3 **Custom Event** untuk mutasi server-authoritative:
   - `SRV_AddHealth(Delta: Float)` → **Replicates: Run on Server**, centang **Reliable**.
   - `SRV_AddStamina(Delta: Float)` → **Replicates: Run on Server**, centang **Reliable**.
   - `SRV_AddMana(Delta: Float)` → **Replicates: Run on Server**, centang **Reliable**.
   - Isi masing-masing: panggil fungsi `AddHealth` / `AddStamina` / `AddMana` yang sudah ada.
4. Tambahkan variabel **`StatHUDRef`** (tipe `WBP_PlayerHUD` Object Reference, tidak direplikasi).
5. Buat fungsi **`EnsureStatHUD`**:
   - Cek `Get Owner` → `Cast To Pawn` → `Is Locally Controlled`.
   - Jika `Get Controller` belum valid, jadwalkan `Set Timer by Function Name ("EnsureStatHUD", 0.1, Looping=false)` lalu return.
   - Jika `StatHUDRef` belum valid: `Create Widget (WBP_PlayerHUD)` → `Set StatsRef = Self` → `Set StatHUDRef` → `Add to Viewport`.
   - Daftarkan `IMC_StatDebug` (priority `1`) ke `EnhancedInputLocalPlayerSubsystem` milik `PlayerController` tersebut.
6. Di **`BPAC_Stats.BeginPlay`**:
   - `Switch Has Authority` → **Authority**: set `Health = MaxHealth`, `Stamina = MaxStamina`, `Mana = MaxMana`.
   - Lanjutkan memanggil **`EnsureStatHUD`**.
7. **Input Debug (opsional):** panggil `SRV_AddHealth` / `SRV_AddStamina` / `SRV_AddMana` saat `IA_DebugHealth` / `IA_DebugStamina` / `IA_DebugMana` dipicu (pastikan hanya diproses bila `Is Locally Controlled`).

### C. Pemasangan di `MrVictim_BP_C`

1. Pastikan `MrVictim_BP_C` sudah bersih (berasal dari `HEAD` branch `PivotSys_LockTargetSys`, di mana `Move_IA`, `Look_IA`, `Jump_IA`, `Dodge_IA`, `Sprint_IA`, `IA_Walk` masih utuh).
2. Buka `MrVictim_BP_C` → panel **Components** → klik **+ Add** → pilih **`BPAC_Stats`**.
3. **Compile** dan **Save**. **Tidak perlu** menambah node apa pun ke Event Graph `MrVictim_BP_C`.

## 6. Troubleshooting

| Gejala | Penyebab Umum | Solusi |
|---|---|---|
| `EnhancedInputActionEvent references invalid 'null' action` pada `MrVictim_BP_C` | `MrVictim_BP_C.uasset` tertimpa oleh versi branch lain sehingga `Move_IA`/`Look_IA`/dll menjadi `None`. | Jangan menimpa `MrVictim_BP_C.uasset` saat cherry-pick; cukup restore ke `HEAD` lalu tambahkan komponen `BPAC_Stats` saja. |
| HUD muncul dobel atau milik pemain lain ikut tampil | Tidak ada pengecekan `IsLocallyControlled` sebelum `Add to Viewport`. | Pastikan `EnsureStatHUD` hanya membuat widget jika `Owner Pawn -> Is Locally Controlled` bernilai `true`. |
| Di PIE 2 pemain, stat di Client tidak berubah | `Component Replicates` mati atau variabel tidak diset `RepNotify`. | Centang `Component Replicates` di Class Defaults `BPAC_Stats`, dan set `Health`/`Stamina`/`Mana` ke `RepNotify`. |
| Client tidak bisa mengubah stat dengan tombol debug | Fungsi `Add*` dipanggil langsung di client tanpa RPC. | Panggil lewat `SRV_AddHealth` / `SRV_AddStamina` / `SRV_AddMana` (`Run on Server`, `Reliable`). |
| Kamera / movement TPS terganggu saat HUD muncul | `WBP_PlayerHUD` mengambil fokus keyboard atau hit test mouse. | Pastikan root widget dan child di `WBP_PlayerHUD` bersifat non-focusable / `Not Hit-Testable`. |

## 7. Checklist Definition of Done

- [x] Dokumentasi v2 dibuat di `Dokumentasi/Pembelajaran Sistem Stat UI Bleeding_v2.md` lengkap 7 bagian.
- [x] `BPAC_Stats` di-set `Component Replicates = true` dan `Health`/`Stamina`/`Mana` memakai `RepNotify` + `OnRep_*`.
- [x] `SRV_AddHealth`, `SRV_AddStamina`, `SRV_AddMana` (`Run on Server`, `Reliable`) dibuat di `BPAC_Stats`.
- [x] `EnsureStatHUD` dipindahkan ke dalam `BPAC_Stats` dengan guard `Is Locally Controlled`.
- [x] `MrVictim_BP_C` hanya memiliki komponen `BPAC_Stats` tanpa tambahan node HUD di Event Graph.
- [x] Compile bersih tanpa error `EnhancedInputAction None`.
- [ ] Uji PIE 1 pemain & 2 pemain (Host + Client) di 1280×720 (`FIKIFOW_OnlineCoop_SoulsLike`).

ℹ️ **Input debug:** karena `IMC_StatDebug` masih kosong (0 mapping), tombol **U/O/P (+10)** dan
**J/K/L (−10)** dipasang sebagai event keyboard di `OnlineCoop_B_PC_From_SoulsTPS_class` yang
memanggil `SRV_Add*` milik `BPAC_Stats`. Jalur `IA_Debug* + IMC_StatDebug` bisa dipakai nanti
setelah mapping diisi.

---

# Milestone 2 — Stamina Regeneration (bisa diatur skala-nya)

> **Untuk PR teman.** Fokus Milestone 2: stamina kembali otomatis setelah dipakai, dengan
> angka yang mudah diatur (item, buff, armor, debuff).
> **Milestone 3** (menyambung ke dodge/roll/sprint di `FIKIFOW_TPS_Soulslike`) **Jangan dikerjakan dulu cuy** —
> lihat pengingat di bagian akhir.

> ## Ringkasan implementasi M2
>
> 1. **M2.6-A** Tambahkan tujuh variabel regen dan satu sakelar override di `BPAC_Stats`.
> 2. **M2.6-B** Buat helper `SetStaminaClamped`.
> 3. **M2.6-C** ⚠️ Ubah fungsi `AddStamina` (pakai helper + mulai delay regen).
> 4. **M2.6-D** Buat `EnableStaminaRegen`.
> 5. **M2.6-E** Buat `RegenStaminaTick`.
> 6. **M2.6-F** Pasang timer regen di `BeginPlay`.
> 7. **M2.6-G** (opsional) Fungsi pengatur multiplier & buff sementara.
> 8. **M2.6-H** Uji manual → lalu **M2.8** checklist.
>
> Bagian **M2.1–M2.5** hanya penjelasan (ℹ️). **M2.7** dipakai kalau ada error (🔍).

## M2.1 Konsep Dasar  ℹ️ *baca saja*

Di Souls-like, stamina bukan "isi ulang instan". Polanya:

```
stamina dipakai (roll / sprint / serangan)
        │
        ▼
  ada JEDA singkat (tidak langsung regen)
        │
        ▼
  regen berjalan perlahan sampai penuh
        │
        ├─ sedang aksi (sprint/roll) → regen berhenti sementara
        └─ item / buff → regen lebih cepat atau lebih lambat
```

Analoginya seperti ember bocor:

- Ember = `Stamina` (kapasitas = `MaxStamina`).
- Keran = `StaminaRegenRate` (berapa banyak per detik).
- Putaran keran = `StaminaRegenMultiplier` (item buff/debuff).
- Jeda sebelum keran dibuka lagi = `StaminaRegenDelay`.

Hasil akhir Milestone 2:

- Stamina kembali otomatis setelah `StaminaRegenDelay`.
- Kecepatan regen bisa diubah tanpa mengubah kode: cukup ubah nilai di Details atau panggil fungsi.
- Bisa dijeda saat aksi (disiapkan untuk Milestone 3).
- HUD (bar + bleeding) otomatis ikut karena `Stamina` adalah `RepNotify` dan memanggil dispatcher.

## M2.2 Rumus  ℹ️ *baca saja*

```
setiap 0,1 detik (hanya di server):
  jika regen aktif:
      Stamina = Clamp(
          Stamina + StaminaRegenRate × StaminaRegenMultiplier × 0,1,
          0, MaxStamina)
```

Nilai default yang dipakai:

| Variabel | Default | Arti |
|---|---|---|
| `StaminaRegenRate` | `20.0` | poin stamina per detik (skala dasar) |
| `StaminaRegenMultiplier` | `1.0` | pengali dari item/buff (0,5 = lambat, 2 = cepat) |
| `StaminaRegenDelay` | `1.0` | jeda (detik) sebelum regen mulai setelah stamina dipakai |

Contoh dengan `Rate = 20` dan `Delay = 1`:

| Kejadian | Multiplier | Waktu sampai penuh |
|---|---|---|
| Pakai 30 stamina | 1,0 | 1 detik jeda + 1,5 detik regen = **2,5 detik** |
| Pakai 30 stamina | 0,5 (debuff) | 1 detik + 3 detik = **4 detik** |
| Pakai 30 stamina | 2,0 (item) | 1 detik + 0,75 detik = **1,75 detik** |

## M2.3 Alasan Pemilihan Node ("The Why")  ℹ️ *baca saja*

| Keputusan | Kenapa | Kalau pakai alternatif |
|---|---|---|
| **Timer 0,1 detik** untuk regen | Cukup halus, sangat murah, sesuai aturan tanpa `Event Tick` | Tick: kerja tiap frame di tiap mesin |
| **Regen hanya di server** (`Switch Has Authority`) | Server pemegang kebenaran stamina | Client menambah stamina sendiri → desync/curang |
| **`Stamina` tetap `RepNotify`** | Client menerima nilai baru dan HUD update lewat `OnRep_Stamina` | Tanpa replikasi: bar client tidak bergerak |
| **Helper `SetStaminaClamped`** | Satu tempat untuk clamp dan menulis nilai yang berubah | Set tersebar membuat aturan batas dan notifikasi lebih sulit diperiksa |
| **`StaminaRegenMultiplier` terpisah dari `Rate`** | Nilai dasar tetap; item hanya mengubah pengali lalu reset ke 1 | Mengubah `Rate` langsung: susah dikembalikan |
| **Delay memakai Timer** | Tidak perlu menghitung waktu manual | Cek `Now - LastSpend` tiap tick: lebih ribet |
| **`bRegenPaused`** | Milestone 3 bisa menjeda saat sprint/roll | Tanpa flag: harus ubah graph lagi nanti |
| **Fungsi setter** (`SetStaminaRegenMultiplier`) | Item/buff cukup memanggil fungsi, tidak menyentuh variabel langsung | Set variabel dari luar: aturan validasi tersebar |

## M2.4 Alur Logika (Flow)  ℹ️ *baca saja*

```
BeginPlay (server)
  → InitializeStaminaRegen → LoadStaminaRegenSettings
  → Set bCanRegenStamina = true
  → Set bRegenPaused = false
  → Set Timer by Function Name ("RegenStaminaTick", 0.1, looping)
  → Set StaminaRegenTimer = return value

AddStamina (Amount)
  → Switch Has Authority (Authority)
  → SetStaminaClamped(Stamina + Amount)
  → Branch (Amount < 0)?          <- stamina dipakai
      True → Set bCanRegenStamina = false
           → Clear and Invalidate Timer (StaminaRegenDelayTimer)
           → Set Timer by Function Name ("EnableStaminaRegen", StaminaRegenDelay, non-loop)
           → Set StaminaRegenDelayTimer = return value

EnableStaminaRegen
  → Set bCanRegenStamina = true

RegenStaminaTick (tiap 0.1 s)
  → Switch Has Authority
      Authority:
        → Branch (bCanRegenStamina AND NOT bRegenPaused AND Stamina < MaxStamina)
            True → SetStaminaClamped(
                       Stamina + StaminaRegenRate × StaminaRegenMultiplier × 0.1)
            False → (kosong)

SetStaminaClamped (NewValue)
  → Clamp(NewValue, 0, MaxStamina)
  → Jika berbeda dari Stamina, Set Stamina
  → OnRep_Stamina → Call OnStaminaChanged (Stamina, MaxStamina)
```

## M2.5 Catatan Performa Low-Spec  ℹ️ *baca saja*

- Timer 0,1 detik hanya berjalan di server, dengan `Max Once Per Frame`. Perhitungan regen dilewati saat penuh, masih dalam jeda, atau pause.
- Tidak ada `Event Tick`.
- HUD hanya update saat nilai berubah (`RepNotify` + dispatcher).
- Tidak ada line trace / alokasi array di loop regen.
- Performa pada i5-3470 dan GT 640 masih perlu diukur.

## M2.6 Langkah Praktis di Blueprint

### A. ✅ Variabel baru di `BPAC_Stats`

Buka `BPAC_Stats` → **Variables → +**:

| Nama | Tipe | Default | Instance Editable | Catatan |
|---|---|---|---|---|
| `StaminaRegenRate` | Float | `20.0` | ✅ | skala dasar regen |
| `StaminaRegenMultiplier` | Float | `1.0` | ✅ | pengali item/buff |
| `StaminaRegenDelay` | Float | `1.0` | ✅ | jeda setelah memakai stamina |
| `bCanRegenStamina` | Boolean | `true` | ❌ | state internal |
| `bRegenPaused` | Boolean | `false` | ❌ | untuk Milestone 3 |
| `StaminaRegenTimer` | Timer Handle | — | ❌ | timer loop regen |
| `StaminaRegenDelayTimer` | Timer Handle | — | ❌ | timer jeda |
| `bOverrideStaminaRegenSettings` | Boolean | `false` | ✅ | memakai tiga nilai tuning instance saat inisialisasi |

Nilai default berasal dari baris `Default` di `Content/Systems/StatSystem_PR/Data/DT_StaminaRegen`, dengan struktur `S_StaminaRegenSettings` berisi `Rate`, `Multiplier`, dan `Delay`. Untuk mencoba tuning per karakter, pilih komponen `BPAC_Stats` lalu buka **Details → Stamina Regeneration**. Aktifkan **Override Stamina Regen Settings** sebelum Play dan isi ketiga nilai.

### B. ✅ Helper `SetStaminaClamped(NewValue)`

Buat fungsi `SetStaminaClamped` dengan parameter `NewValue` (Float):

```
SetStaminaClamped (NewValue)
  → Clamp(NewValue, 0, MaxStamina)
  → Jika hasil berbeda, Set Stamina
  → OnRep_Stamina → Call OnStaminaChanged (Stamina, MaxStamina)
```

> Node **Set Stamina** Blueprint pada variabel RepNotify memicu `OnRep_Stamina` pada mesin yang menulis. Client memanggil `OnRep_Stamina` saat nilai direplikasi. Jalur ini menghasilkan satu notifikasi per perubahan yang diuji pada host, sehingga helper tidak menambahkan panggilan dispatcher kedua.

### C. ⚠️ Ubah `AddStamina`

```
AddStamina (Amount)
  → Switch Has Authority (Authority)
  → SetStaminaClamped(Stamina + Amount)
  → Branch (Amount < 0)
      True → Set bCanRegenStamina = false
           → Clear and Invalidate Timer by Handle (StaminaRegenDelayTimer)
           → Set Timer by Function Name ("EnableStaminaRegen", StaminaRegenDelay, looping=false)
           → Set StaminaRegenDelayTimer = Return Value
      False → (kosong)
```

Jalur negatif memakai `RestartStaminaRegenDelay`. Jika delay nol atau negatif, fungsi langsung membuka izin regen untuk langkah timer berikutnya. Rate dan multiplier negatif diperlakukan sebagai nol.

### D. ✅ Fungsi `EnableStaminaRegen`

```
EnableStaminaRegen
  → Set bCanRegenStamina = true
```

### E. ✅ Fungsi `RegenStaminaTick`

```
RegenStaminaTick
  → Switch Has Authority
      Authority:
        → Branch (bCanRegenStamina AND NOT bRegenPaused AND Stamina < MaxStamina)
            True → SetStaminaClamped(
                       Stamina + StaminaRegenRate × StaminaRegenMultiplier × 0.1)
            False → (kosong)
```

### F. ✅ `BeginPlay`

Di `BPAC_Stats.BeginPlay` (setelah inisialisasi stat):

```
BeginPlay
  → InitializeStaminaRegen (Authority) → LoadStaminaRegenSettings
  → Set bCanRegenStamina = true
  → Set bRegenPaused = false
  → Set Timer by Function Name ("RegenStaminaTick", 0.1, looping=true)
  → Set StaminaRegenTimer = Return Value
```

`EndPlay` membersihkan timer loop dan timer jeda dengan `Clear and Invalidate Timer by Handle`.

### G. 🧩 (opsional) Fungsi pengatur skala (dipanggil item/buff nanti)

```
SetStaminaRegenMultiplier (NewMultiplier)
  → Set StaminaRegenMultiplier = Clamp(NewMultiplier, 0, 10)
```

Opsional, untuk buff sementara:

```
ApplyTemporaryRegenModifier (Multiplier, Duration)
  → Set SavedMultiplier = StaminaRegenMultiplier
  → SetStaminaRegenMultiplier(Multiplier)
  → Set Timer by Function Name ("RestoreRegenMultiplier", Duration, looping=false)

RestoreRegenMultiplier
  → SetStaminaRegenMultiplier(SavedMultiplier)
```

Opsional untuk Milestone 3:

```
SetRegenPaused (bPaused)
  → Set bRegenPaused = bPaused
```

### H. 🔍 Uji manual

1. Play (standalone dulu).
2. Tekan **K** (stamina −10) beberapa kali. Bar instan turun, bar bleeding menyusul.
3. Diamkan ±1 detik → stamina mulai naik sampai penuh.
4. Ubah `StaminaRegenMultiplier` menjadi `0.5` (Details komponen saat PIE atau default) → regen terasa lebih lambat.
5. Ubah menjadi `2.0` → regen jauh lebih cepat.
6. Ubah `StaminaRegenDelay` menjadi `3.0` → jeda sebelum regen makin lama.
7. Ubah `StaminaRegenRate` menjadi `50` → isi penuh lebih cepat.

🔍 **CEK:** Bar stamina naik halus; HUD ikut; tidak ada `Event Tick`; stamina tidak melewati Max.

## M2.7 Troubleshooting  🔍 *pakai kalau ada error*

| Gejala | Penyebab | Solusi |
|---|---|---|
| Stamina tidak regen | `bCanRegenStamina` false terus | Pastikan `EnableStaminaRegen` terpanggil setelah delay |
| Regen tidak jalan sama sekali | Timer tidak dipasang | Cek `BeginPlay → Set Timer (RegenStaminaTick)` |
| Bar HUD tidak naik padahal nilai naik | RepNotify atau binding HUD belum tersambung | Cek `OnRep_Stamina → OnStaminaChanged` dan binding di HUD |
| Client tidak melihat regen | Nilai tidak `RepNotify` | Set `Stamina` = RepNotify |
| Regen terlalu cepat/lambat | `Rate`/`Multiplier` | Atur di Details |
| Regen jalan saat roll/sprint | `bRegenPaused` belum dipakai | Milestone 3 akan mengaturnya |
| Stamina jadi desync 2 pemain | Regen dijalankan di client | Bungkus dengan `Switch Has Authority` |

## M2.8 Checklist Definition of Done (Milestone 2)  🔍 *cek di akhir*

- [x] Tiga pengaturan Instance Editable, dengan default dari `DT_StaminaRegen`. Multiplier 0,5 dan 2,0, rate 50, dan delay 3 detik diuji di runtime tanpa mengubah graph.
- [x] Timer 0,1 detik berjalan di server tanpa `Event Tick`. Pengurangan berikutnya mengulang jeda. HUD host menerima satu notifikasi per perubahan yang diuji.
- [x] PIE level `Basic` satu pemain pada 1280×720. Stamina turun ke 70, lalu 60 setelah pengurangan berikutnya. Stamina masih 60 pada 0,56 detik, naik ke 64 sekitar 1,17 detik setelah pengurangan terakhir, lalu kembali ke 100. Tombol K dan O serta batas 0 dan 100 diuji.
- [x] PIE Host + Client. Pengurangan dari client mengubah nilai server untuk pemain itu dan HUD client mengikuti hingga penuh. Stamina host tetap 100. Pengurangan dari host juga tidak memengaruhi client. Setiap pemain mendapat satu HUD lokal.
- [x] `bRegenPaused` diperiksa di graph dan tersedia untuk Milestone 3. Jalur `Look_IA` dan `Move_IA` masih merespons uji input.
- [ ] Ukur performa 30 FPS pada perangkat target i5-3470 / GT 640.

## M2.9 Panduan manual dari awal

Mulai dari salinan proyek yang sudah punya fondasi M1 v2. Di branch `HP_MN_STA_Bleeding`, semua aset dan fungsi di bawah sudah tersedia, jadi kamu bisa membukanya sambil mengikuti panduan. Untuk latihan membuat ulang, gunakan branch latihan dari versi sebelum M2.

### Kenali aset dan perannya di game

| Nama | Kepanjangan dan kontribusinya |
|---|---|
| `BPAC_Stats` | **Blueprint Actor Component Statistics**. `BPAC_` adalah prefix proyek untuk *Blueprint Actor Component*. Komponen ini ditempel ke karakter. Setiap pemain punya komponen sendiri yang menyimpan HP, Stamina, Mana, dan batas maksimum. Server menghitung perubahan Stamina di sini. |
| `MrVictim_BP_C` | Aset **Character Blueprint** pemain. Komponen `BPAC_Stats` terpasang pada karakter ini. Kamera, gerak, dan input aksi tetap memakai logika karakter yang sudah ada. |
| `S_StaminaRegenSettings` | **Structure** atau **Struct** pengaturan regen. Mendefinisikan tiga kolom bertipe Float, yaitu `Rate`, `Multiplier`, dan `Delay`. |
| `DT_StaminaRegen` | **Data Table Stamina Regeneration**. Menyimpan nilai default untuk ketiga kolom. Ubah baris `Default` untuk tuning dari satu tempat. |
| `WBP_PlayerHUD` | **Widget Blueprint Player Heads-Up Display**. Menyusun tiga bar pemain lokal dan mendengarkan perubahan stat. |
| `WBP_StatBar` | **Widget Blueprint Stat Bar**. Menampilkan satu angka dan dua lapisan bar. Saat Stamina turun, lapisan Bleed menyusul. Saat Stamina naik, kedua lapisan langsung sejajar di setiap pembaruan. |
| `IA_DebugStamina` dan `IMC_StatDebug` | `IA` berarti **Input Action**, sedangkan `IMC` berarti **Input Mapping Context**. K dan O menguji jalur pengurangan serta penambahan Stamina. Pada salinan v2 yang memakai event keyboard di Player Controller, kedua tombol punya tujuan uji yang sama. |

**Istilah di Graph.** `SRV_` menandai event yang dijalankan di server. Client mengirim permintaan perubahan lewat `SRV_AddStamina`, yaitu sebuah *Remote Procedure Call* (RPC). `RepNotify` menyinkronkan nilai dan memberi Unreal fungsi `OnRep_Stamina` untuk menanggapi perubahan. `OnStaminaChanged` adalah dispatcher yang meneruskan angka terbaru kepada HUD. **Pin putih** menjalankan node secara berurutan. **Pin hijau** membawa angka Float. Prefix **`b`** dipakai untuk nilai Boolean, yaitu benar atau salah.

### 1. Cek fondasi M1

1. Buka **Content Drawer** dengan **Ctrl + Space**. Pilih folder **Content**, cari `MrVictim_BP_C`, lalu buka asetnya.
2. Di panel **Components**, cek komponen `BPAC_Stats` sudah terpasang. Kalau membuat ulang fondasi M1 dan komponen belum ada, gunakan **+ Add → BPAC_Stats**.
3. Buka `BPAC_Stats` di **Content → Systems → StatSystem_PR → Components**. Pada **Class Defaults**, cek **Component Replicates** aktif. Di panel **My Blueprint → Variables**, pilih `Stamina` dan cek **Details → Replication → RepNotify**.
4. Buka fungsi `OnRep_Stamina`. Pastikan pin putihnya menuju **Call On Stamina Changed**, lalu isi **New Value** dari `Get Stamina` dan **Max Value** dari `Get MaxStamina`. Saat kamu menyelesaikan M2, HUD akan memakai jalur ini.

### 2. Buat pengaturan default dan variabel komponen

1. Di **Content → Systems → StatSystem_PR**, buka atau buat folder **Data**. Klik kanan di area aset, cari **Structure**, lalu beri nama `S_StaminaRegenSettings`.
2. Buka struct dan buat tiga anggota **Float** bernama `Rate`, `Multiplier`, dan `Delay`. Hapus anggota contoh Boolean bila editor membuatnya otomatis. Simpan.
3. Di folder **Data**, klik kanan dan cari **Data Table**. Pilih `S_StaminaRegenSettings` sebagai struktur baris. Namai aset `DT_StaminaRegen`. Buka tabel, tambahkan baris bernama **`Default`**, pilih baris itu, lalu isi **Rate `20.0`**, **Multiplier `1.0`**, dan **Delay `1.0`** di **Row Editor**. Simpan tabel.
4. Buka `BPAC_Stats`. Di **My Blueprint → Variables → +**, buat tujuh variabel di tabel M2.6-A serta `bOverrideStaminaRegenSettings`. Cari **Timer Handle** pada menu tipe untuk kedua pegangan timer. Centang **Instance Editable** pada tiga Float tuning dan sakelar override. Klik **Compile**, isi **Default Value**, lalu simpan.

### 3. Buat fungsi baca tabel dan satu jalur untuk menyimpan Stamina

1. Di **My Blueprint → Functions → +**, buat `LoadStaminaRegenSettings`. Buat **Branch** dengan `Get bOverrideStaminaRegenSettings` sebagai **Condition**. Dari **False**, buat **Get Data Table Row** dengan tabel `DT_StaminaRegen` dan **Row Name** `Default`. Dari **Row Found**, sambungkan pin putih ke **Set Stamina Regen Rate → Set Stamina Regen Multiplier → Set Stamina Regen Delay**. Tarik pin **Out Row** dan pilih **Break S Stamina Regen Settings**, lalu sambungkan tiga pin Float ke tiga node **Set**. Pada **True**, fungsi selesai dengan nilai instance.
2. Buat fungsi `SetStaminaClamped`. Klik node ungu fungsi, lalu di **Details → Inputs → +**, tambahkan `NewValue` bertipe **Float**.
3. Sambungkan `NewValue` ke **Value** pada **Clamp (Float)**, isi **Min** `0`, lalu sambungkan `Get MaxStamina` ke **Max**. Bandingkan **Return Value** Clamp dengan `Get Stamina` lewat node **Not Equal** (`!=`). Sambungkan hasilnya ke **Condition** pada **Branch**.
4. Jalur putihnya **SetStaminaClamped → Branch → True → Set Stamina**. Tarik hasil Clamp ke input hijau kiri **Set Stamina**. Simpan nilai di node itu. `OnRep_Stamina` yang mengirim notifikasi ke HUD untuk jalur ini.

### 4. Buat ulang jeda setiap kali Stamina dipakai

1. Buat fungsi `EnableStaminaRegen`. Sambungkan node ungu fungsi ke **Set bCanRegenStamina** dengan nilai **true**.
2. Buat fungsi `RestartStaminaRegenDelay`. Jalur putihnya **Function Entry → Set bCanRegenStamina (false) → Clear and Invalidate Timer by Handle → Branch**. Sambungkan `Get StaminaRegenDelayTimer` ke pin **Handle**, dan gunakan perbandingan `StaminaRegenDelay > 0` sebagai **Condition**.
3. Pada cabang **True**, buat **Set Timer by Function Name**. Isi **Function Name** dengan `EnableStaminaRegen`, sambungkan `Get StaminaRegenDelay` ke **Time**, dan biarkan **Looping** mati. Sambungkan **Return Value** ke input `Set StaminaRegenDelayTimer` dan sambungkan pin putih timer ke node Set. Pada **False**, panggil `EnableStaminaRegen` langsung.
4. Buka `AddStamina(Amount)` yang sudah ada. Dari node ungu fungsi, sambungkan ke **Switch Has Authority**. Dari **Authority**, panggil `SetStaminaClamped` dengan hasil **Get Stamina + Amount**. Selanjutnya sambungkan ke **Branch** dengan kondisi `Amount < 0`, lalu panggil `RestartStaminaRegenDelay` dari **True**. Jalur lama yang menyimpan Stamina dan memanggil dispatcher secara langsung digantikan oleh helper.

### 5. Nyalakan timer pengisian dan bersihkan saat sesi berakhir

1. Buat fungsi `RegenStaminaTick`. Sambungkan **Function Entry → Switch Has Authority**. Dari **Authority**, lanjutkan hanya jika `bCanRegenStamina` benar, `bRegenPaused` salah, dan `Stamina < MaxStamina`. Kamu bisa memakai tiga **Branch** berurutan untuk mengecek kondisi itu.
2. Di jalur yang lolos, pakai node **Max (Float)** dengan batas nol untuk **Rate** dan **Multiplier**. Kalikan keduanya, lalu kalikan dengan **`0.1`**. Tambahkan hasil itu ke `Get Stamina` dan sambungkan jumlahnya ke input `NewValue` pada `SetStaminaClamped`. Dengan nilai default, hasil satu langkah adalah `20 × 1 × 0.1 = 2` poin.
3. Buat fungsi `InitializeStaminaRegen`. Dari keluaran **Authority** pada **Switch Has Authority**, panggil `LoadStaminaRegenSettings`, set `bCanRegenStamina` ke **true**, dan `bRegenPaused` ke **false**. Lalu panggil **Set Timer by Function Name** dengan nama `RegenStaminaTick`, **Time** `0.1`, **Looping** aktif, dan **Max Once Per Frame** aktif. Simpan **Return Value** di `StaminaRegenTimer`.
4. Di **Event Graph**, panggil `InitializeStaminaRegen` di ujung jalur **Authority** pada **BeginPlay**, sesudah inisialisasi stat. Pada penyalinan graph dari M1, teruskan inisialisasi Stamina melalui `SetStaminaClamped(MaxStamina)` di posisi node **Set Stamina** sebelumnya. Sambungkan dispatcher awal HP langsung ke dispatcher awal Mana karena `OnRep_Stamina` menangani notifikasi Stamina.
5. Tambahkan **Event EndPlay** di Event Graph. Susun dua node **Clear and Invalidate Timer by Handle**. Isi masing-masing dengan `Get StaminaRegenTimer` dan `Get StaminaRegenDelayTimer`. Klik **Compile** dan **Ctrl + S**.

### 6. Coba seperti pemain

1. Buka level **Basic**, lalu klik **Play**. Fokuskan area permainan dan tekan **K** tiga kali. Angka harus turun **100 → 90 → 80 → 70**.
2. Tekan **K** lagi sebelum jeda selesai. Setelah pengurangan terakhir, bar menunggu sekitar **1 detik**, lalu mulai terisi sampai **100**. Tekan **O** untuk memastikan pengisian manual tetap berfungsi.
3. Untuk melihat perbedaan besar, ubah `Multiplier` pada baris **Default** di Data Table ke **0.5**, simpan, lalu ulangi Play. Kalau komponen memakai override, ubah nilai di **Details** komponen. Kembalikan ke **1.0** setelah tes.
4. Untuk co-op, buka dropdown di samping **Play**, pilih **Number of Players = 2** dan **Net Mode = Play As Listen Server**. Fokuskan jendela client dan tekan **K**. Bar client harus turun dan pulih. Bar milik host tetap penuh jika host belum memakai Stamina.

---

---

# Milestone 3 — Stamina Terhubung ke Dodge, Roll, dan Sprint (FIKIFOW TPS)

> **Milik pemilik proyek (bukan PR teman).** Prasyarat: **Milestone 2 selesai** (regen stamina).
> Status: konsumsi stamina untuk dodge pertama dan full sprint sudah dipasang. Biaya chain roll masih menunggu pemasangan.

> ## ✅ Ringkasan yang harus dikerjakan (setelah M2)
>
> 1. **M3.6-A** Tambah variabel biaya (`RollStaminaCost`, `SprintStaminaPerSecond`, `JumpStaminaCost`, `ChainRollCostMultiplier`).
> 2. **M3.6-B** Buat `TryConsumeStamina(Amount)` → Boolean di `BPAC_Stats`.
> 3. **M3.6-C** Potong stamina sebelum `StartRoll` dan di jalur yang benar-benar memulai `TryChainRoll`.
> 4. **M3.6-D** Full sprint: kirim status Hold ke server, cek gerak horizontal dan potong stamina lewat timer, lalu pulihkan lari biasa saat biaya berikutnya tidak cukup.
> 5. **M3.6-E** ⚠️ Pause regen selama roll/sprint (`bRegenPaused`).
> 6. **M3.6-F** ⏳ Regen delay setelah aksi berakhir.
> 7. **M3.6-G** (opsional) Feedback UI saat stamina kurang.
> 8. **M3.6-H** 🔍 Uji matriks → **M3.8** checklist.

## M3.1 Konsep Dasar  ℹ️ *baca saja*

Di Souls-like, stamina adalah "harga" setiap aksi:

```
stamina dipakai
  ├─ roll / dodge      → biaya tetap per roll
  ├─ chain roll        → biaya lagi (bisa diskon)
  ├─ full sprint       → biaya per detik ketika Hold aktif dan karakter bergerak
  └─ lompat (opsional) → biaya tetap
```

Aturannya:
- Aksi **ditolak** kalau stamina kurang.
- **Regen berhenti** selama roll atau full sprint yang aktif. Menahan Space saat diam tetap membiarkan regen mengikuti aturan M2.
- Server yang memotong stamina; client hanya mengirim niat.

Hasil akhir:
- Dari stamina 100, empat roll dengan biaya 25 menghabiskan bar. Roll kelima ditolak jika stamina belum pulih.
- Full sprint otomatis berhenti saat stamina kurang untuk potongan berikutnya. Jika arah masih ditahan, karakter kembali ke lari biasa.
- Stamina kembali setelah berhenti bergerak cepat.

## M3.2 Rumus & Nilai Awal  ℹ️ *baca saja*

| Aksi | Variabel | Default |
|---|---|---|
| Roll / dodge | `RollStaminaCost` | `25` |
| Chain roll | `RollStaminaCost × ChainRollCostMultiplier` | `1.0` (penuh) |
| Full sprint | `SprintStaminaPerSecond` | `12.0` per detik, atau `1.2` setiap `0.1` detik |
| Lompat | `JumpStaminaCost` | `10` |

Contoh dengan stamina 100:

| Aksi | Perhitungan | Hasil |
|---|---|---|
| 4× roll | 4 × 25 | habis di roll ke-4 |
| Sprint | 12/detik | ±8 detik |
| Sprint + 1 roll | 12 × 4 + 25 | mix |

> Angka ini **contoh awal**; tuning setelah terasa di PIE.

## M3.3 Alasan Pemilihan Node ("The Why")  ℹ️ *baca saja*

| Keputusan | Kenapa | Kalau pakai alternatif |
|---|---|---|
| **Potong stamina saat roll DIMULAI** (server) | Mencegah spam; server sudah memvalidasi roll | Potong saat selesai: pemain bisa spam karena belum terpotong |
| **`TryConsumeStamina` mengembalikan Boolean** | Satu fungsi dipakai roll, sprint, lompat | Cek `Stamina >= Cost` tersebar di banyak graph |
| **Biaya di `BPAC_Stats`**, bukan di karakter | Semua aturan stamina di satu tempat (lego) | Tersebar di `MrVictim_BP_C` |
| **`bRegenPaused`** | Regen otomatis berhenti saat aksi | Tanpa flag: mustahil menghentikan timer regen M2 |
| **Drain sprint lewat timer 0,1 s** | Tanpa `Event Tick`; konsisten M2 | Tick: boros dan melanggar aturan proyek |
| **Server RPC untuk sprint** | Client hanya niat; server memotong stamina | Client memotong sendiri: desync/curang |
| **Data-driven (variabel/DT)** | Mudah diubah untuk item/armor | Hardcode: tiap tuning harus buka graph |

## M3.4 Alur Logika (Flow)  ℹ️ *baca saja*

```
IA_Dodge (client)
  → SRV_RequestRoll (server)                       <- sudah ada
       ├─ TryConsumeStamina(RollCost)
       │     ├─ false → return (roll batal)
       │     └─ true  → Set bRegenPaused = true
       │                → StartRoll / TryChainRoll
       │                → (saat roll selesai) bRegenPaused = false
       │                → mulai regen delay (M2)

Sprint_IA (pemain lokal)
  → Triggered pertama setelah Hold → SRV_SetSprint(true)
  → Completed / Canceled → SRV_SetSprint(false)

SRV_SetSprint (server)
  → true  → simpan niat Hold dan nyalakan satu timer 0.1 s
  → false → StopSprint: bersihkan timer dan pulihkan mode gerak

DrainSprint (setiap 0.1 s selama Hold, server)
  → diam / walk / rolling → lepas state full sprint, tunggu gerak yang memenuhi syarat
  → bergerak dan memenuhi syarat → TryConsumeStamina(SprintStaminaPerSecond × 0.1)
      ├─ true  → aktifkan full sprint dan pause regen
      └─ false → StopSprint: lanjut lari biasa jika input arah masih ditahan
```

## M3.5 Catatan Performa Low-Spec  ℹ️ *baca saja*

- Timer sprint berjalan selama permintaan Hold aktif: hingga 10 pemeriksaan gerak sederhana per detik. Potongan stamina hanya terjadi ketika full sprint memenuhi syarat.
- Tanpa `Event Tick`.
- Satu fungsi `TryConsumeStamina` dipakai ulang → graph kecil.
- Tidak ada trace/array di loop drain.

## M3.6 Langkah Praktis  ✅ *kerjakan*

### A. ✅ Variabel biaya di `BPAC_Stats`

| Nama | Tipe | Default | Instance Editable |
|---|---|---|---|
| `RollStaminaCost` | Float | `25.0` | ✅ |
| `ChainRollCostMultiplier` | Float | `1.0` | ✅ |
| `SprintStaminaPerSecond` | Float | `12.0` | ✅ |
| `JumpStaminaCost` | Float | `10.0` | ✅ |

Simpan nilai balancing di **Data Table / Data Asset**. Kolom di atas menunjukkan nilai awal. Variabel di `BPAC_Stats` bisa menyimpan nilai yang dibaca dari aset data saat inisialisasi.

### B. ✅ Fungsi `TryConsumeStamina(Amount)` → Boolean

1. **Siapkan fungsi dan pin.** Buka `BPAC_Stats` → **My Blueprint → Functions → +**. Beri nama `TryConsumeStamina`. Pilih node ungu di awal fungsi. Di **Details → Inputs**, klik **+** dan buat `Amount` bertipe **Float**. Di **Outputs**, klik **+** dan buat `bSuccess` bertipe **Boolean**. Klik **Compile** supaya pin muncul. Biarkan **Pure** kosong karena fungsi ini mengubah stamina dan perlu pin exec putih.
2. **Cek server.** Buat `Switch Has Authority`. Sambungkan pin putih dari awal fungsi ke input putih node itu. `Remote` menuju **Return Node** dengan `bSuccess` kosong (`false`). Jika `Switch Has Authority` tidak muncul di graph komponen, gunakan **Get Owner → Has Authority** dengan output **Get Owner** sebagai `Target`, lalu sambungkan hasil Boolean ke **Condition** pada `Branch`. Jalur `True` setara dengan `Authority`.
3. **Buat node `Stamina >= Amount`.** Tarik variabel `Stamina` dari **My Blueprint → Variables** ke graph dan pilih **Get Stamina**. Tarik kabel dari pin Float hijau `Get Stamina`, lepaskan di area kosong, lalu ketik `>=`. Pilih **Greater Equal** (`>=`). Karena pencarian dimulai dari pin Float, node akan memakai tipe Float. Pastikan `Get Stamina` masuk ke **input atas (A)**. Tarik pin hijau `Amount` dari node ungu fungsi ke **input bawah (B)**. Node ini menghasilkan Boolean merah, dengan arti **saldo saat ini lebih besar atau sama dengan biaya**. `25 >= 25` menghasilkan `true`, sedangkan `24 >= 25` menghasilkan `false`.
4. **Pakai hasilnya untuk memilih jalur.** Tambahkan `Branch`. Sambungkan keluaran Boolean merah dari `>=` ke pin **Condition**. Pin putih dari jalur server masuk ke input exec `Branch` setelah validasi biaya pada langkah 5. Node `>=` mendapat data melalui pin hijau dan mengirim hasil lewat pin merah. Pin putih menentukan kapan `Branch` membaca hasil itu. Sambungkan exec `False` ke **Return Node** dengan `bSuccess` kosong.
5. **Periksa biaya negatif dan nol sebelum memeriksa saldo.** Pada jalur putih `Authority`, buat `Branch` dengan `Amount < 0` sebagai **Condition**. Untuk membuat pembandingnya, tarik pin hijau `Amount`, cari `<`, lalu isi input bawah dengan `0.0`. `True` menuju `Return` dengan `bSuccess = false`. Dari `False`, masuk ke `Branch` kedua dengan `Amount == 0.0`. Buat pembandingnya dari pin `Amount` dengan mencari `==` dan isi input bawah dengan `0.0`. `True` menuju `Return` dengan `bSuccess = true`, tanpa mengubah stamina. `False` masuk ke `Branch` untuk `Stamina >= Amount` dari langkah 4.
6. **Potong biaya di jalur saldo cukup.** Dari exec `True` pada `Branch (Stamina >= Amount)`, panggil `AddStamina`. Buat node **Subtract** (`-`) bertipe Float dengan input atas `0.0` dan input bawah `Amount`. Sambungkan hasil `0.0 - Amount` ke parameter `Amount` pada node panggilan `AddStamina`. Sambungkan exec keluar `AddStamina` ke **Return Node** dengan `bSuccess` dicentang. Di M2, `AddStamina` sudah membatasi nilai, menjalankan jalur RepNotify untuk HUD, dan memulai ulang jeda regen.
7. **Pasang hasil fungsi di karakter.** Di `MrVictim_BP_C`, pin putih dari node panggilan `TryConsumeStamina` masuk ke `Branch`. Pin merah `bSuccess` masuk ke **Condition** pada `Branch` yang sama. Hanya keluaran putih `True` yang melanjutkan ke aksi dodge atau roll.

```
TryConsumeStamina (Amount)
  → Switch Has Authority
      Authority:
        → Branch (Amount < 0)
            True  → Return (bSuccess = false)
            False → Branch (Amount == 0)
                True  → Return (bSuccess = true)
                False → Branch (Stamina >= Amount)
                    True  → AddStamina(0 - Amount) → Return (bSuccess = true)
                    False → Return (bSuccess = false)
      Remote:
        → Return (bSuccess = false)
```

Untuk membuat beberapa jalur keluar, klik kanan di area kosong fungsi dan pilih **Add Return Node**. Beri satu Return dengan `bSuccess = true` untuk aksi yang diterima dan satu Return dengan `bSuccess = false` untuk aksi yang ditolak. Cabang yang punya hasil sama boleh masuk ke Return yang sama.

### C. Potong stamina di dodge, roll, dan chain roll

**Status manual.** `SRV_RequestRoll` sudah tercatat dibuat sebagai `Run on Server`, `Reliable`, dengan input `bMoving` bertipe Boolean. Buka **Content Drawer → `MrVictim_BP_C` → Event Graph**, lalu cari `SRV_RequestRoll` dengan **Ctrl + F**. Pilih node deklarasi **Custom Event** dan cek **Details → Replicates**. Di upstream, cari `Dodge_IA` untuk menemukan event input yang mengirim permintaan tersebut. Rujukan graph jaringan ada di [Pembelajaran Sistem TPS Soulslike Multiplayer Fix](Pembelajaran%20Sistem%20TPS%20Soulslike%20Multiplayer%20Fix.md), bagian D.2–D.4.

1. **Siapkan biaya dari data.** Pakai aset data biaya yang sudah ada jika tersedia. Jika belum, buat `S_DodgeStaminaSettings` dengan dua Float, `RollStaminaCost` dan `ChainRollCostMultiplier`. Buat `DT_DodgeStaminaSettings` dengan baris `Default` berisi `25.0` dan `1.0`. Pada `BPAC_Stats`, baca baris ini saat inisialisasi di server lalu simpan kedua nilai untuk digunakan oleh karakter.
2. **Dodge atau roll pertama.** Dari panel **Components**, tarik `BPAC_Stats` ke graph sebagai **Get**. Pakai output komponen sebagai **Target** `TryConsumeStamina` dan ambil `RollStaminaCost` dari komponen yang sama. Di jalur `IsRolling = false`, letakkan panggilan ini setelah validasi aksi yang sudah ada, tepat sebelum `StartRoll` atau jalur montage pertama. Sambungkan `bSuccess` ke **Condition** pada `Branch` dan sambungkan pin exec `True` ke awal aksi yang sudah ada. Cabang `False` berhenti di situ. Biaya `25` berlaku untuk dodge diam dan roll bergerak sesuai tabel M3.2.
3. **Chain roll.** Cari `TryChainRoll` di `MrVictim_BP_C`. Setelah gerbang yang sudah ada menyetujui chain, panggil `TryConsumeStamina` dengan `RollStaminaCost × ChainRollCostMultiplier`, sebelum montage chain dan `Launch Character`. Jika berhasil, lanjutkan rangkaian lama. Jika gagal, kosongkan `bRollQueued` dan biarkan roll aktif menyelesaikan `FinishRoll`. Jalur input awal boleh mengisi `bRollQueued`. Anim Notify juga bisa mencapai `TryChainRoll`, sehingga titik ini menangani kedua jalur chain.
4. **Jeda regen.** Saat aksi pertama benar-benar dimulai di server, set `bRegenPaused` pada `BPAC_Stats` ke `true`. Chain yang diterima meneruskan pause. Di jalur `FinishRoll` yang benar-benar mengakhiri roll, set kembali ke `false` dan panggil `RestartStaminaRegenDelay`. Saat sprint nanti dipasang, hitung pause dari apakah roll atau sprint masih aktif.
5. **Compile dan uji.** Di level `Basic`, dodge dari stamina `100` harus menghasilkan `75`. Coba dodge dengan stamina di bawah `25` selama jeda regen dan pastikan aksi ditolak. Antrekan satu chain dan cek hanya satu potongan tambahan saat chain mulai. Ulangi sebagai client di PIE Host + Client. Cek satu kali pembaruan HUD untuk setiap potongan dan pastikan stamina karakter host tidak berkurang.

```
SRV_RequestRoll (bMoving)
  → Jalur aksi pertama yang lolos validasi
  → TryConsumeStamina(RollStaminaCost)
  → Branch bSuccess
      True → Set bRegenPaused = true → lanjut ke aksi pertama

TryChainRoll (server)
  → Gerbang chain yang sudah ada
  → TryConsumeStamina(RollStaminaCost × ChainRollCostMultiplier)
  → Branch bSuccess
      True  → lanjut ke montage dan launch chain
      False → Set bRollQueued = false
```

### D. Pemasangan manual full sprint dengan drain stamina

Full sprint memakai akselerasi dan pengereman **Character Movement** yang sudah ada. `Max Walk Speed` menetapkan batas kecepatan. Saat timer melihat gerak horizontal, pembayaran pertama bisa dilakukan ketika karakter masih berakselerasi. Saat menahan Space dalam keadaan diam atau tertahan dinding, stamina tetap mengikuti aturan regen M2. Lari biasa dengan WASD tidak dikenakan biaya. Satu Hold menghasilkan satu permintaan mulai dan satu permintaan berhenti, dengan satu timer aktif di server.

#### D.1 Temukan input dan jalur kecepatan yang sudah dipakai

1. Buka **Content Drawer → Content → Systems → FIKIFOW_TPS_Soulslike → KarakterLokal → `MrVictim_BP_C`**. Klik tab **EventGraph**, tekan **Ctrl + F**, dan cari `IA_Sprint`. Pada branch lain namanya bisa `Sprint_IA`. Buka hasil yang mengarah ke node **Enhanced Input Action** merah.
2. Ikuti kabel **Triggered** dan **Completed**. Kenali `Set Max Walk Speed`, `Set IsSprinting`, dan perubahan play rate. Cek juga jalur `IA_Walk` yang mengubah kecepatan. Gunakan angka dan kondisi pada graph aktif ketika memindahkan jalur ini. Panduan lama mencatat beberapa angka selama tuning.
3. Di panel **My Blueprint → Variables**, pilih `IsSprinting` yang sudah ada. Variabel ini akan menjadi status full sprint yang diset server. `IsWalking` masih dipakai untuk mode jalan dan `IsRolling` untuk memeriksa apakah karakter sedang roll.

#### D.2 Siapkan biaya per detik di komponen stat

1. Kembali ke **Content → Systems → StatSystem_PR → Data**. Buka `S_DodgeStaminaSettings`, tambahkan field Float **`SprintStaminaPerSecond`**, lalu simpan. Buka `DT_DodgeStaminaSettings`, pilih baris **`Default`**, isi kolom baru dengan **`12.0`**, dan simpan.
2. Buka `BPAC_Stats`. Buat variabel Float **`SprintStaminaPerSecond`** dan Boolean **`bSprintSettingsLoaded`** dengan default `false`. Di `LoadDodgeStaminaSettings`, ambil pin hijau `Out Row Sprint Stamina Per Second` dari `Get Data Table Row`. Jika pin baru belum terlihat, gabungkan pin `Out Row` lalu pecah kembali dengan **Split Struct Pin**.
3. Di jalur putih **Row Found**, sambungkan setelah `Set RollStaminaCost` → **Set SprintStaminaPerSecond** → **Set bSprintSettingsLoaded (true)**. Sambungkan output hijau dari tabel ke nilai pada `Set SprintStaminaPerSecond`. Pada **Row Not Found**, set `bSprintSettingsLoaded` ke `false`. Variabel ini membedakan pengaturan yang gagal dimuat dari biaya `0.0` yang sengaja dipakai untuk uji. Panggilan loader sudah berada di jalur inisialisasi server sesudah `InitializeStaminaRegen`.

#### D.3 Kirim niat Hold dari input ke server

1. Di `MrVictim_BP_C → My Blueprint → Variables`, buat Boolean **`bSprintRequestSent`** untuk input lokal, Boolean **`bWantsSprint`** untuk niat yang diterima server, dan **`SprintDrainTimer`** bertipe **Timer Handle**.
2. Pada ruang kosong **EventGraph**, klik kanan → **Add Custom Event**, beri nama **`SRV_SetSprint`**. Pilih node merah, buka **Details**, set **Replicates → Run on Server**, centang **Reliable**, dan tambahkan input Boolean **`bWantSprint`**.
3. Dari **Triggered** pada `Sprint_IA`, sambungkan `Is Locally Controlled` dan cek `bSprintRequestSent == false`. Jika lolos, set `bSprintRequestSent = true` → panggil `SRV_SetSprint(true)`. Gunakan **Triggered** sebagai tanda Hold sudah terpenuhi. Satu flag lokal mencegah RPC dikirim berulang saat tombol ditahan.
4. Sambungkan **Completed** dan **Canceled** ke jalur berhenti yang sama. Jika `bSprintRequestSent` benar, set ke `false` → panggil `SRV_SetSprint(false)`. Server juga punya jalur berhenti saat stamina kurang. Pada jalur habis itu, flag lokal tetap aktif sampai tombol dilepas supaya Hold yang sama tidak otomatis memulai sprint lagi setelah regen.

#### D.4 Buat timer dan pengecekan gerak di server

1. Buat fungsi **`DrainSprint`** dan **`StopSprint`** di `MrVictim_BP_C → My Blueprint → Functions**. Di `SRV_SetSprint`, sambungkan `bWantSprint` ke **Condition** pada `Branch`. Pada **True**, lanjutkan hanya jika `bWantsSprint` masih `false`, referensi `BPAC_Stats` valid, dan `bSprintSettingsLoaded` benar. Set `bWantsSprint = true` → **Set Timer by Function Name** dengan nama `DrainSprint`, **Time `0.1`**, **Looping** dan **Max Once Per Frame** dicentang. Simpan **Return Value** ke `SprintDrainTimer`. Cabang **False** memanggil `StopSprint`.
2. Di `DrainSprint`, cek **Authority** dan `bWantsSprint`. Untuk kecepatan horizontal, buat **Get Velocity → Vector Length XY**. Bandingkan hasil Float dengan ambang diam yang sudah dipakai TPS, yaitu **`> 10` cm/detik** pada pemeriksaan gerak dodge. Gunakan ambang ini bersama `NOT IsWalking` dan `NOT IsRolling` sebagai **Condition** pada `Branch` kelayakan sprint.
3. Jika kelayakan **False**, turunkan `IsSprinting` ke `false` hanya jika sebelumnya aktif, lalu jalankan pembaruan pause pada M3.6-E. Biarkan timer berjalan selama Hold agar karakter bisa mulai full sprint ketika bergerak lagi. Jika **True**, ambil `SprintStaminaPerSecond` dari `BPAC_Stats`, kalikan dengan **`0.1`**, dan sambungkan hasilnya ke pin **Amount** pada `TryConsumeStamina` dengan `BPAC_Stats` sebagai **Target**. Sambungkan **Success** ke `Branch`. Pada **True**, set `IsSprinting = true` jika sebelumnya `false`, lalu perbarui pause. Pada **False**, panggil `StopSprint`. Pembayaran terjadi di timer, termasuk pembayaran pertama saat gerak terdeteksi.
4. Di `StopSprint` jalur server, set `bWantsSprint = false` → **Clear and Invalidate Timer by Handle** (`SprintDrainTimer`). Jika `IsSprinting` masih aktif, set ke `false` → perbarui pause. Saat **EndPlay**, bersihkan `SprintDrainTimer` supaya tidak ikut ke sesi berikutnya.

#### D.5 Sambungkan status server ke kecepatan dan tampilan

1. `IsSprinting` dan `IsWalking` memakai **RepNotify**. Di `ApplyLocomotionSpeed`, pakai **Get Character Movement → Set Max Walk Speed**. Jika `IsSprinting` benar, pilih **700 cm/detik**. Jika `IsWalking` benar, pilih **110 cm/detik**. Untuk lari biasa pilih **450 cm/detik**. `OnRep_IsSprinting` dan `OnRep_IsWalking` memanggil fungsi yang sama agar perubahan mode diterapkan juga saat server menghentikan sprint ketika pemilik karakter masih menahan tombol.
2. `OnRep_IsSprinting` mengubah `LocomotionPlayRate` memakai nilai yang sudah ada. Jarak kamera mengikuti **SpringArm → Target Arm Length** saat lari biasa maupun full sprint. Saat memindahkan graph lama, lepas jalur sprint yang menyetel `ArmLengthTarget` dan memanggil timer `UpdateArmLength`. Di `MrVictim_BP_C → Components → SpringArm → Details`, matikan **Enable Camera Lag** agar kamera mengikuti posisi karakter tanpa tertinggal saat berakselerasi. **Enable Camera Rotation Lag** dan **Do Collision Test** tetap aktif. Event sprint lokal mengirim status Hold dan jalur `Completed`/`Canceled` memakai `ReleaseSprintInput`.
3. `IA_Walk.Started` memanggil `SRV_SetWalkMode(true)`. `Completed` dan `Canceled` mengirim `false`. Dengan begitu, pemeriksaan `IsWalking` saat `DrainSprint` berjalan membaca status server yang sama dengan status pada client. Compile dan pakai breakpoint di `OnRep_IsSprinting` bila perlu untuk memeriksa penerapan kecepatan di server dan client pemilik.

### E. Pause regen saat aksi berlangsung

Di `MrVictim_BP_C`, buat fungsi **`RefreshStaminaRegenPause`** untuk jalur server. Hitung **`IsRolling OR IsSprinting`** dan gunakan hasilnya untuk memperbarui `bRegenPaused` pada komponen `BPAC_Stats`. Panggil setelah perubahan state roll dan setelah perubahan `IsSprinting` yang sah di server. `RegenStaminaTick` dari M2 sudah memeriksa flag ini. Jika roll masih jalan saat sprint berhenti, OR tetap benar dan regen tetap pause. Hold saat diam membuat `IsSprinting` tetap `false`.

### F. Mulai ulang jeda saat aksi terakhir selesai

Di `RefreshStaminaRegenPause`, simpan dahulu nilai lama `bRegenPaused`, lalu set nilai baru dari OR. Panggil **`RestartStaminaRegenDelay`** yang sudah ada di `BPAC_Stats` hanya pada transisi **`true → false`**. Dengan pola ini, melepas Space saat diam tidak memulai jeda baru. Saat gerak sprint berhenti, timer intent tetap boleh berjalan jika Hold masih aktif, tetapi pause dilepas dan jeda dimulai dari akhir sprint tersebut. Pada default M2, regen bisa mulai lagi sekitar satu detik setelah aksi terakhir selesai.

### G. 🧩 Feedback UI (opsional)

- Saat `TryConsumeStamina` gagal: kedipkan bar stamina (mis. set warna merah 0,1 detik lalu kembali).
- Bisa lewat dispatcher baru `OnStaminaInsufficient` → `WBP_PlayerHUD` → `WBP_StatBar`.

### H. 🔍 Uji matriks

| Uji | Harapan |
|---|---|
| Roll dari 100 tanpa regen di antaranya | `100 → 75 → 50 → 25 → 0`. Roll kelima ditolak jika stamina belum pulih |
| Roll saat stamina < biaya | roll **tidak terjadi** |
| Chain roll | stamina terpotong lagi (atau diskon jika multiplier < 1) |
| Diam sambil menahan Space | kecepatan tetap nol, stamina tidak berkurang, regen M2 tetap berjalan sesuai jedanya |
| Jalan atau lari biasa dengan WASD | stamina tidak terpotong |
| Mulai WASD sambil menahan Space | karakter berakselerasi lewat Character Movement; setelah server mendeteksi gerak, stamina turun `1.2` tiap `0.1` detik |
| Berhenti bergerak atau tertahan dinding saat Hold | drain berhenti dan regen kembali setelah jeda; bergerak lagi boleh memulai sprint jika saldo cukup |
| Stamina kurang dari biaya berikutnya saat Hold | full sprint berhenti dan WASD tetap menghasilkan lari biasa; full sprint baru bisa diminta lagi setelah Space dilepas dan ditahan ulang |
| Lepas Space setelah sprint | kecepatan kembali sesuai mode walk atau lari biasa, dan regen mulai setelah jeda M2 |
| Mulai dan akhiri full sprint di area terbuka | jarak kamera ke pivot tetap sama saat idle, lari biasa, dan full sprint |
| Roll lalu diam | regen setelah delay |
| 2 pemain | stamina tiap pemain terpisah; host & client melihat nilai sama |
| Set `SprintStaminaPerSecond = 0` | sprint tidak menghabiskan stamina (untuk uji) |
| Set `RollStaminaCost = 0` | roll tanpa batas (untuk uji) |

## M3.7 Troubleshooting  🔍 *pakai kalau ada error*

| Gejala | Penyebab | Solusi |
|---|---|---|
| Roll tidak pernah terpotong | `TryConsumeStamina` tidak dipanggil di server | Panggil di `SRV_RequestRoll` |
| Roll tetap bisa saat stamina 0 | Pemotongan di client / tidak cek hasil | Cek `bSuccess` sebelum `StartRoll` |
| Stamina client beda dengan host | Nilai diubah di client | `TryConsumeStamina` hanya di server |
| Sprint tidak berhenti saat stamina kurang | `DrainSprint` tidak memakai `Success`, atau jalur lama menimpa kecepatan | Cek `Success = false → StopSprint` dan `OnRep_IsSprinting` |
| Stamina turun saat diam | timer memotong sebelum cek `Vector Length XY` | Sambungkan konsumsi ke cabang yang lolos syarat gerak |
| Regen tidak kembali setelah sprint | status `IsSprinting` atau pause masih aktif | Cek `RefreshStaminaRegenPause`, lalu transisi `true → false` di `bRegenPaused` |
| Stamina turun dobel saat chain | Biaya dipotong di dua tempat | Potong sekali per roll |
| Sprint drain terlalu cepat | Lupa × 0.1 (per 0,1 s) | `PerSecond × 0.1` |
| Bar tidak update | RepNotify atau binding HUD belum tersambung | Cek `OnRep_Stamina → OnStaminaChanged` dan binding di HUD |

## M3.8 Checklist Definition of Done (Milestone 3)  🔍 *cek di akhir*

- [ ] Variabel biaya roll/sprint/jump ada dan bisa diatur.
- [x] `TryConsumeStamina` ada, server-only, mengembalikan Boolean.
- [ ] Roll dan chain memotong stamina di server dan batal jika kurang.
- [x] Full sprint memakai satu RPC mulai/berhenti per Hold dan satu drain timer 0,1 s di server.
- [x] Diam, walk, dan lari biasa tidak memakai stamina dalam uji PIE. Full sprint memotong `1.2` per putaran dengan default `12.0`.
- [x] Full sprint berhenti saat biaya berikutnya tidak cukup; server dan client kembali ke kecepatan 450 cm/detik meski Space masih ditahan.
- [x] `bRegenPaused` mengikuti `IsRolling OR IsSprinting` dan lepas setelah aksi terakhir selesai.
- [x] Regen delay berjalan setelah aksi.
- [x] Tidak ada `Event Tick` baru.
- [x] Uji 2 pemain untuk sprint dan dodge pertama: stamina tiap pemain terpisah dan tersinkron.
- [ ] Ukur performa 30 FPS pada perangkat target i5-3470 / GT 640.
- [ ] Dokumentasi diperbarui setelah nilai tuning berubah.

> ℹ️ Setelah M3 lulus, baru masuk ke Milestone 4 (combat) yang juga memakai stamina untuk serangan.

## Catatan Perubahan

- 2026-12-31 — Memasang regen stamina, biaya dodge pertama, drain full sprint, dan kamera tetap pada `HP_MN_STA_Bleeding`. `BPAC_Stats` mereplikasi stamina dan menerima permintaan debug melalui `SRV_AddStamina`. PIE satu pemain dan Host + Client pada `Basic`, 1280×720, memeriksa pengurangan 25 saat dodge, pemulihan stamina setelah jeda sprint, dan sinkronisasi kecepatan serta stamina client.

- 2026-12-31 — Melepas perubahan `ArmLengthTarget` dan timer `UpdateArmLength` dari `OnRep_IsSprinting` serta mematikan `Enable Camera Lag` pada SpringArm. `Target Arm Length` memakai nilai dasar `200` cm. Uji posisi kamera dilakukan di area terbuka karena collision SpringArm dapat memendekkan jarak dekat dinding.
- 2026-12-31 — Menyelesaikan wiring full sprint pada `MrVictim_BP_C`, dari Enhanced Input Hold hingga timer server, state RepNotify, pemulihan kecepatan, dan jeda regen. PIE `Basic` satu pemain (1280×720) pada branch PR memeriksa idle sambil Hold, lari biasa, konsumsi `1,2` per langkah, regen setelah pelepasan, biaya dodge pertama `25`, dan berhenti pada sisa `0,6` ketika Space masih ditahan. PIE Host + Client pada branch PR mengonfirmasi walk 110 cm/detik, full sprint 700 cm/detik, dan kembali ke 450 cm/detik saat stamina client kurang; nilai client sesuai dengan server dan stamina host tetap 100.
- 2026-12-30 — Memperinci pemasangan manual full sprint dengan drain berbasis gerak horizontal, satu timer server per Hold, status gerak yang direplikasi, dan tes idle, lari biasa, dinding, serta stamina kurang. Status panduan, belum diuji PIE.
- 2026-12-30 — Memperinci pemasangan pin Float, pembanding `>=`, `Branch`, dan `Return Node` pada fungsi `TryConsumeStamina`.
- 2026-12-30 — Menambahkan panduan manual konsumsi stamina untuk dodge, roll, dan chain roll. Panduan memakai `SRV_RequestRoll` yang tercatat, jalur pengubahan stamina M2, dan satu titik potong untuk chain. Status implementasi M3 tetap menunggu pemasangan dan uji PIE.
- 2026-12-27 — Menambahkan panduan manual M2 yang menjelaskan kepanjangan aset, perannya di game, lokasi panel Unreal, dan sambungan node dari Data Table hingga uji co-op.
- 2026-12-27 — Implementasi M2 di `BPAC_Stats` dengan `DT_StaminaRegen` dan `S_StaminaRegenSettings`. Regen, batas, jeda ulang, dan sinkronisasi HUD diuji di PIE. Pengaturan buff sementara dan integrasi konsumsi stamina aksi tetap menunggu Milestone 3.

- 2026-12-21 — Membuat dokumentasi `v2` setelah investigasi error `EnhancedInputAction None` akibat `MrVictim_BP_C.uasset` tertimpa saat cherry-pick. Merancang ulang arsitektur agar `BPAC_Stats` bersifat *self-contained* (HUD + `IMC_StatDebug` + `RepNotify` + `Run on Server` RPC untuk `FIKIFOW_OnlineCoop_SoulsLike`) sehingga `MrVictim_BP_C` hanya perlu memasang komponennya saja.
- 2026-12-21 — Implementasi via Unreal MCP: `BPAC_Stats` dibuat `Component Replicates`, `Health`/`Stamina`/`Mana` → `RepNotify` dengan `OnRep_*` memanggil dispatcher, ditambah `SRV_AddHealth`/`SRV_AddStamina`/`SRV_AddMana` (`Run on Server`, Reliable), `StatHUDRef`, dan `EnsureStatHUD` (guard `Is Locally Controlled`, create `WBP_PlayerHUD` + set `StatsRef`, `Add to Viewport`, daftarkan `IMC_StatDebug` prioritas 1, retry timer 0,1 s bila controller belum siap). `MrVictim_BP_C` hanya ditambah komponen `BPAC_Stats`. Debug U/O/P/J/K/L dipasang di `OnlineCoop_B_PC_From_SoulsTPS_class` (memanggil `SRV_Add*`) karena `IMC_StatDebug` masih kosong. Semua compile bersih dan disimpan.
- 2026-12-21 — Menambahkan **Milestone 2 (Stamina Regeneration)** ke dokumen: konsep ember bocor, rumus regen, contoh skala, alasan node, alur timer/delay/multiplier, catatan performa, langkah praktis variabel + fungsi (`SetStaminaClamped`, `RegenStaminaTick`, `EnableStaminaRegen`, `SetStaminaRegenMultiplier`, opsional buff sementara & `bRegenPaused`), uji manual, troubleshooting, dan checklist DoD. Ditambahkan juga pengingat **Milestone 3** (dodge/roll/sprint di FIKIFOW TPS) yang belum dikerjakan.
- 2026-12-21 — Menambahkan **CARA MEMBACA DOKUMEN INI** (legend ✅/🔍/ℹ️/🧩/⚠️/⛔) dan **Peta Milestone** (M1 selesai, M2 dikerjakan, M3 ditunda) agar jelas bagian mana yang harus dikerjakan. Menambahkan ringkasan TODO di awal Milestone 2 dan menandai setiap bagian (ℹ️ baca saja, ✅ kerjakan, ⚠️ ubah, 🔍 cek) termasuk sub-langkah A–H.
- 2026-12-22 — Menulis **Milestone 3** (stamina ke dodge/roll/sprint): biaya aksi, `TryConsumeStamina`, potong stamina di `SRV_RequestRoll`, sprint server-authoritative + drain timer, pause regen, delay, feedback opsional, matriks uji, troubleshooting, dan DoD. Status M3 di peta milestone diperbarui; implementasi belum dikerjakan.
