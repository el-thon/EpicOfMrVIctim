# Pembelajaran Sistem Online Coop SoulsLike

> **Co-op 2 pemain untuk game linear Souls-like, lewat LAN / VPN (Radmin), 100% Blueprint.**
> Proyek: *EpicOfMrVictim* · UE 5.9 · Target 30 FPS di GT 640 / i5-3470 / RAM 8 GB.
> Folder sistem (rencana): `/Game/Systems/FIKIFOW_OnlineCoop_SoulsLike/`
> Status: **DOKUMEN DESAIN + PANDUAN** — belum ada aset co-op yang dibuat dan belum ada
> gameplay yang direplikasi. Semua langkah di Bagian 5 masih berupa rencana kerja.

> **Jawaban singkat 4 pertanyaan pemula:**
>
> 1. **Variabel bertabrakan?** Tidak. Tiap mesin punya salinan sendiri dari tiap actor.
>    Yang bisa terjadi bukan "tabrakan", tapi **nilai berbeda antar mesin (desync)**.
> 2. **Game jadi jauh lebih berat?** Tidak, untuk 2 pemain dan level sekecil ini.
>    Perkiraan tambahan ±1–3 ms per frame + ±10–40 KB/s jaringan. Yang berat justru
>    menjalankan server + client di **satu** PC.
> 3. **Bisa dioptimasi di PC kentang?** Bisa — dan sistem ini memang dirancang untuk itu
>    (replikasi seperlunya, tanpa `Event Tick`, UI lewat RepNotify, level kecil).
> 4. **Radmin cukup untuk rilis?** Cukup untuk **development & main bareng teman**.
>    Untuk rilis publik, Radmin kurang ramah pemain → jalur rilis tetap Steam atau EOS.
>    Untungnya kode sesinya sama, cuma config/plugin yang berubah.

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

### 0.1 Istilah wajib (hafalkan 12 kata ini)

| Istilah | Arti sederhana | Contoh di game kita |
|---|---|---|
| **Server** | Komputer yang memegang "kebenaran" dunia | PC pemain A saat jadi host |
| **Client** | Komputer pemain yang menampilkan & mengirim input | PC pemain B |
| **Listen Server** | Server yang **sekaligus dimainkan** host | Pemain A main sambil jadi server |
| **Dedicated Server** | Server tanpa pemain, hanya melayani | Tidak dipakai (terlalu mahal) |
| **Authority** | Hak tertinggi mengubah nilai | Hanya server boleh mengurangi HP |
| **Replication** | Server menyalin nilai/posisi ke client | Posisi pemain A terlihat di PC B |
| **RPC** | Panggilan fungsi antar-mesin | Client minta serang → server |
| **Ownership** | Pemain yang "memiliki" sebuah actor | Pemain B memiliki pawn-nya sendiri |
| **Session** | "Kamar" yang bisa ditemukan/di-join | Kamar host bernama "Coop Teman" |
| **LAN** | Jaringan lokal yang sama | Radmin VPN membuat 2 PC terasa satu LAN |
| **Ping (RTT)** | Waktu bolak-balik paket (ms) | 30 ms = enak, 200 ms = berat |
| **Tick** | Pembaruan tiap frame | **Dilarang** di proyek ini |

ℹ️ **Yang paling penting dipahami pemula:** multiplayer Unreal **bukan** "dua game yang
saling mengirim variabel". Ini **satu dunia logis** yang dijalankan di server, lalu
**disalin sebagian** ke tiap client. Client hanya mengirim *niat* (input), server yang
memutuskan hasilnya.

### 0.2 Status sistem di proyek ini

| Bagian | Status | Catatan |
|---|---|---|
| GameMode `BP_GM_Souls` | ✅ Ada | `Default Pawn Class` = `MrVictim_BP_C` → tiap pemain otomatis dapat pawn sendiri |
| Character `MrVictim_BP_C` | ⚠️ Perlu diubah | Belum ada cek `Is Locally Controlled` untuk input & kamera |
| `PlayerStart` di `Levels/Basic` | ⚠️ Perlu diubah | Baru **1** `PlayerStart_0` → 2 pemain spawn bertumpuk |
| `DebugPrinter_BP_A` | ℹ️ Aman lokal | Teks debug per mesin, tidak perlu direplikasi |
| `Footsteps_ANotify` + `Footsteps_PDA` | ✅ Aman | SFX diputar lokal di tiap mesin, tidak perlu RPC |
| Session / menu host-join | 🧩 Rencana | Belum ada aset |
| Health / Stamina | 🧩 Rencana | Milestone 3; harus server-authoritative |
| Save game co-op | 🧩 Rencana | Milestone 7; aturan save masih perlu diputuskan |

### 0.3 Peta aset (rencana)

```
/Game/Systems/FIKIFOW_OnlineCoop_SoulsLike/
├── BP_Coop_GameMode        (child dari BP_GM_Souls — atur max player & travel)
├── BP_Coop_PlayerState     (data per pemain: nama, souls, bonfire terakhir)
├── WBP_Coop_Menu           (tombol Host / Join / IP)
├── WBP_Coop_Row            (satu baris hasil pencarian sesi)
└── DT_CoopRules            (Data Table: max player 2, jarak spawn, dll)
```

Nama di atas mengikuti standar penamaan proyek (Bagian 4 AGENTS.md): `BP_` untuk actor,
`WBP_` untuk widget, `DT_` untuk Data Table.

### 0.4 Ruang lingkup (supaya tidak melebar)

✅ **Termasuk:** co-op 2 pemain, host jadi listen server, join lewat LAN/Radmin atau IP,
sinkronisasi gerak, serangan, HP musuh, respawn di bonfire, pindah level bersama.

❌ **Tidak termasuk (untuk sekarang):** matchmaking publik, dedicated server, anti-cheat,
PvP/invasion, drop-in acak, split screen, voice chat, cross-platform.

ℹ️ **Kenapa dibatasi 2 pemain?** Karena game kita linear dan kecil. 2 pemain = tidak perlu
matchmaking, tidak perlu load balancing, bandwidth & CPU tetap ramah GT 640. Menambah ke
4 pemain melipatgandakan bug sinkronisasi dan biaya render tanpa manfaat besar.

---

## 1. Konsep Dasar

### 1.1 Multiplayer = satu dunia, banyak salinan

Setiap mesin menjalankan **salinan dunia yang sama**: level, actor, komponen, variabel.
Bedanya:

- **Server** punya salinan yang dianggap benar.
- **Client** punya salinan untuk ditampilkan, dan menunggu kabar dari server.

```
                 ┌─────────────────────────────┐
                 │  SERVER (PC pemain A)       │
                 │  dunia asli + aturan        │
                 │  HP, posisi, damage, AI     │
                 └───────────┬─────────────────┘
                    kirim    │    terima
                 (replikasi) │    (input/niat)
              ┌──────────────┴───────────────┐
              ▼                              ▼
   ┌─────────────────────┐        ┌─────────────────────┐
   │ CLIENT A (host)     │        │ CLIENT B (guest)    │
   │ salinan dunia       │        │ salinan dunia       │
   │ kamera & input A    │        │ kamera & input B    │
   └─────────────────────┘        └─────────────────────┘
```

Poin kuncinya: **PC pemain B tidak pernah "punya" HP musuh**. B hanya menerima angka HP
terbaru dari server untuk ditampilkan. Kalau B mengubah angkanya sendiri, server akan
menimpanya lagi (dan itu bukan cheat yang berhasil).

### 1.2 Server adalah wasit

Semua keputusan yang memengaruhi hasil permainan harus di server:

| Keputusan | Dihitung di mana | Kenapa |
|---|---|---|
| Posisi karakter | Server (dengan prediksi di client) | Supaya tidak tembus dinding / teleport |
| Stamina berkurang | Server | Supaya tidak bisa spam serangan |
| Serangan mengenai musuh | Server | Supaya tidak bisa "hit" dari jauh |
| HP musuh berkurang | Server | Supaya tidak bisa one-hit |
| Kamera & mouse | Client (lokal) | Tidak perlu dan tidak boleh dikirim |
| Suara langkah | Client (lokal) | Kosmetik, cukup di tiap mesin |

ℹ️ **Prediksi gerak** sudah bawaan engine: client langsung menggerakkan karakternya
sendiri supaya responsif, lalu server mengoreksi kalau melenceng. Itu sebabnya berjalan
terasa mulus walau ping 100 ms. Kita **tidak** membuat sistem prediksi sendiri.

### 1.3 Tiga lapisan yang harus jalan

```
LAPISAN 1 — KONEKSI
  "PC B bisa menemukan & menyambung ke PC A"
  alat: Session (Create/Find/Join) atau IP langsung + port 7777

LAPISAN 2 — SINKRONISASI
  "Setelah tersambung, apa yang disalin?"
  alat: Replication, RepNotify, RPC, ownership

LAPISAN 3 — OTORITAS GAMEPLAY
  "Siapa yang berhak memutuskan hasil?"
  alat: HasAuthority / server RPC / GameMode di server
```

Banyak pemula gagal di lapisan 2 dan 3 karena mengira lapisan 1 selesai = multiplayer
selesai. Padahal lapisan 1 hanya membuat dua PC "kenal"; tanpa lapisan 2–3, pemain B
melihat pemain A diam di tempat dan tidak bisa memukul apa pun.

### 1.4 Apa yang otomatis vs yang harus dibuat

| Fitur | Otomatis oleh engine? | Catatan |
|---|---|---|
| Posisi & rotasi karakter berjalan | ✅ Ya | `CharacterMovement` sudah replikasi |
| Animasi lari/idle | ✅ Ya (dari gerak yang direplikasi) | Animasi dihitung lokal di tiap mesin |
| Spawn pawn untuk tiap pemain | ✅ Ya | Dari `Default Pawn Class` di GameMode |
| Melihat pemain lain | ✅ Ya | Asal actor `Replicates` |
| Serangan terlihat di pemain lain | ❌ Tidak | Montage harus dimulai dari **server** |
| HP musuh sama di semua layar | ❌ Tidak | Variabel harus `Replicated` + RepNotify |
| Suara langkah pemain lain | ✅ Ya (kebetulan) | Notify jalan lokal di tiap mesin |
| Menu host/join | ❌ Tidak | Harus dibuat (`WBP_Coop_Menu`) |
| Pindah level bersama | ⚠️ Setengah | Host panggil `Open Level` dengan `listen` |
| Respawn di bonfire | ❌ Tidak | Aturan co-op harus ditulis |

### 1.5 Hasil akhir yang bisa dilihat

Kalau sistem ini selesai, dua orang di PC berbeda (lewat Radmin) bisa:

1. Menyalakan game, memilih **Host** atau **Join**.
2. Masuk ke level yang **sama** dan saling melihat karakter satu sama lain.
3. Berjalan, lari, dodge, dan menyerang — gerakan terlihat di kedua layar.
4. Memukul musuh yang sama; HP musuh berkurang di kedua layar.
5. Mati → respawn di bonfire terakhir yang sama.
6. Pindah level bersama tanpa keluar game.
7. Tetap **≥30 FPS** di GT 640 saat 2 pemain aktif.

### 1.6 Tanya-Jawab Pemula

#### 1) "Apakah variabel akan bertabrakan?"

**Tidak.** Variabel bukan variabel global; ia menempel pada **instance actor di mesin itu**.
Contoh: `MrVictim_BP_C` punya variabel `LastFootstepSurfaceDebug`.

- Di server ada satu salinan untuk pawn pemain A dan satu untuk pawn pemain B.
- Di PC pemain A ada salinan untuk kedua pawn.
- Di PC pemain B juga ada salinan untuk kedua pawn.

Tidak ada "tabrakan nama" karena masing-masing berada di kotak (actor) yang berbeda.

Yang **bisa** terjadi adalah **desync**: nilai di client berbeda dengan server. Penyebab
umum:

| Penyebab desync | Contoh | Solusi |
|---|---|---|
| Variabel tidak `Replicated` | HP musuh hanya berubah di layar host | Centang **Replicated** / `ReplicatedUsing` |
| Client mengubah nilai yang bukan miliknya | Client mengurangi HP musuh sendiri | Ubah hanya di server (`Switch Has Authority`) |
| Membaca data server-only di client | `Get Game Mode` di client → `None` | Pakai `GameState` / `PlayerState` |
| UI polling di Tick | Bar HP telat/berkedip | RepNotify + Event Dispatcher |
| Montage dimulai di client | Serangan hanya terlihat sendiri | Mulai montage dari server |

Aturan praktis proyek ini:

- **Data yang harus sama di semua layar** → `Replicated` (dan `RepNotify` kalau UI butuh).
- **Data debug / kosmetik** → tidak perlu replikasi (`LastFootstepSurfaceDebug` aman lokal).
- **Data hanya-server** → jangan pernah dibaca client (`GameMode`).
- **Data read-only** (`Footsteps_PDA`, Data Table) → aman; tiap mesin memuat salinan dari
  paket game. Yang penting semua pemain memakai **build yang sama**, kalau tidak isi Data
  Asset bisa beda.

#### 2) "Apakah ini akan membuat game jauh lebih berat?"

**Tidak jauh**, selama arsitekturnya benar dan hanya 2 pemain. Angka nyata proyek ini
(dari dokumen Optimasi Low-Spec, PIE 1280×720):

| Metrik | Sekarang (1 pemain) | Perkiraan co-op 2 pemain | Batas aman |
|---|---|---|---|
| FPS | 45,49 | ±41–43 | ≥30 |
| Frame time | 21,98 ms | ±23–25 ms | ≤33,3 ms |
| Game thread | 21,98 ms | +0,5–1,5 ms | <30 ms |
| Draw thread | 20,09 ms | +1–2 ms | <25 ms |
| GPU | 21,71 ms | +1–2 ms | <33 ms |
| VRAM | 302 / 445 MB | +±20–40 MB | <900 MB |
| Bandwidth | 0 | ±10–40 KB/s | <100 KB/s |

Tambahan itu berasal dari: 1 skeletal mesh pemain kedua (±15k triangle, beberapa draw
call), 1 Anim Blueprint tambahan, dan tick jaringan.

Yang **benar-benar berat** adalah:

1. **Menjalankan server + client di satu PC.** Host harus menghitung dunia dua kali
   (server + tampilan sendiri) dan menyimpan dua viewport kalau PIE. Solusi: host di PC
   yang lebih kuat, dan uji di **packaged build**, bukan editor.
2. **Editor (PIE).** PIE jauh lebih berat daripada game jadi. Jangan menilai performa
   final dari PIE 2 pemain dalam satu proses.
3. **Kesalahan arsitektur.** Kalau semua actor direplikasi tiap frame, atau UI di-Tick,
   atau efek dipanggil multicast tiap frame — itu yang bikin berat, bukan jumlah pemain.

#### 3) "Possible optimize di PC kentang?"

**Bisa**, dan justru lebih mudah karena game kita:

- **linear** → tidak perlu streaming dunia besar;
- **2 pemain** → tidak perlu matchmaking/load balancing;
- **level kecil** (`Levels/Basic` sekarang hanya ±26 actor) → sedikit yang perlu direplikasi;
- **tanpa Event Tick** (aturan proyek) → tidak ada polling boros.

Optimasi yang dipakai sistem ini:

| Teknik | Efek |
|---|---|
| Replikasi hanya yang berubah (default engine) | Hemat bandwidth |
| `Net Update Frequency` rendah untuk properti (10–20 Hz) | Hemat CPU & paket |
| **Dormancy** untuk properti statis | Berhenti dikirim setelah awal |
| `Net Cull Distance` | Actor jauh tidak dikirim |
| UI lewat **RepNotify + Dispatcher** | Tidak ada polling tiap frame |
| Tanpa `Event Tick` | Game thread tetap ringan |
| Kamera remote pawn dimatikan | Sedikit hemat render/komponen |
| Audio concurrency max 3 (sudah ada) | Voice audio tidak menumpuk |
| Efek kosmetik lokal, bukan multicast | Tidak ada paket sia-sia |

Target terukur: **Game < 30 ms**, **bandwidth < 50 KB/s per pemain**, **ping < 150 ms**.

#### 4) "Radmin/LAN itu gimana, dan cukup untuk rilis?"

**Cara kerjanya:** Radmin VPN membuat **jaringan lokal virtual** di atas internet. Kedua PC
mendapat IP privat (biasanya `26.x.x.x`) dan bisa saling `ping` seperti di Wi-Fi yang sama.

- **Join lewat LAN session**: host membuat sesi, guest `Find Sessions` → biasanya ketemu
  karena Radmin meneruskan broadcast.
- **Join lewat IP langsung** (paling andal): guest buka console `open 26.x.x.x:7777`.

**Cukup untuk rilis publik? Belum ideal.** Alasan:

| Masalah Radmin untuk pemain umum | Dampak |
|---|---|
| Pemain harus install software pihak ketiga | Banyak yang batal main |
| Harus tahu IP host & buka firewall | Membingungkan pemula |
| Tidak ada friends list / invite / lobby | Tidak terasa seperti game komersial |
| Server relay bisa jauh | Ping tidak stabil |
| Tidak ada matchmaking | Susah cari orang |

Jalur yang disarankan:

| Tahap | Jalur koneksi | Biaya | Catatan |
|---|---|---|---|
| Sekarang (dev & teman) | Null OSS + LAN/IP + Radmin | Gratis | Cukup untuk menguji sistem |
| Nanti (rilis Steam) | OnlineSubsystemSteam + Steam Datagram Relay | App fee Steam | Tanpa port forwarding, ada invite |
| Nanti (multi-store) | EOS (Epic Online Services) | Gratis | NAT punch, lobby, lintas store |
| Kalau pemain banyak | Dedicated server | Bayar hosting | Perlu anti-cheat & matchmaking |

ℹ️ **Kabar baik:** kode host/join-nya **sama** untuk Null, Steam, dan EOS — tetap
`Create Session` → `Find Sessions` → `Join Session` → `Open Level (... ?listen)`.
Yang berubah hanya config & plugin. Jadi membangun sekarang dengan Null **tidak**
membuang pekerjaan saat pindah ke Steam nanti.

#### Bonus 1) "Siapa yang menyimpan progress?"

Untuk co-op story mode linear, cara paling sederhana dan aman: **host yang menyimpan**.
Guest ikut sesi host dan progress-nya mengikuti host. Kalau nanti ingin tiap pemain punya
save sendiri, itu sistem terpisah (dua slot, dua PlayerState, sinkronisasi item) dan
sebaiknya ditunda.

#### Bonus 2) "Bisa cheat tidak?"

- **Guest**: sulit, karena HP/stamina/damage dihitung server.
- **Host**: bisa (dia pemilik server). Untuk main bareng teman ini wajar. Kalau nanti
  publik/kompetitif, baru perlu dedicated server + validasi.

#### Bonus 3) "Kalau host mati, sesinya bagaimana?"

Ini **keputusan desain**, bukan teknis. Souls-like biasanya: host mati = sesi co-op bubar,
guest kembali ke dunianya. Alternatif: keduanya respawn di bonfire. Putuskan dulu
(Bagian 8) sebelum menulis kode respawn.

### 1.7 Di mana data disimpan (penting!)

| Data | Tempat yang benar | Replikasi? | Kenapa |
|---|---|---|---|
| HP & stamina pemain | Actor Component di pawn (`BPAC_Health`) | Ya + RepNotify | Nilai milik pemain, server wasit |
| Nama, souls, bonfire terakhir | `PlayerState` | Ya | Bertahan saat pawn mati/respawn |
| Progress dunia, boss mati, pintu terbuka | `GameState` | Ya | Milik dunia, bukan pemain |
| Aturan game (max player, spawn) | `GameMode` | **Server saja** | Client tidak punya GameMode |
| Pilihan menu / info sesi | `GameInstance` | Tidak (per mesin) | Bertahan saat pindah level |
| Data suara, stats senjata | Data Asset / Data Table | Tidak dikirim | Read-only, sama di semua build |
| Teks debug | Aktor debug | Tidak | Kosmetik lokal |

**Kesalahan klasik pemula:** menaruh HP di `GameMode`. Di client, `GameMode` = `None`,
jadi UI akan error `Accessed None`. HP harus di pawn/PlayerState, progress dunia di
GameState.

### 1.8 Siapa punya salinan apa

| Kelas | Server | Client pemilik | Client lain | Catatan |
|---|---|---|---|---|
| `GameMode` | ✅ | ❌ | ❌ | Jangan pernah diakses dari client |
| `GameState` | ✅ | ✅ | ✅ | Data dunia bersama |
| `PlayerState` | ✅ | ✅ | ✅ | Satu per pemain |
| `PlayerController` | ✅ | ✅ (milik sendiri) | ❌ | Client lain tidak valid |
| Pawn | ✅ | ✅ | ✅ | Salinan remote = simulated proxy |
| `GameInstance` | ✅ | ✅ | ✅ | Tidak sinkron antar mesin |
| Data Asset | ✅ | ✅ | ✅ | Read-only, tidak dikirim |
| Widget UI | ❌ | ✅ | ✅ | Dibuat lokal per pemain |

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa dipilih | Kalau pakai alternatif |
|---|---|---|
| **Listen Server** (host ikut main) | 2 pemain, tanpa biaya hosting, paling sederhana untuk game linear | Dedicated server: perlu build server, hosting, biaya, dan matchmaking |
| **Null Online Subsystem + LAN session** | Gratis, tanpa akun, tanpa backend; langsung jalan di Radmin | Steam/EOS dari awal: setup lebih lama, tapi tidak salah — bisa dipindah nanti |
| **Join IP langsung (`open ip:7777`)** sebagai cadangan | Selalu bekerja walau broadcast Radmin diblokir | Hanya LAN discovery: bisa gagal di jaringan yang memblokir broadcast |
| **Server-authoritative damage & stamina** | Mencegah cheat dan desync; sumber kebenaran tunggal | Client-authoritative: guest bisa mengubah HP sendiri |
| **CharacterMovement bawaan** (prediksi + koreksi) | Sudah teruji, mulus di ping 100 ms, nol kode | Menulis sinkronisasi posisi sendiri: rubber-banding parah |
| **`ReplicatedUsing` (RepNotify) + Event Dispatcher** untuk UI | UI update saat nilai berubah, tanpa polling | Tick/polling: boros dan telat |
| **RPC Server** untuk aksi pemain (serang, dodge) | Server memvalidasi input; hasil konsisten di semua layar | Memproses input langsung di client: hasil beda tiap layar |
| **Multicast hanya untuk efek penting** | Efek terlihat semua pemain tanpa mengirim tiap frame | Multicast tiap frame: bandwidth & CPU terbuang |
| **SFX footstep tetap lokal** | Anim notify sudah jalan di tiap mesin; suara tidak perlu paket | Multicast footstep: suara dobel, paket boros |
| **Data Asset/Data Table** untuk angka | Aturan proyek: jangan hardcode; mudah diubah tanpa compile | Hardcode: tiap perubahan harus edit graph |
| **Tanpa `Event Tick`** | Aturan proyek & hemat CPU 4-core | Tick: Game thread naik, FPS turun |
| **2 `PlayerStart`** | Tiap pemain dapat titik spawn berbeda | 1 start: dua kapsul spawn bertumpuk & saling dorong |
| **Batas 2 pemain** | Level linear kecil; cukup untuk co-op cerita | 4 pemain: bug sinkronisasi & biaya render naik drastis |
| **Debug printer tidak direplikasi** | Tiap mesin hanya perlu melihat datanya sendiri | Replikasi teks debug: paket terbuang tiap 0,1 s |
| **UI dibuat per pemain (`Create Widget` + Owning Player)** | Server tidak punya viewport; tiap client butuh UI sendiri | Membuat widget di server: tidak muncul / error |

---

## 3. Alur Logika (Flow)

### 3.1 Host membuat sesi

```
WBP_Coop_Menu → tombol HOST (On Clicked)
  ├─ Create Session
  │     Player Controller = Get Player Controller (0)
  │     Public Connections = 2        (termasuk host)
  │     Use LAN = ✓
  │     Use Lobbies = ✗
  ├─ On Success → Open Level (by Name)
  │     Level Name = Basic
  │     Options   = listen        ← tanpa tanda tanya, tanpa kutip
  └─ On Failure → Text_Status = "Gagal membuat sesi"
```

`Options = listen` adalah bagian yang membuat level dibuka sebagai **listen server**.
Tanpa itu, level hanya terbuka lokal dan tidak ada yang bisa masuk.

### 3.2 Guest join

**Cara A — LAN session (Radmin):**

```
WBP_Coop_Menu → tombol JOIN
  ├─ Find Sessions
  │     Player Controller = Get Player Controller (0)
  │     Max Results = 20
  │     Use LAN = ✓
  ├─ On Success → Branch (Results.Length > 0)
  │     True  → For Each Loop → buat WBP_Coop_Row (SessionResult) → Add Child
  │     False → Text_Status = "Tidak ada sesi"
  └─ On Failure → Text_Status = "Pencarian gagal"
```

Lalu saat baris diklik:

```
WBP_Coop_Row → Join Session (Player Controller, Search Result)
  ├─ On Success → engine otomatis travel ke level host (jangan panggil Open Level lagi!)
  └─ On Failure → Text_Status = "Gagal join (host penuh / sesi hilang)"
```

**Cara B — IP langsung (paling andal):**

```
Console (~) → open 26.x.x.x:7777
```

ℹ️ **Jangan** memanggil `Open Level` di sisi guest setelah `Join Session` sukses. Itu akan
membuka level **lokal** sendiri, bukan dunia host. `Join Session` sudah menangani travel.

### 3.3 Gerak pemain (otomatis)

```
Client A tekan W
  → Enhanced Input (hanya di client A)
  → Add Movement Input
  → CharacterMovement mengirim gerakan ke server
  → server memvalidasi & menyimpan posisi
  → server mereplikasi posisi ke client B
  → client B melihat karakter A berjalan
```

Tidak ada node yang perlu dibuat untuk ini. Yang perlu dipastikan: input hanya diproses
di **client pemilik** (lihat Fase 4).

### 3.4 Serangan & damage (pola wajib)

```
Client A klik kiri
  ├─ (lokal, opsional) mainkan montage + efek supaya responsif
  └─ Server RPC "RequestAttack"
        └─ SERVER:
             ├─ validasi: masih hidup? stamina cukup? tidak sedang roll?
             ├─ Play Anim Montage (dari server → otomatis terlihat semua client)
             ├─ hit detection (line trace / hitbox) DI SERVER
             └─ Apply Damage ke target DI SERVER
                   └─ Health (ReplicatedUsing=OnRep_Health)
                        └─ OnRep_Health → Event Dispatcher OnHealthChanged
                             └─ WBP_HealthBar (tiap client) update
```

Kunci: **montage yang diputar di client tidak terlihat pemain lain.** Montage harus
dimulai dari server (engine mereplikasi info montage untuk pawn yang direplikasi).

### 3.5 Mati & respawn

```
SERVER: Health <= 0
  ├─ set State = Dead (replikasi)
  ├─ matikan input (disable movement)
  ├─ tunggu 3 detik (Timer, bukan Tick)
  └─ respawn di bonfire terakhir
        ├─ lokasi bonfire dari GameState (replikasi)
        └─ reset HP/stamina di SERVER
```

Aturan siapa respawn di mana = keputusan desain (Bagian 8). Jangan tulis dulu sebelum
diputuskan, karena mengubahnya nanti berarti mengubah save & flow.

### 3.6 Pindah level bersama

```
SERVER (host) → Open Level (by Name)
   Level Name = L_Next
   Options    = listen
        → host pindah
        → engine memerintahkan semua client ikut pindah
```

⚠️ Jangan pernah memanggil `Open Level` dari client untuk pindah bersama. Client hanya
boleh minta ke server (RPC), lalu server yang travel.

### 3.7 SFX & debug (kosmetik, tetap lokal)

```
Animasi berjalan (di tiap mesin, termasuk untuk pawn remote)
  → Footsteps_ANotify
  → PlayFootstep → line trace → Footsteps_PDA
  → Play Sound at Location (LOKAL di mesin itu)
```

Karena animasi pawn remote tetap diputar di tiap client, langkah pemain lain **otomatis
terdengar** tanpa RPC. Jangan mengubahnya menjadi multicast — hasilnya suara dobel.

Debug printer juga lokal: tiap mesin menampilkan data pawn lokalnya sendiri.

### 3.8 Ringkasan pin exec yang paling sering salah

| Situasi | Yang benar |
|---|---|
| Host mulai game | `Create Session → On Success → Open Level (listen)` |
| Guest join | `Find Sessions → Join Session` (tanpa Open Level) |
| Aksi pemain | `Server RPC` → validasi → ubah nilai di server |
| UI update | `RepNotify → Dispatcher → Set Text` (bukan Tick) |
| Efek terlihat semua | `Net Multicast` (hanya untuk efek, bukan tiap frame) |
| Pindah level | hanya dari server, `?listen` |

---

## 4. Catatan Performa Low-Spec

### 4.1 Anggaran & baseline terukur

Baseline proyek (PIE 1280×720, 1 pemain):

| Metrik | Nilai | Anggaran co-op |
|---|---|---|
| FPS | 45,49 | ≥30 |
| Frame time | 21,98 ms | ≤33,3 ms |
| Game | 21,98 ms | <30 ms |
| Draw | 20,09 ms | <30 ms |
| GPU | 21,71 ms | <30 ms |
| Prims | 191,1 K | <220 K |
| VRAM | 302 / 445 MB | <900 MB |

### 4.2 Biaya pemain kedua

| Sumber biaya | Perkiraan | Catatan |
|---|---|---|
| Skeletal mesh kedua (draw call + vertex) | +1–2 ms Draw/GPU | ±15k triangle, 1–2 material |
| Anim Blueprint kedua | +0,3–1 ms Game | Blend space & state machine |
| Replikasi jaringan | +0,1–0,5 ms Game | 2 koneksi, level kecil |
| Audio tambahan | ±0 ms | Sudah dibatasi Sound Concurrency 3 |
| **Total** | **+1,5–3,5 ms** | Masih jauh di bawah 33 ms |

### 4.3 Aturan replikasi hemat

1. **Jangan replikasi yang tidak berubah.** Aktor statis → **Dormancy: Dormant All**
   setelah nilai awal terkirim.
2. **Turunkan `Net Update Frequency`** untuk properti/AI jauh (10–20), biarkan default
   untuk pawn yang dikendalikan.
3. **`Net Cull Distance Squared`** untuk properti kecil (mis. 3000² = 30 m).
4. **Matikan kamera di pawn remote** (`Set Active` false pada SpringArm/Camera) — tidak
   ada yang melihatnya.
5. **UI: RepNotify, bukan Tick.**
6. **Jangan multicast tiap frame.** Multicast untuk event (serangan kena, pintu terbuka).
7. **Jangan replikasi teks debug.**
8. **`bOnlyRelevantToOwner`** untuk data yang hanya perlu dilihat pemiliknya.
9. **Tanpa `Event Tick` baru** (aturan proyek).
10. **Jangan pakai `Get All Actors of Class` tiap frame**; simpan referensi sekali.

### 4.4 Satu PC vs dua PC

| Skenario | Beban | Kesimpulan |
|---|---|---|
| Host + client di **satu** PC (1 proses) | CPU & GPU menghitung 2 viewport + server | Berat; hanya untuk uji cepat |
| Host + client di **satu** PC, 2 proses | 2 proses, masing-masing render 1 view | Lebih realistis, tapi RAM/CPU tetap dobel |
| **Dua PC** (Radmin) | Tiap PC render 1 view | Kondisi sebenarnya; inilah yang dinilai |

Rekomendasi: host di PC yang lebih kuat; uji akhir selalu di 2 PC + **packaged build**.

### 4.5 Cara mengukur (wajib)

```
stat fps            → FPS & frame time
stat unit           → Game / Draw / GPU (yang merah = masalah)
stat net            → Ping, In, Out, Loss per koneksi
stat game           → rincian game thread
t.MaxFPS 30         → kunci 30 FPS (opsional saat uji)
```

Uji kondisi jaringan buruk (bukan Shipping):

```
NetEmulation.PktLag 120
NetEmulation.PktLagVariance 30
NetEmulation.PktLoss 2
```

Atau: **Play dropdown → Advanced Settings → Enable Network Emulation** →
Profile `Bad`, Target `Everyone`. Lalu cek: apakah gerak masih mulus, apakah serangan
masih terasa adil, apakah ada rubber-banding.

### 4.6 Matematika bandwidth

Perkiraan: 10–20 actor relevan × 2–10 paket/detik × ±100–300 byte
≈ **10–40 KB/s** per client (±80–320 kbps).

Radmin/jaringan rumah sanggup jauh di atas itu. **Yang menentukan pengalaman bukan
bandwidth, tapi ping dan packet loss.** Karena itu prioritas optimasi: kurangi paket
(relevansi, dormancy), bukan mengecilkan ukuran data.

---

## 5. Langkah Praktis

> ℹ️ Semua langkah di bawah **belum dikerjakan**. Kerjakan berurutan; jangan lanjut
> kalau 🔍 **CEK** belum lolos.

### Fase 0 — Uji 2 pemain di PIE (30 menit, tanpa koding)

✅ **KERJAKAN:**

1. Buka `Levels/Basic`.
2. Di Outliner, pilih `PlayerStart_0` → **Ctrl+D** (duplicate) → rename `PlayerStart_1`
   → geser ±200 cm dari yang pertama (jangan menempel).
3. Di toolbar **Play**, atur:
   - **Net Mode** = `Play As Listen Server`
   - **Number of Players** = `2`
   - (opsional) buka **Advanced Settings** → **Run Under One Process** = OFF supaya
     lebih mirip 2 PC (dua proses terpisah).
4. Klik **Play**.
5. Di kedua window: gerakkan karakter, lihat apakah karakter pemain lain ikut bergerak.

🔍 **CEK:**
- Dua karakter terlihat, tidak spawn bertumpuk.
- Gerakan pemain lain tersinkron (bukan diam di tempat).
- Output Log tidak menampilkan error replikasi baru.

ℹ️ Kalau **Number of Players / Net Mode** tidak muncul di toolbar, buka
**Edit → Editor Preferences → Level Editor → Play → Multiplayer Options**.

### Fase 1 — Siapkan koneksi LAN (Null Online Subsystem)

✅ **KERJAKAN:**

1. Tutup editor.
2. Buka `Config/DefaultEngine.ini` (Notepad/VS Code), tambahkan di bagian bawah:

   ```ini
   [OnlineSubsystem]
   DefaultPlatformService=Null

   [OnlineSubsystemNull]
   bEnabled=true

   [/Script/OnlineSubsystemUtils.OnlineEngineInterfaceImpl]
   bUseOnlineServicesV2=false
   ```

3. Simpan, buka editor lagi.
4. Izinkan aplikasi di Windows Firewall:
   - `UnrealEditor.exe` (untuk PIE), dan
   - file `.exe` game hasil package.
   - Protokol **UDP**, port game **7777**.
   - Untuk pencarian sesi LAN, izinkan juga aplikasi (bukan hanya port), karena
     broadcast memakai port beacon bawaan engine.

🔍 **CEK:** Output Log memuat baris `LogOnline: OSS: Created online subsystem instance
for: NULL` saat mulai.

ℹ️ `bUseOnlineServicesV2=false` penting: node sesi Blueprint lama (`Create Session`,
`Find Sessions`) memakai antarmuka lama. Kalau V2 aktif, node bisa gagal tanpa pesan jelas.

### Fase 2 — Buat aset co-op (nama & folder)

✅ **KERJAKAN:**

1. Buat folder `Content/Systems/FIKIFOW_OnlineCoop_SoulsLike/`.
2. Buat **Blueprint Class** turunan `BP_GM_Souls` → nama `BP_Coop_GameMode`.
   - Details → **Replicated** biarkan default; GameMode tidak direplikasi.
   - Nanti: atur `Player State Class` = `BP_Coop_PlayerState`.
3. Buat **Blueprint Class** turunan `PlayerState` → nama `BP_Coop_PlayerState`.
   - Tambah variabel: `PlayerDisplayName` (String, Replicated),
     `Souls` (Integer, Replicated), `LastBonfireID` (Name, Replicated).
4. Buat **Widget Blueprint** → `WBP_Coop_Menu` dan `WBP_Coop_Row`.
5. (Opsional) `Data Table` → `DT_CoopRules`, isi `MaxPlayers = 2`.

🔍 **CEK:** Semua nama sesuai standar (`BP_`, `WBP_`, `DT_`) dan berada di folder sistem.

### Fase 3 — Menu Host / Join

✅ **KERJAKAN (WBP_Coop_Menu):**

1. Tambah: `Button_Host`, `Button_Join`, `Text_Status`, `VerticalBox_Results`.
2. **Event Construct** → `Set Input Mode UI Only` + `Show Mouse Cursor = true`.
3. **Button_Host → On Clicked**:

   | Langkah | Node | Nilai |
   |---|---|---|
   | 1 | `Create Session` | Player Controller ← `Get Player Controller (0)` |
   | 2 | | **Public Connections = 2** |
   | 3 | | **Use LAN = ✓** |
   | 4 | | **Use Lobbies = ✗** |
   | 5 | `On Success` | `Open Level (by Name)` → Level Name `Basic`, Options `listen` |
   | 6 | `On Failure` | `Text_Status = "Gagal membuat sesi"` |

4. **Button_Join → On Clicked**:

   | Langkah | Node | Nilai |
   |---|---|---|
   | 1 | `Find Sessions` | Max Results `20`, **Use LAN = ✓**, Use Lobbies `✗` |
   | 2 | `On Success` | `Clear Children` (VerticalBox_Results) |
   | 3 | | `Branch` → `Results.Length > 0` |
   | 4 | True | `For Each Loop` → `Create Widget (WBP_Coop_Row)` (Owning Player = Get Player Controller, SessionResult = Array Element) → `Add Child` |
   | 5 | False | `Text_Status = "Tidak ada sesi"` |
   | 6 | `On Failure` | `Text_Status = "Pencarian gagal"` |

5. **WBP_Coop_Row**: tombol → `Join Session` (Player Controller, `Search Result` ←
   variabel `SessionResult`). `On Success` → tidak perlu apa-apa (engine travel sendiri).

🔍 **CEK:** Host berhasil masuk level dan guest menemukan sesi host di LAN/Radmin.

ℹ️ Kalau `Create Session` selalu gagal di PIE: pastikan Fase 1 selesai dan editor sudah
di-restart. Kalau `Find Sessions` kosong padahal host jalan: coba join lewat IP langsung.

### Fase 4 — Perbaiki sistem yang sudah ada agar siap co-op

⚠️ **PERLU DIUBAH — `MrVictim_BP_C`:**

1. **Input hanya untuk pemilik.** Di `Event BeginPlay`, sebelum
   `Add Mapping Context`, tambahkan `Is Locally Controlled` → **True**:
   - `Add Mapping Context (IMC_Default)`
   - mulai timer `UpdateArmLength`
   - **False**: lewati (jangan pasang input, jangan hitung kamera).
2. **Kamera remote pawn.** Di `BeginPlay` cabang **False**: `Set Active (false)` pada
   `SpringArm` dan `Camera` (opsional, hemat sedikit).
3. **Jangan panggil `Add Movement Input` dari server.** Biarkan hanya dari input lokal.
4. **Cek timer `FinishRoll`.** Saat ini nilainya `0.0`; samakan dengan durasi montage roll
   supaya state tidak nyangkut di multiplayer.
5. **Dodge & serangan lewat Server RPC** (setelah sistem stamina ada): client minta,
   server memutar montage + validasi. Ini yang membuat gerakan terlihat di PC lain.

ℹ️ **`DebugPrinter_BP_A`:** aman lokal. Pastikan `Get Player Pawn (0)` dicek `Is Valid`
sebelum `SetText`, supaya tidak ada `Accessed None` saat PIE mulai/berhenti.

ℹ️ **`Footsteps_ANotify`:** biarkan lokal (jangan multicast). Pastikan guard `IsFalling`
tetap ada supaya tidak ada suara saat melompat.

### Fase 5 — HP & Stamina server-authoritative (saat Milestone 3)

✅ **POLA WAJIB:**

```
BPAC_Health (Actor Component, Replicated)
├─ Health (Float, ReplicatedUsing = OnRep_Health)
├─ Server RPC: RequestDamage / ApplyDamage
│     ← hanya dieksekusi di server
├─ OnRep_Health
│     └─ Event Dispatcher OnHealthChanged (Old, New)
└─ GetHealth
```

Aturan:

- **Jangan** mengurangi HP di client. Client hanya memanggil server RPC.
- UI **bind** ke dispatcher, bukan membaca HP tiap Tick.
- Stamina sama polanya, tapi boleh diprediksi lokal untuk respons (opsional, nanti).

### Fase 6 — Travel level & checkpoint

✅ **KERJAKAN:** saat membuat pintu/level transition:

1. Simpan `LastBonfireID` di `PlayerState` + `GameState` (replikasi).
2. Interaksi bonfire → server set lokasi respawn → semua client lihat efek.
3. Pindah level: **hanya server** yang memanggil `Open Level (by Name)` dengan
   `Options = listen`.
4. Guest tidak boleh memanggil `Open Level`.

🔍 **CEK:** host dan guest pindah level bersamaan, spawn di titik yang benar.

### Fase 7 — Uji di 2 PC + Radmin

✅ **KERJAKAN:**

1. **Package Development build** (bukan Shipping) — **File → Package Project → Windows**.
2. Install Radmin VPN di kedua PC, buat/join network, catat IP `26.x.x.x`.
3. Host: jalankan game → Host (atau `open Basic?listen` dari console).
4. Guest: `open 26.x.x.x:7777`.
5. Uji matriks:

   | Uji | Kondisi | Yang dinilai |
   |---|---|---|
   | Normal | ping ±50 ms | Gerak, serangan, SFX, UI |
   | Buruk | `NetEmulation.PktLag 150` + `PktLoss 2` | Rubber-banding, keadilan serangan |
   | Host lemah | host = GT 640 | FPS host & guest |
   | Guest lemah | guest = GT 640 | FPS guest |
   | Putus | cabut jaringan guest | Tidak crash, kembali ke menu |

6. Catat hasil `stat unit` & `stat net` di Catatan Perubahan.

🔍 **CEK:** semua uji di Bagian 7 lolos.

---

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Guest "Connection timed out" | IP/port salah, firewall, Radmin mati | `ping 26.x.x.x`, izinkan exe di firewall, `open ip:7777` |
| `Find Sessions` selalu kosong | Host belum `Create Session`, **Use LAN** tidak dicentang, OSS bukan Null, V2 aktif | Cek Fase 1, restart editor, coba join IP |
| Log: `OSS: Created ... for: NULL` tidak muncul | Config tidak terbaca / editor belum restart | Simpan `DefaultEngine.ini`, restart editor |
| `Accessed None ... GameMode` di client | Membaca `GameMode` dari client | Pindah data ke `GameState`/`PlayerState` |
| Karakter guest tidak bergerak / balik lagi | Input diproses di server, atau pawn bukan milik client | Tambah `Is Locally Controlled`; jangan `AddMovementInput` di server |
| Pemain lain terlihat T-pose | Animasi remote tidak jalan | Pastikan mesh bergerak (replikasi gerak) & Anim BP aktif |
| Serangan hanya terlihat di satu PC | Montage diputar di client | Mulai montage dari **server** |
| HP musuh beda di tiap layar | Variabel tidak `Replicated` | Centang Replicated + RepNotify |
| Bar HP tidak update | UI polling / tidak bind dispatcher | Pakai `OnRep_Health` → Dispatcher → `Set Text` |
| Suara langkah dobel | Footstep dijadikan multicast | Biarkan lokal, hapus multicast |
| Dua pemain spawn bertumpuk | Hanya 1 `PlayerStart` | Tambah `PlayerStart_1` |
| "Server is full" | `Public Connections` = 1 | Set `2` |
| Guest rubber-banding parah | Ping/loss tinggi, atau server kekurangan CPU | Uji `NetEmulation`, host di PC kuat, kurangi replikasi |
| FPS host anjlok saat guest join | Server + client di satu PC | Host di PC lebih kuat; uji packaged build |
| Host keluar → guest crash | Tidak ada penanganan disconnect | `On Failure`/`Event End Play` → kembali ke menu |
| Guest tidak ikut pindah level | `Open Level` dipanggil dari client | Panggil dari server dengan `listen` |
| Build host ≠ build guest | Versi paket berbeda | Semua pemain pakai build yang sama |
| Ping Radmin 200+ ms | Relay jauh / koneksi jelek | Host lebih dekat, coba ZeroTier/Tailscale |
| Menu muncul lagi setelah pindah level | Widget dibuat ulang di level | Simpan status `bInSession` di `GameInstance` |
| PIE 2 pemain sangat lambat | Satu proses, dua viewport, editor | Uji dengan 2 PC / 2 proses; jangan nilai performa dari sini |

---

## 7. Checklist Definition of Done

### 7.1 Fungsional (2 PC, Radmin)

- [ ] Host bisa membuat sesi dan masuk level.
- [ ] Guest bisa menemukan sesi **atau** join via IP.
- [ ] Kedua pemain saling melihat karakter, gerakan tersinkron.
- [ ] Serangan & dodge terlihat di kedua layar.
- [ ] HP musuh sama di kedua layar dan berkurang bersamaan.
- [ ] Mati → respawn sesuai aturan co-op yang diputuskan.
- [ ] Host pindah level → guest ikut.
- [ ] Guest keluar / putus → host tidak crash.
- [ ] Kembali ke menu tanpa harus menutup game.

### 7.2 Performa (2 PC, packaged build, 1280×720)

- [ ] `stat unit`: Game < 30 ms, Draw < 30 ms, GPU < 30 ms di kedua PC.
- [ ] FPS ≥ 30 saat 2 pemain + 1 musuh aktif.
- [ ] VRAM < 900 MB.
- [ ] `stat net`: bandwidth < 50 KB/s, ping stabil di LAN/Radmin.
- [ ] Tidak ada `Event Tick` baru.
- [ ] Tidak ada warning `Accessed None` baru di log.

### 7.3 Aturan proyek (AGENTS.md)

- [ ] 100% Blueprint, tanpa C++.
- [ ] Nama aset sesuai standar (`BP_`, `WBP_`, `DT_`).
- [ ] Angka gameplay di Data Table/Data Asset, bukan hardcode.
- [ ] Logika co-op di GameMode/PlayerState/Character, **bukan** Level Blueprint.
- [ ] Dokumentasi ini diperbarui + Catatan Perubahan diisi.
- [ ] Uji di PIE 1280×720 dan 2 PC.

---

## 8. Roadmap & Keputusan yang Belum Final

### 8.1 Urutan pengerjaan

| Fase | Isi | Ketergantungan |
|---|---|---|
| 0 | PIE 2 pemain + `PlayerStart_1` | — |
| 1 | Config Null OSS + firewall | — |
| 2 | Aset co-op (GameMode, PlayerState, Widget) | 0, 1 |
| 3 | Menu host/join | 2 |
| 4 | Perbaikan replikasi sistem yang ada | 3 |
| 5 | HP & Stamina server-authoritative | Milestone 3 |
| 6 | Travel + checkpoint | Milestone 6 |
| 7 | Uji 2 PC + rilis (Steam/EOS) | semua |

ℹ️ Fase 5–6 **tidak boleh** dikerjakan sebelum milestone 3 & 6 selesai (aturan
"jangan melompati milestone"). Fase 0–4 boleh dikerjakan lebih awal karena hanya
menyiapkan fondasi dan tidak mengubah gameplay single-player.

### 8.2 Keputusan yang harus diputuskan pemilik proyek

| # | Pertanyaan | Pilihan | Dampak |
|---|---|---|---|
| 1 | Maksimal pemain? | 2 (disarankan) / 3–4 | Bug & biaya render |
| 2 | Join di tengah game? | Boleh (spawn di bonfire) / hanya dari awal | Kompleksitas state |
| 3 | Host mati? | Sesi bubar / keduanya respawn | Flow respawn |
| 4 | Guest mati? | Respawn bonfire / keluar sesi | Flow respawn |
| 5 | Save progress | Host saja (disarankan) / per pemain | Sistem save |
| 6 | Boss scaling | HP ×1,5 untuk 2 pemain / tetap | Balance |
| 7 | Friendly fire | Mati (disarankan) / nyala | Damage filter |
| 8 | Pause menu | Tidak pause (disarankan) / pause host-only | Desain UI |
| 9 | Rilis | Steam (disarankan) / EOS / Radmin-only | Biaya & setup |
| 10 | Nama sesi | "EpicOfMrVictim Co-op" | Ditampilkan di daftar |

---

## 9. Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-13 | Dokumen dibuat. Berisi konsep client-server, tanya-jawab pemula (variabel, performa, optimasi, Radmin), peta data (GameMode/GameState/PlayerState/GameInstance), alasan pemilihan node, alur host/join/gameplay, anggaran performa berbasis baseline 45,49 FPS / 21,98 ms, langkah praktis Fase 0–7, troubleshooting, checklist DoD, dan daftar keputusan desain yang belum final. Status implementasi: **belum ada aset co-op**; sistem hanya dokumen desain. |
