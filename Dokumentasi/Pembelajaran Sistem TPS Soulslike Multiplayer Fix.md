# Pembelajaran Sistem TPS Soulslike Multiplayer Fix

> **Menyiapkan `FIKIFOW_TPS_Soulslike` agar aman untuk Online Co-op (LAN/Radmin, 100% Blueprint).**
> Proyek: *EpicOfMrVictim* · UE 5.9 · Target 30 FPS di GT 640 / i5-3470 / RAM 8 GB.
> Folder sistem: `/Game/Systems/FIKIFOW_TPS_Soulslike/`
> Dokumen terkait: `Pembelajaran Sistem Third Person.md`, `Pembelajaran Sistem Dodge Roll.md`,
> `Pembelajaran Sistem Online Coop SoulsLike.md`.
> Status: **PANDUAN PERBAIKAN** — dikerjakan sendiri di editor, bertahap.

---

## Jawaban Singkat

1. **Kapan memperbaiki TPS?** Sekarang, sebelum lanjut ke langkah co-op **2.8** (`BP_Coop_PlayerController`), karena 2.8 adalah **child** dari `FIKIFOW_TPS_Souls_BP_PC`. Bug di induk akan diwarisi anak.
2. **Apakah harus menyelesaikan semua sistem TPS dulu?** Tidak. Cukup **bagian jaringan (net)**-nya: input, kamera, lompat, dan dodge roll.
3. **Apakah perlu menulis ulang semuanya?** Tidak. Sebagian besar logika yang sudah ada **dipakai ulang**; yang berubah adalah **di mesin mana** logika itu dijalankan.
4. **Prinsip satu kalimat:** *client mengirim niat, server memutuskan hasil, semua mesin hanya menampilkan.*
5. **Yang tidak perlu disentuh:** SFX footstep (`Footsteps_ANotify`), `DebugPrinter_BP_A`, tuning `CharacterMovement`, dan pengaturan `SpringArm` (selain menonaktifkannya di pawn remote).

---

## Cara Membaca Dokumen Ini

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah yang harus dikerjakan berurutan |
| 🔍 **CEK** | Verifikasi hasil sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja |
| ⚠️ **HATI-HATI** | Jebakan yang sering terjadi |
| 🧩 **OPSIONAL** | Boleh dilewati dulu |

---

## 0. Ringkasan

### 0.1 Masalah yang diselesaikan

Gejala yang kamu lihat saat 2+ pemain masuk: **dodge dan lompat tidak sinkron** antar layar. Gejala ini bukan satu bug, melainkan beberapa penyebab yang menumpuk:

| Gejala | Penyebab paling mungkin |
|---|---|
| Roll pemain lain tidak terlihat | Montage diputar hanya di mesin pemain itu |
| Karakter pemain lain meluncur/teleport saat roll | `Launch Character` dan nilai rem (`GroundFriction`) hanya diubah di client |
| Roll kedua tidak bisa di-chain di layar lain | `bCanChain`, `bRollQueued`, dan timer hanya hidup di satu mesin |
| Input terasa "dobel" / gerakan ganjil | Mapping Context didaftarkan berkali-kali ke pemain lokal yang sama |
| Kamera/lampu terasa berat saat banyak pemain | SpringArm & kamera tetap aktif di pawn remote |
| Semua karakter bereaksi pada satu input | `Auto Possess Player` tidak `Disabled`, atau input dipasang di luar cek lokal |

### 0.2 Keputusan urutan kerja

```
(sekarang)
  Fase A  Input & kamera aman          <- wajib dulu
  Fase B  Shadow pawn remote off      <- performa
  Fase C  Lompat                      <- cek & rapikan
  Fase D  Dodge roll server-side      <- inti
  Fase E  7 PlayerStart + uji PIE 2 pemain
  Fase F  Baru lanjut co-op 2.8 -> 2.13
```

Alasan detail: **Fase A–D mengubah perilaku jaringan karakter**. Kalau kamu melanjutkan co-op (ready gate, scaling HP, gate boss) sebelum karakter stabil di 2 pemain, setiap bug nanti punya dua kemungkinan asal dan jauh lebih sulit dilacak.

### 0.3 Peta aset yang disentuh

| Aset | Path | Peran di dokumen ini |
|---|---|---|
| `MrVictim_BP_C` | `Content/Systems/FIKIFOW_TPS_Soulslike/KarakterLokal/` | Input, kamera, roll, lompat |
| `FIKIFOW_TPS_Souls_BP_PC` | `Content/Systems/FIKIFOW_TPS_Soulslike/` | Pengecekan `Is Local Controller` |
| `FIKIFOW_TPS_Souls_BP_GM` | `Content/Systems/FIKIFOW_TPS_Soulslike/` | Default Pawn / PlayerController |
| `IMC_Default`, `IA_Dodge`, `IA_Jump` | `Content/Systems/FIKIFOW_TPS_Soulslike/InputActions/` | Input |
| `Anim_Player_Rolling_AM` | `.../3DeeAnimations/FIKIFOW_Souls_Locomotions/` | Montage roll |
| `Anim_Player_Rolling_ANotify` | `.../3DeeAnimations/FIKIFOW_Souls_Locomotions/` | Notify frame 26 |
| `Levels/Basic` | `Content/Levels/` | Tempat uji PIE |

---

## 1. Konsep Dasar

### 1.1 Multiplayer = satu dunia, banyak salinan

Setiap mesin menjalankan salinan dunia yang sama. Server (PC host) memegang kebenaran; client hanya menampilkan dan mengirim niat pemain.

```
            ┌───────────────────────────┐
            │ SERVER (PC host)          │
            │ posisi, HP, state roll    │
            └────────────┬──────────────┘
                replikasi│  ◄── niat (input/RPC)
      ┌──────────────────┼──────────────────┐
      ▼                  ▼                  ▼
  CLIENT host        CLIENT teman 1     CLIENT teman 2
  (listen server)    (guest)            (guest)
```

Penting untuk pemula: **client tidak "punya" karakter pemain lain**. Yang terlihat di layar temanmu adalah *salinan tampilan* (simulated proxy) dari karakter yang sebenarnya diputuskan server.

### 1.2 Tiga peran actor (hafalkan tabel ini)

| Peran | Di mesin mana | `Has Authority` | `Is Locally Controlled` | Contoh |
|---|---|---|---|---|
| **Authority** | Server | ✅ true | hanya pawn host: true | pawn host saat 2 pemain |
| **Autonomous Proxy** | Client pemilik pawn | ❌ false | ✅ true | pawn milik guest di PC guest |
| **Simulated Proxy** | Client lain | ❌ false | ❌ false | pawn host dilihat dari PC guest |

Konsekuensi:
- `Switch Has Authority` → **hanya** jalur gameplay yang mengubah nilai (HP, rem roll, launch, timer).
- `Is Locally Controlled` → **hanya** untuk input, kamera, dan hal yang berhubungan dengan pemain di mesin itu.
- Pawn remote **tidak punya Controller** di client lain. Jadi jangan mengandalkan `Get Controller` di sana.

### 1.3 Apa yang sudah otomatis, apa yang harus dibuat

| Kebutuhan | Otomatis? | Catatan |
|---|---|---|
| Posisi & gerak (`Add Movement Input`) | ✅ | `CharacterMovement` mengirim *saved move* ke server |
| Lompat (fisika) | ✅ | Flag lompat ikut di *saved move* |
| Animasi jalan/idle/lompat | ✅ | Anim Blueprint dihitung lokal di tiap mesin |
| Melihat pemain lain | ✅ | Asal pawn direplikasi |
| Spawn pawn tiap pemain | ✅ | Dari `Default Pawn Class` |
| **Montage roll terlihat semua orang** | ❌ | Harus eksplisit (Multicast) |
| **`Launch Character` roll** | ❌ | Harus di server |
| **Nilai rem saat roll** | ❌ | Harus di server |
| **State roll (`IsRolling`, buffer, chain)** | ❌ | Harus server-authoritative |
| **Kamera pawn remote** | ❌ | Harus dinonaktifkan manual |
| Menu sesi / ready gate | ❌ | Sistem co-op terpisah |

### 1.4 Tiga jenis RPC (cara client & server berbicara)

| Jenis | Dipanggil dari | Dieksekusi di | Dipakai untuk |
|---|---|---|---|
| **Run on Server** (Server RPC) | Client pemilik actor | Server saja | Niat pemain: minta roll, minta serang, minta siap |
| **Net Multicast** | Server | Server + semua client | Efek yang harus terlihat semua: montage, VFX, suara, gate terbuka |
| **Run on Owning Client** | Server | Client pemilik actor saja | UI, kamera shake, pesan pribadi |

Aturan praktis:
- **Jangan** multicast untuk mengubah HP atau stamina (server saja).
- **Jangan** memakai Server RPC untuk efek kosmetik (mahal, tidak perlu).
- RPC hanya jalan kalau **actor-nya direplikasi dan dimiliki** oleh pemanggil. Pawn pemain dimiliki `PlayerController` → aman. `PlayerState` **tidak punya owning connection** → jangan taruh RPC di sana.

### 1.5 Variabel: replikasi atau lokal?

| Data | Replikasi? | Alasan |
|---|---|---|
| `IsRolling` | ✅ `Replicated` | State publik; nanti dipakai UI/anim |
| `bCanChain` | ❌ lokal (server) | Hanya untuk keputusan server |
| `bRollQueued` | ❌ lokal (server) | Buffer input diputuskan server |
| `LastLaunchVelocity` | ❌ lokal (server) | Data perhitungan server |
| `RollTimerHandle` | ❌ lokal (server) | Timer tidak direplikasi |
| `LastFootstepSurfaceDebug` | ❌ | Kosmetik |
| `bReady` (co-op) | ✅ | Ada di `PlayerState`, bukan pawn |

ℹ️ **Timer tidak direplikasi.** Kalau timer dipasang di client, server tidak tahu apa-apa. Pasang timer di server, lalu replikasikan *hasilnya* (mis. `IsRolling`).

### 1.6 Kenapa dodge & lompat "tidak sinkron" (bedah gejala)

```
YANG TERJADI SEKARANG (logika single-player tetap dipakai di multiplayer)

IA_Dodge (ditekan di client guest)
  └─ IsRolling? ──► StartRoll
        ├─ Play Anim Montage        → hanya di layar guest
        ├─ Launch Character         → hanya di guest (server mengoreksi)
        ├─ GroundFriction = 0       → hanya di guest
        └─ Set Timer FinishRoll     → hanya di guest

HASIL: guest melihat roll; host & pemain lain melihat karakter meluncur/teleport.
```

```
YANG BENAR

IA_Dodge (client guest)
  └─ SRV_RequestRoll ──────────────────────────► SERVER
                                                   ├─ validasi (grounded? rolling?)
                                                   ├─ IsRolling = true  (Replicated)
                                                   ├─ rem = 0, Launch Character
                                                   ├─ MC_PlayRollMontage  ──► semua mesin
                                                   └─ Set Timer FinishRoll (server)

SEMUA MESIN: montage jalan → notify frame 26
  └─ SERVER: Stop Roll Slide, Stop Movement, cek buffer chain
```

### 1.7 Hubungan dengan sistem co-op

Di dokumen `Pembelajaran Sistem Online Coop SoulsLike.md`:
- **2.7** `BPAC_CoopReady` → di folder proyek kamu sudah ada `CoopReady_B_A`.
- **2.8** `BP_Coop_PlayerController` → **child** dari `FIKIFOW_TPS_Souls_BP_PC`.

Artinya: perbaikan di `FIKIFOW_TPS_Souls_BP_PC` **otomatis diwarisi** oleh sistem co-op. Itu sebabnya Fase A dikerjakan sekarang, bukan setelah 2.13.

⚠️ **Komponen ready di PlayerController** nanti juga butuh `Component Replicates = true` agar RPC `Run on Server` di dalam komponen bisa dipanggil. Catat ini saat mengerjakan 2.8.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa dipilih | Kalau pakai alternatif |
|---|---|---|
| **`Is Locally Controlled`** (Pawn) untuk input & kamera | Di tiap mesin hanya ada satu pawn per pemain lokal; aman untuk host (server) maupun guest | Tanpa cek: mapping context terdaftar berkali-kali, kamera pawn remote tetap bekerja |
| **`Is Local Controller`** (PlayerController) untuk input/UI dari sisi PC | Controller eksis di server dan client pemilik; pengecekan ini paling tepat saat logikanya menempel di PC | Memakai `Get Player Controller (0)` → di host selalu PC host, walau yang diproses pawn guest |
| **`Event Receive Restarted` (server + owning client), bukan `Possessed` atau `BeginPlay`** | `Possessed`/`Unpossessed` **hanya dipanggil di server**; `Restarted` dipanggil di server untuk semua pawn dan di owning client untuk pawn pemain. `BeginPlay` bisa jalan **sebelum** pawn dipossess → `Get Controller` = `None` | Setup input hanya di `BeginPlay` bisa gagal; setup hanya di `Possessed` membuat client tidak pernah dapat input dan kamera tidak aktif |
| **`Get Controller` dari pawn** | Mengembalikan controller yang benar-benar memiliki pawn itu | `Get Player Controller (0)` mengambil pemain indeks 0, bukan pemilik pawn |
| **`Switch Has Authority`** untuk roll/HP/rem/timer | Hanya server yang boleh memutuskan | Client mengubah nilai → desync & mudah dicurangi |
| **Server RPC untuk dodge/serang/ready** | Client menyampaikan niat; server memvalidasi | Client memproses sendiri → hasil beda tiap layar |
| **Net Multicast hanya untuk montage/VFX** | Sekali kirim ke semua, bukan tiap frame | Semua logika di multicast → 7 mesin mengubah state sendiri-sendiri |
| **`Play Anim Montage` di Multicast** | Animasi adalah visual; semua mesin harus memutarnya | Hanya di client pemilik → pemain lain tidak melihat roll |
| **`Launch Character` di server** | Velocity adalah milik server; client hanya memprediksi | Di client → server mengoreksi → rubber-band |
| **`Set Ground Friction` / `Braking` di server** | Nilai tuning komponen tidak dikirim otomatis antar mesin | Di client → rem beda antar layar, gerak terasa "aneh" |
| **Timer di server** | Timer tidak direplikasi | Timer di client → server tidak tahu kapan roll selesai |
| **`IsRolling` Replicated** | State yang harus sama di semua mesin | Lokal → UI/anim pemain lain salah |
| **Kamera: `Set Active(false)` di pawn remote** | SpringArm melakukan line trace tiap frame; 6 pawn remote = 6 trace tambahan | Dibiarkan → CPU & GPU terbuang |
| **Shadow off untuk pawn remote** | GT 640 hanya 1 GB VRAM dan GPU lemah | 6 shadow skeletal mesh → frame time naik |
| **Tanpa `Event Tick`** | Semua reaksi dari event input/notify/RPC | Tick × 7 mesin = pemborosan besar di i5-3470 |

---

## 3. Alur Logika (Flow)

### 3.1 Input & kamera (setelah fix)

```
Possessed (pawn)
  └─ Branch Is Locally Controlled?
       ├─ true  → Get Controller → Cast To PlayerController
       │           → Get EnhancedInputLocalPlayerSubsystem
       │           → Add Mapping Context (IMC_Default, Priority 0)
       │           → SpringArm Set Active(true), Camera Set Active(true)
       │           → Mesh Set Cast Shadow(true)
       └─ false → SpringArm Set Active(false), Camera Set Active(false)
                   → Mesh Set Cast Shadow(false)

Unpossessed
  └─ Branch Is Locally Controlled? (pakai controller terakhir)
       └─ true → Remove Mapping Context (IMC_Default)
```

Kenapa urutannya begitu: `Add Mapping Context` harus terjadi **sebelum** pemain menekan tombol, dan hanya untuk pemain lokal. `Remove` mencegah context menumpuk saat respawn/pindah pawn.

### 3.2 Move & Look

Tetap seperti sekarang: `IA_Move → Break Vector 2D → Add Movement Input (Forward/Right)` dan `IA_Look → Add Controller Yaw/Pitch Input`.

Alasannya: `Add Movement Input` dan `Add Controller ... Input` **sudah** ditangani engine untuk jaringan:
- Gerak dikirim sebagai *saved move* oleh `CharacterMovement`.
- Rotasi kamera adalah milik Controller lokal dan tidak perlu dikirim ke server.

⚠️ Yang harus dipastikan: kedua event ini **hanya** terpicu di pawn yang dipossess pemain lokal. Kalau kamu memasang `Add Mapping Context` untuk semua pawn, context menumpuk dan input bisa terasa dobel.

### 3.3 Lompat

```
IA_Jump (Triggered) → Jump
IA_Jump (Completed) → Stop Jumping
```

- Fisika lompat **sudah** direplikasi.
- Animasi lompat (Anim Blueprint) berjalan otomatis di tiap mesin dari state `IsFalling`/velocity.
- Kalau memakai **montage lompat** (`Anim_Player_Mulai_Lompat_AM`), perlakukan seperti roll: putar lewat Multicast, bukan hanya di client.
- Jangan menambahkan `Launch Character` manual untuk lompat; `Jump` sudah benar.

### 3.4 Dodge roll (target akhir)

```
IA_Dodge (Triggered, owning client)
  └─ SRV_RequestRoll (bMoving)

SRV_RequestRoll (SERVER, Reliable)
  └─ Branch IsRolling?
       ├─ false → StartRoll (server)
       └─ true  → Branch bCanChain?
                    ├─ true  → TryChainRoll (server)
                    └─ false → Set bRollQueued = true

StartRoll (SERVER)
  ├─ Set IsRolling = true            (Replicated)
  ├─ Set bCanChain = false
  ├─ Set bRollQueued = false
  ├─ Set GroundFriction = 0
  ├─ Set BrakingDecelerationWalking = 0
  ├─ Launch Character (arah roll)
  ├─ Set LastLaunchVelocity
  ├─ MC_PlayRollMontage (montage dipilih server)
  └─ Set Timer by Function Name (FinishRoll, panjang montage)

MC_PlayRollMontage (Net Multicast)
  └─ Play Anim Montage (mesh)

Notify frame 26 (jalan di semua mesin yang memutar montage)
  ├─ Switch Has Authority
  │    ├─ Authority → Stop Roll Slide
  │    │             → Stop Movement Immediately
  │    │             → Set bCanChain = true
  │    │             → Branch bRollQueued → TryChainRoll
  │    └─ Remote    → (kosong)
  └─ (selesai)

FinishRoll (SERVER, dipanggil timer)
  └─ Branch Montage Is Playing?
       ├─ true  → Set Timer (FinishRoll, 0.1)   (tunggu chain selesai)
       └─ false → Set IsRolling = false
                  → GroundFriction = 8
                  → BrakingDecelerationWalking = 1800
                  → Stop Movement Immediately
```

### 3.5 Kenapa chain harus di server

Buffer `bRollQueued` dan window `bCanChain` adalah **keputusan gameplay** ("boleh roll lagi atau tidak"). Kalau diputuskan di client:
- Client bisa memaksa chain kapan saja (dan `Launch Character`-nya hanya di client).
- Pemain lain melihat roll baru tanpa server pernah menyetujuinya.

Dengan buffer di server, semua pemain melihat hasil yang sama.

### 3.6 Urutan pin exec yang sering salah

| Situasi | Yang benar |
|---|---|
| Input roll | `IA_Dodge → SRV_RequestRoll` (bukan langsung `StartRoll`) |
| Efek terlihat | `Server → MC_...` (bukan `Client → MC_...`) |
| Ubah rem/launch | Hanya di dalam jalur server |
| Notify | `Set bCanChain` + aksi gerak hanya di jalur `Authority` |
| Timer | Dipasang di server |
| Kamera | Hanya di jalur `Is Locally Controlled` |

---

## 4. Catatan Performa Low-Spec

| Keputusan | Mengapa aman untuk GT 640 / i5-3470 |
|---|---|
| Tidak ada `Event Tick` baru | Semua reaksi dari input, notify, RPC, dan timer |
| SpringArm nonaktif di pawn remote | Tiap SpringArm aktif melakukan 1 line trace per frame. 6 pawn remote = 6 trace sia-sia |
| Kamera nonaktif di pawn remote | Mengurangi update komponen & render target yang tidak perlu |
| Shadow pawn remote dimatikan | 6 skeletal shadow caster sangat berat untuk GPU 1 GB VRAM |
| Multicast hanya saat roll | 1 paket per aksi, bukan per frame |
| `IsRolling` satu bool | Bandwidth hampir nol |
| Buffer/chain/timer tidak direplikasi | Mengurangi paket dan mencegah client mengubah keputusan |
| URO & LOD skeletal (🧩 opsional) | Animasi pawn jauh di-update lebih jarang |
| Tanpa replikasi teks debug | Paket tidak terbuang tiap 0,1 detik |

Target: **Game thread < 30 ms** saat 2–4 pemain, dan tidak ada penambahan biaya per frame dari sistem roll.

---

## 5. Langkah Praktis

> ℹ️ Nama fungsi roll di bawah (`StartRoll`, `FinishRoll`, `TryChainRoll`, `StopRollSlide`) diambil dari `Pembelajaran Sistem Dodge Roll.md`. Kalau graph-mu memakai nama lain, ganti namanya di pikiranmu — logikanya sama.

### Fase A — Input & kamera aman

#### A.1 Cek kondisi sekarang

✅ **KERJAKAN:**

1. Buka `MrVictim_BP_C` → **Event Graph**.
2. Cari node **`Add Mapping Context`**.
3. Lihat dari mana pin `Target`-nya berasal:
   - Jika dari **`Get Player Controller` (Player Index 0)** → ini yang harus diperbaiki.
   - Jika dari `Get EnhancedInputLocalPlayerSubsystem` yang sumbernya `Get Player Controller (0)` → sama, harus diperbaiki.

🔍 **CEK:** Kamu menemukan lokasi `Add Mapping Context` dan sumber Player Controller-nya.

#### A.2 Pindahkan setup ke `Event Receive Restarted`

> ⚠️ **Koreksi (2026-12-14, dari uji 2 pemain):** `Event Possessed` ternyata **hanya dipanggil di
> server** (deskripsi engine: *"Only called on the server (or in standalone)"*). Karena itu client
> tidak pernah menjalankan setup ini → kamera first-person dan tidak bisa bergerak. Event yang
> benar adalah **`Event Receive Restarted`** (*"called on the server for all pawns and the owning
> client for player pawns"*). Implementasi di proyek sudah memakai `ReceiveRestarted`.

✅ **KERJAKAN:**

1. Putuskan kabel exec `BeginPlay → Add Mapping Context` (klik kanan kabel → **Break Link**).
2. Klik kanan di area kosong → ketik `Restarted` → pilih **Event Receive Restarted**
   (jangan `Possessed`: event itu server-only).
3. Tambahkan **`Branch`** dan sambungkan: `Event Receive Restarted → Branch`.
4. Klik kanan → `Is Locally Controlled` → sambungkan ke pin **Condition**.
5. Dari cabang **True**:
   - Klik kanan → `Get Controller` (dari Pawn / self) → tarik → ketik `Cast To PlayerController`.
   - Dari cast → `Get Enhanced Input Local Player Subsystem`.
   - Dari subsystem → **`Remove Mapping Context`** (`IMC_Default`) lalu **`Add Mapping Context`**
     (`IMC_Default`, Priority `0`). Remove dulu supaya tidak menumpuk saat repossess/respawn.
6. Cabang **False** → `SetLocalVisuals(false)` (lihat Fase B); pawn remote tidak butuh input.

🔍 **CEK:** Setup hanya dijalankan lewat `Event Receive Restarted` dan cabang
`Is Locally Controlled = true`. Tidak ada lagi `Get Player Controller (0)`, dan tidak ada setup
input di `BeginPlay`.

#### A.3 Lepas context saat unpossessed

✅ **KERJAKAN:**

1. Klik kanan → `Unpossessed` → **Event Unpossessed**.
2. Tambahkan `Get Enhanced Input Local Player Subsystem` (sumber: `Cast To PlayerController` dari `Get Controller`) → **`Remove Mapping Context`** (`IMC_Default`).

ℹ️ Kalau `Get Controller` sudah kosong saat unpossess, simpan referensi PC di variabel saat posses (mis. `CachedPC`), lalu pakai variabel itu di unpossess.

🔍 **CEK:** Compile tanpa error.

#### A.4 PlayerController

✅ **KERJAKAN:**

1. Buka `FIKIFOW_TPS_Souls_BP_PC` → **Event Graph**.
2. Jika ada `Add Mapping Context` atau setup UI di `BeginPlay`, bungkus dengan **`Branch → Is Local Controller`**.
3. Cabang false tidak melakukan apa-apa.

🔍 **CEK:** Tidak ada mapping context yang ditambahkan tanpa cek lokal.

---

### Fase B — Kamera & shadow pawn remote

> ✅ **Status implementasi (2026-12-14): sudah terpasang via MCP** dalam bentuk fungsi
> **`SetLocalVisuals`** (parameter `bLocal`) di `MrVictim_BP_C`. Langkah manual di bawah
> adalah versi inline yang menjelaskan *tujuan*-nya; hasil akhirnya sama.

✅ **KERJAKAN (versi manual):**

1. Buka `MrVictim_BP_C` → panel **Components** → pilih **SpringArm** → Details → **Auto Activate** = **unchecked**.
2. Pilih **Camera** → **Auto Activate** = **unchecked**.
3. Di **Event Receive Restarted** (lanjutan A.2), pada cabang **True** tambahkan:
   - `SpringArm → Set Active(true)`
   - `Camera → Set Active(true)`
   - `Mesh → Set Cast Shadow(true)`
4. Pada cabang **False** tambahkan:
   - `SpringArm → Set Active(false)`
   - `Camera → Set Active(false)`
   - `Mesh → Set Cast Shadow(false)`
5. Di **Event Unpossessed**, matikan kembali SpringArm & Camera.

**Implementasi aktual (yang terpasang, diperbaiki 2026-12-14):**

```
Fungsi SetLocalVisuals (bLocal)
  Branch (bLocal)
    ├─ True  → SpringArm Set Active(true)  → Camera Set Active(true)  → Mesh Set Cast Shadow(true)
    └─ False → SpringArm Set Active(false) → Camera Set Active(false) → Mesh Set Cast Shadow(false)

EventGraph
  BeginPlay   → (kosong)
  Restarted   → Branch Is Locally Controlled?
                  ├─ True  → SetLocalVisuals(true) → Cast To PlayerController
                  │          → Remove Mapping Context → Add Mapping Context → init arm length
                  └─ False → SetLocalVisuals(false)
  Unpossessed → SetLocalVisuals(false)  → Cast To PlayerController → Remove Mapping Context
```

**Class defaults komponen (diset via MCP):**

| Komponen | Properti | Nilai |
|---|---|---|
| `SpringArm` | `bAutoActivate` | `false` (sudah dari awal) |
| `Camera` | `bAutoActivate` | `false` |
| `Mesh` | `CastShadow` | `false` |

ℹ️ **Bug yang ditemukan:** ada dua penyebab bertumpuk.
1. **Di client**, `Event Possessed` tidak pernah dipanggil (server-only), sehingga kamera, arm
   length, dan mapping context tidak pernah disiapkan → **first person dan tidak bisa bergerak**.
   Perbaikannya: event diganti `Receive Restarted`, yang juga berjalan di owning client.
2. **Di host**, `BeginPlay` bisa berjalan **setelah** `Restarted`/`Possessed` (pawn pemain
   di-spawn saat `StartPlay`, lalu `BeginPlay` baru didispatch). Akibatnya
   `SetLocalVisuals(false)` menimpa `SetLocalVisuals(true)` yang baru saja menyalakan SpringArm
   & Camera. Karena `SpringArm` default-nya nonaktif, kamera berhenti di kepala karakter walau
   `TargetArmLength` tetap 200. Perbaikannya: panggilan di `BeginPlay` dihapus.

Logika sekarang tidak bergantung urutan: `BeginPlay` tidak menyentuh apa pun; `Restarted`
menangani `true`/`false`, dan `Unpossessed` mematikan. Komponen default dibuat nonaktif agar
pawn remote tetap hemat tanpa bergantung pada `BeginPlay`.

🔍 **CEK (uji nanti di PIE 2 pemain):** Di layar host, pawn guest tidak punya kamera aktif; di layar guest, pawn host tidak punya kamera aktif. Kamu tetap melihat karakter lain (mesh tetap dirender), hanya kamera/shadow-nya yang mati.

ℹ️ **Bug kamera "mendekat ke model sendiri" saat pemain lain dekat:** `SpringArm` memakai `ProbeChannel = ECC_Camera` dan `bDoCollisionTest = true`. Capsule serta Mesh karakter memblok channel `Camera`, sehingga tubuh pemain lain yang berada di belakang kamera dianggap halangan → panjang arm ditekan. Perbaikannya: set **Collision Response ke `Camera` = `Ignore`** pada `Capsule` (`CollisionCylinder`, profile `Pawn`) dan `Mesh` (`CharacterMesh0`, profile `CharacterMesh`). `ProbeChannel` tetap `Camera`, jadi kamera masih menghindar dari dinding/lantai, tetapi tidak lagi tertarik oleh pemain lain.

ℹ️ **Jangan hapus komponen Camera.** Kamera tetap harus ada untuk pemilik pawn. Yang dimatikan hanya salinan di pawn remote.

---

### Fase C — Lompat

> ✅ **Status implementasi (2026-12-14):** sudah diperiksa via MCP. `IA_Jump → Triggered`
> melewati validasi (`IsSprinting`, `!IsRecovering`, `!IsRolling && !IsJumping`) lalu `Jump`.
> **Tidak ada montage lompat** di jalur ini (animasi lompat ditangani Anim Blueprint), jadi
> tidak ada yang perlu di-Multicast. Ditambahkan `Completed → Stop Jumping`.
> `Auto Possess Player` sudah **Disabled**.

✅ **KERJAKAN:**

1. Buka `IA_Jump` di `MrVictim_BP_C`.
2. Pastikan `Triggered → Jump` dan `Completed → Stop Jumping`.
3. Jika ada montage lompat:
   - Buat custom event **`MC_PlayJumpMontage`** → Details → **Replicates = Net Multicast** → isi `Play Anim Montage`.
   - Panggil dari server (atau dari `SRV_` event), jangan dari client.

🔍 **CEK:** Di PIE 2 pemain, lompat kedua karakter terlihat di kedua layar, tidak ada lompat dobel, dan karakter tidak "terbang".

⚠️ Kalau lompat terasa dobel, periksa dulu Fase A (mapping context ganda) dan pastikan `Auto Possess Player` di Class Defaults = **Disabled**.

---

### Fase D — Dodge roll server-side (inti)

> ℹ️ Kerjakan berurutan. Compile & uji di tiap sub-fase kecil.

#### D.1 Jadikan `IsRolling` direplikasi

> ✅ **Status implementasi (2026-12-14): sudah terpenuhi.** Dicek via MCP:
> `Get Variable Replication (IsRolling)` = **`Replicated`**. Tidak ada perubahan graph yang
> diperlukan; Blueprint tetap di-compile ulang dan bersih. `bRollQueued`, `bCanChain`,
> `LastLaunchVelocity`, dan `RollTimerHandle` tetap **tidak** direplikasi (state server-only).

✅ **KERJAKAN:**

1. `MrVictim_BP_C` → **Variables** → pilih `IsRolling`.
2. Details → **Replication** → `Replicated`.
3. (Nanti, saat UI butuh) ubah ke `RepNotify` dan isi `OnRep_IsRolling`.

🔍 **CEK:** Ikon/checkbox replikasi aktif di variabel.

#### D.2 Buat dua custom event jaringan

> ✅ **Status implementasi (2026-12-14): sudah dibuat via MCP** di `MrVictim_BP_C`:
> `SRV_RequestRoll` (Replicates = `Run on Server`, Reliable, parameter `bMoving` Boolean) dan
> `MC_PlayRollMontage` (Replicates = `Net Multicast`/`Multicast`, Reliable, parameter `Montage`
> Anim Montage Object Reference). Isi graph menyusul di D.3–D.8.

✅ **KERJAKAN:**

1. Klik kanan di graph → ketik `Add Custom Event` → buat event **`SRV_RequestRoll`**.
2. Details event → **Replicates** = `Run on Server`; **Reliable** = ✅.
3. Tambahkan input parameter `bMoving` (Boolean).
4. Buat event kedua **`MC_PlayRollMontage`** → **Replicates** = `Net Multicast`; **Reliable** = ✅; parameter `Montage` (Anim Montage Object Reference).

ℹ️ `Reliable` dipakai karena roll adalah aksi gameplay yang jarang; kehilangan paketnya bisa membuat state macet.

🔍 **CEK:** Ikon event menunjukkan RPC (bukan event biasa).

#### D.3 Ubah `IA_Dodge` agar mengirim niat

> ✅ **Status implementasi (2026-12-14): sudah via MCP.** `IA_Dodge → Triggered` sekarang masuk ke
> `Branch (Is Locally Controlled)` lalu memanggil `SRV_RequestRoll`. `bMoving` diambil dari
> perbandingan yang sudah ada: `VSizeXY(GetVelocity) > 10` (sama dengan ambang pemilihan montage
> roll vs dodge-diam, jadi tidak ada angka duplikat).

✅ **KERJAKAN:**

1. Pada `IA_Dodge → Triggered`, hapus sambungan langsung ke logika roll lama.
2. Tambahkan `Branch → Is Locally Controlled` (opsional tapi disarankan agar graph jelas).
3. Dari cabang true → panggil **`SRV_RequestRoll`**.
4. Isi `bMoving` dari `Get Velocity → Vector Length > 0` (atau boolean yang sudah ada di logikamu untuk memilih roll vs dodge-diam).

🔍 **CEK:** Menekan dodge di client tidak lagi memanggil `StartRoll` langsung.

#### D.4 Isi `SRV_RequestRoll` (server)

> ✅ **Status implementasi (2026-12-14): sudah via MCP.** `SRV_RequestRoll` sekarang menyambung ke
> rantai lama `Branch IsRolling?` (yang sebelumnya dijalankan langsung dari `IA_Dodge`). Rantai itu
> **tidak diduplikasi**; eksekusinya hanya dipindah ke event server, sehingga buffer
> (`bRollQueued`), `TryChainRoll`, pemilihan montage, `Launch Character`, rem, dan timer semuanya
> berjalan di server. Montage masih diputar di server saja sampai D.5.

✅ **KERJAKAN:**

1. Buka event `SRV_RequestRoll`.
2. Tambahkan `Switch Has Authority` sebagai pengaman (opsional; event ini memang sudah di server).
3. Rangkai logika yang **sudah ada** di `IA_Dodge`:
   - `Branch IsRolling?`
     - **false** → panggil **`StartRoll`**
     - **true** → `Branch bCanChain?`
       - true → panggil **`TryChainRoll`**
       - false → `Set bRollQueued = true`

🔍 **CEK:** Logika buffer & chain sekarang diputuskan lewat event server, bukan di tombol.

#### D.5 Ubah `StartRoll` agar server-authoritative

> ✅ **Status implementasi (2026-12-14): sudah via MCP.** Di proyek ini logika start roll
> masih inline di `EventGraph` (tidak ada fungsi `StartRoll`), jadi yang diubah adalah rantai itu:
> kedua `Play Anim Montage` lokal diganti panggilan **`MC_PlayRollMontage`** (montage roll dan
> montage dodge-diam), sementara `GroundFriction`, `BrakingDecelerationWalking`,
> `Launch Character`, `LastLaunchVelocity`, dan timer tetap di jalur server.
> `MC_PlayRollMontage` diisi `Play Anim Montage (Montage, InPlayRate = RollPlayRate)`.
> Karena Multicast tidak punya nilai balik, durasi timer sekarang dihitung dari
> **`Get Play Length`(montage) ÷ `RollPlayRate`**. `bCanChain` dan `bRollQueued` sudah di-set
> `false` di awal roll (sudah ada sebelumnya, tidak perlu ditambah).

✅ **KERJAKAN:**

1. Buka fungsi `StartRoll`.
2. **Hapus** node `Play Anim Montage` lokal; ganti dengan **`MC_PlayRollMontage`** (isi `Montage` dengan montage yang dipilih).
3. Pastikan node berikut **tetap** di jalur server (fungsi ini hanya dipanggil dari event server):
   - `Set GroundFriction (0)`
   - `Set BrakingDecelerationWalking (0)`
   - `Launch Character`
   - `Set LastLaunchVelocity`
   - `Set Timer by Function Name (FinishRoll)`
4. Tambahkan `Set bCanChain = false` dan `Set bRollQueued = false` di awal roll baru.

🔍 **CEK:** Tidak ada lagi `Play Anim Montage` langsung di `StartRoll`.

#### D.6 Ubah `TryChainRoll`

> ✅ **Status implementasi (2026-12-14): sudah via MCP.** Dibuat event **`MC_ChainRollMontage`**
> (`Multicast`, Reliable) yang isinya `Get Mesh → Get Anim Instance → Montage Jump to Section
> ("Default")`. Di `TryChainRoll`, `Montage Jump to Section` lokal diganti panggilan
> `MC_ChainRollMontage`. `Set GroundFriction 0`, `Set BrakingDecelerationWalking 0`, dan
> `Launch Character (LastLaunchVelocity)` tetap di jalur server. `bRollQueued` dan `bCanChain`
> sudah di-reset `false` sebelum chain.

✅ **KERJAKAN:**

1. Buka `TryChainRoll`.
2. Ganti `Montage Jump to Section` lokal dengan **`MC_PlayRollMontage`** (atau buat `MC_ChainRollMontage` yang berisi `Montage Jump to Section ("Default")`).
3. Biarkan `Set GroundFriction 0`, `Set BrakingDecelerationWalking 0`, dan `Launch Character (LastLaunchVelocity)` di jalur server.
4. Reset `bRollQueued` dan `bCanChain`.

⚠️ **Jangan** memanggil multicast dari dalam Anim Notify yang berjalan di client. Multicast harus dipanggil dari server. Notify di server boleh memanggil `TryChainRoll`.

#### D.7 Amankan Anim Notify

> ✅ **Status implementasi (2026-12-14): sudah via MCP** di `Anim_Player_Rolling_ANotify`
> (graph `Received_Notify`). Rantai sekarang:
> `Received Notify → Branch (Has Authority, target ← Get Owner) → True → Cast MrVictim → StopRollSlide
> → StopMovementImmediately → Set bCanChain = true → TryChainRoll → Return`; cabang `False` kosong.
> `Switch Has Authority` diimplementasikan sebagai **`Branch` + `Has Authority`** (node macro itu tidak
> diekspos MCP; hasilnya identik). `Branch (bRollQueued)` tidak ditambahkan karena `TryChainRoll`
> sudah memiliki gerbang `bCanChain AND bRollQueued` di dalamnya.

✅ **KERJAKAN:**

1. Buka `Anim_Player_Rolling_ANotify`.
2. Susun ulang menjadi:
   ```
   Received Notify
     → Switch Has Authority
          ├─ Authority → Stop Roll Slide
          │             → Stop Movement Immediately
          │             → Set bCanChain = true
          │             → Branch (bRollQueued) → Try Chain Roll
          └─ Remote    → (kosong)
   ```
3. **Compile → Save.**

🔍 **CEK:** Notify tidak lagi mengubah rem/kecepatan di jalur remote.

#### D.8 Amankan `FinishRoll`

> ✅ **Status implementasi (2026-12-14): sudah via MCP.** `Switch Has Authority` (macro
> `ActorMacros.Switch Has Authority`) dipasang di awal `FinishRoll`; hanya pin **Authority** yang
> masuk ke `Branch (Montage Is Playing?)`. Pin **Remote** kosong. Rantai akhir tetap
> `IsRolling = false → GroundFriction 8 → BrakingDecelerationWalking 1800 → Stop Movement Immediately`,
> dan timer `FinishRoll` tetap dipasang dari jalur server.

✅ **KERJAKAN:**

1. Buka `FinishRoll`.
2. Tambahkan `Switch Has Authority` di awal; jalur Remote langsung return.
3. Pastikan rantai akhirnya tetap: `IsRolling = false → GroundFriction 8 → Braking 1800 → Stop Movement Immediately`.
4. Timer `FinishRoll` harus dipasang **di server** (dari `StartRoll`).

🔍 **CEK:** Compile bersih.

#### D.9 Cari sisa panggilan lokal

> ✅ **Status implementasi (2026-12-14): sudah di-audit via MCP.** Hasil audit:
>
> | Lokasi | Node | Status |
> |---|---|---|
> | `EventGraph` rantai roll | `Launch Character`, `LastLaunchVelocity`, `GroundFriction`, `Braking` | ✅ hanya terjangkau dari `SRV_RequestRoll` (server) |
> | `EventGraph` `MC_PlayRollMontage` / `MC_ChainRollMontage` | `Play Anim Montage`, `Montage Jump to Section` | ✅ sengaja: visual Multicast, bukan gameplay |
> | `EventGraph` `MC_PlayJumpMontage` (baru) | `Play Anim Montage` montage lompat | ✅ visual Multicast |
> | `EventGraph` `OnJumped` / `OnLanded` | `Play Anim Montage` montage lompat | ⚠️ **diperbaiki**: diganti `Branch (Has Authority) → MC_PlayJumpMontage`; rantai `Delay → IsRecovering = false` tetap lokal lewat `Sequence` |
> | `TryChainRoll` | `Launch Character`, `GroundFriction`, `Braking` | ✅ dipanggil dari rantai server dan notify yang sudah Authority-gated |
> | `FinishRoll` | `GroundFriction`, `Braking`, `StopMovementImmediately` | ✅ sudah di belakang `Switch Has Authority` (D.8) |
> | `StopRollSlide` | `GroundFriction`, `Braking` | ✅ pemanggilnya hanya notify (Authority) |
> | `PlayFootstep` | SFX | ✅ sengaja lokal (kosmetik) |
>
> Temuan penting: montage lompat (`Anim_Player_Mulai_Lompat_AM` dan `Anim_Player_Akhir_Lompat_AM`)
> sebelumnya hanya diputar di mesin pemilik. Sekarang diputar lewat `MC_PlayJumpMontage` dari server.
> Saat menyambung `StopMovementImmediately` ke dua tujuan, dipakai **`Sequence`** karena satu pin
> exec output hanya boleh punya satu sambungan.

✅ **KERJAKAN:**

1. Di `MrVictim_BP_C`, cari semua node:
   - `Launch Character`
   - `Set Ground Friction`
   - `Set Braking Deceleration Walking`
   - `Play Anim Montage`
2. Untuk tiap hasil, tanyakan: *apakah ini berjalan di server?* Jika tidak, pindahkan ke jalur server atau hapus.

🔍 **CEK:** Semua node tersebut hanya ada di jalur yang dipanggil dari event server.

#### D.10 Uji cepat sebelum lanjut

✅ **KERJAKAN:**

1. PIE → **Net Mode** = `Play As Listen Server`, **Number of Players** = `2`.
2. Di layar guest, tekan dodge.
3. Lihat layar host.

🔍 **CEK:**
- Roll terlihat di kedua layar.
- Posisi karakter tidak teleport/rubber-band.
- Roll kedua (chain) terlihat di kedua layar.
- `IsRolling` kembali false setelah animasi selesai.

---

### Fase E — Spawn & pengaturan pemain

✅ **KERJAKAN:**

1. Buka `Levels/Basic`.
2. Duplicate `PlayerStart_0` menjadi `PlayerStart_1` … `PlayerStart_6` (total 7), geser ±200 cm agar tidak bertumpuk.
3. Buka `FIKIFOW_TPS_Souls_BP_GM` → Class Defaults:
   - **Default Pawn Class** = `MrVictim_BP_C`
   - **Player Controller Class** = `FIKIFOW_TPS_Souls_BP_PC`
4. Pastikan `MrVictim_BP_C` → Class Defaults → **Auto Possess Player** = `Disabled`.
5. Kembali ke PIE: `Number of Players` = `2`, lalu `4` (hanya cek spawn; FPS boleh turun).

🔍 **CEK:**
- Tiap pemain spawn di titik berbeda.
- Tiap layar hanya punya satu kamera aktif.
- Output Log tidak menampilkan error replikasi baru.

---

### Fase F — Baru lanjut co-op

Setelah Fase A–E lolos:

1. Lanjut ke co-op **2.8** `BP_Coop_PlayerController` (child dari `FIKIFOW_TPS_Souls_BP_PC`).
2. Ingat: komponen ready harus `Component Replicates = true`.
3. Setelah aset co-op 2.8–2.13 selesai, baru masuk ke pengujian session (Fase 3 dokumen co-op).

---

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Satu input menggerakkan dua karakter | `Auto Possess Player` aktif, atau mapping context dipasang tanpa cek lokal | Set `Disabled`; ikuti Fase A |
| Roll tidak terlihat oleh pemain lain | Montage hanya diputar di client | Ubah `Play Anim Montage` → `MC_PlayRollMontage` (Net Multicast) |
| Roll terlihat dobel | Montage diputar dua kali (lokal + multicast) | Hapus salah satu; pilih satu sumber |
| Karakter meluncur/teleport setelah roll | `Launch Character` / rem diubah di client | Pindahkan ke server (D.5) |
| Chain roll tidak jalan | `bCanChain`/`bRollQueued` di client, atau timer lama tidak dibatalkan | Pindahkan buffer ke server; `Clear and Invalidate Timer by Handle` |
| `IsRolling` macet `true` | Timer `FinishRoll` tidak jalan di server, atau montage tidak pernah selesai | Pastikan timer dipasang server; cek `FinishRoll` bisa dipanggil |
| Roll tidak bisa dipakai lagi | `FinishRoll` tidak dijalankan | Uji dengan log/Print String sementara di server |
| `SRV_RequestRoll` tidak jalan | Actor tidak dimiliki client / tidak direplikasi | Pastikan pawn dimiliki PlayerController dan `Replicates = true` |
| Multicast tidak tampil di client | Dipanggil dari client, bukan server | Panggil multicast dari jalur server |
| Kamera pindah ke karakter lain | `Get Player Controller (0)` | Pakai `Get Controller` dari pawn |
| Kamera pawn remote masih berat | SpringArm/Camera tidak dinonaktifkan | Fase B |
| Lompat dobel | Dua mapping context / dua event | Fase A |
| Guest spawn bertumpuk | Hanya 1 PlayerStart | Fase E |
| Nilai HP/state beda antar layar | Variabel tidak direplikasi | Centang `Replicated` (dan RepNotify untuk UI) |
| Error `Accessed None` di UI | Membaca `GameMode` di client | Baca dari `GameState`/`PlayerState` |

---

## 7. Checklist Definition of Done

- [ ] `Add Mapping Context` hanya berjalan untuk pawn yang `Is Locally Controlled`, dipanggil dari `Event Possessed`.
- [ ] `Remove Mapping Context` dipanggil saat unpossess.
- [ ] Tidak ada `Get Player Controller (0)` untuk setup input.
- [ ] SpringArm & Camera nonaktif di pawn remote; shadow pawn remote mati.
- [ ] `IsRolling` direplikasi.
- [ ] `SRV_RequestRoll` (`Run on Server`, Reliable) ada dan dipakai `IA_Dodge`.
- [ ] `MC_PlayRollMontage` (`Net Multicast`) memutar montage roll.
- [ ] `Launch Character`, `GroundFriction`, `BrakingDecelerationWalking`, timer roll hanya di server.
- [ ] Anim Notify & `FinishRoll` dibatasi `Switch Has Authority`.
- [ ] Tidak ada `Event Tick` baru.
- [ ] PIE 2 pemain: roll, chain, lompat, gerak terlihat sama di kedua layar.
- [ ] PIE 4 pemain: spawn tidak bertumpuk, tidak ada error replikasi.
- [ ] Mode 1 pemain (solo) tetap berfungsi tanpa jaringan.
- [ ] Dokumen ini diperbarui jika nama fungsi atau nilai berubah.

---

## 8. Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-14 | Dokumen dibuat. Berisi panduan perbaikan multiplayer untuk `FIKIFOW_TPS_Soulslike` sebelum melanjutkan co-op 2.8. |
| 2026-12-14 | Dikerjakan via Unreal MCP di `MrVictim_BP_C`: **A.2** (`Add Mapping Context` dipindah ke `Event Possessed` + `Is Locally Controlled`, `Get Player Controller (0)` dihapus), **A.3** (`Remove Mapping Context` di `Event Unpossessed` lewat `Old Controller` + `Is Local Controller`), **A.4** (`FIKIFOW_TPS_Souls_BP_PC` diperiksa: `BeginPlay` kosong, tidak ada setup input/UI), **Fase B** (fungsi `SetLocalVisuals`: SpringArm/Camera aktif dan shadow hanya untuk pemain lokal; dipanggil di `BeginPlay`, `Possessed`, `Unpossessed`). Compile bersih. Belum diuji PIE dan belum disimpan ke disk. |
| 2026-12-14 | **Fase C** diperiksa via MCP: `IA_Jump` → validasi → `Jump`; tidak ada montage lompat sehingga tidak perlu Multicast; ditambahkan `Completed → Stop Jumping`; `Auto Possess Player` = `Disabled`. Compile bersih. |
| 2026-12-14 | **D.2** dibuat via MCP: `SRV_RequestRoll` (`RunOnServer`, Reliable, `bMoving` Boolean) dan `MC_PlayRollMontage` (`Multicast`, Reliable, `Montage` AnimMontage). Compile bersih. |
| 2026-12-14 | **D.3 + D.4** via MCP: `IA_Dodge → Branch Is Locally Controlled → SRV_RequestRoll` (`bMoving` dari `VSizeXY(GetVelocity) > 10`); event `SRV_RequestRoll` menjalankan rantai roll lama di server. Compile bersih. |
| 2026-12-14 | **D.5** via MCP: kedua `Play Anim Montage` lokal diganti `MC_PlayRollMontage`; body Multicast memutar montage dengan `RollPlayRate`; durasi timer dihitung dari `Get Play Length ÷ RollPlayRate`. Rem, launch, dan timer tetap server-side. Compile bersih. |
| 2026-12-14 | **D.6** via MCP: event `MC_ChainRollMontage` (`Multicast`, Reliable) dengan `Montage Jump to Section ("Default")`; `TryChainRoll` memanggilnya menggantikan jump lokal. Rem, launch, dan reset flag tetap server-side. Compile bersih. |
| 2026-12-14 | **D.7** via MCP: `Anim_Player_Rolling_ANotify` kini memulai dengan `Branch (Has Authority)` dari `Get Owner`; hanya cabang Authority yang menjalankan `StopRollSlide`, `StopMovementImmediately`, `bCanChain = true`, dan `TryChainRoll`. Compile bersih. |
| 2026-12-14 | **D.8** via MCP: `FinishRoll` dimulai dengan `Switch Has Authority`; hanya cabang Authority yang menjalankan cek montage, timer ulang, dan reset rem/kecepatan. Compile bersih. |
| 2026-12-14 | **D.9** via MCP: audit sisa panggilan lokal. Montage lompat (`OnJumped`/`OnLanded`) dipindah ke `MC_PlayJumpMontage` (Multicast) lewat `Branch (Has Authority)`; rantai `Delay → IsRecovering` tetap lokal via `Sequence`. Rem/launch/timer roll terverifikasi hanya di jalur server. Compile bersih. |
| 2026-12-14 | **D.1** diverifikasi via MCP: `IsRolling` sudah `Replicated`. Tidak ada perubahan graph; compile bersih. Fase D selesai. |
| 2026-12-14 | **Perbaikan bug kamera first-person (host):** panggilan `SetLocalVisuals(false)` di `BeginPlay` dihapus (bisa berjalan setelah `Restarted`/`Possessed`), cabang `False` diisi `SetLocalVisuals(false)`, dan default komponen `Camera.bAutoActivate`/`Mesh.CastShadow` diset `false`. Compile bersih. |
| 2026-12-14 | **Perbaikan client tidak bisa gerak / first person:** `Event Possessed` terbukti server-only, jadi event diganti **`Receive Restarted`** (server + owning client). Sebelum `Add Mapping Context` ditambahkan `Remove Mapping Context` agar tidak menumpuk saat repossess. Compile bersih. |
| 2026-12-14 | **Perbaikan kamera tertarik oleh pemain lain:** Collision Response ke channel `Camera` diset `Ignore` pada `Capsule` dan `Mesh` karakter. `SpringArm.ProbeChannel` tetap `Camera` sehingga kamera masih menghindar dari dinding. Compile bersih. |

---

## Lampiran A — Nama di Dokumen Co-op vs Aset Aktual

| Dokumen co-op | Aset aktual di proyek |
|---|---|
| `BP_Coop_PlayerState` | `OnlineCoop_PlayerState_B_PS` |
| `BP_Coop_GameState` | `OnlineCoop_GameStateBase_B_GSB` |
| `BPAC_CoopReady` | `CoopReady_B_A` |
| `EnemyScaling_DT` | `EnemyScalingRow_DT` |

ℹ️ Saat kamu memperbarui dokumen co-op, samakan nama-nama ini agar tidak bingung antara "rencana" dan "aset yang ada".

---

## Lampiran B — Urutan Kerja yang Disarankan

```
1. Fase A  (input & kamera)          ±30 menit
2. Fase B  (kamera/shadow remote)    ±10 menit
3. Fase C  (lompat)                  ±10 menit
4. Fase D  (roll server-side)        ±1–2 jam   <- paling besar
5. Fase E  (spawn & uji 2 pemain)    ±20 menit
6. Co-op 2.8 -> 2.13
7. Uji session (dokumen co-op Fase 3)
```

Aturan: **jangan lanjut ke nomor berikutnya sebelum 🔍 CEK di fase sebelumnya lolos.**
