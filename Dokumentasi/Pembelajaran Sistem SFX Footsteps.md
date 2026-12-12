# Pembelajaran Sistem SFX Footsteps

> **Suara langkah kaki natural untuk game Souls-like, berbeda per permukaan.**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint · Target 30 FPS di GT 640 / i5-3470.
> Aset suara: `/Game/Systems/FIKIFOW_SFX_Footsteps/Footstep_Sounds/` (SoundWave).

---

## CARA BACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, kerjakan berurutan |
| 🔍 **CEK** | Verifikasi hasil sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja, tidak perlu dikerjakan |

---

## 0. Peta Aset

Aset suara yang sudah tersedia (semuanya `SoundWave`, one-shot):

| Kelompok | Jumlah | Contoh |
|---|---|---|
| `OneShot_Footsteps_On_Gravel_01..31` | 31 | kerikil / batu |
| `OneShot_Footsteps_On_Bark_And_Leaves_01..38` | 38 | tanah hutan, kulit kayu, dedaunan |
| `OneShot_Footsteps_On_Leaf_Path_01..23` | 23 | jalan setapak berdaun / rumput kering |
| `OneShot_Footsteps_On_Wooden_Bridge_01..09` | 9 | papan kayu |

Struktur aset proyek (nama persis yang dipakai):

```
/Game/Systems/FIKIFOW_SFX_Footsteps/
├── Footstep_Sounds/            (SoundWave - sudah ada)
├── PhysicalMaterials/          Gravel_PM, Leaves_PM, Wood_PM, Stone_PM, Dirt_PM, Metal_PM, Water_PM
├── Footsteps_SA                (Sound Attenuation)
├── Footsteps_SC                (Sound Concurrency)
├── FootstepsSet_Struct         (Struct)
├── Footsteps_B_PDA             (Blueprint class - Primary Data Asset)
├── Footsteps_PDA                (instans Data Asset - dibuat dari Footsteps_B_PDA)
└── Footsteps_ANotify           (Anim Notify)
```

---

## 1. Konsep Dasar

Footstep system menjawab tiga pertanyaan untuk setiap langkah:

1. **KAPAN** kaki menyentuh tanah? → **Anim Notify** di animasi jalan/lari.
2. **DI MANA** kaki menyentuh? → **Get Socket Location** pada tulang kaki + **Line Trace** ke bawah.
3. **SUARA APA** yang diputar? → **Data Asset** yang memetakan *jenis permukaan* → kumpulan sound.

```
Animasi jalan/lari
   └─ Footsteps_ANotify (kiri/kanan)  ── KAPAN
        └─ socket foot_l / foot_r ── DI MANA
             └─ line trace → physical material → surface type
                  └─ Footsteps_PDA ── SUARA APA
                       └─ random sound + random pitch/volume
                            └─ Play Sound at Location
```

Hasil yang bisa kamu lihat: berjalan di batu → suara batu; pindah ke rumput/daun → suara
daun; di jembatan kayu → suara kayu. Tiap langkah diacak supaya tidak terdengar robotik.

ℹ️ **Kenapa permukaan dibaca dari Physical Material, bukan dari nama mesh?**
Nama mesh bisa berubah-ubah dan satu mesh bisa punya banyak material. Physical Material
adalah data fisik yang menempel langsung di lantai dan bisa diatur per-material.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| **Anim Notify**, bukan `Event Tick` | Notify hanya jalan saat kaki menyentuh; event-driven sesuai aturan proyek | Tick 60×/detik mengecek kaki terus-menerus, buang CPU |
| **Get Socket Location** (`foot_l`/`foot_r`) | Titik awal trace tepat di kaki, hasil akurat walau badan miring | Trace dari kapsul tengah bisa mengenai lantai yang salah |
| **Line Trace by Channel (Visibility)** | Sederhana, murah, bisa membaca `Phys Material` dari Hit Result | Multi-trace/depan-belakang overkill untuk 1 langkah |
| **Physical Material → Surface Type** | Pemetaan permukaan terpusat di aset, bukan if-else nama mesh | Setiap lantai baru harus ditambah manual di graph |
| **Data Asset (Map)** | Menambah permukaan baru = tambah baris data, tanpa ubah graph | Hardcode di graph melanggar aturan project |
| **Random sound + Random pitch/volume** | Menghilangkan kesan "same sound on repeat" | Langkah terdengar seperti mesin |
| **Play Sound at Location + Attenuation** | Suara 3D mengikuti posisi kaki, ada jarak dengar | 2D selalu terdengar penuh, bikin bising |
| **Sound Concurrency** | Membatasi suara bertumpuk saat lari cepat | Bisa pecah / terlalu keras |
| **Bool `bLeftFoot` di notify** | Satu kelas notify dipakai semua animasi, mudah dipilih per instance | Harus bikin dua kelas notify duplikat |
| **Cek `IsFalling` sebelum bunyi** | Tidak ada langkah saat melompat/jatuh | Suara langkah muncul di udara |

---

## 3. Alur Logika (Flow)

```
Footsteps_ANotify (Received Notify)
 ├─ bLeftFoot? -> socket "foot_l" / "foot_r"
 └─ Cast To MrVictim_BP_C -> panggil PlayFootstep(bLeftFoot)

PlayFootstep (fungsi di karakter)
 ├─ Get Mesh -> Get Socket Location(socket)
 ├─ Line Trace by Channel (Visibility)
 │     Start = socket location
 │     End   = socket location + (0,0,-60)
 │     bIgnoreSelf = true
 ├─ Break Hit Result -> Phys Material -> Get Surface Type
 ├─ FootstepData.Footsteps -> Find(SurfaceType)  (dapat FootstepsSet_Struct)
 │     └─ tidak ketemu -> pakai DefaultFootstep
 ├─ Random Integer in Range(0, Sounds.Length-1) -> Get dari array Sounds
 ├─ Random Float in Range(PitchMin, PitchMax)
 └─ Play Sound at Location (Sound, Location = hit location,
       Volume = VolumeMultiplier, Pitch = hasil random,
       Attenuation = Footsteps_SA, Concurrency = Footsteps_SC)
```

Pin putih (exec) menentukan urutan; pin berwarna (data) hanya mengalirkan nilai.
`Play Sound at Location` tidak butuh exec ke mana pun setelahnya (akhir rantai).

---

## 4. Catatan Performa Low-Spec

- **Satu** line trace per langkah (2–4 langkah/detik) → tidak terasa di i5-3470.
- Tidak ada `Event Tick`, tidak ada polling; semua dari Anim Notify (event).
- `Play Sound at Location` memakai komponen audio *fire-and-forget* yang dipool engine,
  bukan membuat komponen baru setiap langkah.
- SoundWave one-shot pendek, sudah dimuat; jangan mengubahnya jadi Sound Cue/MetaSound berat.
- Batasi **Sound Concurrency Max 3** dan **Falloff Distance** attenuation ±800 → hemat voice audio.
- Jangan pasang notify lebih dari 2 per siklus animasi (satu per kaki).

---

## 5. Langkah Praktis

### Bagian A — Tambah Surface Type

✅ **KERJAKAN:**

1. **Edit → Project Settings → Physics** → bagian **Physical Surface**.
2. Tambahkan baris (klik **+**), isi **Name**:
   `Grass`, `Gravel`, `Leaves`, `Wood`, `Stone`, `Dirt`, `Metal`, `Water`.
   (Nomor `SurfaceType1..` tetap ada; tidak masalah.)
3. Tutup Project Settings.

🔍 **CEK:** Daftar Surface Type berisi nama-nama di atas.

### Bagian B — Buat Physical Material

✅ **KERJAKAN:**

1. Content Browser → buat folder `PhysicalMaterials`.
2. Klik kanan → **Physics → Physical Material** → nama `Stone_PM` → Enter.
3. Buka `Stone_PM` → Details → **Surface Type = Stone** → Save.
4. Ulangi untuk: `Gravel_PM` (Gravel), `Leaves_PM` (Leaves), `Wood_PM` (Wood),
   `Dirt_PM` (Dirt), `Metal_PM` (Metal), `Water_PM` (Water).

#### 5. Cara memasang Physical Material ke lantai

1. Klik actor lantai di level (mis. `Floor` di Outliner).
2. Panel **Details** → di kotak **Search** (ikon kaca pembesar) ketik **`Phys Material`**.
3. Akan muncul properti **Phys Material Override** (bagian Collision/Physics dari
   StaticMeshComponent) → pilih **`Stone_PM`**.
   - Kalau kotak search tidak dipakai: Details → **Static Mesh (StaticMeshComponent0)** →
     buka kategori **Collision** → **Phys Material Override**.
4. Ulangi untuk platform uji: pilih Cube → Details → cari `Phys Material` →
   `Gravel_PM` / `Leaves_PM` / `Wood_PM` / `Dirt_PM`.

ℹ️ **Kenapa lewat komponen, bukan material?** Phys Material menempel pada
StaticMeshComponent (per instance di level), jadi satu mesh yang sama bisa berbunyi
berbeda di lantai batu vs lantai kayu tanpa menggandakan mesh.

🔍 **CEK:** Tiap platform punya Phys Material berbeda di Details (ketik ulang `Phys Material`
di kotak search untuk memastikan nilainya).

### Bagian C — Attenuation & Concurrency

> ℹ️ Nama setting di bawah mengikuti UI **UE 5.9**. Di screenshot-mu (aset `Footsteps_SA`)
> panelnya berisi grup: **Attenuation (Volume)**, **Attenuation (Spatialization)**,
> **Attenuation (Air Absorption)**, dan **Attenuation (Focus)**.

✅ **KERJAKAN:**

1. Di `/Game/Systems/FIKIFOW_SFX_Footsteps` (root) → klik kanan → **Sounds → Sound Attenuation** → `Footsteps_SA`.
   Di **Details**:
   - Grup **Attenuation (Volume)**:
     - **Enable Volume Attenuation** ✓
     - **Attenuation Function** = `Logarithmic`
     - **Attenuation Shape** = `Sphere`
     - **Inner Radius** = `100`
     - **Falloff Distance** = `800`
   - Grup **Attenuation (Spatialization)**:
     - **Enable Spatialization** ✓
     - **Spatialization Method** = `Panning`
     - **3D Stereo Spread** = `200` (default, biarkan)
   - Grup **Attenuation (Air Absorption)** / **(Focus)**: biarkan default (tidak dicentang).

   ℹ️ `Inner Radius` = jarak di mana suara masih 100% volume; `Falloff Distance` = jarak
   tambahan sampai suara habis. Nilai di screenshot (`400` / `3500`) terlalu lebar untuk
   footstep (terdengar dari jauh) → pakai `100` / `800`.

2. Klik kanan → **Sounds → Sound Concurrency** → `Footsteps_SC`.
   Di Details cari **Max Count** = `3` dan **Resolution Rule** = `Stop Oldest`.
3. (Opsional) **Sounds → Sound Class** `Footsteps_SClass` kalau nanti mau slider volume terpisah
   (jangan pakai nama `Footsteps_SC` — itu sudah dipakai Sound Concurrency).

### Bagian D — Struct & Data Asset

> ⚠️ **Struct TIDAK dibuat lewat "Pick Parent Class".** Jendela itu hanya untuk Blueprint
> biasa. Di UE 5.9, Struct dibuat langsung dari Content Browser.

✅ **KERJAKAN:**

1. Di root `FIKIFOW_SFX_Footsteps` → klik kanan di area kosong → di kotak menu **"Start typing to search"**
   ketik **`Structure`** → pilih **Structure** (atau **Add/Import Content → Blueprints → Structure**)
   → nama `FootstepsSet_Struct`.
2. Buka `FootstepsSet_Struct` → tombol **+** untuk tiap anggota:
   | Nama | Cara set tipe | Default |
   |---|---|---|
   | `Sounds` | dropdown tipe → **Array** → elemen **Sound Base** | (kosong) |
   | `VolumeMultiplier` | **Float** | `0.8` |
   | `PitchMin` | **Float** | `0.95` |
   | `PitchMax` | **Float** | `1.05` |

   ⚠️ **Nilai default TIDAK diisi di tab Structure.** Panel Details anggota hanya berisi
   metadata (Tooltip, Editable, Save Game, Value Range, Slider Range). Isi default di tab
   **`Default Values`** (tab di sebelah `Structure` di editor struct) → ketik `0.8`, `0.95`, `1.05`
   pada anggota yang sesuai.
   → **Save**.

   ℹ️ Nama di proyek ini: struct-nya `FootstepsSet_Struct` di root `FIKIFOW_SFX_Footsteps`.
3. Buat kelas Data Asset: klik kanan → **Blueprint Class** → **All Classes** → cari
   **`Data Asset`** (kalau tidak ada, pilih **`Primary Data Asset`**) → nama `Footsteps_B_PDA`.
4. Buka `Footsteps_B_PDA` → **My Blueprint → Variables → +**:
   - `Footsteps` → di Details, baris **Variable Type** punya 3 dropdown:
     `[Key Type] [Container] [Value Type]`.
     1. Dropdown pertama → `EPhysicalSurface`.
     2. Dropdown kedua (ikon wadah) → **Map**.
     3. Dropdown ketiga (sebelumnya bertulis `Integer`) → pilih struct **`FootstepsSet_Struct`**
        (inilah **Value Type**; baru bisa dipilih setelah container = Map).
   - `DefaultFootstep` → tipe struct **`FootstepsSet_Struct`**.
   - **Compile & Save**.
5. Buat instansnya. Di UE 5.9 entri **Data Asset** tidak ada di `Miscellaneous`
   (coba juga submenu **Data**). Jika tetap tidak ketemu, buat lewat Python di
   **Tools → Script Editor**:

   ```python
   import unreal
   asset_tools = unreal.AssetToolsHelpers.get_asset_tools()
   cls = unreal.load_class(None, "/Game/Systems/FIKIFOW_SFX_Footsteps/Footsteps_B_PDA.Footsteps_B_PDA_C")
   factory = unreal.DataAssetFactory()
   factory.set_editor_property("data_asset_class", cls)
   unreal.AssetToolsHelpers.get_asset_tools().create_asset(
       "Footsteps_PDA", "/Game/Systems/FIKIFOW_SFX_Footsteps", cls, factory)
   ```

   ✅ Di proyek ini `Footsteps_PDA` sudah dibuat dan **array Sounds-nya sudah diisi via MCP**
   (2026-12-13). Isinya saat ini:

   | Key (Surface Type) | Sound yang diisi | Jumlah |
   |---|---|---|
   | `Grass` (SurfaceType1) | `OneShot_The_Grass_*` | 6 |
   | `Leaves` (SurfaceType3) | `OneShot_Footsteps_On_Bark_And_Leaves_*` + `OneShot_Crushing_Leaves_*` | 52 |
   | `Wood` (SurfaceType4) | `OneShot_Footsteps_On_Wooden_Bridge_*` | 9 |
   | `Stone` (SurfaceType5) | `OneShot_Footsteps_On_Gravel_*` | 31 |
   | `Dirt` (SurfaceType6) | `OneShot_Footsteps_On_Leaf_Path_*` | 23 |
   | `Metal` (SurfaceType7) | `OneShot_Footsteps_On_Wooden_Bridge_*` (sementara) | 9 |
   | `SurfaceType_Default` | `OneShot_Footsteps_On_Gravel_*` | 31 |

   ℹ️ Belum ada key **Gravel** (SurfaceType2) dan **Water** (SurfaceType8) — tambahkan sendiri
   kalau ingin suara berbeda; selama belum ada, batu/kerikil memakai `SurfaceType_Default`.
   `VolumeMultiplier` 0.8, `PitchMin` 0.95, `PitchMax` 1.05 untuk semua entri.

   💡 Cara manual: buka `Footsteps_PDA` → pada tiap entri map klik **+** di array `Sounds` →
   pilih sound. Bisa juga lewat Python/MCP (lihat lampiran).

### Bagian E — Anim Notify `Footsteps_ANotify`

✅ **KERJAKAN:**

1. Di root `FIKIFOW_SFX_Footsteps` → **Blueprint Class → All Classes → AnimNotify** → `Footsteps_ANotify`.
2. Buka → **My Blueprint → Variables → +** → `bLeftFoot` (Boolean).
   - Klik variabel → Details → centang **Instance Editable** (supaya bisa diatur per notify).
3. **FUNCTIONS → Override → Received Notify**.
4. Di graph:
   - `Mesh Comp → Get Owner → Cast To MrVictim_BP_C`.
   - Dari pin `As Mr Victim BP C` → cari fungsi **`Play Footstep`** (dibuat di Bagian F).
   - Pin `bLeftFoot` fungsi ← variabel `bLeftFoot` (drag dari My Blueprint).
   - Exec: `Cast then → Play Footstep → Return Node`.
5. **Compile → Save**.

✅ **Status di proyek ini (2026-12-13): sudah dikerjakan via MCP.**
Rantai `Footsteps_ANotify → Received_Notify` sekarang:
`Received_Notify → Cast To MrVictim_BP_C → Play Footstep (bLeftFoot ← variabel) → Return Node`.
Fungsi `PlayFootstep` **sudah dibuat beserta parameter `bLeftFoot`**, tapi isi logikanya masih kosong
(lanjut Bagian F).

### Bagian F — Fungsi `PlayFootstep` di `MrVictim_BP_C`

✅ **KERJAKAN:**

1. Buka `MrVictim_BP_C` → **My Blueprint → FUNCTIONS → +** → nama `PlayFootstep`.
2. Tambah parameter input: `bLeftFoot` (Boolean).
3. Tambah variabel:
   - Member: **`FootstepData`** tipe `Footsteps_B_PDA`, default = `Footsteps_PDA`.
   - Lokal (di fungsi): **`SelectedSet`** tipe `FootstepsSet_Struct`.
4. Di graph fungsi:
   1. **Select Name** (A = `foot_l`, B = `foot_r`, `bPickA` ← `bLeftFoot`)
      → `Get Mesh → Get Socket Location` (pin `InSocketName`).
      ℹ️ Ini pengganti Branch: memilih nama socket tanpa exec bercabang.
   2. **Add** (vector): A ← hasil socket, B = `0, 0, -60` → titik akhir trace.
   3. **Line Trace by Channel**:
      - **Trace Channel = Visibility**, `bIgnoreSelf ✓`
      - **Start** ← hasil socket
      - **End** ← hasil Add
   4. **Break Hit Result** (Hit ← `Out Hit`) → pin **PhysMat** → **Get Surface Type**.
   5. `Get FootstepData → Get Footsteps` (map) → **Find** (Key ← Surface Type)
      → `Value` + `ReturnValue` (bFound).
   6. **Find** kedua dengan Key literal **`SurfaceType_Default`** (fallback).
   7. **Select** (bool): `Index` ← bFound, `Option 0` ← Value Find pertama,
      `Option 1` ← Value Find kedua.
   8. Exec: `Line Trace then → Set SelectedSet` (`SelectedSet` ← `Select ReturnValue`).
   9. `Get SelectedSet → Break FootstepsSet Struct`:
      - `Sounds` → **Length** → **Subtract** (B = 1) → **Random Integer in Range** (Min 0)
        → **Get (a copy)** → Sound.
      - `PitchMin`/`PitchMax` → **Random Float in Range** → Pitch.
      - `VolumeMultiplier` → Volume.
   10. **Play Sound at Location** (exec dari `Set SelectedSet`): Sound, Location = `Hit Location`,
       Volume, Pitch, Attenuation = `Footsteps_SA`, Concurrency = `Footsteps_SC`.
5. **Compile → Save**.

✅ **Status di proyek ini (2026-12-13): sudah dikerjakan via MCP** persis seperti langkah 4 di atas.
Compile bersih; fungsi dipanggil manual lewat PIE untuk kaki kiri & kanan tanpa error
(suara belum bisa diverifikasi otomatis — perlu didengar setelah Bagian G).

### Debug: Detection Footstep On Surface

`PlayFootstep` mengisi variabel **`LastFootstepSurfaceDebug`** (String):

- Terdeteksi → `Gravel_PM / Gravel` (nama Phys Material / nama Surface Type)
- Tidak terdeteksi (trace kosong / tanpa Phys Material) → `Default`

**Arsitektur DebugPrinter (expandable):**

```
forDebugging_All            <- dipanggil timer 0.1 s
 ├─ Set DebugTextAccumulator = ""
 ├─ forDebugging_Locomotion      (append baris locomotion)
 ├─ forDebugging_SFX_Footsteps   (append "Detection Footstep On Surface : ...")
 └─ SetText(DebugTextRef, ToText(DebugTextAccumulator))
```

Menambah sistem baru cukup:
1. Buat fungsi `forDebugging_<NamaSistem>` yang **append** ke `DebugTextAccumulator`.
2. Tambahkan pemanggilannya di `forDebugging_All` (sebelum `SetText`).

Semua sistem menulis ke satu string, dan layar hanya di-update **sekali** per 0,1 detik →
hemat layout Slate dan ramah framerate.

⚠️ Akses `PhysMat` dijaga dengan **Is Valid** sebelum `Get Surface Type`. Tanpa itu, saat trace
tidak mengenai apa pun muncul warning *"Accessed None trying to read property ... PhysMat"*.
Saat tidak valid, `LastFootstepSurfaceDebug` diisi `Default` dan suara dilewati.

ℹ️ **Fallback suara**: karena map `Footsteps_PDA` tidak lagi punya key `SurfaceType_Default`,
`PlayFootstep` memakai variabel **`DefaultFootstep`** milik `Footsteps_B_PDA`
(sudah diisi 31 sound Gravel, volume 0.7). Tambahkan key baru di map atau ubah `DefaultFootstep`
untuk mengganti suara default.

### Bagian G — Pasang Notify di Animasi

✅ **KERJAKAN (ulangi untuk tiap animasi):**

1. Buka `Anim_Player_Cowok_Jalan_Ke_Depan`.
2. Klik timeline di frame saat kaki **kiri** menyentuh tanah (lihat preview, ± frame kontak) →
   track **Notifies** klik kanan → **Add Notify… → Footsteps_ANotify**.
3. Pilih notify itu → Details → centang **bLeftFoot** untuk notify kaki kiri.
4. Ulangi di frame kontak kaki **kanan** dengan **bLeftFoot tidak dicentang**.
5. Lakukan hal sama di `Anim_Player_Cowok_Lari_Ke_Depan` (dan animasi lari samping/belakang nanti).
6. Save semua animasi.

🔍 **CEK:** Di tiap animasi ada 2 notify per siklus (kiri & kanan).

### Bagian H — Uji & Tuning

✅ **KERJAKAN:**

1. Play di level dengan platform uji tadi.
2. Jalan/lari di platform berbeda → suara harus berganti sesuai Phys Material.
3. Kalau suara terlalu keras/pelan → ubah `VolumeMultiplier` di `Footsteps_PDA`.
4. Kalau terlalu monoton → pastikan random sound benar-benar memakai `Random Integer in Range`;
   naikkan variasi pitch (`PitchMin 0.92`, `PitchMax 1.08`) untuk efek lebih hidup.
5. Sebagai rasa Souls-like: volume footstep pemain ±0.6–0.8 dari SFX tempur,
   lari lebih keras dari jalan (bisa buat dua baris data atau volume berbeda per notify).

---

## Lampiran (opsional) — Isi Array Sounds Otomatis

Kalau malas mengisi 30+ sound satu per satu, buka **Tools → Script Editor** (Python) dan jalankan
(disesuaikan setelah `Footsteps_PDA` ada):

```python
import unreal

da = unreal.load_asset("/Game/Systems/FIKIFOW_SFX_Footsteps/Footsteps_PDA")
folder = "/Game/Systems/FIKIFOW_SFX_Footsteps/Footstep_Sounds"

def sounds(prefix):
    ar = unreal.AssetRegistryHelpers.get_asset_registry()
    assets = ar.get_assets_by_path(folder)
    return [a.get_asset() for a in assets if str(a.asset_name).startswith(prefix)]

footsteps = da.get_editor_property("footsteps")
# Contoh: isi key Gravel
for key in list(footsteps.keys()):
    if "Gravel" in str(key):
        s = footsteps[key]
        s.set_editor_property("sounds", sounds("OneShot_Footsteps_On_Gravel"))
        footsteps[key] = s
da.set_editor_property("footsteps", footsteps)
unreal.EditorAssetLibrary.save_asset(da.get_path_name())
```

ℹ️ Script di atas hanya contoh pola; sesuaikan key dan prefix sound.

---

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Tidak ada suara sama sekali | Notify tidak terpasang / cast gagal | Cek notify ada di animasi; `Get Owner` harus `MrVictim_BP_C` |
| Tidak ada suara, node getter "menggantung" | `Get FootstepData` tidak tersambung ke pin `Target` map, atau `Get SelectedSet` tidak tersambung ke `Break` | Sambungkan: `FootstepData → Target` map `Footsteps`, dan `Selected Set → FootstepsSet_Struct` pada `Break` |
| Notify berbunyi di log tapi tidak ada suara | Exec `Function Entry` tidak tersambung ke node pertama yang impure (mis. `Line Trace`) | Sambungkan `Entry then → Line Trace execute` |
| Warning "Attempted to access index 0 from array ... of length 0" | `Select` memilih Option kosong (urutan Option tertukar: bool false = Option 0) | Set `Option 0` = nilai fallback (`SurfaceType_Default`), `Option 1` = nilai spesifik |
| Warning "Accessed None trying to read property ... PhysMat" | Trace tidak kena lantai / objek tanpa Physical Material, lalu `Get Surface Type` dibaca dari `None` | Tambahkan **Is Valid** (PhysMat) sebelum `Get Surface Type`; jalur invalid isi `Default` |
| Suara selalu sama | Random tidak dipakai / array hanya 1 sound | Pastikan `Random Integer in Range` + `Get`; isi lebih banyak sound |
| Suara dobel di satu langkah | Notify dobel di frame yang sama (animasi + montage) | Hapus salah satu; notify cukup di AnimSequence |
| Bersuara saat melompat | Tidak ada cek jatuh | Tambah `Branch` dengan kondisi `NOT Is Falling` sebelum `PlayFootstep` |
| Permukaan tidak berubah suara | Phys Material belum dipasang di lantai atau Surface Type PM salah | Set **Phys Material Override** di mesh lantai; cocokkan Surface Type PM dengan key Data Asset |
| Suara terlalu kecil/hilang saat menjauh | `Falloff Distance` terlalu kecil | Naikkan **Falloff Distance** di `Footsteps_SA` |
| Suara pecah saat lari | Terlalu banyak suara bertumpuk | Batasi concurrency `Footsteps_SC` Max 3 |
| Notify `Footsteps_ANotify` tidak muncul di daftar | Blueprint belum di-compile | Compile dulu `Footsteps_ANotify`, lalu buka animasi |
| Error "Target must have connection" di notify | Cast output belum disambung ke `self` fungsi | Sambungkan `As Mr Victim BP C` → `self` `Play Footstep` |

---

## 7. Checklist Definition of Done

- [ ] Surface Type baru ditambahkan di Project Settings → Physics.
- [ ] Physical Material dibuat dan dipasang di lantai / platform uji.
- [ ] `Footsteps_SA` + `Footsteps_SC` dibuat.
- [ ] `FootstepsSet_Struct` + `Footsteps_B_PDA` + `Footsteps_PDA` terisi untuk semua permukaan.
- [ ] `Footsteps_ANotify` punya parameter `bLeftFoot` dan memanggil `PlayFootstep`.
- [ ] `PlayFootstep` melakukan trace, lookup data, random sound/pitch, dan memutar suara 3D.
- [ ] Notify terpasang 2× per siklus di animasi Walk & Run.
- [ ] PIE 1280×720: suara berbeda per permukaan, tidak dobel, tidak bersuara saat melompat.
- [ ] Tidak ada `Event Tick` baru.
- [ ] Dokumen ini diperbarui bila menambah permukaan atau animasi baru.

---

## Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-12 | Dokumen dibuat. Konsep: Anim Notify → socket kaki → line trace → Physical Material/Surface Type → Data Asset (Map) → random sound + pitch → Play Sound at Location. Aset suara terverifikasi 4 set: Bark_And_Leaves (38), Gravel (31), Leaf_Path (23), Wooden_Bridge (9). Bone kaki terverifikasi: `foot_l`, `foot_r`, `ball_l`, `ball_r`. Animasi Walk/Run belum punya notify. |
| 2026-12-13 | Semua nama placeholder diganti nama asli proyek: `Footsteps_SA`, `Footsteps_SC`, `FootstepsSet_Struct`, `Footsteps_B_PDA`, `Footsteps_PDA`, `Footsteps_ANotify`, `<Surface>_PM`. Struktur folder disesuaikan (aset di root `FIKIFOW_SFX_Footsteps`). |
| 2026-12-13 | Array `Sounds` di `Footsteps_PDA` diisi via MCP (ObjectToolset): Grass 6, Leaves 52, Wood 9, Stone 31, Dirt 23, Metal 9, Default 31. Aset disave. |
| 2026-12-13 | Bagian E dikerjakan via MCP: `Footsteps_ANotify → Received_Notify → Cast → Play Footstep (bLeftFoot) → Return`. Fungsi `PlayFootstep(bLeftFoot)` dibuat di `MrVictim_BP_C` (isi masih kosong, lanjut Bagian F). Compile & save sukses. |
| 2026-12-13 | Bagian F dikerjakan via MCP: `PlayFootstep` lengkap (Select Name socket → Line Trace → Surface Type → map Find + fallback SurfaceType_Default via Select → random sound/pitch → Play Sound at Location dengan Footsteps_SA/SC). Variabel `FootstepData` (default `Footsteps_PDA`) dan lokal `SelectedSet` ditambahkan. Compile bersih, uji panggil di PIE sukses. |
| 2026-12-13 | Perbaikan: dua getter yang menggantung disambungkan — `FootstepData → Target` map `Footsteps` dan `Selected Set → FootstepsSet_Struct` pada `Break`. Compile bersih, uji panggil PIE (kiri/kanan) sukses. |
| 2026-12-13 | Perbaikan saat uji walk: (a) `Entry then` disambungkan ke `Line Trace execute` (sebelumnya trace tidak pernah jalan), (b) urutan pin `Select` dibalik (`Option 0` = fallback default, `Option 1` = hasil spesifik) karena index bool false = Option 0. Setelah itu log PIE tidak lagi menampilkan warning array kosong; notify terbukti terpicu saat jalan. |
| 2026-12-13 | Debug permukaan: variabel `LastFootstepSurfaceDebug` diisi `Nama_PM / Nama Surface` (atau `Default`). Guard **Is Valid** ditambahkan sebelum `Get Surface Type`. Phys Material Override lantai `Floor` dibiarkan **kosong (disengaja)** oleh pemilik proyek untuk membedakan kasus default; level tetap tersimpan. Saat override kosong, debug menampilkan `Default`. |
| 2026-12-13 | DebugPrinter dirapikan: `forDebugging_Locomotion` kini hanya *append* ke `DebugTextAccumulator`; dibuat `forDebugging_SFX_Footsteps` dan manager `forDebugging_All` (timer 0.1 s memanggil manager, lalu satu kali `SetText`). Ditambahkan variabel `DefaultFootstep` di `Footsteps_B_PDA` + isi 31 sound Gravel (volume 0.7) sebagai fallback karena key `SurfaceType_Default` sudah dihapus dari map. Verifikasi PIE: teks debug memuat 5 baris tanpa warning. |
