# Pembelajaran Sistem Online Coop SoulsLike

> **Co-op hingga 7 pemain untuk game linear Souls-like, lewat LAN / VPN (Radmin), 100% Blueprint.**
> Proyek: *EpicOfMrVictim* · UE 5.9 · Target 30 FPS di GT 640 / i5-3470 / RAM 8 GB.
> Folder sistem (rencana): `/Game/Systems/FIKIFOW_OnlineCoop_SoulsLike/`
> Status: **DOKUMEN DESAIN + PANDUAN** — belum ada aset co-op yang dibuat dan belum ada
> gameplay yang direplikasi. Semua langkah di Bagian 5 masih berupa rencana kerja.

> **Jawaban singkat pertanyaanmu:**
>
> 1. **Variabel bertabrakan?** Tidak. Tiap mesin punya salinan sendiri dari tiap actor.
>    Yang bisa terjadi bukan "tabrakan", tapi **nilai berbeda antar mesin (desync)**.
> 2. **Co-op tanpa `Event Tick`?** **Bisa, 100%.** Tick tetap ada, tapi di dalam C++ engine
>    (`NetDriver`, `CharacterMovement`, animasi). Blueprint kita hanya bereaksi pada event.
> 3. **Berat untuk 7 pemain?** Tidak gratis. Host merender 6 karakter lain + meng-upload
>    data ke 6 orang. Di GT 640, **4 pemain masih aman; 7 pemain butuh host lebih kuat**
>    dan optimasi ketat (LOD, update rate, tanpa shadow dinamis).
> 4. **Bisa dioptimasi di PC kentang?** Bisa, dengan aturan replikasi ketat dan target
>    pemain yang realistis per perangkat.
> 5. **Radmin cukup?** Untuk dev & teman: cukup. Untuk 7 pemain, lebih nyaman ZeroTier/
>    Tailscale; untuk rilis publik: Steam/EOS.
> 6. **Solo ↔ Co-op?** Bisa, dengan **dua file save** (model Remnant): `SG_Character`
>    (level, souls, item — dibawa dua arah) dan `SG_World` (cerita/boss/event — milik
>    host). Detail ada di **1.9**.

---

## CARA BACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, kerjakan berurutan |
| 🔍 **CEK** | Verifikasi hasil sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja, tidak perlu dikerjakan |
| 🧩 **RENCANA** | Belum ada di proyek; akan dibuat pada fase tersebut |
| ⚠️ **PERLU DIUBAH** | Sudah ada di proyek, tapi belum siap multiplayer |

---

## 0. Peta Istilah, Aset, dan Ruang Lingkup

### 0.1 Istilah wajib

| Istilah | Arti sederhana | Contoh di game kita |
|---|---|---|
| **Server** | Komputer yang memegang "kebenaran" dunia | PC host |
| **Client** | Komputer pemain yang menampilkan & mengirim input | PC 6 teman lainnya |
| **Listen Server** | Server yang **sekaligus dimainkan** host | Host main sambil jadi server |
| **Dedicated Server** | Server tanpa pemain, hanya melayani | Tidak dipakai (biaya & kompleksitas) |
| **Authority** | Hak tertinggi mengubah nilai | Hanya server boleh mengurangi HP |
| **Replication** | Server menyalin nilai/posisi ke client | Posisi pemain 3 terlihat di PC lain |
| **RepNotify** | Event otomatis saat nilai hasil replikasi berubah | Bar HP update |
| **RPC** | Panggilan fungsi antar-mesin | Client minta serang → server |
| **Multicast** | Perintah server ke **semua** client | Efek ledakan |
| **Ownership** | Pemain yang "memiliki" sebuah actor | Tiap pemain memiliki pawn-nya |
| **PlayerArray** | Daftar pemain di `GameState` | Sumber jumlah pemain untuk scaling |
| **Session** | "Kamar" yang bisa ditemukan/di-join | Kamar host |
| **NetDriver** | Mesin jaringan C++ di engine | Mengirim paket tiap *net tick* |
| **Ping (RTT)** | Waktu bolak-balik paket (ms) | 30 ms enak, 200 ms berat |
| **Tick** | Pembaruan tiap frame | **Di Blueprint: dilarang** |

ℹ️ **Inti multiplayer Unreal:** satu dunia logis di server, **disalin sebagian** ke tiap
client. Client mengirim *niat* (input); server memutuskan hasilnya.

### 0.2 Status sistem di proyek ini

| Bagian | Status | Catatan |
|---|---|---|
| GameMode `BP_GM_Souls` | ✅ Ada | `Default Pawn Class` = `MrVictim_BP_C` → tiap pemain dapat pawn sendiri |
| Character `MrVictim_BP_C` | ⚠️ Perlu diubah | Belum ada cek `Is Locally Controlled` untuk input & kamera |
| `PlayerStart` di `Levels/Basic` | ⚠️ Perlu diubah | Baru **1** `PlayerStart_0` → 7 pemain akan bertumpuk |
| `DebugPrinter_BP_A` | ℹ️ Aman lokal | Teks debug per mesin, tidak perlu direplikasi |
| `Footsteps_ANotify` + `Footsteps_PDA` | ✅ Aman | SFX diputar lokal di tiap mesin, tidak perlu RPC |
| Session / menu host-join | 🧩 Rencana | Belum ada aset |
| GameState / PlayerState co-op | 🧩 Rencana | Untuk jumlah pemain, ready gate, progress |
| Scaling HP musuh | 🧩 Rencana | Data Table + komponen di musuh |
| Ready gate portal/boss | 🧩 Rencana | "Waiting for other player X/Y" |
| Save dua file (`SG_Character` + `SG_World`) | 🧩 Rencana | Milestone 7 |
| Health / Stamina | 🧩 Rencana | Milestone 3; harus server-authoritative |

### 0.3 Peta aset (rencana)

```
/Game/Systems/FIKIFOW_OnlineCoop_SoulsLike/
├── BP_Coop_GameMode        (child BP_GM_Souls — set GameState/PlayerState, max player)
├── OnlineCoop_B_PC_From_SoulsTPS_class(child FIKIFOW_TPS_Souls_BP_PC — tempat komponen ready)
├── BP_Coop_GameState       (jumlah pemain, ready gate, state dunia)
├── BP_Coop_PlayerState     (nama, souls, bReady, bonfire terakhir)
├── BPAC_CoopReady          (komponen di PlayerController: RPC set ready)
├── BP_Coop_Gate            (portal / kabut boss — hanya server yang membuka)
├── WBP_Coop_Menu           (Solo / Host / Join / IP)
├── WBP_Coop_Row            (satu baris hasil pencarian sesi)
├── WBP_Coop_Waiting        (Waiting for other player X/Y)
├── CoopGateState_B_E       (Enum: Closed / Counting / Open)
├── CoopRules_B_S           (Struct baris CoopRules_DT)
├── EnemyScalingRow_B_S     (Struct baris EnemyScaling_DT)
├── SG_Character            (SaveGame: level, souls, inventory, equipment)
├── SG_World                (SaveGame: cerita, boss, bonfire, event flags)
├── CoopRules_DT            (MaxPlayers, TargetPartySize, opsi save)
└── EnemyScaling_DT         (multiplier HP per jumlah pemain: P1..P7)
```

ℹ️ `SG_` = SaveGame (Blueprint turunan kelas `SaveGame`). Kalau mau lebih ketat
mengikuti AGENTS.md, tambahkan `SG_` ke tabel prefix di dokumen itu.

Nama mengikuti standar proyek (AGENTS.md): `BP_` actor, `BPAC_` komponen, `WBP_` widget,
`DT_` Data Table.

ℹ️ Untuk aset data, kamu kini memakai **konvensi suffix** (tipe di belakang nama):
`CoopGateState_B_E` (Enum), `CoopRules_B_S` / `EnemyScalingRow_B_S` (Struct),
`CoopRules_DT` / `EnemyScaling_DT` (Data Table). Itu pilihan pemilik proyek; dokumen ini
mengikutinya. Aset lain (`BP_`, `WBP_`, `SG_`) belum di-rename ke pola suffix.
`EnemyScaling_DT` mengikuti pola; kalau nama finalmu berbeda, rename dan samakan.

### 0.4 Ruang lingkup

✅ **Termasuk:** co-op **hingga 7 pemain**, host listen server, join LAN/Radmin atau IP,
sinkronisasi gerak/serangan/HP, scaling HP musuh, gate "waiting for players", respawn
bonfire, pindah level bersama, **mode solo offline** dengan progress karakter yang sama.

❌ **Tidak termasuk:** matchmaking publik, dedicated server, anti-cheat, PvP/invasion,
drop-in acak tanpa aturan, split screen, voice chat, cross-platform, UI party lengkap.

### 0.5 Tiga mode bermain

| Mode | Cara masuk | Session? | Dunia siapa? | Save |
|---|---|---|---|---|
| **Solo** | Menu → Play Solo | Tidak | Milik sendiri | `SG_Character` + `SG_World` sendiri |
| **Host** | Menu → Host Co-op | Ya (7 kursi) | Milik host | `SG_Character` host + `SG_World` host |
| **Join** | Menu → Join (LAN/IP) | Ya | Milik host | `SG_Character` sendiri (`SG_World` tidak disentuh) |

ℹ️ Mode solo **tidak boleh** bergantung pada Online Subsystem, session, atau jaringan.
Solo harus tetap jalan walau internet mati.

---

## 1. Konsep Dasar

### 1.1 Multiplayer = satu dunia, banyak salinan

Setiap mesin menjalankan **salinan dunia yang sama**: level, actor, komponen, variabel.
Bedanya: server punya salinan yang dianggap benar; client punya salinan untuk ditampilkan
dan menunggu kabar dari server.

```
                 ┌─────────────────────────────┐
                 │  SERVER (PC host)           │
                 │  dunia asli + aturan        │
                 │  HP, posisi, damage, AI     │
                 └───────────┬─────────────────┘
                    kirim    │    terima
                 (replikasi) │    (input/niat)
        ┌──────────────┬─────┴──────┬──────────────┐
        ▼              ▼            ▼              ▼
   CLIENT 1       CLIENT 2     CLIENT 3  ...  CLIENT 6
   (host)         (guest)      (guest)        (guest)
   kamera+input   kamera+input kamera+input   kamera+input
```

Poin kunci: **client tidak "punya" HP musuh**. Client hanya menerima angka terbaru dari
server untuk ditampilkan. Mengubah angka di client tidak berpengaruh ke server.

### 1.2 Server adalah wasit

| Keputusan | Dihitung di mana | Kenapa |
|---|---|---|
| Posisi karakter | Server (dengan prediksi di client) | Tidak tembus dinding / teleport |
| Stamina berkurang | Server | Tidak bisa spam serangan |
| Serangan mengenai musuh | Server | Tidak bisa "hit" dari jauh |
| HP musuh (termasuk scaling) | Server | Konsisten untuk semua pemain |
| Kapan gate/portal terbuka | Server | Tidak ada yang masuk boss sendirian |
| Kamera & mouse | Client (lokal) | Tidak perlu dikirim |
| Suara langkah | Client (lokal) | Kosmetik, cukup di tiap mesin |

ℹ️ **Prediksi gerak** sudah bawaan engine: client langsung menggerakkan karakternya
supaya responsif, lalu server mengoreksi kalau melenceng. Kita **tidak** membuat sistem
prediksi sendiri.

### 1.3 Tiga lapisan yang harus jalan

```
LAPISAN 1 — KONEKSI
  "PC lain bisa menemukan & menyambung ke host"
  alat: Session (Create/Find/Join) atau IP langsung + port 7777

LAPISAN 2 — SINKRONISASI
  "Setelah tersambung, apa yang disalin?"
  alat: Replication, RepNotify, RPC, ownership

LAPISAN 3 — OTORITAS GAMEPLAY
  "Siapa yang berhak memutuskan hasil?"
  alat: HasAuthority / server RPC / GameMode di server
```

Banyak pemula berhenti di lapisan 1. Akibatnya: sudah "tersambung", tapi pemain lain
diam di tempat dan tidak bisa memukul apa pun.

### 1.4 Apa yang otomatis vs yang harus dibuat

| Fitur | Otomatis? | Catatan |
|---|---|---|
| Posisi & rotasi karakter berjalan | ✅ | `CharacterMovement` sudah replikasi |
| Animasi lari/idle | ✅ | Dihitung lokal di tiap mesin |
| Spawn pawn untuk tiap pemain | ✅ | Dari `Default Pawn Class` |
| Melihat pemain lain | ✅ | Asal actor `Replicates` |
| Serangan terlihat semua pemain | ❌ | Montage harus dimulai dari **server** |
| HP musuh sama di semua layar | ❌ | `Replicated` + RepNotify |
| **Scaling HP sesuai jumlah pemain** | ❌ | Data Table + server + komponen musuh |
| **Gate "waiting for players"** | ❌ | GameState + server RPC |
| Suara langkah pemain lain | ✅ | Notify jalan lokal di tiap mesin |
| Menu host/join | ❌ | `WBP_Coop_Menu` |
| Pindah level bersama | ⚠️ | Host panggil `Open Level (... ?listen)` |
| Save solo ↔ co-op | ❌ | Dibagi dua file: `SG_Character` vs `SG_World` (lihat 1.9) |

### 1.5 Hasil akhir yang bisa dilihat

1. Pemain memilih **Solo**, **Host**, atau **Join**.
2. Host membuat sesi 7 kursi; 1–6 teman join lewat LAN/Radmin atau IP.
3. Semua berada di dunia yang sama, saling melihat, gerak tersinkron.
4. Serangan/dodge terlihat semua pemain; HP musuh sama di semua layar.
5. HP musuh otomatis naik sesuai jumlah pemain (normal +20% / boss +100% per pemain
   tambahan), dihitung server.
6. Saat masuk portal boss, muncul **"Waiting for other player 3/7"** sampai semua siap.
7. Mati → respawn di bonfire; host pindah level → semua ikut.
8. Karakter yang sama bisa dipakai main **solo offline**; souls/item terbawa.

### 1.6 Tanya-Jawab Pemula

#### 1) "Apakah variabel akan bertabrakan?"

**Tidak.** Variabel menempel pada **instance actor di mesin itu**, bukan global.

Contoh `MrVictim_BP_C` di sesi 7 pemain:

- Di server ada 7 salinan pawn (satu per pemain).
- Di tiap PC ada 7 salinan pawn (milik sendiri + 6 remote).
- Variabel `LastFootstepSurfaceDebug` di tiap salinan berdiri sendiri.

Yang **bisa** terjadi adalah **desync**:

| Penyebab | Contoh | Solusi |
|---|---|---|
| Variabel tidak `Replicated` | HP musuh hanya berubah di layar host | Centang **Replicated** / `ReplicatedUsing` |
| Client mengubah nilai server | Client mengurangi HP musuh sendiri | Ubah hanya di server (`Switch Has Authority`) |
| Membaca data server-only | `Get Game Mode` di client → `None` | Pakai `GameState` / `PlayerState` |
| UI polling | Bar HP telat/berkedip | RepNotify + Event Dispatcher |
| Montage dari client | Serangan hanya terlihat sendiri | Mulai montage dari server |
| Scaling dihitung di client | HP musuh beda tiap layar | Hitung di server, replikasi hasilnya |

Aturan praktis:

- Data yang harus sama → `Replicated` (+ RepNotify kalau UI butuh).
- Data debug/kosmetik → **tidak perlu** replikasi (`LastFootstepSurfaceDebug` aman lokal).
- Data server-only → jangan dibaca client (`GameMode`).
- Data read-only (`Footsteps_PDA`, Data Table) → aman, tapi semua pemain harus pakai
  **build yang sama**.

#### 2) "Apakah co-op bisa tanpa `Event Tick`?"

**Bisa, dan sistem ini memang dirancang tanpa Tick di Blueprint.**

Alasannya: di Unreal, sinkronisasi **sudah dikerjakan C++ engine tiap net tick**:

| Kebutuhan | Di Unity biasanya | Di UE |
|---|---|---|
| Kirim posisi pemain | `Update()` + kirim manual | `CharacterMovementComponent` (native) |
| Interpolasi pemain remote | `Update()` + Lerp manual | Native net smoothing |
| Deteksi perubahan nilai | `Update()` polling | Replication delta + RepNotify |
| Animasi | `Update()` state | Anim Blueprint + State Machine |

Jadi "tick" tidak hilang — ia pindah ke kode engine. Blueprint kita hanya menangani
**event**:

- `BeginPlay`, input action, overlap, interact, `RepNotify`, Event Dispatcher, timer.
- Contoh periodik yang sah: `Set Timer by Event` 0.5–1 detik untuk skor/ping/UI.
  Timer **tidak direplikasi**; kalau butuh di server, pasang timernya di server.

Kapan Tick masih boleh? Hampir tidak pernah. Aturan proyek: hanya kalau benar-benar
tidak ada alternatif, wajib ada komentar alasan, `Set Tick Interval ≥ 0.05`, dan
`bStartWithTickEnabled` diatur. Untuk co-op ini, **tidak ada kebutuhan Tick**.

⚠️ Ingat: `Event Tick` di multiplayer jalan di **server dan semua client** untuk actor
yang ada di sana. Satu Tick di karakter = 7 kali kerja (server + 6 client) + biaya
jaringan. Itu alasan utamanya dilarang, bukan hanya soal FPS.

#### 3) "Berapa berat untuk 7 pemain?"

Tidak gratis, tapi terukur. Perkiraan tambahan **per pemain remote** yang dirender:

| Sumber | Per pemain | 6 pemain remote |
|---|---|---|
| Draw/GPU (1 skeletal mesh) | +0,8–1,5 ms | +4,8–9 ms |
| Game thread (Anim BP + movement) | +0,3–0,6 ms | +1,8–3,6 ms |
| Jaringan (server) | +0,05–0,2 ms | +0,3–1,2 ms |

Dari baseline 21,98 ms → host 7 pemain: **±24–27 ms Game**, **±25–31 ms GPU/Draw**.
Itu masih di bawah 33,3 ms **kalau scene-nya hanya karakter**. Tambah musuh, efek, dan
bayangan → bisa melewati 30 FPS di GT 640.

Kesimpulan jujur:

- **Host GT 640 + 7 pemain + musuh banyak = berat.** Target realistis di mesin itu
  adalah **4 pemain**.
- 7 pemain bisa, dengan syarat: host lebih kuat (6 core+), LOD/URO aktif, bayangan
  pemain remote dimatikan, update rate diturunkan, dan area boss tidak terlalu ramai.
- Semua PC harus cukup kuat, karena **tiap client juga merender 6 karakter lain**.

#### 4) "Possible optimize di PC kentang?"

Bisa, karena game linear, level kecil (`Levels/Basic` ±26 actor), dan kita tidak memakai
Tick. Optimasi yang dipakai:

| Teknik | Efek |
|---|---|
| Replikasi hanya yang berubah | Hemat bandwidth |
| `Net Update Frequency` 10–20 Hz untuk properti/AI jauh | Hemat CPU & paket |
| **Dormancy** properti statis | Berhenti dikirim setelah awal |
| `Net Cull Distance` | Actor jauh tidak dikirim |
| UI lewat **RepNotify + Dispatcher** | Tidak ada polling |
| Anim Update Rate Optimization (URO) | Animasi jauh di-update lebih jarang |
| Matikan shadow/camera pawn remote | Hemat GPU |
| Tanpa `Event Tick` | Game thread ringan |
| Audio concurrency max 3 (sudah ada) | Voice tidak menumpuk |

Target: **Game < 30 ms**, **upload host < 2 Mbps untuk 7 pemain**, **ping < 150 ms**.

#### 5) "Radmin cukup? Bagaimana untuk 7 orang?"

- **2–4 pemain:** Radmin nyaman.
- **7 pemain:** Radmin tetap bisa, tapi host meng-upload ke 6 orang lewat relay.
  Kalau upload rumah kecil (mis. 10 Mbps) masih cukup, tapi ping bisa naik.
  Alternatif lebih baik: **ZeroTier** atau **Tailscale** (routing lebih bagus, gratis).
- **Rilis publik:** tetap **Steam / EOS**. Pemain tidak perlu install VPN, ada invite
  dan daftar teman.

Yang penting: kode host/join **sama** untuk Null, Steam, dan EOS — hanya config/plugin
yang berubah.

#### 6) "Progress solo ↔ co-op bagaimana?"

Sudah diputuskan: **Opsi A** dengan **dua file save** (model Remnant).
Karakter (`SG_Character`) dibawa dua arah; dunia (`SG_World`) hanya maju saat kamu
host. Detail isi file, aturan per mode, dan kapan save ada di **1.9**.

#### 7) "Siapa yang menyimpan save? Bisa cheat?"

- **Host** menulis `SG_World` (bos, pintu, bonfire, event).
- **Tiap pemain** menulis `SG_Character` miliknya di PC masing-masing.
- Guest **tidak pernah** menulis dunia host.
- Guest bisa mengedit save karakternya sendiri (tidak ada anti-cheat) — wajar untuk
  co-op teman. Kalau nanti publik, profil harus disimpan/divalidasi di backend
  (Steam/EOS).

#### 8) "Kalau host mati / keluar?"

Keputusan desain (Bagian 9): sesi bubar (gaya Souls) atau semua respawn. Guest yang
keluar **tidak boleh** membuat host crash: tangani `OnFailure`/disconnect → kembali ke
menu.

### 1.7 Di mana data disimpan (penting!)

| Data | Tempat yang benar | Replikasi? | Kenapa |
|---|---|---|---|
| HP & stamina pemain | Actor Component di pawn (`BPAC_Health`) | Ya + RepNotify | Nilai milik pemain, server wasit |
| Nama, souls, `bReady`, bonfire terakhir | `PlayerState` | Ya | Bertahan saat pawn mati/respawn |
| Jumlah pemain, ready count, gate state | `GameState` | Ya | Data dunia bersama |
| Aturan game (max player, scaling) | `GameMode` + `CoopRules_DT` | Server saja | Client tidak punya GameMode |
| Pilihan menu / info sesi / status save | `GameInstance` | Tidak (per mesin) | Bertahan saat pindah level |
| Data suara, stats senjata, multiplier HP | Data Asset / Data Table | Tidak dikirim | Read-only, sama di semua build |
| Save karakter | `SG_Character` (SaveGame lokal) | Tidak | Ditulis pemain itu sendiri |
| Save dunia | `SG_World` (SaveGame host) | Tidak | Hanya host/server yang menulis |
| Teks debug, last surface | Aktor debug / variabel lokal | Tidak | Kosmetik |

**Kesalahan klasik:** menaruh HP atau jumlah pemain di `GameMode`. Di client,
`GameMode` = `None` → UI error `Accessed None`.

### 1.8 Siapa punya salinan apa

| Kelas | Server | Client pemilik | Client lain | Catatan |
|---|---|---|---|---|
| `GameMode` | ✅ | ❌ | ❌ | Jangan pernah diakses dari client |
| `GameState` | ✅ | ✅ | ✅ | Data dunia bersama |
| `PlayerState` | ✅ | ✅ | ✅ | Satu per pemain |
| `PlayerController` | ✅ | ✅ (milik sendiri) | ❌ | Client lain tidak valid |
| Pawn | ✅ | ✅ | ✅ | Salinan remote = simulated proxy |
| `GameInstance` | ✅ | ✅ | ✅ | Tidak sinkron antar mesin |
| Data Asset / Data Table | ✅ | ✅ | ✅ | Read-only, tidak dikirim |
| Widget UI | ❌ | ✅ | ✅ | Dibuat lokal per pemain |

### 1.9 Solo, Co-op, dan Dua File Save (Model Remnant)

#### Keputusan yang sudah diambil

- **7 pemain total = 1 host + 6 guest** (bukan 7 guest + host).
- **Progress: Opsi A** — dunia hanya milik host, karakter terbawa dua arah.
- Save dipisah menjadi **dua file**, mengikuti model *Remnant: From the Ashes*.

#### Dua file save

| File | Nama (rencana) | Isi | Ditulis oleh |
|---|---|---|---|
| **Save 1 — Karakter** | Kelas `SG_Character`, slot `Char_<nama>_01` | Level, souls, atribut (Vigor/Endurance/…), inventory, equipment, item, estus, penampilan, statistik, playtime | Pemain itu sendiri |
| **Save 2 — Dunia** | Kelas `SG_World`, slot `World_<nama>_Main` | Progress cerita, boss mati, bonfire menyala, event flag, pintu/gerbang, item dunia, state NPC, level terakhir | **Host saja** (server) |

Analogi Remnant:

```
Remnant                         Proyek kita
────────                        ────────────
character save   ────────────►  SG_Character  (bawa ke mana-mana)
world save       ────────────►  SG_World      (hanya milik host)
```

#### Apa masuk file mana (contoh)

| Data | `SG_Character` | `SG_World` | Catatan |
|---|---|---|---|
| Level & atribut karakter | ✅ | ❌ | Milik pemain |
| Souls / currency | ✅ | ❌ | Dibawa antar mode |
| Inventory & equipment | ✅ | ❌ | Termasuk item unik |
| Estus / consumable | ✅ | ❌ | |
| Penampilan & nama | ✅ | ❌ | "Settingan character" |
| Boss sudah mati | ❌ | ✅ | Flag dunia |
| Bonfire menyala / checkpoint | ❌ | ✅ | Dunia host |
| Pintu, gerbang, lift, event | ❌ | ✅ | Flag dunia |
| Item yang diambil dari dunia | ❌ | ✅ | Supaya tidak respawn |
| NPC state / dialog | ❌ | ✅ | |
| Setting grafis/audio/keybind | ❌ | ❌ | Pakai `GameUserSettings` engine, bukan save game |

#### Aturan per mode

| Mode | Membaca | Menulis |
|---|---|---|
| **Solo** | `SG_Character` sendiri + `SG_World` sendiri | Keduanya |
| **Host** | `SG_Character` host + `SG_World` host | Keduanya (guest tidak disimpan host) |
| **Guest** | `SG_Character` sendiri + dunia host (di memori) | **Hanya `SG_Character` sendiri** |

Konsekuensi yang harus dipahami:

- **Co-op → Solo:** karakter (level/souls/item) terbawa; **dunia solo tidak berubah**.
- **Solo → Co-op (host):** mainkan duniamu dengan karakter yang sudah kuat.
- **Solo → Co-op (guest):** bawa karakter ke dunia teman; duniamu aman.
- **Guest mengambil item unik di dunia host:** item masuk `SG_Character` guest, tetapi
  pintu di dunia guest tetap tertutup sampai dia membukanya sendiri. Ini konsisten
  dengan Opsi A. Karena itu **jangan** memakai item unik sebagai "kunci cerita dunia";
  kunci tetap flag di `SG_World` host.

#### Alur load/save per mode

```
Solo
  Load SG_Character (slot sendiri)
  Load SG_World (slot sendiri)
  Open Level Basic (tanpa listen)

Host
  Load SG_Character host + SG_World host
  Create Session (7 kursi) → Open Level Basic?listen

Guest
  Load SG_Character sendiri
  Join Session / open IP
  (SG_World guest TIDAK dibuka dan TIDAK ditulis)
```

#### Kapan save?

| Momen | Disimpan |
|---|---|
| Istirahat di bonfire | `SG_Character` **semua** pemain + `SG_World` host |
| Boss mati | Souls semua pemain (karakter) + flag boss (`SG_World` host) |
| Naik level / allocate stat | `SG_Character` pemain itu |
| Keluar ke menu | `SG_Character` sendiri (+ `SG_World` kalau host) |
| Mati | Tidak perlu (respawn dari bonfire) |

Aturan: **jangan save di tengah combat**; tunggu state stabil (bonfire/menu).

#### Penamaan slot & versi

| Item | Contoh | Aturan |
|---|---|---|
| Slot karakter | `Char_Fikifow_01` | Satu slot per karakter (bisa 2–3 slot) |
| Slot dunia | `World_Fikifow_Main` | Satu dunia per pemain |
| Versi save | `SaveVersion` (Integer) | Wajib ada di kedua file |
| Backup | `Char_Fikifow_01_bak` | Simpan backup sebelum overwrite (opsional, disarankan) |

ℹ️ Tanpa akun (Null OSS), "identitas pemain" bisa memakai nama yang diketik di menu.
Saat pindah ke Steam/EOS, ganti dengan SteamID/EOSID — **format save tetap sama**.

ℹ️ **Dunia per karakter atau per pemain?** Rekomendasi: satu `SG_World` **per slot
karakter** (`World_Fikifow_01`, `World_Fikifow_02`) supaya ganti karakter tidak
mencampur progress cerita. Kalau kamu ingin semua karakter berbagi satu dunia, pakai
satu slot `World_Fikifow_Main` — konsekuensinya, karakter baru langsung melihat boss
yang sudah mati.

⚠️ **Jangan** menyimpan ke save:
`bReady`, posisi pawn, kecepatan, state combat, referensi actor, atau ID koneksi.
Semua itu state sementara yang harus dibuat ulang saat load.

#### Otoritas & keamanan

- Server memberi souls/item; client menulis `SG_Character` miliknya.
- Host menulis `SG_World`; guest **tidak pernah** menulis dunia host.
- Guest bisa mengedit save lokalnya (tidak ada anti-cheat) — wajar untuk co-op teman.
  Kalau nanti publik, profil harus disimpan/divalidasi di backend (Steam/EOS).


### 1.10 Scaling HP Musuh Berdasarkan Jumlah Pemain

#### Rumus

Dengan **N = jumlah pemain di sesi** (termasuk host):

```
HP Normal = BaseHP × (1 + 0,20 × (N - 1))
HP Boss   = BaseHP × (1 + 1,00 × (N - 1))
```

| Pemain (N) | Normal | Boss |
|---|---|---|
| 1 (solo) | 100% | 100% |
| 2 | 120% | 200% |
| 3 | 140% | 300% |
| 4 | 160% | 400% |
| 5 | 180% | 500% |
| 6 | 200% | 600% |
| 7 | 220% | 700% |

ℹ️ Angka ini **hanya HP**. Damage musuh tidak berubah. Kalau nanti terasa terlalu
mudah/susah, ubah di `EnemyScaling_DT` — **jangan** hardcode di graph.

#### Aturan implementasi

1. **Hitung di server saja**, simpan hasilnya di komponen HP musuh (replikasi).
2. **Jangan hitung ulang tiap frame.** Hanya saat:
   - musuh pertama kali aktif (spawn/encounter start), atau
   - jumlah pemain berubah (`RepNotify` dari GameState).
3. **Jangan kalikan dua kali.** Kalau scaling dipanggil dua kali, HP jadi 1,2 × 1,2.
   Simpan `BaseHealth` dan `AppliedMultiplier`; hitung dari `BaseHealth`, bukan dari
   `MaxHealth` saat ini.
4. **Boss dikunci saat fight mulai.** Join di tengah boss ditolak (lihat 1.11), jadi HP
   boss tidak berubah-ubah.
5. **Pembulatan:** `Round`, minimal 1.
6. Kalau pemain keluar saat fight biasa berjalan, boleh rescale **dengan menjaga
   persentase HP**:

   ```
   NewMax = Round(BaseHP × NewMultiplier)
   Health = Clamp(Health × NewMax / OldMax, 1, NewMax)
   MaxHealth = NewMax
   ```

#### Kenapa scaling perlu hati-hati di level linear

Musuh di level sudah ditempatkan sebelum pemain join. Kalau `BeginPlay` musuh dihitung
saat level load (pemain masih 1), HP-nya jadi 100% dan tidak pernah naik. Karena itu:

- **Jangan** scaling di `BeginPlay` musuh yang ditempatkan di level.
- Scaling saat **encounter aktif** (pemain masuk area / aggro pertama), atau
- reaktif saat jumlah pemain berubah (dengan aturan nomor 6).

### 1.11 Gate "Waiting for Other Player X/Y"

#### Tujuan

Mencegah bug klasik co-op:

- Satu pemain masuk boss sendirian → boss scaling salah, pemain lain terkunci di luar.
- Cutscene/event besar jalan tanpa semua pemain.
- Pemain yang masih loading ketinggalan trigger.

#### Konsep

```
Pemain menyentuh portal / kabut boss
  → prompt: "Teken E untuk siap"
  → Server RPC: SetReady(true)
  → GameState menghitung: ReadyCount / TotalCount
  → UI semua pemain: "Waiting for other player 3/7"
  → jika ReadyCount == TotalCount:
        server buka gate (collision off, VFX multicast, travel/teleport)
```

Teks menyesuaikan jumlah pemain di sesi: main berempat → `1/4`; bertujuh → `1/7`.

#### Aturan

| Aturan | Alasan |
|---|---|
| Hanya **server** yang membuka gate | Client tidak bisa memaksa masuk |
| `TotalCount` = jumlah pemain terhubung (bukan selalu 7) | Main 4 orang tidak menunggu 7 |
| Pemain mati **otomatis dianggap siap** (atau dikecualikan) | Tidak memblokir gate |
| Pemain keluar saat menunggu → hitung ulang | Tidak deadlock |
| Gate reset saat dibatalkan / pindah level | `bReady` tidak terbawa |
| Join ditolak saat boss fight | Scaling & state boss tidak berubah |
| (Opsional) `TargetPartySize` di menu | Host mau menunggu 7 walau baru 4 masuk |
| (Opsional) timeout 60 detik → semua siap | Menghindari nunggu selamanya |

#### Data & UI

- `BP_Coop_PlayerState.bReady` (Bool, Replicated).
- `BP_Coop_GameState.ReadyCount`, `TotalCount`, `GateState`
  (Enum `CoopGateState_B_E`: `Closed`, `Counting`, `Open`), semua Replicated + RepNotify.
- `WBP_Coop_Waiting`: bind ke dispatcher GameState →
  `Waiting for other player {ReadyCount}/{TotalCount}`.
- `BP_Coop_Gate`: trigger + RPC + buka collision + VFX multicast.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa dipilih | Kalau pakai alternatif |
|---|---|---|
| **Listen Server** | 7 pemain tanpa biaya hosting; paling sederhana | Dedicated: perlu build server + hosting + matchmaking |
| **Null OSS + LAN session** | Gratis, tanpa akun, jalan di Radmin/ZeroTier | Steam/EOS dari awal: setup lebih lama (tapi bisa dipindah nanti) |
| **Join IP langsung (`open ip:7777`)** | Selalu bekerja walau broadcast diblokir | Hanya discovery: bisa gagal di jaringan tertentu |
| **Server-authoritative damage/HP/scaling** | Satu sumber kebenaran; anti desync | Client-authoritative: HP beda tiap layar, bisa dicurangi |
| **CharacterMovement bawaan** | Prediksi + koreksi sudah teruji | Menulis sinkronisasi sendiri: rubber-banding |
| **`ReplicatedUsing` + Dispatcher** untuk UI | UI update saat berubah, tanpa polling | Tick/polling: boros dan telat |
| **Server RPC untuk aksi** (serang, dodge, ready) | Server memvalidasi; hasil konsisten | Aksi diproses lokal: hasil beda tiap layar |
| **Multicast hanya untuk efek** | Terlihat semua tanpa paket tiap frame | Multicast tiap frame: bandwidth & CPU terbuang |
| **Scaling lewat `EnemyScaling_DT`** | Angka bisa diubah tanpa compile; aturan proyek data-driven | Hardcode 1,2 / 2,0: tiap tuning harus edit graph |
| **Scaling di encounter, bukan BeginPlay** | Pemain sudah join saat angka dihitung | BeginPlay: scaling terkunci di 100% |
| **Gate di `GameState` + server RPC** | Semua client melihat hitungan sama; server yang membuka | Gate lokal per client: ada yang masuk duluan |
| **Tanpa `Event Tick`** | Hemat CPU 4-core; tidak ×7 mesin | Tick: Game thread naik, FPS turun |
| **SFX footstep tetap lokal** | Anim notify sudah jalan di tiap mesin | Multicast footstep: suara dobel, paket boros |
| **Debug printer tidak direplikasi** | Tiap mesin cukup datanya sendiri | Replikasi teks debug: paket terbuang tiap 0,1 s |
| **Dua file save dipisah** | Solo ↔ co-op aman, urutan cerita tidak rusak | Satu save global: konflik host/guest, cerita bisa loncat |
| **7 `PlayerStart`** | Tiap pemain spawn di titik berbeda | 1 start: 7 kapsul bertumpuk & saling dorong |

---

## 3. Alur Logika (Flow)

### 3.1 Host membuat sesi

```
WBP_Coop_Menu → tombol HOST (On Clicked)
  ├─ Create Session
  │     Player Controller = Get Player Controller (0)
  │     Public Connections = 7      (termasuk host; kalau versimu tidak menghitung
  │                                  host, pakai 8)
  │     Use LAN = ✓
  │     Use Lobbies = ✗
  ├─ On Success → Open Level (by Name)
  │     Level Name = Basic
  │     Options   = listen
  └─ On Failure → Text_Status = "Gagal membuat sesi"
```

### 3.2 Guest join

**Cara A — LAN session (Radmin / ZeroTier):**

```
WBP_Coop_Menu → tombol JOIN
  ├─ Find Sessions (Max Results 20, Use LAN ✓)
  ├─ On Success → Branch (Results.Length > 0)
  │     True  → For Each Loop → WBP_Coop_Row (SessionResult) → Add Child
  │     False → Text_Status = "Tidak ada sesi"
  └─ On Failure → Text_Status = "Pencarian gagal"
```

Saat baris diklik:

```
WBP_Coop_Row → Join Session (Player Controller, Search Result)
  ├─ On Success → engine otomatis travel (jangan panggil Open Level lagi!)
  └─ On Failure → Text_Status = "Gagal join (penuh / sesi hilang)"
```

**Cara B — IP langsung (paling andal):**

```
Console (~) → open 26.x.x.x:7777
```

### 3.3 Gerak pemain (otomatis)

```
Client tekan W
  → Enhanced Input (hanya di client itu)
  → Add Movement Input
  → CharacterMovement mengirim gerakan ke server
  → server memvalidasi & menyimpan posisi
  → server mereplikasi posisi ke semua client
  → semua pemain melihat karakter itu berjalan
```

### 3.4 Serangan & damage

```
Client klik kiri
  ├─ (lokal) mainkan montage + efek supaya responsif
  └─ Server RPC "RequestAttack"
        └─ SERVER:
             ├─ validasi: hidup? stamina cukup? tidak sedang roll?
             ├─ Play Anim Montage (dari server → terlihat semua client)
             ├─ hit detection DI SERVER
             └─ Apply Damage ke target DI SERVER
                   └─ Health (ReplicatedUsing=OnRep_Health)
                        └─ Dispatcher OnHealthChanged → WBP_HealthBar (tiap client)
```

### 3.5 Scaling HP musuh saat encounter

```
Musuh diaktifkan (pemain masuk area / aggro pertama) DI SERVER
  ├─ N = GameState.TotalCount (server)
  ├─ Row = Get Data Table Row (EnemyScaling_DT, "P" + N)
  ├─ Mult = bIsBoss ? Row.BossEnemies_HP_Multiplier : Row.OrdinaryEnemies_HP_Multiplier
  ├─ MaxHealth = Round(BaseHealth × Mult)
  └─ Health = MaxHealth  → replikasi ke client
```

Saat jumlah pemain berubah:

```
GameState.OnRep_TotalCount (server)
  ├─ untuk tiap musuh hidup yang belum aggro → recalc dari BaseHealth
  └─ untuk musuh sedang fight → jaga persentase HP (lihat 1.10)
```

⚠️ Jangan memanggil scaling dari `BeginPlay` musuh yang sudah ditempatkan di level.

### 3.6 Gate portal / boss

```
Pemain overlap gate → prompt
  → Server RPC SetReady(true)   (validasi: dekat gate? hidup?)
  → PlayerState.bReady = true
  → GameState hitung ulang ReadyCount → RepNotify → UI "Waiting 3/7"
  → jika ReadyCount == TotalCount:
        GateState = Open (replikasi)
        server: collision off + VFX multicast
        (opsional) Open Level / teleport
```

Jika semua pemain sudah siap tapi ada yang keluar → hitung ulang; jika gate belum
dibuka, tetap menunggu; kalau sudah dibuka, tidak perlu ditutup lagi.

### 3.7 Mati & respawn

```
SERVER: Health <= 0
  ├─ State = Dead (replikasi)
  ├─ matikan input/movement
  ├─ Timer 3 detik (bukan Tick)
  └─ respawn di bonfire terakhir
        ├─ lokasi dari PlayerState/GameState (replikasi)
        └─ HP/stamina reset DI SERVER
```

Aturan siapa respawn di mana = keputusan desain (Bagian 9).

### 3.8 Pindah level bersama

```
SERVER (host) → Open Level (by Name)
   Level Name = L_Next
   Options    = listen
        → host pindah
        → engine memerintahkan semua client ikut
```

⚠️ Jangan memanggil `Open Level` dari client untuk pindah bersama.

### 3.9 Solo / offline dan save (dua file)

```
Menu → Play Solo
  ├─ Load SG_Character (slot sendiri)
  ├─ Load SG_World (slot sendiri)
  └─ Open Level Basic (tanpa "listen")

Menu → Host Co-op
  ├─ Load SG_Character host + SG_World host
  ├─ Create Session (7 kursi = 1 host + 6 guest)
  └─ Open Level Basic?listen

Guest join
  ├─ Load SG_Character sendiri
  ├─ SG_World guest TIDAK dibuka (dunia = host, di memori)
  └─ Join Session / open ip:7777

Bonfire (server)
  ├─ semua client menulis SG_Character masing-masing
  └─ host menulis SG_World
```

ℹ️ Guest yang keluar dari sesi langsung menulis `SG_Character`-nya. Dunia guest tetap
seperti terakhir kali dia host/solo.

### 3.10 SFX & debug (kosmetik, tetap lokal)

```
Animasi berjalan di tiap mesin (termasuk pawn remote)
  → Footsteps_ANotify → PlayFootstep → trace → Footsteps_PDA
  → Play Sound at Location (LOKAL)
```

Langkah pemain lain otomatis terdengar tanpa RPC. Jangan diubah menjadi multicast.

### 3.11 Ringkasan pin exec yang sering salah

| Situasi | Yang benar |
|---|---|
| Host mulai | `Create Session → On Success → Open Level (listen)` |
| Guest join | `Find Sessions → Join Session` (tanpa Open Level) |
| Aksi pemain | `Server RPC` → validasi → ubah nilai di server |
| UI update | `RepNotify → Dispatcher → Set Text` |
| Scaling HP | server, saat encounter / jumlah pemain berubah |
| Gate | server RPC → GameState → server buka gate |
| Pindah level | hanya dari server, `?listen` |
| Solo | tanpa session, `Open Level` biasa |

---

## 4. Catatan Performa Low-Spec

### 4.1 Anggaran & baseline terukur

Baseline proyek (PIE 1280×720, 1 pemain):

| Metrik | Nilai | Anggaran |
|---|---|---|
| FPS | 45,49 | ≥30 |
| Frame time | 21,98 ms | ≤33,3 ms |
| Game | 21,98 ms | <30 ms |
| Draw | 20,09 ms | <30 ms |
| GPU | 21,71 ms | <30 ms |
| Prims | 191,1 K | <220 K |
| VRAM | 302 / 445 MB | <900 MB |

### 4.2 Perkiraan biaya per jumlah pemain

| Pemain | Remote pawn | Game (est.) | Draw/GPU (est.) | FPS (est.) | Catatan |
|---|---|---|---|---|---|
| 1 | 0 | 22 ms | 22 ms | 45 | Baseline |
| 2 | 1 | 22–23 ms | 23–24 ms | 41–43 | Aman |
| 4 | 3 | 23–24 ms | 24–26 ms | 36–40 | **Target realistis GT 640** |
| 7 | 6 | 24–27 ms | 25–31 ms | 30–36 | Butuh optimasi + host kuat |

Angka ini **hanya karakter** (belum musuh/efek). Kalau ada 6 musuh aktif, tambahkan
±2–5 ms. Karena itu 7 pemain di GT 640 **tidak dijamin** 30 FPS.

### 4.3 Upload host (sering dilupakan)

Host mengirim data ke **setiap** client:

| Pemain | Perkiraan upload host |
|---|---|
| 2 | 10–40 KB/s |
| 4 | 30–120 KB/s |
| 7 | 60–240 KB/s (±0,5–2 Mbps) |

Upload rumah 10 Mbps masih cukup, tapi kalau ada stream/unduhan lain, ping bisa naik.
Radmin merelay lewat server mereka; ZeroTier/Tailscale biasanya lebih efisien.

### 4.4 Aturan replikasi hemat (khusus 7 pemain)

1. Properti statis → **Dormancy: Dormant All** setelah nilai awal terkirim.
2. `Net Update Frequency` 10–20 untuk properti/AI jauh; biarkan pawn yang dikendalikan.
3. `Net Cull Distance Squared` untuk properti kecil.
4. Matikan **shadow** dan kamera pawn remote (`Cast Shadow = false`,
   `SpringArm/Camera Set Active false`).
5. Animasi: aktifkan **URO** (`bEnableUpdateRateOptimizations`) dan LOD skeletal.
6. UI: RepNotify, bukan Tick.
7. Multicast hanya untuk event (serangan kena, gate terbuka).
8. Jangan replikasi teks debug / `LastFootstepSurfaceDebug`.
9. `bOnlyRelevantToOwner` untuk data yang hanya perlu dilihat pemilik.
10. Tanpa `Event Tick`; timer untuk UI/skor.

### 4.5 Satu PC vs banyak PC

| Skenario | Beban | Kesimpulan |
|---|---|---|
| 7 window PIE di 1 PC | 7 viewport + server + editor | Sangat berat; hanya untuk uji logika |
| Host + beberapa client 1 PC (2 proses) | 2 proses, masing-masing render | Lebih realistis, tetap dobel |
| **Beberapa PC (Radmin/ZeroTier)** | Tiap PC render 1 view | Kondisi sebenarnya |
| Dedicated server + 7 client | Server tanpa render | Paling adil, tapi butuh mesin/hosting |

Rekomendasi: host di PC terkuat; uji akhir di beberapa PC + **packaged build**.

### 4.6 Cara mengukur (wajib)

```
stat fps            → FPS & frame time
stat unit           → Game / Draw / GPU (merah = masalah)
stat net            → Ping, In, Out, Loss per koneksi
stat game           → rincian game thread
t.MaxFPS 30         → kunci 30 FPS (opsional saat uji)
```

Uji jaringan buruk (non-Shipping):

```
NetEmulation.PktLag 120
NetEmulation.PktLagVariance 30
NetEmulation.PktLoss 2
```

Atau **Play → Advanced Settings → Enable Network Emulation** → Profile `Bad`.

### 4.7 Matematika bandwidth

Perkiraan per client: 10–20 actor relevan × 2–10 paket/detik × ±100–300 byte
≈ **10–40 KB/s**. Host mengalikan dengan jumlah client (lihat 4.3).

**Yang menentukan pengalaman bukan bandwidth, tapi ping dan packet loss.** Prioritas
optimasi: kurangi jumlah paket (relevansi, dormancy, update rate).

---

## 5. Langkah Praktis

> ℹ️ Semua langkah di bawah **belum dikerjakan**. Kerjakan berurutan; jangan lanjut
> kalau 🔍 **CEK** belum lolos.

### Fase 0 — Uji banyak pemain di PIE

✅ **KERJAKAN:**

1. Buka `Levels/Basic`.
2. Duplicate `PlayerStart_0` menjadi `PlayerStart_1` … `PlayerStart_6` (total **7**),
   geser masing-masing ±200 cm supaya tidak menumpuk.
3. Di toolbar **Play**:
   - **Net Mode** = `Play As Listen Server`
   - **Number of Players** = `2` dulu (bukan 7 — PIE 7 window sangat berat)
   - (opsional) **Advanced Settings → Run Under One Process** = OFF
4. Klik **Play**; gerakkan kedua karakter.
5. Setelah 2 pemain stabil, coba `4`, lalu `7` **hanya untuk cek spawn** (FPS boleh
   turun; jangan nilai performa dari sini). Kalau dropdown **Number of Players** hanya
   sampai 4, tambah instance lewat `-game` (lihat 6.6).

🔍 **CEK:**
- Tiap pemain spawn di titik berbeda, tidak bertumpuk.
- Semua karakter terlihat dan bergerak.
- Output Log tidak menampilkan error replikasi baru.
- Kembali ke `Number of Players = 1` setelah uji (biar PIE tidak berat).

ℹ️ Kalau **Number of Players / Net Mode** tidak muncul di toolbar:
**Edit → Editor Preferences → Level Editor → Play → Multiplayer Options**.

### Fase 1 — Siapkan koneksi LAN (Null Online Subsystem)

✅ **KERJAKAN:**

1. Tutup editor.
2. Tambahkan di `Config/DefaultEngine.ini`:

   ```ini
   [OnlineSubsystem]
   DefaultPlatformService=Null

   [OnlineSubsystemNull]
   bEnabled=true

   [/Script/OnlineSubsystemUtils.OnlineEngineInterfaceImpl]
   bUseOnlineServicesV2=false
   ```

3. Simpan, buka editor lagi.
4. Windows Firewall: izinkan `UnrealEditor.exe` dan exe game hasil package.
   Untuk join IP, cukup **UDP 7777**. Untuk pencarian sesi LAN, izinkan aplikasinya
   (broadcast memakai port beacon bawaan engine).

🔍 **CEK:** Output Log memuat `LogOnline: OSS: Created online subsystem instance
for: NULL`.

ℹ️ `bUseOnlineServicesV2=false` penting: node `Create Session` / `Find Sessions` memakai
antarmuka lama. Kalau V2 aktif, node bisa gagal tanpa pesan jelas.

### Fase 2 — Buat aset co-op (step by step)

> ℹ️ Fase ini **hanya membuat aset kosong** (nama, parent class, variabel). Logika graph
> diisi di Fase 3, 5, 6, dan 8. Kerjakan berurutan karena beberapa aset saling bergantung.

#### 2.0 Dulu pahami: "Parent Class" itu apa?

Di Unreal, **Blueprint = Class**. Setiap Blueprint mewarisi (inherit) dari class lain
yang disebut **Parent Class**. Contoh:

```
Actor                         (class bawaan engine)
 └─ BP_Coop_Gate              (warisan Actor → bisa ditaruh di level)

PlayerState                   (class bawaan engine)
 └─ BP_Coop_PlayerState       (warisan PlayerState → data per pemain)

BP_GM_Souls                   (GameMode proyekmu)
 └─ BP_Coop_GameMode          (warisan BP_GM_Souls → semua setting proyek ikut)
```

Saat klik kanan → **Blueprint Class**, muncul jendela **Pick Parent Class**
(seperti di screenshot-mu):

| Bagian jendela | Fungsi |
|---|---|
| **COMMON** (atas) | Pintasan class yang sering dipakai: `Actor`, `Pawn`, `Character`, `Player Controller`, `Game Mode Base`, `Actor Component`, `Scene Component` |
| **ALL CLASSES** (bawah) | Daftar **semua** class (±1.484 item). Di sinilah class seperti `PlayerState`, `GameStateBase`, `SaveGame`, `UserWidget`, atau Blueprint-mu sendiri (`BP_GM_Souls`) dicari |
| **Search** | Ketik nama class. Ini cara tercepat; jangan scroll manual |

⚠️ **Jebakan pemula:** mencari `PlayerState` di daftar COMMON lalu tidak menemukannya.
`PlayerState` **hanya ada di ALL CLASSES** → ketik di search.

#### Ringkasan aset yang akan dibuat

| Aset | Parent Class | Cari di | Fungsi singkat |
|---|---|---|---|
| `CoopGateState_B_E` | (Enum, bukan Blueprint) | — | Status gate: Closed/Counting/Open |
| `CoopRules_B_S` | (Struct) | — | Satu baris `CoopRules_DT` |
| `EnemyScalingRow_B_S` | (Struct) | — | Satu baris `EnemyScaling_DT` |
| `CoopRules_DT` | (Data Table) | — | Max player, target party |
| `EnemyScaling_DT` | (Data Table) | — | Multiplier HP P1..P7 |
| `BP_Coop_PlayerState` | `PlayerState` | ALL CLASSES | Data per pemain (nama, souls, ready) |
| `BP_Coop_GameState` | `GameStateBase` | ALL CLASSES | Data dunia (jumlah pemain, ready) |
| `BPAC_CoopReady` | `ActorComponent` | COMMON | RPC set ready dari client ke server |
| `OnlineCoop_B_PC_From_SoulsTPS_class` | `FIKIFOW_TPS_Souls_BP_PC` | ALL CLASSES | Menampung komponen ready |
| `BP_Coop_GameMode` | `BP_GM_Souls` | ALL CLASSES | Menentukan class di atas dipakai |
| `BP_Coop_Gate` | `Actor` | COMMON | Portal / kabut boss |
| `WBP_Coop_Menu` | `UserWidget` | ALL CLASSES (atau menu Widget Blueprint) | Menu Solo/Host/Join |
| `WBP_Coop_Row` | `UserWidget` | ALL CLASSES | Satu baris hasil sesi |
| `WBP_Coop_Waiting` | `UserWidget` | ALL CLASSES | Teks `Waiting X/Y` |
| `SG_Character` | `SaveGame` | ALL CLASSES | Save karakter |
| `SG_World` | `SaveGame` | ALL CLASSES | Save dunia |

#### 2.1 Buat folder

✅ **KERJAKAN:**

1. Buka **Content Drawer** (atau Content Browser).
2. Masuk ke `Content/Systems/`.
3. Klik kanan di area kosong → **New Folder** → nama `FIKIFOW_OnlineCoop_SoulsLike`.
4. Double-click folder itu. **Semua aset di Fase 2 dibuat di dalam folder ini.**

🔍 **CEK:** Path di atas Content Browser menunjukkan
`Content > Systems > FIKIFOW_OnlineCoop_SoulsLike`.

---

#### 2.2 Buat Enum `CoopGateState_B_E`

> Enum = daftar pilihan bernama. Dipakai agar `GateState` hanya bisa berisi
> nilai yang kita izinkan (bukan angka sembarangan).

✅ **KERJAKAN:**

1. Klik kanan di folder → **Blueprints → Enumeration**.
   - Kalau tidak melihat submenu itu: **All Classes** tidak berlaku untuk Enum;
     gunakan menu **Blueprints** atau **Create Advanced Asset → Blueprints → Enumeration**.
2. Nama: `CoopGateState_B_E` → Enter.
3. Buka asetnya → di daftar **Enumerator**, klik **+** tiga kali dan isi:
   `Closed`, `Counting`, `Open`.
4. **Compile → Save**.

🔍 **CEK:** Enum berisi tepat tiga entri dengan urutan Closed, Counting, Open.

---

#### 2.3 Buat Struct baris Data Table

✅ **KERJAKAN (Struct 1):**

1. Klik kanan → **Blueprints → Structure** → nama `CoopRules_B_S`.
2. Buka → **+** untuk tiap anggota:
   | Nama | Tipe |
   |---|---|
   | `MaxPlayers` | Integer (default 7) |
   | `TargetPartySize` | Integer (default 7) |
   | `bShareWorldProgress` | Boolean (default false) |
3. **Compile → Save**.

✅ **KERJAKAN (Struct 2):**

1. Klik kanan → **Blueprints → Structure** → nama `EnemyScalingRow_B_S`.
2. Tambah:
   | Nama | Tipe |
   |---|---|
   | `OrdinaryEnemies_HP_Multiplier` | Float |
   | `BossEnemies_HP_Multiplier` | Float |
3. **Compile → Save**.

ℹ️ Nama field memakai akhiran satuan: `_HP_Multiplier` = pengali HP. Kalau nanti ada
stat lain (mis. damage), tambahkan field baru seperti `BossEnemies_Damage_Multiplier`
alih-alih mencampurnya ke field HP.

ℹ️ Kalau default value tidak bisa diisi di tab Structure, buka tab **Default Values**
(sebelah tab Structure) dan isi di sana.

---

#### 2.4 Buat Data Table

✅ **KERJAKAN (`CoopRules_DT`):**

1. Klik kanan → **Miscellaneous → Data Table**
   (di beberapa versi: **Blueprints → Data Table**).
2. Akan muncul jendela **Select Row Structure** → pilih **`CoopRules_B_S`** → OK.
3. Nama: `CoopRules_DT`.
4. Buka → **+ Add** → nama baris `Default` → isi:
   `MaxPlayers = 7`, `TargetPartySize = 7`, `bShareWorldProgress = false`.
5. **Save**.

✅ **KERJAKAN (`EnemyScaling_DT`):**

1. Klik kanan → **Miscellaneous → Data Table** → pilih **`EnemyScalingRow_B_S`** → nama
   `EnemyScaling_DT`.
2. Tambah **7 baris** dengan nama `P1` sampai `P7`, isi:

   | Row | OrdinaryEnemies_HP_Multiplier | BossEnemies_HP_Multiplier |
   |---|---|---|
   | `P1` | 1.0 | 1.0 |
   | `P2` | 1.2 | 2.0 |
   | `P3` | 1.4 | 3.0 |
   | `P4` | 1.6 | 4.0 |
   | `P5` | 1.8 | 5.0 |
   | `P6` | 2.0 | 6.0 |
   | `P7` | 2.2 | 7.0 |

3. **Save**.

🔍 **CEK:** `EnemyScaling_DT` punya 7 baris; `CoopRules_DT` punya 1 baris `Default`.

ℹ️ `EnemyScaling_DT` mengikuti pola suffix. Kalau kamu menamainya lain (mis.
`EnemyScalingRow_DT`), pakai nama itu konsisten di graph dan dokumen.

---

#### 2.5 Buat `BP_Coop_PlayerState`

> `PlayerState` = data per pemain yang **bertahan** walau pawn mati/respawn.

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class**.
2. Di **Pick Parent Class** → bagian **ALL CLASSES** → search `PlayerState` →
   pilih **PlayerState** → OK.
3. Nama: `BP_Coop_PlayerState`.
4. Buka → **My Blueprint → Variables → +** dan buat:

   | Nama | Tipe | Replicated? |
   |---|---|---|
   | `PlayerDisplayName` | String | Replicated |
   | `Souls` | Integer | Replicated |
   | `bReady` | Boolean | Replicated |
   | `LastBonfireID` | Name | Replicated |

   **Cara mengisi tipe:** klik variabel → panel Details → dropdown **Variable Type** →
   ketik tipe (`String`, `Integer`, `Boolean`, `Name`).

   **Cara mengaktifkan replikasi:** pilih variabel → Details → grup **Replication** →
   dropdown **Replication** → `Replicated`.
   (Pilih `RepNotify` hanya kalau ada UI yang harus bereaksi saat nilai berubah.)

5. **Compile → Save**.

⚠️ Jangan taruh RPC di `PlayerState`. `PlayerState` **tidak punya koneksi
(owning connection)**, jadi `Run on Server` tidak bisa dipanggil dari sana. RPC dibuat
di `PlayerController` (lihat 2.7–2.8).

---

#### 2.6 Buat `BP_Coop_GameState` (gunakan naming sistem ku OnlineCoop_GameStateBase_B_GSB)

> `GameState` = data **dunia** yang dilihat semua pemain (jumlah pemain, ready count,
> status gate). Beda dengan `GameMode` yang **hanya ada di server**.

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **ALL CLASSES** → search `GameStateBase` →
   pilih **GameStateBase** → nama `BP_Coop_GameState`.
2. Buka → **Variables → +**:

   | Nama | Tipe | Replication |
   |---|---|---|
   | `TotalCount` | Integer | Replicated |
   | `ReadyCount` | Integer | **RepNotify** |
   | `GateState` | `CoopGateState_B_E` | **RepNotify** |

   - Untuk `GateState`: dropdown tipe → ketik `CoopGateState_B_E`.
   - Setelah memilih **RepNotify** untuk `ReadyCount`, **Compile**. Engine akan membuat
     fungsi `OnRep_ReadyCount` di daftar Functions.
     Ulangi untuk `GateState` → `OnRep_GateState`.

3. **Event Dispatchers** (di panel My Blueprint) → **+** dua kali:
   `OnReadyChanged`, `OnGateChanged`.

4. Isi fungsi `OnRep_ReadyCount`:
   `OnRep_ReadyCount → Call OnReadyChanged`.

5. Isi fungsi `OnRep_GateState`:
   `OnRep_GateState → Call OnGateChanged`.

6. Buat fungsi baru **`RecalculateReady`** (hanya boleh dijalankan server).
   Di dalam fungsi itu buat **Local Variable** `ReadyTemp` (Integer):

   - Buka panel **My Blueprint → LOCAL VARIABLES (RECALCULATEREADY)** → klik **+**
     (ikon plus kecil di kanan judul bagian itu).
   - Nama: `ReadyTemp` → tipe: `Integer` → **Compile**.
   - ℹ️ Di UE 5.9 **tidak ada** menu "Add Local Variable" saat klik kanan graph kosong.
     Local variable hanya dikelola dari panel itu.
   - Untuk memakai di graph: **drag** `ReadyTemp` dari panel ke graph → pilih
     **Get ReadyTemp** (membaca) atau **Set ReadyTemp** (menulis).

   ```
   RecalculateReady
     ├─ Switch Has Authority
     │     └─ Authority (True):
     │          ├─ Get Player Array → Length → Set TotalCount
     │          ├─ Set ReadyTemp = 0
     │          ├─ For Each Loop (Player Array)
     │          │      └─ Cast To BP_Coop_PlayerState
     │          │             └─ Branch (bReady)
     │          │                    └─ True → Set ReadyTemp = ReadyTemp + 1
     │          └─ Set ReadyCount = ReadyTemp
   ```

   ℹ️ `Get Player Array` ada di GameState → node `Get Player Array` (setiap pemain punya
   satu `PlayerState`).

7. **Compile → Save**.

🔍 **CEK:** Kedua variabel RepNotify punya fungsi `OnRep_...`; dispatcher bisa dipanggil
dari graph.

✅ **Status di proyek ini (2026-12-13): sudah dikerjakan via MCP** di
`OnlineCoop_GameStateBase_B_GSB`. Graph `RecalculateReady` sekarang:

```
RecalculateReady
 ├─ Switch Has Authority (Authority)
 │    ├─ Set TotalCount  ← Length(PlayerArray)
 │    ├─ Set ReadyTemp   = 0
 │    ├─ For Each Loop (PlayerArray)
 │    │    └─ Loop Body → Cast To OnlineCoop_PlayerState_B_PS
 │    │                   └─ Branch (bReady)
 │    │                        └─ True → Set ReadyTemp = ReadyTemp + 1
 │    └─ Completed → Set ReadyCount ← ReadyTemp
```

Sudah **Compile (0 error)** dan **Save**.

---

#### 2.7 Buat `BPAC_CoopReady` (Actor Component)

> Komponen = potongan logika yang ditempel ke actor lain. Kita tempel ke
> `PlayerController` karena hanya PlayerController yang punya koneksi pemain.

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **COMMON → Actor Component** → nama
   `BPAC_CoopReady`.
2. Buka → buat **Custom Event** (klik kanan graph → `Add Custom Event`) → nama
   `ServerSetReady`.
3. Dengan event terpilih → panel **Details** → **Replicates** → `Run on Server`.
4. Tambah input event: klik event → Details → **Inputs → +** → `bWantsReady` (Boolean).
5. Di graph, bangun:

   ```
   ServerSetReady (bWantsReady)
     ├─ Get Owner → Cast To OnlineCoop_B_PC_From_SoulsTPS_class
     └─ Cast “As BP Coop Player Controller”
           ├─ Get Player State → Cast To BP_Coop_PlayerState
           │      └─ Set bReady = bWantsReady
           └─ Get World → Get Game State → Cast To BP_Coop_GameState
                  └─ Call RecalculateReady
   ```

   - `Get Owner` → node dari komponen.
   - `Get Player State` → node dari PlayerController.
   - `Get Game State` → node dari World (`Get Game State`).

6. **Compile → Save**.

✅ **Status di proyek ini (2026-12-13): sudah dikerjakan via MCP** di
`CoopReady_B_A` (nama aset komponenmu). Graph `ServerSetReady` sekarang:

```
ServerSetReady (bWantsReady)
 └─ Get Owner → Cast To FIKIFOW_TPS_Souls_BP_PC
      ├─ Get Player State → Cast To OnlineCoop_PlayerState_B_PS
      │     └─ Set bReady = bWantsReady
      └─ Get Game State (GameplayStatics) → Cast To OnlineCoop_GameStateBase_GSB
            └─ Call RecalculateReady
```

Sudah **Compile (0 error)** dan **Save**.

ℹ️ Cast memakai `FIKIFOW_TPS_Souls_BP_PC` (PlayerController proyek yang sudah ada),
karena belum ada aset PlayerController khusus co-op.
⚠️ `CoopReady_B_A` belum dipasang ke actor mana pun (belum ada referencer). Tambahkan
komponen itu ke PlayerController dulu supaya RPC-nya bisa dipanggil.
⚠️ Properti **Replicates = Run on Server** pada node event tidak bisa dibaca lewat
tools MCP; pastikan sekali lagi di panel Details.

ℹ️ **Kenapa `Run on Server`?** Pemain yang menekan tombol ada di **client**. Client
tidak boleh mengubah `bReady` sendiri; ia mengirim permintaan, lalu **server** yang
mengubah nilai. Itulah RPC.

---

#### 2.8 Buat `OnlineCoop_B_PC_From_SoulsTPS_class`

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **ALL CLASSES** → search
   `FIKIFOW_TPS_Souls_BP_PC` (nama Blueprint PlayerController proyekmu) →
   pilih class itu → nama `OnlineCoop_B_PC_From_SoulsTPS_class`.
2. Buka → panel **Components** → **+ Add** → cari `BPAC_CoopReady` → tambahkan.
   (Kalau belum muncul, pastikan `BPAC_CoopReady` sudah di-Compile & Save lalu buka
   ulang `OnlineCoop_B_PC_From_SoulsTPS_class`.)
3. **Compile → Save**.

🔍 **CEK:** Di Components terlihat `BPAC_CoopReady` sebagai komponen.

---

#### 2.9 Buat `BP_Coop_GameMode` dan pasang class-nya

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **ALL CLASSES** → search `BP_GM_Souls` →
   pilih → nama `BP_Coop_GameMode`.
   - ℹ️ Kita memakai `BP_GM_Souls` sebagai parent supaya semua setting GameMode proyek
     ikut, tanpa menyalin ulang.
2. Buka → toolbar **Class Defaults**.
3. Panel **Details** → kotak search → ketik **`Classes`** → atur:

   | Properti | Nilai |
   |---|---|
   | **Player Controller Class** | `OnlineCoop_B_PC_From_SoulsTPS_class` |
   | **Player State Class** | `BP_Coop_PlayerState` |
   | **Game State Class** | `BP_Coop_GameState` |

4. **Compile → Save**.
5. Aktifkan GameMode ini di level kerja:
   - Buka `Levels/Basic`.
   - Menu **Window → World Settings** (atau ikon gerigi di toolbar).
   - Panel Details → search **`GameMode`** → **GameMode Override** = `BP_Coop_GameMode`.
   - **Save level (Ctrl+S)**.

🔍 **CEK:**
- World Settings level `Basic` menampilkan GameMode Override `BP_Coop_GameMode`.
- Saat PIE, Output Log tidak error `Game State Class is not a ...`.

ℹ️ Karena `BP_Coop_GameMode` adalah anak `BP_GM_Souls`, **mode solo juga memakai
GameMode ini** dan tetap berjalan normal. Ini disengaja: satu GameMode untuk solo dan
co-op.

---

#### 2.10 Buat `BP_Coop_Gate`

> Logika gate diisi di **Fase 6**; sekarang hanya kerangka.

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **COMMON → Actor** → nama `BP_Coop_Gate`.
2. Buka → **Components → + Add**:
   - `Box Collision` → nama `Box_Gate`, atur ukuran (Details → Shape → Box Extent)
     supaya sebesar portal.
   - (Opsional) `Static Mesh` untuk kabut/pintu.
3. **Variables → +**:
   | Nama | Tipe |
   |---|---|
   | `GateID` | Name |
   | `bIsBossGate` | Boolean |
4. **Compile → Save**.

🔍 **CEK:** Bisa ditaruh di level dan punya Box Collision.

---

#### 2.11 Buat Widget

> ℹ️ **UI UE 5.9 (penting):** membuat Widget Blueprint **selalu** membuka dialog
> **Pick Parent Class for New Widget Blueprint**. Pilih **`User Widget`** (bagian COMMON),
> lalu konfirmasi (tombol bisa berlabel *Select*/*Create*, atau tekan **Enter**).
> Jangan pilih `CommonUserWidget` kecuali proyek memakai plugin **CommonUI**.
> Setelah dibuat, editor langsung membuka tab **Designer**.

> ℹ️ **Layout Designer UE 5.9:**
>
> | Panel | Lokasi | Isi |
> |---|---|---|
> | **Palette** | kiri atas | daftar widget yang bisa di-drag (COMMON, PANEL, LISTS, …) |
> | **Hierarchy** | kiri bawah | pohon widget yang sudah ada di widget ini |
> | **Details** | kanan | properti widget yang dipilih |
> | **Canvas** | tengah | area desain (ada zoom & ukuran layar) |
> | **Designer / Graph** | kanan atas | pindah antara desain dan graph |
>
> Widget baru **tidak otomatis punya `Canvas Panel`**; Hierarchy hanya berisi nama widget
> (mis. `[CoopMenu_UI_WB]`). Canvas harus di-drag sendiri dari Palette.

✅ **KERJAKAN (`WBP_Coop_Menu` — di proyek ini namanya `CoopMenu_UI_WB`):**

1. Content Browser → klik kanan → **User Interface → Widget Blueprint**.
2. Dialog parent class → pilih **`User Widget`** → konfirmasi.
3. Nama: `WBP_Coop_Menu` (atau ikuti konvensimu, mis. `CoopMenu_UI_WB`).
4. Di tab **Designer**:
   - **Palette** → cari `Canvas Panel` (kategori **PANEL**) → drag ke canvas/hierarchy.
   - Cari `Vertical Box` (**PANEL**) → drag ke dalam Canvas Panel.
   - Cari `Button` (**COMMON**) → drag ke Vertical Box, ulangi 3×.
   - Cari `Text` (**COMMON**) → drag ke Vertical Box.
   - Cari `Vertical Box` lagi → drag ke Vertical Box utama.
5. Rename di **Hierarchy** (klik widget → **F2**, atau isi nama di Details):

   | Widget | Nama baru |
   |---|---|
   | Button pertama | `Button_Solo` |
   | Button kedua | `Button_Host` |
   | Button ketiga | `Button_Join` |
   | Text | `Text_Status` |
   | Vertical Box kedua | `VerticalBox_Results` |

   ℹ️ `Button` sudah membawa `Text` anaknya sendiri; yang di-rename adalah Button-nya,
   bukan Text di dalamnya.

6. **Is Variable:** pilih tiap widget di Hierarchy → panel **Details** → centang
   **`Is Variable`** untuk `Button_Solo`, `Button_Host`, `Button_Join`, `Text_Status`,
   dan `VerticalBox_Results`.
7. **Compile** (toolbar kiri atas) → **Save** (Ctrl+S).

🔍 **CEK:** Di Hierarchy terlihat `Canvas Panel → Vertical Box → (3 Button, Text,
Vertical Box)` dan semua widget yang butuh diakses graph sudah ber-Centang `Is Variable`.

✅ **KERJAKAN (`WBP_Coop_Row`):**

1. Buat Widget Blueprint baru → dialog parent class → pilih **User Widget** → nama `WBP_Coop_Row`.
2. Designer: drag **Button** (`Button_Join`) + **Text** (`Text_RoomName`) ke Canvas Panel
   (drag `Canvas Panel` dulu jika Hierarchy masih kosong). Set `Is Variable` untuk keduanya.
3. **My Blueprint → Variables → +**:
   | Nama | Tipe | Detail |
   |---|---|---|
   | `SessionResult` | `Blueprint Session Result` | centang **Instance Editable** + **Expose on Spawn** |
   | `MenuRef` | `WBP_Coop_Menu` (Object Reference) | centang **Instance Editable** + **Expose on Spawn** |

   ℹ️ `Blueprint Session Result` adalah Struct bawaan engine untuk hasil pencarian sesi.
   Ketik namanya di dropdown tipe.

4. **Compile → Save**.

✅ **KERJAKAN (`WBP_Coop_Waiting`):**

1. Widget Blueprint baru → dialog parent class → pilih **User Widget** → nama `WBP_Coop_Waiting`.
2. Designer: drag **Text** ke Canvas Panel → rename `Text_Waiting` → isi awal
   `Waiting for other player 0/0` → centang `Is Variable`.
3. **Compile → Save**.

🔍 **CEK:** Ketiga widget ada di folder dan bisa dibuka tanpa error.

---

#### 2.12 Buat Save Game

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **ALL CLASSES** → search `SaveGame` →
   pilih **SaveGame** → nama `SG_Character`.
2. Buka → **Variables → +**:
   | Nama | Tipe |
   |---|---|
   | `CharacterName` | String |
   | `Level` | Integer |
   | `Souls` | Integer |
   | `Inventory` | Array of Name |
   | `SaveVersion` | Integer (default 1) |
3. **Compile → Save**.
4. Ulangi untuk `SG_World`:
   | Nama | Tipe |
   |---|---|
   | `WorldName` | String |
   | `DefeatedBosses` | Array of Name |
   | `LitBonfires` | Array of Name |
   | `EventFlags` | Map (Name → Boolean) |
   | `SaveVersion` | Integer (default 1) |

ℹ️ SaveGame bukan actor; ia objek data yang dibuat lewat `Create Save Game Object`
lalu disimpan dengan `Save Game to Slot`.

---

#### 2.13 Jebakan pemula & checklist Fase 2

| Jebakan | Akibat | Solusi |
|---|---|---|
| Membuat **Blueprint Interface** padahal butuh **Blueprint Class** | Tidak ada graph/variabel | Klik kanan → **Blueprint Class** |
| Mencari `PlayerState`/`GameStateBase` di COMMON | Tidak ketemu | Pakai **ALL CLASSES → Search** |
| Lupa **Compile** | Variabel/fungsi baru tidak muncul di aset lain | Compile setiap selesai |
| Lupa **Save** (Ctrl+S) | Aset hilang setelah editor ditutup | Save setelah compile |
| Memberi nama dengan spasi | Sulit dipanggil di graph | Pakai prefix + underscore |
| Set variabel Replicated di client | Nilai tidak berubah di mesin lain | Ubah hanya di server |
| RPC di `PlayerState` | Gagal senyap | RPC di `PlayerController`/pawn |
| Membuat `BP_Coop_GameMode` tapi tidak dipasang | Class co-op tidak dipakai | World Settings / Project Settings |
| Dua `PlayerStart` menumpuk | Karakter saling dorong | Geser ±200 cm |

✅ **Checklist Fase 2:**

- [ ] Folder `FIKIFOW_OnlineCoop_SoulsLike` ada.
- [ ] `CoopGateState_B_E`, `CoopRules_B_S`, `EnemyScalingRow_B_S` dibuat.
- [ ] `CoopRules_DT` (1 baris) dan `EnemyScaling_DT` (7 baris) dibuat.
- [ ] `BP_Coop_PlayerState` punya 4 variabel Replicated.
- [ ] `BP_Coop_GameState` punya 3 variabel + 2 dispatcher + `RecalculateReady`.
- [ ] `BPAC_CoopReady` punya `ServerSetReady` bertipe **Run on Server**.
- [ ] `BPAC_CoopReady` terpasang di `OnlineCoop_B_PC_From_SoulsTPS_class`.
- [ ] `BP_Coop_GameMode` dipasang di World Settings `Levels/Basic`.
- [ ] `BP_Coop_Gate` punya Box Collision.
- [ ] 3 Widget dan 2 SaveGame dibuat.
- [ ] Semua aset di-Compile dan di-Save.

### Fase 3 — Menu Host / Join / Solo

> ℹ️ Widget `WBP_Coop_Menu` dan `WBP_Coop_Row` sudah dibuat di **2.11**. Di fase ini kita
> mengisi graph-nya. Pastikan kedua widget sudah di-Compile & Save.

✅ **KERJAKAN (WBP_Coop_Menu):**

1. Tambah `Button_Solo`, `Button_Host`, `Button_Join`, `Text_Status`,
   `VerticalBox_Results`.
2. **Button_Solo** → `Open Level (by Name)` → `Basic` (tanpa opsi).
3. **Button_Host**:

   | Langkah | Node | Nilai |
   |---|---|---|
   | 1 | `Create Session` | Player Controller ← `Get Player Controller (0)` |
   | 2 | | **Public Connections = 7** |
   | 3 | | **Use LAN = ✓**, Use Lobbies `✗` |
   | 4 | `On Success` | `Open Level (by Name)` → `Basic`, Options `listen` |
   | 5 | `On Failure` | `Text_Status = "Gagal membuat sesi"` |

4. **Button_Join**:

   | Langkah | Node | Nilai |
   |---|---|---|
   | 1 | `Find Sessions` | Max Results `20`, **Use LAN = ✓** |
   | 2 | `On Success` | `Clear Children` → `Branch` (`Results.Length > 0`) |
   | 3 | True | `For Each Loop` → `Create Widget (WBP_Coop_Row)` → `Add Child` |
   | 4 | False | `Text_Status = "Tidak ada sesi"` |
   | 5 | `On Failure` | `Text_Status = "Pencarian gagal"` |

5. `WBP_Coop_Row`: `Join Session` (Player Controller, `Search Result`).

🔍 **CEK:** Host berhasil masuk; guest menemukan sesi atau join IP; Solo jalan tanpa
session.

### Fase 4 — Perbaiki sistem yang sudah ada

> ✅ **Status (2026-12-14): SELESAI** untuk semua item yang sudah bisa dikerjakan.
> Detail lengkap ada di **`Pembelajaran Sistem TPS Soulslike Multiplayer Fix.md`**
> (A.2–A.4, Fase B, D.1–D.9).

| Item | Status | Implementasi aktual |
|---|---|---|
| Input hanya untuk pemilik | ✅ | `Event Receive Restarted` + `Is Locally Controlled` (bukan `BeginPlay`, bukan `Possessed`) |
| Kamera pawn remote | ✅ | `SetLocalVisuals(false)`; default `SpringArm`/`Camera` nonaktif |
| Jangan `Add Movement Input` dari server | ✅ | hanya di event `IA_Move` (client pemilik) |
| Timer `FinishRoll` | ✅ | `Get Play Length`(montage) ÷ `RollPlayRate` |
| Dodge lewat Server RPC | ✅ | `SRV_RequestRoll` → server memutar `MC_PlayRollMontage` |
| Serangan lewat Server RPC | ⏳ | belum ada sistem serangan (Milestone 4); pola sama saat dibuat |
| Shadow pawn remote | ✅ | `Cast Shadow = false` untuk pawn non-lokal |
| `DebugPrinter_BP_A` | ✅ | sudah memakai `Is Valid` sebelum `PlayerRef` dipakai |
| `Footsteps_ANotify` | ✅ | tetap lokal, tidak diubah |

⚠️ **Koreksi penting dari uji 2 pemain:** `Event Possessed`/`Unpossessed` **hanya dipanggil di server**.
Untuk client gunakan **`Event Receive Restarted`**. Setup input di `BeginPlay` juga tidak dapat diandalkan
karena bisa berjalan sebelum pawn dipossess.

ℹ️ Kalau kamu ingin mengulang manual untuk belajar, ikuti dokumen TPS fix di atas (bagian A.2, Fase B, dan D).

### Fase 5 — Scaling HP musuh (data-driven)

> ✅ **Status (2026-12-14): fondasi selesai, integrasi ke musuh menunggu Milestone 6.**
>
> | Langkah | Status | Keterangan |
> |---|---|---|
> | 1. Data Table multiplier P1–P7 | ✅ | `EnemyScalingRow_DT` (7 baris) |
> | 2. Komponen scaling | ✅ | `EnemyScaling_B_AC`: `BaseHealth`, `AppliedMultiplier`, `ScaledMaxHealth`, `bIsBoss`, fungsi `ApplyScaling(PlayerCount)` |
> | 3. Panggil saat encounter | ⏳ | Belum ada musuh (Milestone 6) |
> | 4. GameState saat jumlah pemain berubah | ✅ (hook) | `TotalCount` = RepNotify; dispatcher `OnTotalCountChanged`; `OnRep_TotalCount` memanggilnya; `RecalculateReady` memanggilnya setelah `Set TotalCount` |
> | 5. `Round` + minimal 1 | ✅ | `Round(BaseHealth × Mult)` → `Max(..., 1)` |
>
> `ApplyScaling` berisi `Switch Has Authority` (server only), membuat row name `P<N>`,
> membaca `EnemyScalingRow_DT`, memilih multiplier Boss/Normal berdasarkan `bIsBoss`,
> lalu mengisi `AppliedMultiplier` dan `ScaledMaxHealth`. Saat musuh dibuat nanti:
> pasang komponen ini, panggil `ApplyScaling` saat aggro/encounter, dan bind ke
> `GameState.OnTotalCountChanged` (server) untuk rescale.
> Untuk musuh yang sedang fight, jaga persentase HP saat rescale (1.10 nomor 6) — dilakukan
> di komponen HP musuh, bukan di komponen scaling ini.

✅ **KERJAKAN:**

1. Buat `EnemyScaling_DT` dengan kolom `OrdinaryEnemies_HP_Multiplier`, `BossEnemies_HP_Multiplier`, baris
   `P1`..`P7` sesuai tabel 1.10.
2. Buat `BPAC_EnemyScaling` (Actor Component) untuk musuh:
   - `BaseHealth` (Float)
   - `AppliedMultiplier` (Float)
   - `bIsBoss` (Bool)
   - fungsi `ApplyScaling(PlayerCount)` — server only
3. Di musuh, panggil `ApplyScaling` saat **encounter aktif**, bukan `BeginPlay`.
4. Di `BP_Coop_GameState`, saat `TotalCount` berubah (RepNotify) → server memanggil
   scaling ulang untuk musuh yang belum aggro; musuh yang sedang fight memakai
   persentase HP (1.10 nomor 6).
5. Jangan lupa `Round` dan minimal 1.

🔍 **CEK:** HP musuh di layar host dan guest sama; cek dengan 2 pemain:
N=2 → normal 120%, boss 200%. Matikan satu client → HP menyesuaikan (jika belum fight).

### Fase 6 — Gate "Waiting for Other Player"

> ✅ **Status (2026-12-14): inti sudah dikerjakan via MCP; belum diuji PIE.**
>
> | Langkah | Status | Implementasi |
> |---|---|---|
> | 1. `bReady` Replicated | ✅ | `OnlineCoop_PlayerState_B_PS.bReady` |
> | 2. `ServerSetReady(bool)` | ✅ | `CoopReady_B_AC` (`RunOnServer`, Reliable); validasi dekat gate/hidup belum |
> | 3. `ReadyCount`/`TotalCount` + `GateState` | ✅ | `RecalculateReady` sekarang menghitung `GateState`: `Open` jika `TotalCount > 0 && ReadyCount >= TotalCount`, `Counting` jika ada yang siap, selain itu `Closed` |
> | 4. Gate overlap → RPC → buka gate | ✅ (disederhanakan) | `CoopGate_B_A`: `Box_Gate Begin/EndOverlap` (server) → `CoopReady.ServerSetReady(true/false)` → `RecalculateReady` → jika `GateState = Open`: `Box_Gate` collision off + `MC_GateOpened` |
> | 5. Teks `Waiting for other player {n}/{total}` | ✅ | `CoopMenuWaiting_UI_WB`: bind `OnReadyChanged` & `OnTotalCountChanged` → `UpdateWaiting` → `Set Text_Waiting` |
> | 6. Reset `bReady` saat batal / pindah level | ✅ sebagian | Keluar dari box → `bReady = false`; pindah level membuat `PlayerState` baru |
>
> ℹ️ **Penyederhanaan:** belum ada prompt "tekan E untuk siap" dan belum ada travel/teleport/VFX. Pemain otomatis siap saat berdiri di dalam volume gate. `MC_GateOpened` saat ini mematikan collision gate di semua mesin; efek visual bisa ditambahkan nanti.

✅ **KERJAKAN:**

1. `BP_Coop_PlayerState.bReady` (Replicated).
2. `BPAC_CoopReady.ServerSetReady(bool)` — validasi dekat gate & hidup.
3. `BP_Coop_GameState`: hitung `ReadyCount`/`TotalCount`; `GateState`.
4. `BP_Coop_Gate`: trigger overlap → prompt → RPC; saat `GateState = Open`:
   collision off + VFX multicast (+ travel/teleport).
5. `WBP_Coop_Waiting`: teks `Waiting for other player {n}/{total}`.
6. Reset `bReady` semua pemain saat gate dibatalkan / pindah level.

🔍 **CEK:**
- 2 pemain: satu siap → teks `1/2`; keduanya siap → gate terbuka.
- Satu pemain keluar saat menunggu → total turun, tidak deadlock.
- Pemain mati tidak memblokir gate.

### Fase 7 — HP & Stamina server-authoritative (Milestone 3)

✅ **POLA WAJIB:**

```
BPAC_Health (Actor Component, Replicated)
├─ Health (Float, ReplicatedUsing = OnRep_Health)
├─ Server RPC: ApplyDamage
├─ OnRep_Health → Dispatcher OnHealthChanged
└─ GetHealth
```

- Jangan mengurangi HP di client.
- UI bind ke dispatcher, bukan Tick.
- Stamina sama, boleh diprediksi lokal nanti.

### Fase 8 — Travel, respawn, save dua file

✅ **KERJAKAN:**

1. Buat `SG_Character` dan `SG_World` (Blueprint turunan `SaveGame`), masing-masing
   dengan `SaveVersion` (Integer).
2. Bonfire → server set `LastBonfireID` (PlayerState) + flag dunia (GameState).
3. Respawn: server, Timer 3 detik, lokasi bonfire.
4. Pindah level: hanya server, `Open Level (... ?listen)`.
5. Simpan karakter: `Save Game to Slot` → slot `Char_<nama>_01`, **di PC masing-masing**.
6. Simpan dunia: hanya host, slot `World_<nama>_Main`.
7. Load sesuai mode (lihat 1.9): Solo = dua file sendiri; Host = dua file sendiri;
   Guest = karakter sendiri saja.
8. Sebelum overwrite, simpan backup `..._bak` (opsional tapi disarankan).
9. Jangan simpan `bReady`, posisi pawn, atau state combat.

🔍 **CEK:**
- Host pindah level → semua ikut.
- Keluar-masuk game → level/souls/item tetap; boss/pintu host tetap.
- Guest join → `SG_World` guest **tidak berubah** (cek timestamp file).
- Guest main solo setelah co-op → karakter lebih kuat, dunia sendiri tetap.

### Fase 9 — Uji banyak PC + Radmin/ZeroTier

✅ **KERJAKAN:**

1. **Package Development build** (bukan Shipping).
2. Radmin/ZeroTier di semua PC; catat IP.
3. Host: game → Host (atau `open Basic?listen`).
4. Guest: `open ip:7777`.
5. Uji matriks di Bagian 6.9.

🔍 **CEK:** semua uji di Bagian 8 lolos.

---

## 6. Debugging & Testing Multiplayer

### 6.1 Alat utama di editor (PIE)

| Alat | Lokasi | Fungsi |
|---|---|---|
| **Net Mode** | toolbar Play | `Play Standalone` / `Play As Listen Server` / `Play As Client` |
| **Number of Players** | toolbar Play | Jumlah window client (mulai dari 2) |
| **Run Under One Process** | Play → Advanced Settings | OFF = tiap client proses sendiri (lebih realistis) |
| **Run Dedicated Server** | Play → Advanced Settings | Server tanpa viewport → menguji bug otoritas |
| **Network Emulation** | Play → Advanced Settings | Simulasi lag/loss |
| **Output Log** | Window → Output Log | Tempat semua pesan jaringan |
| **Gameplay Debugger** | tekan `'` saat PIE | Debug AI/perilaku |
| **Visual Logger** | Window → Developer Tools | Rekam gerak/animasi/AI |
| **Unreal Insights** | `Trace.Start` / `-trace=net` | Analisis performa & jaringan |

### 6.2 Membaca Output Log

Filter yang paling berguna:

| Filter | Isi |
|---|---|
| `LogNet` | koneksi, join, relevansi, warning replikasi |
| `LogOnline` | session (berhasil/gagal), OSS |
| `LogScript` | warning Blueprint (Accessed None, array kosong) |
| `LogBlueprintUserMessages` | `Print String` buatan sendiri |

Tips:

- Beri prefix pada `Print String` debugging: `[COOP] ...`, lalu matikan
  `Print to Screen` saat tidak dipakai.
- Untuk debugging yang lebih rapi, pakai `DebugPrinter_BP_A` (sudah ada) daripada
  `Print String` bertebaran.
- Log lengkap ada di `Saved/Logs/EpicOfMrVictim.log`; kirim potongan yang relevan saat
  minta bantuan.

### 6.3 Console command penting

```
stat net                 → ping, in/out rate, loss per koneksi
stat unit                → Game/Draw/GPU
stat game                → rincian game thread
stat fps                 → FPS & frame time
open 26.x.x.x:7777       → join IP
disconnect               → keluar dari server
NetEmulation.PktLag 150  → simulasi lag 150 ms
NetEmulation.PktLoss 3   → simulasi 3% paket hilang
NetEmulation.Off         → matikan emulasi
log LogNet Verbose       → log jaringan detail (matikan setelah selesai)
log LogNetTraffic Verbose→ log isi paket (sangat spam; sebentar saja)
```

### 6.4 Menguji lag & packet loss

1. Play → Advanced Settings → **Enable Network Emulation**.
2. Target `Everyone`, Profile `Bad`, atau Custom:
   - Lag 100–150 ms, variance 20–30 ms, loss 2–3%.
3. Uji: gerak, serangan, dodge, gate, scaling.
4. Target uji yang disarankan Epic: **500 ms RTT & 10% loss** untuk menemukan bug
   ekstrem (bukan untuk menilai kenyamanan).

### 6.5 Menguji bug otoritas dengan dedicated server

1. Play → **Run Dedicated Server** ✓, Net Mode `Play As Client`, Number of Players 2.
2. Server berjalan tanpa viewport.
3. Perhatikan: apakah ada kode yang mengandalkan "host sebagai client"? Contoh bug:
   `Get Player Controller (0)` di server mengembalikan controller host, padahal
   seharusnya tidak dipakai untuk logika world.

Ini cara tercepat menemukan kesalahan `GameMode` vs `GameState` dan input yang
diproses di tempat salah.

### 6.6 Menguji 7 pemain di 1 PC (tanpa 7 PC)

PIE 7 window sangat berat. Strategi:

1. **Uji logika** dengan 2–3 window (cukup untuk replication & RPC).
2. **Uji scaling** dengan override jumlah pemain di server:
   `BP_Coop_GameState.DebugPlayerCountOverride` (hanya di Development; 0 = pakai asli).
   Set 2/4/7 → cek HP musuh sesuai tabel 1.10.
3. **Uji beban** dengan beberapa instance `-game` di resolusi kecil:
   `Game.exe 127.0.0.1:7777 -windowed -ResX=640 -ResY=360`.
4. Uji akhir tetap di beberapa PC sungguhan.

### 6.7 Gejala → arti

| Gejala | Kemungkinan penyebab |
|---|---|
| Client tidak bisa join | firewall, IP/port, host belum `?listen`, session gagal |
| Join sukses tapi karakter diam | posisi tidak replikasi / pawn bukan milik client |
| HP musuh beda tiap layar | nilai tidak `Replicated` / scaling dihitung lokal |
| Serangan hanya terlihat sendiri | montage diputar di client |
| UI tidak berubah | tidak ada RepNotify / UI polling |
| Gate tidak terbuka | `TotalCount` salah / RPC tidak sampai / gate tidak di server |
| HP musuh 1,2 × 1,2 | scaling dipanggil dua kali (hitung dari `MaxHealth`) |
| Ping naik saat 7 pemain | upload host penuh / update rate terlalu tinggi |
| `Accessed None ... GameMode` | membaca GameMode dari client |
| Warning array kosong | sound set kosong (kasus Footsteps pernah terjadi) |

### 6.8 Kapan memakai Insights / Visual Logger

- **`stat unit` sudah cukup** untuk 90% masalah performa.
- **Unreal Insights** kalau butuh melihat biaya jaringan per frame:
  `Trace.Start default,net` → main → `Trace.Stop` → buka trace di Unreal Insights.
- **Visual Logger** kalau bug-nya soal gerak/animasi/AI (mis. pawn remote "sliding").

---

## 7. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Guest "Connection timed out" | IP/port salah, firewall, VPN mati | `ping`, izinkan exe, `open ip:7777` |
| `Find Sessions` kosong | Host belum buat sesi, Use LAN off, OSS bukan Null, V2 aktif | Cek Fase 1, restart editor, coba IP |
| `OSS: Created ... NULL` tidak muncul | Config tidak terbaca | Simpan `DefaultEngine.ini`, restart editor |
| `Accessed None ... GameMode` | Membaca GameMode dari client | Pindah ke GameState/PlayerState |
| Karakter guest diam / balik | Input diproses di server / pawn bukan milik client | `Is Locally Controlled` guard |
| Remote pawn T-pose | Animasi remote tidak jalan | Cek replikasi gerak & Anim BP |
| Serangan hanya di 1 layar | Montage dari client | Mulai montage dari server |
| HP musuh beda | Tidak `Replicated` / scaling lokal | Hitung di server, replikasi |
| HP musuh jadi 1,44× | Scaling dobel | Hitung dari `BaseHealth`, simpan multiplier |
| HP musuh tidak naik di 7 pemain | Scaling di `BeginPlay` level | Scaling saat encounter / RepNotify |
| Bar HP tidak update | UI polling / tidak bind | RepNotify + Dispatcher |
| Suara langkah dobel | Footstep multicast | Biarkan lokal |
| Pemain spawn bertumpuk | PlayerStart kurang | 7 `PlayerStart` |
| "Server is full" | Public Connections < jumlah | Set 7 (atau 8) |
| Gate tidak terbuka | `TotalCount` salah / pemain mati dihitung | Hitung ulang, kecualikan mati |
| Gate terbuka duluan | Dibuka di client | Hanya server membuka |
| Guest ikut pindah tapi gagal | Travel dari client | Travel hanya dari server |
| Guest rubber-banding parah | Ping/loss tinggi, upload host penuh | Emulasi, host lebih dekat, kurangi paket |
| FPS host anjlok saat 7 pemain | Render 6 pawn + server | LOD/URO, shadow off, host kuat |
| Host keluar → guest crash | Tidak ada penanganan disconnect | `OnFailure`/`EndPlay` → menu |
| Progress guest hilang | `SG_Character` tidak dipanggil saat keluar/bonfire | Simpan karakter per pemain (bonfire/keluar) |
| Dunia guest ikut berubah | Guest menulis `SG_World` | Guest hanya menulis `SG_Character`; dunia host tidak pernah ditulis guest |
| Save lama tidak bisa dibuka | `SaveVersion` berubah / field beda | Cek versi, buat migrasi atau tolak dengan pesan jelas |
| Boss/pintu muncul lagi setelah load | Flag tidak masuk `SG_World` | Simpan flag dunia di host saat boss/event selesai |
| Item di dunia bisa diambil dua kali | Item pickup tidak dicatat | Catat ID item di `SG_World` |
| Menu muncul setelah travel | Widget dibuat ulang | `GameInstance.bInSession` |
| PIE 7 window sangat lambat | Satu proses + 7 viewport + editor | Uji 2–3 window atau beberapa PC |
| `NetEmulation` tidak berpengaruh | Build Shipping | Pakai Development build |

---

## 8. Checklist Definition of Done

### 8.1 Fungsional (2–7 pemain)

- [ ] Solo jalan tanpa session dan tanpa internet.
- [ ] Host membuat sesi 7 kursi; guest join via LAN atau IP.
- [ ] Semua pemain saling melihat, gerakan tersinkron.
- [ ] Serangan & dodge terlihat semua pemain.
- [ ] HP musuh sama di semua layar; scaling sesuai tabel 1.10.
- [ ] Scaling tidak dobel saat pemain join/keluar.
- [ ] Gate menampilkan `Waiting for other player X/Y` dan hanya terbuka saat semua siap.
- [ ] Pemain keluar saat menunggu → hitungan menyesuaikan, tidak deadlock.
- [ ] Mati → respawn sesuai aturan co-op.
- [ ] Host pindah level → semua ikut.
- [ ] Host/guest keluar → tidak crash.
- [ ] Progress karakter terbawa solo ↔ co-op; dunia tidak rusak.
- [ ] `SG_Character` diperbarui saat bonfire/level up/keluar; `SG_World` hanya ditulis host.
- [ ] Guest join co-op → file `SG_World` guest **tidak berubah**.
- [ ] Save memiliki `SaveVersion`; load menolak/migrasi versi lama dengan aman.
- [ ] Kembali ke menu tanpa menutup game.

### 8.2 Performa (packaged build, 1280×720)

- [ ] 2 pemain: FPS ≥ 40 di GT 640.
- [ ] 4 pemain: FPS ≥ 30 di GT 640.
- [ ] 7 pemain: FPS ≥ 30 **di host yang direkomendasikan** (bukan GT 640).
- [ ] `stat unit`: Game/Draw/GPU < 33 ms.
- [ ] VRAM < 900 MB.
- [ ] Upload host < 2 Mbps saat 7 pemain.
- [ ] Tidak ada `Event Tick` baru.
- [ ] Tidak ada warning baru di log.

### 8.3 Aturan proyek (AGENTS.md)

- [ ] 100% Blueprint, tanpa C++.
- [ ] Nama aset sesuai standar (`BP_`, `BPAC_`, `WBP_`, `DT_`).
- [ ] Angka gameplay di Data Table/Data Asset, bukan hardcode.
- [ ] Logika co-op di GameMode/GameState/PlayerState/Character, bukan Level Blueprint.
- [ ] Dokumentasi diperbarui + Catatan Perubahan diisi.
- [ ] Uji 2 PC + PIE 1280×720.

---

## 9. Roadmap & Keputusan yang Belum Final

### 9.1 Urutan pengerjaan

| Fase | Isi | Ketergantungan |
|---|---|---|
| 0 | PIE multi pemain + 7 `PlayerStart` | — |
| 1 | Config Null OSS + firewall | — |
| 2 | Aset co-op (GameMode/GameState/PlayerState/Widget/DT) | 0, 1 |
| 3 | Menu Solo/Host/Join | 2 |
| 4 | Perbaikan replikasi sistem yang ada | 3 |
| 5 | Scaling HP musuh | 4 + sistem musuh |
| 6 | Gate "waiting" | 5 |
| 7 | HP & Stamina server-authoritative | Milestone 3 |
| 8 | Travel + respawn + save dua file | Milestone 6–7 |
| 9 | Uji banyak PC + rilis | semua |

ℹ️ Fase 5–8 bergantung pada milestone lain; Fase 0–4 boleh dikerjakan lebih awal
karena hanya fondasi dan tidak merusak single-player.

### 9.2 Keputusan yang harus diputuskan pemilik proyek

| # | Pertanyaan | Pilihan | Dampak |
|---|---|---|---|
| 1 | Jumlah pemain | ✅ **Diputuskan: 1 host + 6 guest = 7 total** | `Public Connections = 7`, 7 `PlayerStart` |
| 2 | Jumlah pemain target realistis | 7 (butuh host kuat) / 4 (aman GT 640) | Performa & ekspektasi |
| 3 | Join di tengah game? | Boleh saat eksplorasi, **ditolak saat boss** (disarankan) | Scaling & gate |
| 4 | Host mati? | Sesi bubar / semua respawn | Flow respawn |
| 5 | Guest mati? | Respawn bonfire / keluar sesi | Flow respawn |
| 6 | Progress dunia | ✅ **Diputuskan: A + dua file save** (`SG_Character`, `SG_World`) | Sistem save |
| 7 | Jumlah slot karakter | 1 / 2–3 (disarankan 3, seperti Remnant) | Menu & save |
| 8 | Boss scaling 100%/pemain | Tetap / turunkan (mis. 60%) | Balance & durasi fight |
| 9 | Pemain mati di gate | Auto-ready (disarankan) / blokir | Gate bisa deadlock |
| 10 | Target party size | Semua yang terhubung / angka tetap 7 | Teks `X/Y` |
| 11 | Friendly fire | Mati (disarankan) / nyala | Damage filter |
| 12 | Pause menu | Tidak pause (co-op) / pause (solo) | Desain UI |
| 13 | Rilis | Steam (disarankan) / EOS / Radmin-only | Biaya & setup |

---

## 10. Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-13 | Dokumen dibuat: konsep client-server, FAQ pemula, peta data, alasan node, alur host/join, anggaran performa, Fase 0–7, troubleshooting, DoD. Status: belum ada aset. |
| 2026-12-13 | **Revisi besar** sesuai masukan: target pemain 2 → **7**; tambah penjelasan **co-op tanpa `Event Tick`**; tambah **scaling HP musuh** (normal +20%, boss +100% per pemain tambahan, `EnemyScaling_DT`); tambah **gate "Waiting for other player X/Y"**; tambah bagian **Debugging & Testing Multiplayer**; tambah **solo/offline**; update alur, performa 7 pemain, Fase 0–9, troubleshooting, DoD, dan keputusan desain. |
| 2026-12-13 | **Revisi save & komposisi pemain**: diputuskan **1 host + 6 guest = 7 total**; progress memakai **Opsi A**; save dipecah **dua file** mengikuti model *Remnant: From the Ashes* — `SG_Character` (level, souls, inventory, equipment, penampilan) dan `SG_World` (cerita, boss, bonfire, event, pintu, NPC). Ditambahkan tabel isi file, aturan per mode (solo/host/guest), alur load/save, jadwal save, penamaan slot + `SaveVersion` + backup, otoritas tulis, checklist DoD, troubleshooting save, dan deskripsi Fase 8. |
| 2026-12-13 | **Fase 2 ditulis ulang step-by-step**: penjelasan jendela *Pick Parent Class* (COMMON vs ALL CLASSES), tabel parent class setiap aset, pembuatan Enum/Struct/Data Table, variabel + replikasi, dispatcher, `RecalculateReady`, RPC `ServerSetReady` (Run on Server) di komponen PlayerController, pemasangan GameMode lewat World Settings, kerangka gate, shell widget, SaveGame, serta jebakan pemula dan checklist. Ditambahkan `OnlineCoop_B_PC_From_SoulsTPS_class`, `CoopRules_B_S`, dan `EnemyScalingRow_B_S` ke peta aset. |
| 2026-12-13 | **Naming aset data disesuaikan dengan pemilik proyek (konvensi suffix)**: Enum `CoopGateState_B_E`, Struct `CoopRules_B_S` dan `EnemyScalingRow_B_S`, Data Table `CoopRules_DT` (dan `EnemyScaling_DT` mengikuti pola); field struct `OrdinaryEnemies_HP_Multiplier` dan `BossEnemies_HP_Multiplier`. Semua referensi di dokumen (peta aset, Fase 2, Fase 5, checklist) ikut diperbarui, dan catatan konvensi prefix/suffix ditambahkan di 0.3. |
| 2026-12-13 | Graph `RecalculateReady` di `OnlineCoop_GameStateBase_B_GSB` diisi via MCP: `Switch Has Authority → Set TotalCount → Set ReadyTemp(0) → For Each Loop`; `Loop Body → Cast To OnlineCoop_PlayerState_B_PS → Branch (bReady) → Set ReadyTemp = ReadyTemp + 1`; `Completed → Set ReadyCount`. Compile 0 error, aset disimpan. |
| 2026-12-13 | Graph `ServerSetReady` di `CoopReady_B_A` diisi via MCP: `Get Owner → Cast To FIKIFOW_TPS_Souls_BP_PC → Get Player State → Cast To OnlineCoop_PlayerState_B_PS → Set bReady → Get Game State → Cast To OnlineCoop_GameStateBase_B_GSB → Call RecalculateReady`. Compile 0 error, disimpan. Cast memakai PlayerController proyek yang ada; komponen belum terpasang ke actor mana pun. |
| 2026-12-14 | **2.11 diperbarui untuk UI Widget Blueprint UE 5.9**: dialog *Pick Parent Class* → pilih `User Widget`; widget baru tidak otomatis punya `Canvas Panel`; tabel panel Designer; langkah Is Variable. `CoopMenu_UI_WB` diisi `Canvas → VerticalBox → Button_Solo/Host/Join, Text_Status, VerticalBox_Results`; `CoopMenuRow_UI_WB` dan `CoopMenuWaiting_UI_WB` dibuat. |
| 2026-12-14 | **Fase 4 ditandai selesai**: input hanya pemilik, kamera/shadow pawn remote, movement input lokal, timer roll, dan dodge Server RPC dikerjakan lewat `Pembelajaran Sistem TPS Soulslike Multiplayer Fix.md`. `Event Possessed` dikoreksi menjadi `Receive Restarted` (Possessed server-only). |
| 2026-12-14 | **Fase 5 (fondasi)** via MCP: `EnemyScaling_B_AC` diberi variabel `BaseHealth`/`AppliedMultiplier`/`ScaledMaxHealth`/`bIsBoss` dan fungsi `ApplyScaling(PlayerCount)` (server-only, baca `EnemyScalingRow_DT`, `Round` + minimal 1). GameState: `TotalCount` jadi RepNotify, dispatcher `OnTotalCountChanged`, dipanggil dari `OnRep_TotalCount` dan setelah `Set TotalCount` di `RecalculateReady`. Integrasi ke musuh menunggu Milestone 6. |
| 2026-12-14 | **Fase 6 (inti)** via MCP: `GateState` dihitung di `RecalculateReady` (Open/Counting/Closed) + `OnReadyChanged` dipanggil manual di server; `CoopGate_B_A` memakai `Box_Gate Begin/EndOverlap` (server) untuk `ServerSetReady` lalu membuka collision gate via `MC_GateOpened`; `CoopMenuWaiting_UI_WB` meng-update teks dari dispatcher `OnReadyChanged`/`OnTotalCountChanged`. Compile bersih, aset disimpan. Belum diuji PIE; prompt E-press dan travel belum dibuat. |

