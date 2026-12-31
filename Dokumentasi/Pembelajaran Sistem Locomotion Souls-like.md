# Pembelajaran Sistem Locomotion Souls-like

> **Milestone 2 — Walk / Jog / Run / Jump / Dodge-Roll**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint · DX11/SM5 · GT 640 / i5-3470
> **Prasyarat:** Milestone 1 selesai. Baca `Pembelajaran Sistem Third Person.md` dulu kalau belum.

---

## CARA BACA DOKUMEN INI (WAJIB DIBACA DULU)

Dokumen ini sengaja dibagi dua bagian supaya kamu tidak bingung mana yang harus dikerjakan:

| Label | Artinya | Apa yang harus kamu lakukan |
|---|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, **wajib dan berurutan** | Ikuti persis di editor. Jangan loncat. |
| 🔍 **CEK** | Verifikasi hasil | Kalau gagal, **jangan lanjut**. Buka Bagian 3 (Troubleshooting). |
| ℹ️ **INFO** | Penjelasan / alasan | **Boleh dibaca, tidak perlu dikerjakan.** |
| ⚠️ **CATATAN** | Koreksi atau pengecualian | Baca sebelum mengerjakan langkah terkait. |

**Kalau target kamu cuma "jadi": kerjakan BAGIAN 1 (Langkah 1, 1B, 2–12) saja.**
**BAGIAN 2 sampai 4 adalah referensi — dibaca kalau penasaran atau ada masalah.**

### Istilah yang paling sering bikin bingung

> ℹ️ **"Buat event" di dokumen ini = menambahkan node `EnhancedInputAction <Nama>` di EventGraph.**
> Bukan *Custom Event*, bukan *Event Dispatcher*.
>
> **Cara membuatnya:** di EventGraph, **klik kanan di area kosong** → ketik nama Input Action
> (mis. `IA_Walk`) → pilih **EnhancedInputAction IA_Walk** (ikon petir). Setelah dibuat, node itu
> akan muncul juga di panel **My Blueprint → GRAPHS**, sama seperti `IA_Move`/`IA_Look` di proyekmu.
>
> Node ini punya beberapa **pin putih (exec)** di sisi kanan:
>
>| Pin | Kapan menyala | Dipakai untuk |
>|---|---|---|
>| `Started` | **Sekali** saat tombol ditekan | Walk mulai, tombol ditekan |
>| `Triggered` | **Terus** selama tombol ditahan / nilainya berubah | Sprint, Look, Move |
>| `Completed` | **Sekali** saat tombol dilepas | Walk selesai, Sprint selesai |
>| `Canceled` | Saat input dibatalkan | Jarang dipakai di milestone ini |
>
> Jadi kalau ada tulisan **`[IA_Walk Started]`**, itu bukan node yang sudah ada — itu **petunjuk
> untuk membuat node `EnhancedInputAction IA_Walk`, lalu memakai pin `Started`-nya.**

### Kenapa pin `IA_Sprint` merah, node lain biru/hijau? (bukan error)

> ℹ️ **INFO:** warna pin **hanya menandakan tipe data**, bukan tanda error.
>
>| Warna pin | Tipe data | Contoh di proyek ini |
>|---|---|---|
>| Putih | Exec (alur) | `Triggered`, `Started`, `Completed`, `then` |
>| Merah marun | **Boolean** | `ActionValue` milik `IA_Sprint` dan `IA_Walk` |
>| Hijau muda | Float / Vector 2D | `ActionValue` milik `IA_Move` / `IA_Look`, `MaxWalkSpeed` |
>| Biru | Object reference | `InputAction`, `self`, `CharacterMovement` |
>| Cyan | Integer | index `ForLoop` |
>| Magenta | String / Text | nama fungsi di `Set Timer by Function Name` |
>
> **Jadi:** `IA_Sprint` dibuat dengan **Value Type = Digital (bool)**, maka pin `ActionValue`-nya
> bertipe Boolean → **merah**. `IA_Move`/`IA_Look` Value Type-nya **Axis 2D**, jadi pinnya Vector 2D.
> Semuanya benar, tidak perlu diperbaiki.
>
> Pin baru bermasalah kalau: ada tulisan **`ERROR!`** di header node, node bergaris merah, atau
> muncul di panel **Compiler Results**. Warna pin saja tidak pernah jadi error.

---

## 0. Peta Jalan 13 Langkah (termasuk Langkah 1B)

| Langkah | Hasil akhir | Selesai? |
|---|---|---|
| 1 | Cek aset animasi yang tersedia | ☐ |
| **1B** | **Normalisasi animasi: Force Root Lock + Loop (WAJIB sebelum Blend Space)** | ☐ |
| 2 | `BS_Locomotion` (Blend Space 2D) jadi | ☐ |
| 3 | Variabel di `ABP_MrVictim` jadi | ☐ |
| 4 | Anim Graph: Blend Space → Slot → Output | ☐ |
| 5 | `Speed` & `Direction` terisi otomatis | ☐ |
| 6 | Mesh pakai `ABP_MrVictim` | ☐ |
| 7 | 4 Input Action baru dibuat | ☐ |
| 8 | Semua tombol masuk `IMC_Default` | ☐ |
| 9 | Mode Walk (Alt) jalan | ☐ |
| 10 | Sprint + clamp diagonal jalan | ☐ |
| 11 | Jump (wajib lari) + Roll jalan | ☐ |
| 12 | Compile, test PIE, `stat unit` | ☐ |

---

# BAGIAN 1 — TUTORIAL: KERJAKAN BERURUTAN

## ✅ Langkah 1 — Cek aset animasi

**KERJAKAN:**

1. Buka Content Browser, masuk ke `Content/3D_Animations/FIKIFOW_Souls_Locomotions/`.
2. Pastikan 13 aset ini ada:

| No | Nama aset | Dipakai untuk |
|---|---|---|
| 1 | `Anim_Player_Cowok_Idle` | Idle |
| 2 | `Anim_Player_Cowok_Jalan_Ke_Depan` | Walk (satu-satunya) |
| 3 | `Anim_Player_Cowok_Lari_Ke_Depan` | Run depan |
| 4 | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kanan` | Run depan-kanan |
| 5 | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kiri` | Run depan-kiri |
| 6 | `Anim_Player_Cowok_Lari_Samping_Kanan` | Run samping kanan |
| 7 | `Anim_Player_Cowok_Lari_Samping_Kiri` | Run samping kiri |
| 8 | `Anim_Player_Cowok_Lari_Ke_Belakang` | Run belakang |
| 9 | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kanan` | Run belakang-kanan |
| 10 | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kiri` | Run belakang-kiri |
| 11 | `Anim_Player_Mulai_Lompat` | Jump start |
| 12 | `Anim_Player_Akhir_Lompat` | Jump end |
| 13 | `Anim_Player_Rolling` | Roll |

🔍 **CEK:** Semua nama di atas persis (tanpa spasi).

> ⚠️ **CATATAN:** Dokumen referensi lama menyebut 8 animasi **Walk**, tapi yang ter-import hanya
> **nomor 2**. Itu tidak masalah — baca INFO di bawah.
>
> ℹ️ **INFO:** Karena `Orient Rotation to Movement` sudah aktif di Milestone 1, tubuh selalu
> menghadap arah gerak. Jadi animasi Walk forward cukup dipakai untuk semua arah.

---

## ✅ Langkah 1B — Normalisasi animasi (WAJIB sebelum Langkah 2)

**Kenapa langkah ini ada:** semua animasi FIKIFOW ter-import dengan **root bone yang berjalan**
(saat uji MCP, `Anim_Player_Cowok_Lari_Ke_Depan`_root_ bergerak `Y = 0 → 326 → 652 → 978 → 1287`
lalu snap balik ke `0`). Karena `Enable Root Motion = false`, mesh ikut bergeser menjauh dari capsule
dan **kembali mendadak** tiap loop. Di Blend Space preview ini terlihat sebagai character "teleport"
saat pindah sample.

**KERJAKAN (bulk, sekali untuk semua animasi):**

1. Di Content Browser, masuk ke `Content/3D_Animations/FIKIFOW_Souls_Locomotions/`.
2. **Blok pilih semua 13 `AnimSequence`** (Ctrl+A di folder tersebut).
3. Klik kanan → **Asset Actions → Bulk Edit via Property Matrix**
   (di UE 5.9 bisa juga disebut **Animation Matrix**).
4. Di Property Matrix, tekan Ctrl+A pada baris, lalu cari `root`.
5. Set **Force Root Lock = ✓** untuk semua. **Jangan** mengaktifkan `Enable Root Motion` —
   kita memakai `Add Movement Input` dari CharacterMovement, bukan animasi yang menggerakkan actor.
6. Cari `loop`, lalu set:
   - **Loop = ✓** untuk `Idle`, `Walk`, dan 8 animasi `Run`.
   - **Loop = ☐** untuk `Anim_Player_Mulai_Lompat`, `Anim_Player_Akhir_Lompat`, `Anim_Player_Rolling`.
7. Klik **Save All** (Ctrl+Shift+S).
8. **Tutup dan buka ulang tab `BS_Locomotion`** supaya preview memakai data baru.

🔍 **CEK:** Di preview Blend Space, gerakkan control point dengan **Ctrl + klik kiri**. Karakter
harus tetap di tempatnya; hanya pose kaki/tangan yang berubah. Tidak ada loncatan posisi.

> ℹ️ **INFO:** `Force Root Lock` mengunci root bone ke reference pose saat evaluasi, sehingga
> pergerakan yang tertanam di FBX dihapus. Ini berbeda dengan `Enable Root Motion`, yang justru
> menyerahkan pergerakan ke animasi — itu akan membuat karakter makin melayang di setup kita.

---

## ✅ Langkah 2 — Buat `BS_Locomotion`

**KERJAKAN:**

1. Klik kanan di folder animasi → **Animation → Blend Space 2D** → nama `BS_Locomotion`.
2. Saat ditanya skeleton, pilih **skeleton yang sama dengan mesh karakter** di `BP_P_MrVictim`.
3. Double-click `BS_Locomotion`. Di panel **Details → Axis Settings** isi:

| Axis | Field | Nilai |
|---|---|---|
| Horizontal (Direction) | Minimum Axis Value | `-180` |
| Horizontal (Direction) | Maximum Axis Value | `180` |
| Horizontal (Direction) | Grid Divisions | `8` |
| Horizontal (Direction) | **Wrap Input** | **✓ centang** |
| Vertical (Speed) | Minimum Axis Value | `0` |
| Vertical (Speed) | Maximum Axis Value | `600` |
| Vertical (Speed) | Grid Divisions | `2` |

4. Isi sample dengan cara **drag animasi dari Content Browser ke titik grid**:

| Titik (Direction, Speed) | Animasi |
|---|---|
| (0, 0) | `Anim_Player_Cowok_Idle` |
| (0, 110) | `Anim_Player_Cowok_Jalan_Ke_Depan` |
| (0, 510) | `Anim_Player_Cowok_Lari_Ke_Depan` |
| (+45, 510) | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kanan` |
| (−45, 510) | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kiri` |
| (+90, 510) | `Anim_Player_Cowok_Lari_Samping_Kanan` |
| (−90, 510) | `Anim_Player_Cowok_Lari_Samping_Kiri` |
| (+135, 510) | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kanan` |
| (−135, 510) | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kiri` |
| (+180, 510) | `Anim_Player_Cowok_Lari_Ke_Belakang` |
| (−180, 510) | `Anim_Player_Cowok_Lari_Ke_Belakang` |

> ℹ️ **INFO:** angka `Speed` di tabel ini **bukan pilihan selera** — nilainya = kecepatan alami
> animasinya (perpindahan badan per siklus ÷ durasi clip). Walk: 140 cm ÷ 1,333 s ≈ **105 cm/s**
> (dipakai **110**), Run: 1.287 cm ÷ 2,53 s ≈ **508 cm/s** (dipakai **510**). Kalau angka ini diubah
> tanpa alasan, kaki akan selip (badan lebih cepat daripada langkah).

5. **Save** (Ctrl+S).

🔍 **CEK:** Di grid terlihat 11 titik. `Wrap Input` centang.

> ℹ️ **INFO:** `Wrap Input` bikin transisi −180° ↔ +180° mulus. Tanpa itu, karakter akan
> "memutar" animasi saat arah melintasi belakang.

---

## ✅ Langkah 3 — Buat variabel di `ABP_MrVictim`

**KERJAKAN:**

1. Content Browser → klik kanan → **Animation → Animation Blueprint** → nama `ABP_MrVictim`.
   Pilih skeleton yang sama seperti Langkah 2.
2. Buka `ABP_MrVictim` → tab **My Blueprint** → panel **Variables** → klik **+**.
3. Buat 5 variabel ini satu per satu:

| Nama | Tipe | Default |
|---|---|---|
| `Speed` | Float | `0.0` |
| `Direction` | Float | `0.0` |
| `IsWalking` | Bool | `false` |
| `IsSprinting` | Bool | `false` |
| `IsRolling` | Bool | `false` |

4. Compile & Save.

🔍 **CEK:** Kelima variabel muncul di My Blueprint tanpa error merah.

---

## ✅ Langkah 4 — Susun Anim Graph

**KERJAKAN:**

1. Di `ABP_MrVictim`, buka tab **Anim Graph**.
2. Klik kanan → cari **Blend Space Player** → pilih `BS_Locomotion`.
3. Tarik kabel:
   - Variabel `Speed` → pin **Speed** di Blend Space Player.
   - Variabel `Direction` → pin **Direction** di Blend Space Player.
4. Klik kanan → cari **Slot 'DefaultSlot'** → tambahkan.
5. Sambungkan:
   `Blend Space Player` → `Slot 'DefaultSlot'` → **Output Pose**.

🔍 **CEK:** Tidak ada node mengambang. Compile sukses.

> ℹ️ **INFO:** Slot dipakai supaya montage Roll/Jump bisa diputar **di atas** animasi jalan tanpa
> mengganti Blend Space.

---

## ✅ Langkah 5 — Isi `Speed` dan `Direction` otomatis

> ✅ **Status proyek:** langkah ini **sudah diterapkan lewat MCP** di `BP_A_Locomotion`
> (AnimBP milik proyek; nama dokumen `ABP_MrVictim` adalah target penamaan `AGENTS.md`).
> Kalau kamu ingin memasang manual / mengulang, ikuti urutan pin di bawah ini persis.

**KERJAKAN (pin demi pin):**

1. Buka `BP_A_Locomotion` → tab **EventGraph**.
2. Sudah ada `Event Blueprint Update Animation` → pin putih **`then`** → pin putih **`execute`**
   milik `Cast To BP_P_MrVictim`.
3. **⚠️ Yang sering salah:** pin **`Object`** di `Cast To BP_P_MrVictim` **wajib diisi**.
   Tarik dari **`Return Value`** milik `Try Get Pawn Owner` → **`Object`** milik Cast.
   Kalau pin ini kosong, node akan merah **ERROR!** walaupun pin putihnya sudah tersambung.
4. Tarik dari **`As BP P Mr Victim`** (Cast) → pin **`self`** milik **`Get Velocity`**.
   (Tidak perlu `Get Mesh` — `Get Velocity` bisa dipanggil langsung dari Actor.)
5. Tarik **`Return Value`** (`Get Velocity`) → pin **`A`** milik **`VectorLengthXY`**
   (di menu cari *Vector Length XY*; ini yang dipakai, **bukan** `VSize 2D`).
6. Tarik **`Return Value`** (`VectorLengthXY`) → pin **`Speed`** milik **`Set Speed`**.
7. Sambung exec berurutan: **`then`** (Cast) → **`execute`** (`Set Speed`) →
   **`execute`** (`Set Direction`).
8. Biarkan pin **`Direction`** di `Set Direction` = **`0.0`**.
9. **Setelah `Set Direction`, kunci `Speed` ke 0 selama roll** (ini yang menghilangkan "dua langkah"
   setelah roll — lihat kotak ⚠️ di bawah):
   1. Tambah node **`Branch`** (kanan `Set Direction`).
   2. Tambah node **`Get Is Rolling`**, tapi **jangan** dari kategori `Variables` (itu variabel milik
      AnimBP sendiri yang tidak pernah diisi). Tarik dari pin **`As BP P Mr Victim`** milik Cast →
      ketik `Is Rolling` → pilih yang kategorinya **`Class 'BP P Mr Victim'`**. Hasilnya node ini punya
      pin **`self`**; sambungkan `As BP P Mr Victim` → `self`.
   3. `Get Is Rolling` → pin **`Condition`** milik `Branch`.
   4. Pin exec **`then`** milik `Set Direction` → pin **`execute`** milik `Branch`.
   5. Tambah **`Set Speed`** kedua (nilai **`0.0`**), sambungkan: pin **`then`** (True) milik `Branch` →
      pin **`execute`** milik `Set Speed` kedua ini. Pin **`else`** (False) dibiarkan kosong.
10. **Compile** → **Save All**.

Rangkuman kabel:

```
Event BlueprintUpdateAnimation.then → Cast.execute
TryGetPawnOwner.ReturnValue          → Cast.Object        ← WAJIB
Cast.AsBP P Mr Victim                → GetVelocity.self
GetVelocity.ReturnValue              → VectorLengthXY.A
VectorLengthXY.ReturnValue           → SetSpeed.Speed
Cast.then → SetSpeed.execute → SetDirection.execute
SetDirection.Direction = 0.0
Cast.AsBP P Mr Victim                → GetIsRolling.self   (Class 'BP P Mr Victim')
SetDirection.then → Branch.execute
GetIsRolling.IsRolling → Branch.Condition
Branch.then (True) → SetSpeed#2.execute   ; SetSpeed#2.Speed = 0.0
```

> ⚠️ **Kenapa `Speed` harus dikunci 0 saat roll:** `Get Velocity` tetap membaca **dorongan roll**
> (±283 cm/s), jadi tanpa pengunci ini blend space di bawah montage terus memutar **siklus lari**
> sepanjang roll. Begitu montage lepas, pose lari itu sempat tampil 1–2 frame → terlihat seperti
> karakter mengambil **dua langkah** walau kapsulnya sudah diam.

🔍 **CEK:** Tidak ada node merah `ERROR!`. Saat PIE, `Speed` berubah saat karakter jalan
(±450), **menjadi 0 selama roll**, lalu kembali mengikuti kecepatan saat roll selesai.

> ℹ️ **INFO:** Ini satu-satunya "update tiap frame" di Milestone 2, dan hanya di AnimBP untuk
> membaca Velocity. **Jangan taruh logika gameplay di sini.**
>
> ⚠️ **CATATAN:** `Direction = 0` karena `Orient Rotation to Movement` aktif. Kalau nanti kamu
> mematikan orient rotation dan ingin strafe murni, hitung selisih yaw `Get Actor Rotation` dengan
> `Get Control Rotation`, lalu masukkan ke `Set Direction`.

---

## ✅ Langkah 6 — Pasang ABP ke Mesh

**KERJAKAN:**

1. Buka `BP_P_MrVictim` → klik komponen **Mesh** → panel **Details**.
2. **Animation Mode** = **Use Animation Blueprint**.
3. **Anim Class** = `ABP_MrVictim`.
4. Compile & Save.

🔍 **CEK:** Di viewport karakter tidak lagi T-pose saat PIE.

---

## ✅ Langkah 7 — Buat 4 Input Action baru

**KERJAKAN:**

Di `Content/InputActions/`, klik kanan → **Input → Input Action** empat kali:

| Nama | Value Type | Trigger | Tombol |
|---|---|---|---|
| `IA_Walk` | Digital (bool) | *(default)* | `Left Alt` |
| `IA_Sprint` | Digital (bool) | **Hold**, Threshold `0.2` | `Space Bar` |
| `IA_Dodge` | Digital (bool) | **Tap**, Threshold `0.2` | `Space Bar` |
| `IA_Jump` | Digital (bool) | *(default)* | `Middle Mouse Button` + `TAB` |

> `IA_Jump` sudah ada dari Milestone 1 — cukup **tambahkan `TAB`** di mapping-nya untuk development.
> Hapus TAB sebelum rilis kalau tombol final tetap Middle Mouse.

🔍 **CEK:** `IA_Sprint` punya trigger `Hold`, `IA_Dodge` punya trigger `Tap`, keduanya threshold `0.2`.

> ⚠️ **CATATAN:** `Space Bar` memang dipakai dua kali. Aman karena Trigger berbeda: Tap menyala saat
> tombol dilepas < 0,2 detik; Hold menyala setelah 0,2 detik. Jangan digabung dalam satu Action.

---

## ✅ Langkah 8 — Daftarkan ke `IMC_Default`

**KERJAKAN:**

1. Buka `IMC_Default`.
2. Di panel **Details → Mappings**, klik **+** empat kali dan pilih berturut-turut:
   `IA_Walk`, `IA_Sprint`, `IA_Dodge`, `IA_Jump`.
3. Perbarui binding `IA_Jump` agar punya `Middle Mouse Button` **dan** `TAB`.
4. Save.

🔍 **CEK:** Di `IMC_Default` ada 7 Action: Move, Look, Jump, Walk, Sprint, Dodge (+ map lama).

---

## ✅ Langkah 9 — Graph: Mode Walk

> ✅ **Status proyek:** langkah ini **sudah diperbaiki lewat MCP** di `BP_P_MrVictim`
> (compile & save sukses). Ikuti urutan di bawah kalau ingin mengulang manual.

**KERJAKAN (langkah demi langkah):**

1. **Buat dulu variabel milik `BP_P_MrVictim`** (ini yang sering terlewat):
   - Panel **My Blueprint → Variables → +**, buat 3 Bool: `IsWalking`, `IsSprinting`, `IsRolling`
     (default `false`).
   - ⚠️ Jangan mengambil variabel dari `BP_A_Locomotion` (AnimBP) lewat Content Browser — nanti
     node `Set IsWalking` bersasar ke kelas AnimBP dan BP jadi error.
2. Buka `BP_P_MrVictim` → tab **EventGraph**.
3. **Buat node event `IA_Walk`:** klik kanan di area kosong → ketik `IA_Walk` → pilih
   **EnhancedInputAction IA_Walk** (ikon petir).
   - Kalau tidak muncul, pastikan `IA_Walk` sudah ada di `IMC_Default` (Langkah 8) dan matikan
     *Context Sensitive* di popup pencarian.
4. Node itu muncul di panel **My Blueprint → GRAPHS** bernama `EnhancedInputAction IA_Walk`.
5. Tambahkan node **`Get Character Movement`** (kategori *Character*). Dari pin
   **`CharacterMovement`**-nya, sambungkan ke pin **`self`** pada **kedua** node `Set Max Walk Speed`.
   ⚠️ Tanpa ini, `Set Max Walk Speed` error karena `Target` kosong.
6. Dari pin putih **`Started`**, sambungkan ke:
   - `Set IsWalking` (milik **BP_P_MrVictim**, kategori `Locomotion`) → `true`
   - `Set Max Walk Speed` → `110`
7. Dari pin putih **`Completed`**, sambungkan ke:
   - `Set IsWalking` (milik **BP_P_MrVictim**) → `false`
   - `Set Max Walk Speed` → `510`

Rangkuman kabel:

```
[EnhancedInputAction IA_Walk]
   │ Started ──► Set IsWalking (true)  ──► Set Max Walk Speed (110)
   │ Completed─► Set IsWalking (false) ──► Set Max Walk Speed (510)
                      ↑
      Get CharacterMovement ──► pin self kedua node Set Max Walk Speed
```

> Cara cepat membuat `Set ...`: tarik pin dari variabel `IsWalking` **di My Blueprint BP_P_MrVictim**
> ke graph → pilih **Set**, atau klik kanan → ketik `Set IsWalking` → pilih yang kategorinya
> **`Locomotion`**, bukan yang bertuliskan `/BP_A_Locomotion_C`.

🔍 **CEK:** Compile sukses, tidak ada node merah. Tahan Alt + WASD → karakter melambat; lepas Alt →
kembali ke kecepatan base.

> ℹ️ **INFO:** Variabel `IsWalking` di AnimBP boleh disinkronkan di Langkah 5 EventGraph:
> `Cast to BP_P_MrVictim` → `Get IsWalking` → `Set IsWalking` (AnimBP). Tidak wajib untuk
> pergerakan, tapi berguna kalau nanti animasi Walk dibedakan.

---

## ✅ Langkah 10 — Graph: Sprint + clamp diagonal

> ✅ **Status proyek:** sudah diperbaiki lewat MCP (compile & save sukses). Prosedur manual di bawah
> sekarang lengkap.

> ⚠️ **BACA DULU — langkah ini menyentuh DUA node event berbeda.** Jangan kerjakan semuanya di
> `IA_Sprint`.
>
>| Poin | Dikerjakan di node event | Kenapa di situ |
>|---|---|---|
>| 1–5 | **`EnhancedInputAction IA_Sprint`** | Perubahan kecepatan 700/510 dan `IsSprinting` adalah reaksi tombol Sprint |
>| **6** (clamp diagonal) | **`EnhancedInputAction IA_Move`** | Yang di-clamp adalah `Action Value` milik `IA_Move`, lalu masuk ke `Break Vector 2D` milik `IA_Move` |
>| **7** (gate `IsRolling`) | **`EnhancedInputAction IA_Move`** | Yang di-gate adalah dua `Add Movement Input` yang dipicu pin `Triggered` milik `IA_Move` |
>
> ℹ️ **Kenapa poin 6–7 tidak boleh di `IA_Sprint`:** `IA_Sprint` hanya menyala saat tombol Sprint
> ditekan/dilepas. Gerakan WASD dipicu `IA_Move` **setiap frame** selama tombol arah ditahan. Kalau
> Branch `IsRolling` dipasang di `IA_Sprint`, saat roll tanpa menekan Sprint tidak ada yang
> menghentikan input gerak — karakter tetap meluncur. Gate harus berada di jalur yang benar-benar
> mengeksekusi `Add Movement Input`, yaitu `IA_Move`.

**KERJAKAN:**

> **Bagian A — di node `EnhancedInputAction IA_Sprint` (poin 1–5)**

1. **Buat node event `IA_Sprint`** dengan cara yang sama seperti Langkah 9 poin 3
   (klik kanan → `IA_Sprint` → **EnhancedInputAction IA_Sprint**).
2. **Siapkan kondisi Branch (`IsWalking == false`):**
   - Tambahkan `Get IsWalking` (kategori `Locomotion`, **milik `BP_P_MrVictim`**).
   - Tambahkan node **`NOT Boolean`** (`Math|Boolean|NOTBoolean`).
   - Sambungkan: `Get IsWalking.IsWalking` → `NOT.A` → **`Branch.Condition`**.
   - ⚠️ Jangan mengambil `Get IsWalking` dari `BP_A_Locomotion` (AnimBP).
3. **Sambungkan pin `Triggered` dan `Completed`:**

```
[EnhancedInputAction IA_Sprint]
   │ Triggered ──► Branch.execute
   │                └─ (then) ──► Set Max Walk Speed (700) ──► Set IsSprinting (true)
   │ Completed ──► Set Max Walk Speed (510) ──► Set IsSprinting (false)

Get IsWalking ──► NOT Boolean ──► Branch.Condition
```

4. **Target `Set Max Walk Speed`:** pakai lagi node **`Get Character Movement`** dari Langkah 9.
   Sambungkan `CharacterMovement` ke pin **`self`** pada node 700 **dan** 510.
   ⚠️ Tanpa ini BP error/warning.
5. ⚠️ **Jangan membuat node `Set IsWalking` di bagian Sprint.** Kalau ada node `Set IsWalking`
   dengan pin `execute` kosong, **hapus** — itu penyebab warning *"was pruned because its Exec pin
   is not connected"*. Yang benar di `Completed` adalah **`Set IsSprinting (false)`**.
5b. **Jarak kamera saat lari dan full sprint**

- Di `MrVictim_BP_C`, buka **Components → SpringArm → Details**. `Target Arm Length` memakai jarak dasar **200 cm** untuk idle, lari biasa, dan full sprint.
- Di bagian **Lag**, matikan **Enable Camera Lag** supaya kamera mengikuti posisi karakter saat berakselerasi. **Enable Camera Rotation Lag** menghaluskan putaran, dan **Do Collision Test** menyesuaikan kamera ketika terhalang.
- Di **My Blueprint → Functions → OnRep_IsSprinting**, jalur sprint memperbarui `ApplyLocomotionSpeed` dan `LocomotionPlayRate`. Pada graph lama, putus jalur yang menyetel `ArmLengthTarget` dan memasang timer `UpdateArmLength` untuk sprint.
- Uji di `Basic` pada area terbuka. Bandingkan jarak kamera saat idle, lari dengan WASD, sprint dengan menahan Space, dan setelah Space dilepas.

> **Bagian B — di node `EnhancedInputAction IA_Move` (poin 6–7), BUKAN di `IA_Sprint`**

**6. Clamp diagonal (biar W+D tidak lebih cepat) — dikerjakan di node `IA_Move`**

>✅ Sudah dipasang lewat MCP. Ini prosedur manual kalau mau mengulang.
>
>Kerjakan di node event **`EnhancedInputAction IA_Move`** (yang pin `Triggered`-nya menuju
>`Add Movement Input`), karena `Action Value` dan `Break Vector 2D` yang dipakai ada di sana.
>
>Kalau kamu cari `VSize 2D`, tidak akan ketemu. Cari **`Vector2DLength`**.

Kerjakan satu per satu:

1. Putus kabel lama dari **`Action Value`** ke **`Break Vector 2D`**.
2. Klik kanan → ketik `Vector2DLength` → pilih. Tarik **`Action Value`** → pin **`A`**.
3. Klik kanan → ketik `Min` → pilih **`Min (Float)`**. Isi pin **`B`** dengan **`1.0`**.
   Tarik **`Vector2DLength.ReturnValue`** → pin **`A`**.
4. Klik kanan → ketik `Safe Divide` → pilih. Tarik **`Min.ReturnValue`** → pin **`A`**,
   lalu tarik **`Vector2DLength.ReturnValue`** → pin **`B`**.
5. Klik kanan → ketik `Multiply` → pilih. Tarik **`Action Value`** → pin **`A`**,
   lalu tarik **`Safe Divide.ReturnValue`** → pin **`B`**.
6. Tarik **`Multiply.ReturnValue`** → pin **`InVec`** milik **`Break Vector 2D`**.

**7. Gate gerak saat roll (`IsRolling == false`) — dikerjakan di node `IA_Move`**

> ✅ Sudah dipasang lewat MCP (pada node `EnhancedInputAction IA_Move`, bukan `IA_Sprint`).
>
> ⚠️ **Jangan** memasang Branch ini di `IA_Sprint`: Sprint hanya menyala saat tombol Sprint
> ditekan, sedangkan `Add Movement Input` dijalankan oleh `IA_Move`. Gate di tempat yang salah tidak
> akan pernah mencegah karakter meluncur saat roll.

Urutan manual:

1. **Putus** kabel exec lama dari pin `Triggered` milik `IA_Move` ke `Add Movement Input` pertama.
2. Tarik `IA_Move.Triggered` → pin `execute` **Branch** baru.
3. `Get IsRolling` (kategori `Locomotion`, milik `BP_P_MrVictim`) → **`NOT Boolean`** →
   **`Branch.Condition`**.
4. `Branch.then` → `Add Movement Input` (Forward) → `Add Movement Input` (Right).

```
[EnhancedInputAction IA_Move]
   └─ Triggered ──► Branch (IsRolling == false)
                       └─ then ──► Add Movement Input (Forward) ──► Add Movement Input (Right)

Get IsRolling ──► NOT Boolean ──► Branch.Condition
```

> ℹ️ **INFO:** Tanpa gate ini, `IA_Move` yang masih ditahan saat roll akan terus mengirim input dan
> karakter meluncur sambil guling. `IsRolling` default `false`, jadi gate ini tidak mengganggu
> sebelum Langkah 11 dipasang.

🔍 **CEK:** Compile tanpa error. Hold Space + WASD lebih cepat. W+D tidak lebih cepat dari W saja.
Nanti setelah Langkah 11: roll sambil menahan WASD → karakter tidak meluncur.

---

## 📏 Panduan ubah kecepatan (semua di satu tempat)

| Yang diubah | Di mana | Nilai sekarang |
|---|---|---|
| **Walk** | EventGraph jalur `IA_Walk Started` → `Set Max Walk Speed` | **110** |
| **Sprint Biasa** (WASD) | `IA_Walk Completed` + `IA_Sprint Completed` (dua node, samakan) dan **Class Defaults** CharMove → `Max Walk Speed` | **510** |
| **Sprint Full** (WASD + Space) | `IA_Sprint Triggered` → `Set Max Walk Speed` | **700** |
| Kamera idle, lari, dan full sprint | Komponen **SpringArm** → Details → `Target Arm Length` | **200** |

**Kecepatan animasi (kaki):**

- Diatur **posisi sample** di BlendSpace `BP_A_BS_Locomotion` (buka asetnya, lihat sumbu vertikal
  **Speed**): Walk di **110**, Run di **510**. Kalau kecepatan gerak diubah jauh dari angka sample,
  kaki akan selip (skate).
- Kecepatan alami file animasi: Walk ±105 cm/s, Run ±508 cm/s (perpindahan root asli ÷ durasi).
- Mempercepat animasi tanpa mengubah kecepatan gerak: di AnimGraph `BP_A_Locomotion`, pilih node
  **BlendSpacePlayer** → Details → klik ikon pin di samping **Play Rate** → sambungkan rumus
  `Max(Speed / 510, 1)`. *(Opsional, belum dipasang — Sprint Full 700 saat ini sedikit skate,
  tertolong kamera yang mundur.)*

---

## ✅ Langkah 11 — Graph: Jump + Roll

> Langkah ini punya dua bagian yang beda tempat:
>
>| Bagian | Dikerjakan di | Poin |
>|---|---|---|
>| A | **Content Browser** (bikin aset `AM_Roll`) | 1 |
>| B | **EventGraph `BP_P_MrVictim`** (node `IA_Jump`, `IA_Dodge`, fungsi `FinishRoll`) | 2–4 |

### ℹ️ Apa itu Anim Montage, dan di mana `Anim_Player_Rolling`?

> ℹ️ **INFO — baca 1 menit, ini yang bikin Kamu tidak tersesat:**
>
> **`Anim_Player_Rolling`** adalah **AnimSequence** (file animasi biasa) dan letaknya di
> **Content Browser** pada folder:
>
> ```
> Content/3D_Animations/FIKIFOW_Souls_Locomotions/Anim_Player_Rolling
> ```
>
> Di Content Browser: klik **All** (panel kiri) → **Content** → **3D_Animations** →
> **FIKIFOW_Souls_Locomotions**. Atau lebih cepat: ketik `Anim_Player_Rolling` di kotak
> **Search** di kanan atas Content Browser.
>
> **Anim Montage** = aset **pembungkus AnimSequence** yang bisa diputar sekali di tengah gameplay
> lewat **Animation Slot**. Anggap saja:
>
>| | AnimSequence | Anim Montage |
>|---|---|---|
>| Isi | data animasi mentah | AnimSequence + slot + section + blend in/out |
>| Bisa dipanggil saat runtime? | ❌ (hanya dari Anim Graph / State Machine) | ✅ `Play Anim Montage` |
>| Bisa diputar **di atas** locomotion yang sedang jalan? | ❌ | ✅ lewat `Slot 'DefaultSlot'` |
>| Dipakai untuk | Idle/Walk/Run di Blend Space | **Roll**, attack, hit reaction |
>
> **Kenapa Roll harus Montage, bukan State Machine:** Montage bisa diputar sekali lalu otomatis
> kembali ke pose locomotion (Blend Out), dan tidak perlu menambah state + transisi baru di Anim
> Graph. Satu montage = satu blok; kalau nanti ada 10 serangan, kita tetap cuma butuh 1 Slot.
>
> ⚠️ Montage **tidak akan terlihat** kalau Anim Graph belum punya node **`Slot 'DefaultSlot'`**
> (Langkah 4). Slot itu "lubang" tempat montage diputar di atas Blend Space.

**KERJAKAN:**

> **Bagian A — buat montage `AM_Roll` (poin 1), dikerjakan di Content Browser**

1. **Buat montage `AM_Roll`**

   1. Buka **Content Browser** (kalau tertutup: menu **Window → Content Browser → Content Browser 1**).
   2. Masuk ke `Content/3D_Animations/FIKIFOW_Souls_Locomotions` (lihat INFO di atas).
   3. **Klik kanan aset `Anim_Player_Rolling`** (klik tepat di file-nya, bukan di area kosong) →
      pilih **Create** → **Create Anim Montage**.

      > Alternatif kalau menu `Create` tidak muncul: **double-click** `Anim_Player_Rolling` untuk
      > membuka **Animation Editor**, lalu di toolbar atas klik **Create Asset → Create Anim Montage**.

   4. Muncul dialog **Pick a Path**: pilih folder yang **sama**
      (`Content/3D_Animations/FIKIFOW_Souls_Locomotions`) → **OK**.
   5. ⚠️ Kotak nama terisi otomatis **`Anim_Player_Rolling_Montage`**. Ganti jadi **`AM_Roll`**
      sebelum menyimpan. Kalau sudah telanjur tersimpan dengan nama panjang itu: klik asetnya di
      Content Browser → tekan **F2** → tulis `AM_Roll` → **Enter**.
   6. Editor **Anim Montage** terbuka, isinya dua track: `Anim_Player_Rolling` (animasinya) dan
      **`DefaultGroup:DefaultSlot`** (slot yang dipakai montage ini).
   7. **Slot `DefaultSlot` sudah dibuat otomatis oleh Unreal** — Kamu **tidak** perlu mengetik nama
      slot di mana pun. Buktinya: di panel track kiri-bawah ada baris
      **`DefaultGroup:DefaultSlot`**.
   8. Yang perlu dicentang hanya di panel **Asset Details** (kiri):
      - **Blend Out → Enable Auto Blend Out** = **✓**
      - **Blend Out → Blend Out Trigger Time** = `-1.0` (blend out tepat di akhir montage)
      - **Blend Out → Blend Time** = **`0.0`** (⁉️ wajib 0 — lihat catatan di bawah)
   9. **Ctrl+S** untuk menyimpan montage.

> **Di mana "slot" itu terlihat di editor?** Buka `AM_Roll`. Panel track di kiri-bawah daftar
> `… (DefaultGroup)` → baris **`DefaultGroup:DefaultSlot`**. Itu slot-nya. Nama setelah titik dua
> (`DefaultSlot`) **harus sama** dengan nama node `Slot 'DefaultSlot'` di Anim Graph (`BP_A_Locomotion`).
> Kalau barisnya bernama lain (mis. `DefaultGroup:Foo`), ganti nama node Slot di Anim Graph jadi `Foo`
> — montage dan Anim Graph hanya cocok kalau namanya identik.

🔍 **CEK (Bagian A):** Di folder `FIKIFOW_Souls_Locomotions` sekarang ada aset baru `AM_Roll`.
Buka `AM_Roll`: preview karakter berguling, ada track **`DefaultGroup:DefaultSlot`**, dan
**Enable Auto Blend Out** tercentang di panel **Asset Details**.

> ℹ️ **INFO:** Montage disimpan di folder yang sama dengan animasinya supaya gampang dicari. Yang
> penting bukan foldernya, tapi **Slot Name harus `DefaultSlot`** — kalau beda, montage tidak akan
> pernah diputar oleh `Slot 'DefaultSlot'` di Anim Graph.

> ⚠️ **Blend Out → Blend Time `AM_Roll` harus `0.0`.** Default-nya `0.25` (HermiteCubic). Dengan 0,25 dtk,
> setelah montage roll habis pose roll masih **dicampur** ke pose locomotion selama seperempat detik —
> dan karena `Speed` baru menjadi 0 sesudah roll selesai, pose tujuan frame pertama masih pose **lari**.
> Hasilnya terlihat seperti karakter mengambil **1–2 langkah lagi** setelah roll, walau kapsulnya sudah
> benar-benar diam. Cara set: buka `AM_Roll` → panel **Asset Details** → **Blend Out** → **Blend Time** = `0`
> → **Ctrl+S**. (Kalau `0.0` terasa "patah", coba `0.05`; jangan balik ke `0.25`.)

> **Bagian B — graph (poin 2–4), dikerjakan di EventGraph `BP_P_MrVictim`**
>
> ✅ **Status proyek:** semua node sudah dipasang; pin `IsRolling` pada `Set IsRolling` di jalur
> `IA_Dodge` pernah tertinggal `false` dan sudah diperbaiki jadi `true` lewat MCP (compile & save
> sukses).

2. **Buat node event `IA_Jump`** (klik kanan → `IA_Jump` → **EnhancedInputAction IA_Jump**),
   lalu sambungkan **pin `Triggered`**:

```
[EnhancedInputAction IA_Jump]
   └─ Triggered ──► Branch (IsSprinting == true)
                      └─► Jump
```

3. **Buat node event `IA_Dodge`** (klik kanan → `IA_Dodge` → **EnhancedInputAction IA_Dodge**),
   lalu sambungkan **pin `Triggered`**:

```
[EnhancedInputAction IA_Dodge]
   └─ Triggered ──► Branch (Condition = Get IsRolling)
          ├─ then : (biarkan kosong) — sedang dodge, input diabaikan
          └─ else : Set IsRolling = true
                    └─ Branch (Condition = Velocity XY > 10)
                          ├─ then (sedang bergerak):
                          │     Play Anim Montage (AM_Roll)
                          │        └─ Set Ground Friction 0
                          │             └─ Set Braking Deceleration Walking 0
                          │                  └─ Launch Character (forward × 275)
                          │                       └─ Set Timer "FinishRoll"
                          │                             Time = ReturnValue ÷ RollPlayRate
                          └─ else (diam):
                                Play Anim Montage (AM_DodgeMenunduk)
                                   └─ Set Timer "FinishRoll"
                                         Time = ReturnValue AM_DodgeMenunduk
```

> ℹ️ **INFO — dua cara yang sama benarnya:** `Branch` bisa memakai `Get IsRolling` langsung lalu
> kerja roll ditaruh di pin **`else`** (ini yang dipakai di proyek sekarang), atau ditambah
> `NOT Boolean` lalu kerja roll ditaruh di pin **`then`**. Pilih satu, jangan dua-duanya.
>
> ⚠️ **Yang tidak boleh salah:** pin **`IsRolling`** di node `Set IsRolling` **harus `true`**.
> Kalau `false`, `IsRolling` tidak pernah bernilai true sehingga (a) gate `IA_Move` dari Langkah 10
> tidak pernah aktif → karakter masih bisa jalan sambil roll, dan (b) Branch di atas selalu masuk
> `else` → roll bisa di-spam tanpa jeda. Yang mengembalikan ke `false` adalah fungsi `FinishRoll`.
>
> ℹ️ **INFO:** `Time` pada `Set Timer by Function Name` disambungkan ke **`ReturnValue` milik
> `Play Anim Montage`** (berisi panjang montage dalam detik), bukan angka manual — jadi kalau durasi
> montage diubah, timer ikut menyesuaikan.

```

4. Buat fungsi `FinishRoll` (di My Blueprint → Functions) isinya: `Set Is Rolling = false` → `Set Ground Friction = 8` → `Set Braking Deceleration Walking = 1800` → **`Stop Movement Immediately`** (self ← `Get Character Movement`).

5. **Landing recovery 2 detik — berhenti dulu setelah mendarat**

> ✅ Sudah dipasang lewat MCP.
>
> Tanpa ini, kecepatan lari masih terbawa saat kaki menyentuh tanah: karakter **meluncur (gliding)**
> dan bisa langsung lompat lagi (spam lompat). Rantai di bawah menghentikan gerak saat mendarat,
> lalu mengunci gerak + lompat selama **2 detik**.

**a. Buat variabel baru**

1. Panel **My Blueprint → VARIABLES → +** → nama `IsRecovering`, tipe **Boolean**, default **false**.

**b. Pasang rantai saat mendarat** (di jalur `EventOnLanded` yang sudah ada)

1. Putus kabel dari `Set IsJumping (false)` ke `Play Anim Montage (AM_JumpEnd)`.
2. Tambah node **`Set IsRecovering`** → centang **`true`**. Sambungkan:
   `Set IsJumping.then` → `Set IsRecovering.execute`.
3. Tambah node **`Stop Movement Immediately`**. Sambungkan `then` → `execute`.
   Pin **`self`** ← `Get Character Movement` (sama seperti Langkah 9).
4. Sambungkan `Stop Movement Immediately.then` → `Play Anim Montage (AM_JumpEnd).execute`.
5. Tambah node **`Delay`**, isi **`Duration = 2.0`**. Sambungkan `AM_JumpEnd.then` → `Delay.execute`.
6. Tambah node **`Set IsRecovering`** → **`false`**. Sambungkan `Delay.then` → `execute`.

```
EventOnLanded ──► Set IsJumping(false) ──► Set IsRecovering(true)
   ──► Stop Movement Immediately ──► Play Anim Montage (AM_JumpEnd)
   ──► Delay (2.0) ──► Set IsRecovering(false)
```

**c. Kunci gerak & lompat selama recovery**

1. Di jalur **`IA_Move`**: sisipkan **Branch** baru **sebelum** gate `IsRolling` yang sudah ada.
   - `IA_Move.Triggered` → `Branch.execute`
   - `Get IsRecovering` → **`NOT Boolean`** → `Branch.Condition`
   - `Branch.then` → gate `IsRolling` lama
2. Di jalur **`IA_Jump`**: sisipkan **Branch** yang sama **antara** Branch `IsSprinting` dan `Jump`.
   - `Get IsRecovering` yang sama boleh dipakai lagi → `NOT Boolean` → `Branch.Condition`

🔍 **CEK:** Space diam = roll. Space + WASD lama = lari. TAB/Middle Mouse saat lari = lompat.
Lari → lompat → mendarat: karakter **berhenti di tempat** (tidak meluncur), **2 detik tidak bisa
jalan/lompat**, lalu bisa bergerak lagi.

---

## 🩹 Perbaikan Root Motion — animasi bergeser & kamera tidak ikut (sudah diterapkan via MCP)

> ℹ️ **INFO:** bagian ini adalah catatan perbaikan yang **sudah dieksekusi lewat MCP** pada 13 aset
> AnimSequence. Kamu tidak perlu mengulanginya; baca supaya paham kenapa perilakunya berubah, dan
> pakai sebagai rujukan kalau nanti mengimpor animasi baru.

**Gejala:** (1) menekan WASD membuat badan karakter menjauhi kamera, (2) roll punya perpindahan
posisi tetapi kamera tidak mengikuti, (3) hampir semua animasi terasa "teleport"/tidak terkunci.

**Penyebab:** ketiga gejala itu satu akar — **track bone `root` di tiap AnimSequence masih berisi
perpindahan**, sedangkan Character Movement Component (CMC) juga menggerakkan kapsul. Hasilnya
badan berjalan sendiri di dalam kapsul, kamera (nempel di kapsul) tidak ikut, dan tiap clip selesai
loop badan men-snap balik ke titik nol. Jarak yang tertanam di file animasinya:

| Animasi | Perpindahan `root` (cm) |
|---|---|
| `Anim_Player_Cowok_Idle` | 0 |
| `Anim_Player_Cowok_Jalan_Ke_Depan` | 140 |
| `Anim_Player_Cowok_Lari_Ke_Depan` | **1.287** |
| `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kanan/Kiri` | 1.288 |
| `Anim_Player_Cowok_Lari_Samping_Kanan/Kiri` | 853 |
| `Anim_Player_Cowok_Lari_Ke_Belakang` | 793 |
| `Anim_Player_Rolling` | 538 |

> ⚠️ **Penting:** `Force Root Lock = True` (Langkah 1B) **tidak** menghapus perpindahan itu saat
> runtime — dia hanya mencegah root menggeser di *preview*. Yang benar-benar menghapusnya adalah
> menulis ulang track-nya. Itu sebabnya gejala masih muncul walau checklist Langkah 1B sudah ✓.

**Yang diubah:**

| Aset | Perubahan |
|---|---|
| 12 AnimSequence locomotion (Idle, Walk, 8 Run, Mulai/Akhir Lompat) | track `root` ditulis ulang: **X/Y = 0** di semua key, **Z dipertahankan** (supaya naik-turun badan tetap ada). Rotasi & scale tidak diubah. `Enable Root Motion` tetap **mati**. Disimpan. |
| `Anim_Player_Rolling` | track `root` diberi perpindahan **0 → 300 cm** dengan kurva *ease-out* (cepat di awal, melambat di akhir), `Enable Root Motion` = **✓**, `Force Root Lock` = **mati**. |
| `AM_Roll` | tidak diubah — montage memakai aset `Anim_Player_Rolling` yang sama, jadi root motion-nya ikut otomatis. |

**Kenapa pembagiannya begitu:** locomotion (Idle/Walk/Run) harus **in-place** karena kecepatannya
diatur `Max Walk Speed` (300/400/600) — kalau animasi juga menggerakkan kapsul, kecepatannya jadi
dobel. Roll sebaliknya butuh jarak yang sudah "dipanggang" di animasinya, dan karena
`Root Motion Mode` di `BP_A_Locomotion` = **`Root Motion from Montages Only`**, root motion hanya
dipakai dari **montage** — pas sekali untuk roll.

> ⚠️ **Jangan ubah `Root Motion Mode` AnimBP** jadi `Ignore Root Motion`: roll akan kehilangan
dorongannya. Dan jangan set `Enable Root Motion` ✓ pada 12 clip locomotion: karakter akan melaju
dobel (animasi + CMC) dan kembali terasa teleport.

**Cara mengecek sendiri (opsional, lewat MCP):** baca nilai `root` di frame terakhir sebuah clip
(`AnimationLibrary.get_bone_pose_for_frame`); untuk locomotion harus `0,0,0`, untuk
`Anim_Player_Rolling` harus `0, 300, 0`.

> ⚠️ **Sudah diganti:** nilai roll `0, 300, 0` **tidak lagi dipakai**. Root motion di skeleton ini
tidak diteruskan ke Character Movement, jadi roll sekarang in-place + dorongan kapsul. Lihat
**Perbaikan Root Motion 2** di bawah.

---

## 🩹 Perbaikan Root Motion 2 — lari tersendat & roll "kabur" (sudah diterapkan via MCP)

> ℹ️ **INFO:** ini lanjutan dari perbaikan di atas, lahir dari tes PIE pemilik proyek: (1) WASD saja
> terasa tersendat dan lambat, (2) roll masih meninggalkan kamera lalu balik ke posisi awal.

### A. Lari tersendat saat WASD saja — biang keroknya angka 400

Blend Space 2D kita hanya punya tiga baris kecepatan: `Idle 0`, `Walk 300`, `Run 600`. Saat WASD
saja, `Max Walk Speed` = **400** — persis di antara dua sample. Artinya pose yang tampil adalah
campuran ±33% animasi lari + 67% animasi jalan. Dua siklus kaki berbeda fase kalau di-blend
seenaknya → kelihatan "tersendat"; dan karena mayoritas bobotnya animasi jalan, langkahnya terasa
lambat (kaki jalan biasa, badan bergerak 4 m/detik = kaki selip).

**Yang diubah:**

| Aset / node | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| Sample Run di `BP_A_BS_Locomotion` (9 sample, semua arah) | Speed = 600 | **510** | Kecepatan alami animasi lari = 1.287 cm ÷ 2,53 s ≈ **508 cm/s**; di 510 kaki nyaris tidak selip |
| `Set Max Walk Speed` di `IA_Walk → Completed` | 400 | **510** | WASD saja jadi tepat 100% sample Run (satu animasi, tanpa blend) |
| `Set Max Walk Speed` di `IA_Sprint → Completed` | 400 | **510** | Setelah sprint dilepas, base kembali align dengan sample |
| `CharacterMovement → Max Walk Speed` (default) | 300 | **510** | Sebelum Alt/Spasi pernah ditekan, default 300 memakai pose Walk padahal badan 3 m/detik |
| Walk (Hold Alt) | 300 | 300 (tidak diubah) | Sudah terasa pas menurut pemilik proyek |

Sprint tetap **600**: karena sample Run sekarang di 510, nilai 600 tetap memakai 100% animasi lari
(blend space menahan di sample teratas). Bedanya dengan base hanya kecepatan, bukan pose.

> ℹ️ **INFO:** `Direction` di AnimBP masih selalu `0`, jadi hanya sample arah depan (`Lari_Ke_Depan`)
> yang aktif. Itu **benar** untuk setup ini karena `Orient Rotation to Movement` membuat karakter
> selalu menghadap arah gerak. Sample samping/belakang baru berguna kalau nanti ada lock-on
> (Milestone 5).

### B. Roll: kenapa root motion tidak pernah jalan di proyek ini

Perbaikan sebelumnya memberi `Anim_Player_Rolling` perpindahan 300 cm di track bone **`root`** dan
menyalakan `Enable Root Motion`. Hasil tes ber-instrumen di PIE: kapsul **tidak bergerak sama
sekali** (lokasi tetap `0, -84.2` selama 2 detik) — yang bergerak hanya badan di dalam kapsul, lalu
snap balik.

Penyebabnya ditemukan dari daftar bone mesh saat runtime:

```
bone[0] = SKM_Manny_Simple   <- root bone skeleton yang sebenarnya
bone[1] = root               <- anak dari bone di atas
```

Unreal hanya mengekstrak root motion dari **bone root skeleton** (`SKM_Manny_Simple`). Track `root`
hanyalah bone biasa, jadi perpindahannya cuma menggeser badan di dalam kapsul — persis gejala
"meninggalkan kamera lalu teleport balik".

**Keputusan akhir (yang dipakai sekarang):** roll diperlakukan sama seperti locomotion — **animasi
in-place, kapsul yang digerakkan**. Lebih murah dan tidak bergantung pada struktur skeleton.

| Bagian | Isi |
|---|---|
| `Anim_Player_Rolling` | `Enable Root Motion` = **mati**; track `root` = 0; track `SKM_Manny_Simple` = 0 (in-place total) |
| Jalur `IA_Dodge` (setelah `Play Anim Montage`) | `Get Actor Forward Vector × 275` → **`Launch Character`** (`bXYOverride` ✓, `bZOverride` ✗) |
| Sebelum launch | `Set Ground Friction` = **0** dan `Set Braking Deceleration Walking` = **0** (target `Get CharacterMovement`) |
| `FinishRoll` | `Set Is Rolling` = false → `Set Ground Friction` = **8** → `Set Braking Deceleration Walking` = **1800** → **`Stop Movement Immediately`** |
| `Set Timer` | tidak berubah, `Time` = `ReturnValue` dari `Play Anim Montage` |

Angka **275** adalah kecepatan dorongan kapsul saat roll (dikalikan `Get Actor Forward Vector`). Selama
montage berjalan karakter bergerak konstan ±275 cm/detik (terukur ±287 cm/detik di lantai miring ±
level `Basic`) — total ±385 cm (±3,8 m); kapsul pemilik perpindahan, jadi kamera (SpringArm di kapsul)
otomatis mengikuti dan collision CMC tetap bekerja (tidak menembus dinding).

> ⚠️ **Jangan hapus dua node friksi.** Tanpa `Ground Friction = 0` + `Braking Deceleration = 0`,
> `Launch Character` langsung direm (friksi 8 / deselerasi 1800) sehingga roll hanya maju ±12 cm.
> Dan kalau `FinishRoll` tidak mengembalikannya ke 8 / 1800, karakter akan meluncur terus.

> ⚠️ **`Stop Movement Immediately` di akhir `FinishRoll` wajib ada.** Itu yang memaksa velocity jadi
> **0** tepat saat roll selesai. Tanpa node itu, sisa kecepatan `Launch Character` (±275 cm/s) masih
> terbawa beberapa saat setelah montage habis, dan karena AnimBP memilih animasi dari **kecepatan**,
> karakter terlihat "jalan/sprint sendiri" walau semua tombol sudah dilepas.

**Hasil uji di PIE (instrumen MCP, sesi baru setelah compile):**

| Timing lepas WASD | Hasil |
|---|---|
| Dilepas **di tengah roll** | vel 287 → **0 tepat saat roll selesai**, jarak berhenti bertambah, animSpeed 0 |
| Ditahan **sampai roll selesai** | vel 287 bertahan sepanjang roll, lalu naik 0 → 450 dalam ±0,35 s (lanjut lari) |
| `RollPlayRate = 1.5` (uji konsistensi) | lock roll **±0,95 dtk** (1,4667 ÷ 1,5) — sudah sama dengan durasi animasi, velocity 0 tepat di akhir |

> ❓ **Belum bisa dipastikan dari sisi agen:** rasa roll saat Space benar-benar ditap (urutan
> `Branch IsRolling` → montage → friksi 0 → launch → timer). Compile `BS_UP_TO_DATE` dan wiring sudah
> diperiksa, tapi tolong tes sendiri di PIE.

---

## 🩹 Perbaikan 3 — Walk "aura farming" & dua tipe dodge (sudah diterapkan via MCP)

> ℹ️ **INFO:** permintaan pemilik proyek: (1) walk (Hold Alt) masih terasa terlalu cepat dan
> langkahnya tidak nyambung dengan animasi, (2) di Souls-like, Space saat **bergerak** = **roll**,
> sedangkan Space saat **diam** = **evade/menunduk**. Dua-duanya sudah dipasang lewat MCP.

### A. Kenapa Walk 300 terasa "ditarik"

Sama seperti kasus lari sebelumnya: **kecepatan badan ≠ kecepatan langkah animasi**. Data aslinya:

| Yang diukur | Nilai |
|---|---|
| Perpindahan `root` `Anim_Player_Cowok_Jalan_Ke_Depan` per siklus (data lama, sebelum di-nol-kan) | **140 cm** |
| Panjang clip (`sequence length`) | **1,3333 s** |
| Kecepatan alami animasi | 140 ÷ 1,3333 ≈ **105 cm/s** |
| Speed yang dipakai sebelumnya | **300 cm/s** → hampir **3× lebih cepat** dari langkahnya = kaki selip |

**Yang diubah:**

| Aset / node | Sebelum | Sesudah | Alasan |
|---|---|---|---|
| Sample Walk di `BP_A_BS_Locomotion` | Speed = 300 | **110** | Sudah 1:1 dengan kecepatan alami animasi (105 cm/s, dibulatkan) |
| `Set Max Walk Speed` di `IA_Walk → Started` (node `K2Node_VariableSet_3`) | 300 | **110** | Supaya badan bergerak sepelan langkahnya → tidak selip, terasa santai |
| `Set Max Walk Speed` di `IA_Walk → Completed` | 510 | 510 (tidak berubah) | Lepas Alt kembali ke Jog |
| Run (sample 510) & Sprint (600) | — | tidak berubah | Hanya Walk yang diminta dipelankan |

> ⚠️ **Kalau mau mengubah lagi:** sample Walk di Blend Space **dan** `Set Max Walk Speed` di
> `IA_Walk → Started` **harus angka yang sama**. Beda 50 saja sudah cukup untuk memunculkan blend
> dua animasi lagi (gejala "tersendat" seperti kasus lari).
>
> ℹ️ **Kalau 110 terasa terlalu lambat** untuk rasa yang kamu mau, naikkan keduanya bersama, mis.
> **160 / 160**. Yang dilarang cuma satu: mengubah speed tanpa mengubah sample.

### B. Dua tipe dodge: roll vs menunduk

**Aturannya:**

| Kondisi saat Space ditap | Yang diputar | Ada dorongan kapsul? |
|---|---|---|
| Sedang bergerak (WASD biasa **atau** WASD + Space sprint) | `AM_Roll` | ✅ `Launch Character` forward × 275 |
| Diam (kecepatan XY ≤ 10 cm/s) | `AM_DodgeMenunduk` | ❌ tidak ada (menunduk di tempat) |

**Aset baru:**

| Aset | Isi |
|---|---|
| `Anim_Player_DodgeMenunduk_WhileNotMoving` | animasi dodge menunduk, 18 frame, **0,6 s**, `Enable Root Motion` **mati** (in-place) |
| `AM_DodgeMenunduk` | montage 0,6 s, slot `DefaultSlot` (sama dengan Anim Graph), `Enable Auto Blend Out` ✓ |

**Node yang ditambahkan di EventGraph `BP_P_MrVictim` (jalur `IA_Dodge`):**

| Node | Type ID | Keterangan |
|---|---|---|
| `Branch (Speed > 10)` | `Utilities|FlowControl|Branch` | ditaruh tepat **setelah** `Set Is Rolling = true` |
| `Get Velocity` | `Transformation|GetVelocity` | kecepatan kapsul saat tombol ditap |
| `Vector Length XY` | `Math|Vector|VectorLengthXY` | hanya kecepatan horizontal (jatuh tidak dihitung) |
| `Greater (>)` | `Utilities|Operators|Greater(>)` | pembanding `B = 10.0` |
| `Play Anim Montage` (kedua) | `Animation|PlayAnimMontage` | `AnimMontage` = `AM_DodgeMenunduk` |
| `Set Timer by Function Name` (kedua) | `Utilities|Time|SetTimerbyFunctionName` | `FunctionName` = `FinishRoll`, `Time` ← `ReturnValue` montage |

**Alur exec lengkap (yang terpasang sekarang):**

```
IA_Dodge.Triggered
 └► Branch (Get IsRolling)                → else?
      └► Set Is Rolling = true
          └► Branch (Velocity XY > 10)
               ├ then ─► Play Anim Montage AM_Roll
               │           └► Set Ground Friction 0
               │                └► Set Braking Deceleration Walking 0
               │                     └► Launch Character (forward × 275, XYOverride ✓)
               │                          └► Set Timer "FinishRoll"
               └ else ─► Play Anim Montage AM_DodgeMenunduk
                           └► Set Timer "FinishRoll"
```

**Kenapa `Velocity XY > 10`, bukan tombol WASD?** Karena yang menentukan tipe dodge adalah
**badan benar-benar bergerak atau tidak**. Kalau memakai tombol, kasus "baru lepas WASD lalu langsung
tap Space" akan salah masuk ke menunduk padahal badan masih meluncur. Angka 10 cm/s praktis berarti
"diam", tapi sisa peluncuran tetap dihitung sebagai bergerak.

**`FinishRoll` (dipanggil timer saat montage selesai):**

```
Set Is Rolling = false
  └► Set Ground Friction = 8
       └► Set Braking Deceleration Walking = 1800
            └► Stop Movement Immediately      ← velocity dipaksa 0 di sini
```

> ℹ️ **Timer `StopRollSlide` sudah dihapus.** Versi lama memakai timer kedua di `ReturnValue − 0,35 s`
> yang mengembalikan friksi 8 / braking 1800 **sebelum** roll selesai. Akibatnya roll berhenti meluncur
> ±0,35 s lebih awal (terlihat seperti "nyangkut"), lalu kalau WASD masih ditahan karakter
> berakselerasi lagi. Sekarang hanya ada **satu** timer (`FinishRoll`) dan penghentian total terjadi di
> akhir `FinishRoll`.

> ⚠️ **Jebakan PlayRate (ini biang bug "jalan sendiri"):** pin `ReturnValue` pada `Play Anim Montage`
> berisi **panjang ASET montage** (1,4667 dtk), **bukan** durasi setelah `InPlayRate`. Kalau `InPlayRate`
> = 1,5, animasi roll selesai di 0,98 dtk tapi timer `FinishRoll` tetap menyala di 1,47 dtk → selama
> **0,49 dtk** karakter masih dianggap "sedang roll" (input diblokir) sementara velocity dorongan masih
> ada dan montage sudah habis → yang tampil adalah animasi lari mengikuti velocity, persis seperti
> "setelah roll malah jalan sendiri meski WASD dilepas".
>
> **Solusi yang dipasang:** variabel float **`RollPlayRate`** (kategori `Locomotion`, default **1,0**)
> dipakai sebagai satu-satunya sumber:
> - `Get RollPlayRate` → pin **`InPlayRate`** pada kedua `Play Anim Montage` (`AM_Roll` & `AM_DodgeMenunduk`)
> - `ReturnValue ÷ RollPlayRate` (node **Divide**) → pin **`Time`** pada kedua `Set Timer "FinishRoll"`
>
> Jadi kalau kamu mau roll lebih cepat, cukup ubah **`RollPlayRate`** (mis. `1.5`) — animasi **dan**
> lock roll ikut menyesuaikan, tidak bisa lagi berselisih. Kalau roll dipercepat, jarak roll mengecil
> (300 cm/dtk × 0,98 dtk ≈ 2,9 m); naikkan dorongan `Launch Character` (275) kalau ingin jaraknya tetap.

**Kenapa dodge menunduk tidak memakai `Launch Character`?** Karena animasinya **di tempat** — tidak
ada perpindahan yang perlu diimbangi. Kalau diberi launch, karakter akan meluncur ke depan sambil
menunduk (aneh dan bisa menembus sudut). Kapsul memang harus diam di dodge tipe ini.

> ⚠️ **Jangan hapus `FinishRoll` di jalur menunduk.** Timer itulah yang mengembalikan `Is Rolling` ke
> `false`; tanpa itu input gerak (`IA_Move` di-gate `IsRolling`) terkunci selamanya.
>
> ℹ️ **INFO:** `FinishRoll` juga mengembalikan `Ground Friction` 8 dan `Braking Deceleration` 1800.
> Di dodge menunduk nilainya memang sudah 8 / 1800, jadi tidak ada efek samping.

**Cara membuat ulang secara manual (kalau mau mengulang sendiri):**

1. Klik kanan `EnhancedInputAction IA_Dodge` → **Branch** baru, sisipkan setelah `Set Is Rolling`.
2. Klik kanan → `Get Velocity` → **Vector Length XY** → **Greater (>)**; isi `B` = `10.0`.
   Sambungkan `Greater.ReturnValue` → `Branch.Condition`.
3. `Branch.then` → `Play Anim Montage` lama (`AM_Roll`). `Branch.else` → **Play Anim Montage** baru,
   pilih `AM_DodgeMenunduk`.
4. Setelah montage baru: **Set Timer by Function Name**, `FunctionName` = `FinishRoll`,
   `Time` ← pin `ReturnValue` milik `Play Anim Montage` tersebut. `bLooping` = ✗.
5. Compile `BP_P_MrVictim` + Save All.

🔍 **CEK:** Diam → tap Space = menunduk di tempat (kamera diam, posisi tidak berubah).
WASD → tap Space = roll ±3 m. Saat WASD + Space (sprint) → tap Space = tetap roll.

**Hasil uji ber-instrumen (MCP, saat PIE):**

| Yang diuji | Hasil |
|---|---|
| `AM_DodgeMenunduk` diputar lewat slot `DefaultSlot` | ✅ durasi terbaca **0,6 s**, montage aktif muncul di AnimInstance |
| Kapsul saat montage menunduk berjalan | ✅ perpindahan **0,0 cm** (benar-benar di tempat) |
| `Max Walk Speed` saat `IA_Walk` ditahan + `IA_Move` | ✅ bergerak **±141 cm dalam 1 detik** (±110 cm/s + ramp akselerasi), lalu kembali **510** setelah Alt dilepas |
| Tap Space di PIE lewat input sintetis | ⚠️ **tidak bisa dipakai** — trigger `Tap` pada `IA_Dodge` tidak menyala untuk press lewat injeksi (start & release di tick yang sama). Jadi cabang `Velocity > 10` belum terbukti dari sisi agen; **yang perlu kamu tes sendiri** adalah tap Space sungguhan pakai keyboard |

---

## ✅ Langkah 12 — Compile, test, ukur

**KERJAKAN:**

1. Compile `ABP_MrVictim`, compile `BP_P_MrVictim`, lalu **Save All** (Ctrl+Shift+S).
2. PIE → tekan `~` → ketik `stat unit` dan `stat fps`.
3. Uji urutan ini:
   - Diam → Idle
   - Alt + WASD → Walk pelan
   - Lepas Alt → Jog
   - Hold Space + WASD → Lari
   - Tap Space saat **diam** → dodge menunduk (tidak geser)
   - Tap Space saat **WASD / sprint** → roll ±3 m
   - Hold Space + WASD lalu TAB → Lompat
4. Catat angka **Game / Draw / GPU**. Target < 33 ms (atau < 16,7 ms untuk 60 FPS).

🔍 **CEK:** Tidak ada error di Compiler Results. FPS tidak turun drastis dibanding Milestone 1.

---

# BAGIAN 2 — REFERENSI (INFO SAJA, TIDAK DIKERJAKAN)

## Konsep Dasar (INFO)

| Mode | Input | Speed | Animasi |
|---|---|---|---|
| Idle | — | 0 | `Anim_Player_Cowok_Idle` |
| Walk | Hold Alt + WASD | 110 | `Anim_Player_Cowok_Jalan_Ke_Depan` |
| Base/Jog | WASD | 510 | 8 animasi Run (sample di 510) |
| Run | Hold Space + WASD | 600 | 8 animasi Run |
| Jump | Middle Mouse / TAB (dev) | — | Start + End |
| Roll | Tap Space **+ sedang bergerak** | — | `Anim_Player_Rolling` (digulir ke depan ±300 cm) |
| Dodge menunduk | Tap Space **+ diam** | — | `Anim_Player_DodgeMenunduk_WhileNotMoving` (di tempat) |

Blend Space 2D mengubah `Speed` + `Direction` jadi satu pose dengan interpolasi — lebih murah
daripada puluhan state transition.

## Alasan Pemilihan Node ("The Why") (INFO)

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| Blend Space 2D | Satu interpolasi per frame | State Machine banyak transisi, rawan error |
| Walk 1 animasi | Orient Rotation membuat arah = 0 | Harus import 7 animasi ekstra |
| Hold + Tap trigger | Space bisa dua fungsi | Harus pakai Timer di Tick |
| `VSize 2D` dari Velocity | Kecepatan mengikuti akselerasi nyata | Anim berhenti mendadak saat tombol dilepas |
| Montage Roll | Diputar sekali lalu balik ke locomotion | State roll permanen lebih rumit |
| Branch `IsRolling` | Mencegah meluncur saat guling | Karakter geser saat animasi |
| Branch `IsSprinting` | Jump hanya saat lari (Souls-like) | Bisa lompat diam |

## Alur Logika (Flow) (INFO)

**Exec Walk:** Started → `IsWalking=true` → Speed **110** → Completed → false → 510.

**Exec Sprint:** Triggered → Branch !Walking → Speed 600 → Completed → 510.

**Exec Move:** Action Value → clamp → Break 2D → AddMovementInput(Right, X) → AddMovementInput(Forward, Y).

**Exec Jump:** Triggered → Branch IsSprinting → Jump.

**Exec Dodge:** Triggered → Branch (IsRolling == false) → `Set IsRolling=true` → **Branch (kecepatan XY > 10?)**
- **gerak (then):** `AM_Roll` → friksi 0 → braking 0 → `Launch Character` (forward × 275) → Timer `FinishRoll`
- **diam (else):** `AM_DodgeMenunduk` → Timer `FinishRoll` (tanpa launch, tanpa ubah friksi)

**Data ke AnimBP:** Velocity → VSize2D → `Speed`; Direction = 0 → Blend Space → Slot → Output Pose.

## Catatan Performa Low-Spec (INFO)

- Tidak ada `Event Tick` gameplay. Satu-satunya update per frame ada di AnimBP untuk membaca Velocity.
- 8 animasi Run dipakai ulang untuk Jog dan Sprint — tidak ada VRAM tambahan.
- Montage Roll hanya diputar sekali.
- Clamp diagonal beberapa operasi ALU, hanya saat magnitude > 1.
- Jangan tambah IK, cloth, Niagara, atau layer additive di milestone ini.
- Setiap selesai satu langkah, jalankan `stat unit`. Game/Draw/GPU harus < 33 ms.

---

# BAGIAN 3 — TROUBLESHOOTING (INFO — baca kalau ada masalah)

| Gejala | Penyebab | Solusi |
|---|---|---|
| Karakter teleport / loncat posisi di preview Blend Space | Root bone animasi berjalan, `Force Root Lock` masih mati | **Langkah 1B** — bulk set Force Root Lock ✓, jangan aktifkan Enable Root Motion |
| Tekan WASD, badan karakter **jalan menjauhi kamera** | Track bone `root` di AnimSequence masih menyimpan perpindahan (run 12,87 m per putaran) → badan keluar dari kapsul | **Perbaikan Root Motion** di bawah — track `root` di-nol-kan (in-place), CMC yang menggerakkan kapsul |
| Roll bergeser tapi **kamera tidak mengikuti**, lalu badan balik ke tempat semula | Animasi `Anim_Player_Rolling` punya perpindahan di track `root`, sementara kapsul tidak ikut bergerak | **Perbaikan Root Motion 2** di bawah — animasi roll dibuat in-place, dorongan kapsul dari `Launch Character` (205 cm/s selama montage) |
| Semua animasi terasa **teleport / tidak terkunci** | Setiap clip menggeser badan lalu men-snap balik saat loop | **Perbaikan Root Motion** di bawah — semua clip locomotion dibuat benar-benar in-place |
| Animasi lari **tersendat-sendat** saat WASD saja (tanpa Spasi) | Speed dasar 400 jatuh di tengah dua sample berbeda (Walk 300 & Run 600) → dua siklus kaki di-blend tanpa fase sama | **Perbaikan Root Motion 2** — sample Run dipindah ke 510 dan Speed dasar dinaikkan ke 510 supaya 100% satu animasi |
| Roll sudah tidak geser, tapi **karakter tidak maju** | Bone root skeleton ini bernama `SKM_Manny_Simple`, bukan `root`; root motion dari track `root` diabaikan engine | **Perbaikan Root Motion 2** — dorongan roll dipindah ke Character Movement (`Launch Character`), animasi dibuat in-place |
| Walk (Hold Alt) **kakinya selip / langkah tidak sesuai kecepatan** | Speed Walk 300 padahal kecepatan alami animasi walk hanya ±105 cm/s | **Perbaikan 3** — sample Walk jadi **110** dan `Set Max Walk Speed` di `IA_Walk → Started` juga **110** (dua angka harus sama) |
| Tap Space saat **diam** malah roll | Belum ada Branch pembeda, atau ambang kecepatannya 0 sehingga sisa peluncuran pun dianggap diam | **Perbaikan 3** — Branch `Velocity XY > 10`: di atas 10 = roll, di bawah = menunduk |
| Dodge menunduk tapi **karakter meluncur** | Jalur menunduk ikut mengeksekusi `Launch Character` | **Perbaikan 3** — `Launch Character` hanya di cabang `then` (roll); cabang `else` cuma montage + timer |
| Animasi menunduk **tidak keluar** saat diam | `AM_DodgeMenunduk` belum ada / slot-nya bukan `DefaultSlot` / montage belum di-save | Cek aset `AM_DodgeMenunduk` di `Content/3D_Animations/FIKIFOW_Souls_Locomotions/`, track `DefaultGroup:DefaultSlot`, lalu Save + compile BP |
| Karakter balik ke titik awal tiap akhir animasi | `Loop = false` pada Idle/Walk/Run | Langkah 1B — set Loop ✓ untuk locomotion, biarkan mati untuk Jump/Roll |
| Node `IA_Walk` / `IA_Sprint` tidak muncul saat dicari | Input Action belum masuk `IMC_Default`, atau `Context Sensitive` masih aktif | Langkah 8 + matikan Context Sensitive, lalu cari lagi |
| Pin `ActionValue` di `IA_Sprint` merah, node lain biru/hijau | Bukan error — warna pin = tipe data. `IA_Sprint` Value Type **Digital (bool)** → pin Boolean (merah) | Tidak perlu diperbaiki. Cek hanya tulisan `ERROR!` / Compiler Results |
| Bingung "buat event" maksudnya apa | Istilah `EnhancedInputAction <Nama>` belum dijelaskan | Lihat **Istilah yang paling sering bikin bingung** di awal dokumen |
| `Set IsWalking` merah / menyasar `/BP_A_Locomotion_C` | Variabel diambil dari AnimBP lewat Content Browser | Langkah 9 poin 1: buat variabel Bool di `BP_P_MrVictim`, pakai node kategori `Locomotion` |
| `Set Max Walk Speed` merah karena `self` kosong | Target CharacterMovement belum diisi | Langkah 9 poin 5: `Get CharacterMovement.CharacterMovement` → pin `self` |
| Warning *"Set IsWalking was pruned because its Exec pin is not connected"* | Ada node `Set IsWalking` sisa/exec kosong di bagian Sprint | Hapus node itu; di `Completed` pakai `Set IsSprinting(false)` (Langkah 10 poin 5) |
| `Branch.Condition` kosong | `Get IsWalking` belum dihubungkan lewat `NOT Boolean` | Langkah 10 poin 2: `GetIsWalking → NOT → Branch.Condition` |
| `Cast To BP_P_MrVictim` merah `ERROR!` | Pin **Object** kosong; hanya pin putih yang tersambung | Langkah 5 poin 3: `TryGetPawnOwner.ReturnValue` → `Cast.Object` |
| Node `VSize 2D` tidak ditemukan | Beda konteks: Langkah 5 pakai Velocity (`Vector` 3D), Langkah 10 pakai `Vector2D` | Langkah 5: **VectorLengthXY**; Langkah 10: **Vector2DLength** |
| T-pose | Animation Mode bukan Use Animation Blueprint | Kembali ke Langkah 6 |
| Menu **Create → Create Anim Montage** tidak muncul | Yang diklik bukan AnimSequence (mis. area kosong, folder, atau Skeleton) | Klik kanan tepat di file `Anim_Player_Rolling` di Content Browser; atau pakai **Create Asset → Create Anim Montage** di Animation Editor |
| Bingung `Anim_Player_Rolling` ada di mana | Letaknya di `Content/3D_Animations/FIKIFOW_Souls_Locomotions/` | Content Browser → **All → Content → 3D_Animations → FIKIFOW_Souls_Locomotions**, atau ketik namanya di kotak **Search** |
| Dialog **Pick a Path** tidak muncul setelah buat montage | Montage langsung tersimpan di folder aset sumber | Cek Content Browser di folder `FIKIFOW_Souls_Locomotions`; kalau tidak ada, ulangi dengan klik kanan file animasinya |
| Roll tidak terlihat / karakter balik ke pose jalan | Nama slot di montage beda dengan node `Slot` di Anim Graph, atau node Slot belum ada | Samakan nama: track montage `DefaultGroup:DefaultSlot` ↔ node `Slot 'DefaultSlot'` di `BP_A_Locomotion` (Langkah 4) |
| Nama aset montage jadi `Anim_Player_Rolling_Montage` | Unreal menamai otomatis dari AnimSequence-nya | Klik aset di Content Browser → **F2** → `AM_Roll` → Enter |
| Roll bisa di-spam / karakter masih bisa jalan saat roll | Pin `IsRolling` di node `Set IsRolling` (jalur `IA_Dodge`) masih `false` | Ubah jadi `true`; fungsi `FinishRoll` yang mengembalikannya ke `false` saat montage selesai |
| `Play Anim Montage` tidak menemukan `AM_Roll` | Montage belum di-compile/disimpan, atau Slot Name kosong | Save montage, compile `BP_P_MrVictim`, cari lagi di dropdown |
| Blend Space diam | `Speed` tidak terisi | Cek Cast di Langkah 5 |
| Walk tidak aktif | `IA_Walk` belum di IMC | Langkah 8 |
| Hold Space tidak lari | Trigger Hold belum ada | Langkah 7 |
| Tap Space tidak roll | Trigger Tap belum ada / `IsRolling` masih true | Langkah 7 + cek `FinishRoll` |
| Sprint + Roll bareng | Threshold beda | Samakan `0.2` |
| Jump tidak jalan | `IsSprinting` false | Lari dulu |
| Roll tapi meluncur | `AddMovementInput` tidak di-gate, atau Branch-nya salah tempat | Langkah 10 poin 7 — Branch `IsRolling` dipasang di node **`IA_Move`**, bukan `IA_Sprint` |
| **Setelah roll selesai karakter jalan/sprint sendiri** padahal WASD sudah dilepas | Sisa kecepatan `Launch Character` (±275 cm/s) masih terbawa setelah `FinishRoll`; friksi/braking baru dipulihkan setelahnya, dan AnimBP memilih animasi dari **kecepatan** sehingga terlihat seperti "jalan sendiri" | `FinishRoll` ditutup **`Stop Movement Immediately`** (velocity dipaksa 0 tepat saat roll selesai). Timer `StopRollSlide` yang dulu mengembalikan friksi **0,35 s sebelum** roll selesai juga dihapus. Terverifikasi PIE: lepas WASD di tengah roll → berhenti di tempat; ditahan → lanjut lari dari 0. Ingat: **Play ulang dari awal** setelah compile |
| Setelah roll masih terlihat **1–2 langkah jalan** padahal kapsulnya diam | **Blend Out → Blend Time** di `AM_Roll` masih `0.25` dtk **dan** `Speed` di AnimBP tidak dikunci: selama roll `Get Velocity` masih membaca dorongan (±283), jadi blend space di bawah montage memutar siklus lari; begitu montage lepas, pose lari itu tampil 1–2 frame | Dua-duanya wajib: (1) `AM_Roll` → **Asset Details → Blend Out → Blend Time = `0.0`** → **Ctrl+S**; (2) di `BP_A_Locomotion` EventGraph ditambah `Branch` + `Get Is Rolling` (`Class 'BP P Mr Victim'`) → `Set Speed = 0.0` saat roll (Langkah 5 poin 9). Terverifikasi PIE: `Speed` 0 sepanjang roll, kaki diam setelah roll (sisa 1 frame peralihan pose) |
| Setelah landing karakter meluncur (gliding) | Velocity lari masih terbawa saat menyentuh tanah | Langkah 11 poin 5b: `Stop Movement Immediately` + `Delay 2.0` |
| Bisa spam lompat setelah landing | `IA_Jump` belum di-gate | Langkah 11 poin 5c: Branch `NOT IsRecovering` di jalur `IA_Jump` |
| Jalan saat diam | `Speed` dari input, bukan Velocity | Langkah 5 |
| W+D cepat | Clamp belum ada | Langkah 10 poin 2 |
| Gamepad sedikit jadi penuh | Normalize tanpa Branch | Langkah 10 poin 2 |

---

# BAGIAN 4 — CHECKLIST DEFINITION OF DONE (INFO)

- [ ] Semua 13 animasi: **track `root` = 0 di sumbu X/Y** (in-place), Loop sesuai Langkah 1B.
- [ ] `Anim_Player_Rolling`: **in-place** (`Enable Root Motion` mati; track `root` dan `SKM_Manny_Simple` = 0); dorongan roll dari `Launch Character` 275 cm/s × ±1,4 s ≈ 385 cm.
- [ ] Jalur `IA_Dodge`: `Play Anim Montage` → `Set Ground Friction 0` → `Set Braking Deceleration Walking 0` → `Launch Character` (forward × 275) → `Set Timer`.
- [ ] `FinishRoll`: `Set Is Rolling false` → `Set Ground Friction 8` → `Set Braking Deceleration Walking 1800` → `Stop Movement Immediately` (velocity jadi 0 tepat saat roll selesai).
- [ ] Variabel `RollPlayRate` (float, default **1.0**) menggerakkan `InPlayRate` kedua montage **dan** pembagi `Time` timer (`ReturnValue ÷ RollPlayRate`).
- [ ] `BP_A_Locomotion` → `Root Motion Mode` = **Root Motion from Montages Only**.
- [ ] `BP_A_Locomotion` EventGraph: `Set Direction` → `Branch` (`Get Is Rolling` dari `Class 'BP P Mr Victim'`) → True → `Set Speed = 0.0` (animasi lari tidak ikut "menunggu" di bawah montage roll).
- [ ] Preview Blend Space tidak teleport saat control point digeser.
- [ ] `BS_Locomotion`: Direction −180…180 + Wrap Input ✓, Speed 0…600, 11 sample.
- [ ] `ABP_MrVictim`: 5 variabel, Blend Space Player → Slot → Output Pose.
- [ ] Mesh `BP_P_MrVictim` = Use Animation Blueprint → `ABP_MrVictim`.
- [ ] `IA_Walk`, `IA_Sprint`, `IA_Dodge`, `IA_Jump` terdaftar di `IMC_Default`.
- [ ] Hold = Sprint, Tap = Roll, threshold sama `0.2`.
- [ ] Speed **Walk 110** / Sprint Biasa 510 / Sprint Full 700 sesuai sample Blend Space (sample Walk 110, Run 510).
- [ ] Jarak kamera di area terbuka tetap sama saat idle, lari biasa, full sprint, dan setelah sprint.
- [ ] Walk: `Set Max Walk Speed` di `IA_Walk → Started` = **110** (sama dengan sample Walk).
- [ ] `IsWalking` blokir Sprint; `IsSprinting` izinkan Jump; `IsRolling` blokir Move.
- [ ] `AM_Roll` diputar via Slot dan `FinishRoll` mengembalikan `IsRolling=false`.
- [ ] `IA_Dodge` bercabang: `Velocity XY > 10` → `AM_Roll` (+ Launch 275); ≤ 10 → `AM_DodgeMenunduk` (tanpa launch).
- [ ] `AM_Roll`: `Enable Auto Blend Out` ✓, **Blend Out → Blend Time = 0.0**, `Rate Scale` 1.0, slot `DefaultSlot`.
- [ ] `AM_DodgeMenunduk` ada di folder animasi, slot `DefaultSlot`, `Enable Auto Blend Out` ✓.
- [ ] Landing recovery: `EventOnLanded` → `Set IsRecovering true` → `Stop Movement Immediately` → `AM_JumpEnd` → `Delay 2.0` → `Set IsRecovering false`; `IA_Move` & `IA_Jump` ter-gate `NOT IsRecovering`.
- [ ] Clamp diagonal bersyarat terpasang.
- [ ] Tidak ada `Event Tick` gameplay baru.
- [ ] PIE: Idle/Walk/Jog/Sprint/Jump/Roll berfungsi, `stat unit` < 33 ms.

---

## Catatan Perubahan

| Tanggal | Milestone | Perubahan |
|---|---|---|
| 2026-12-31 | 3 | Kamera memakai jarak SpringArm tetap pada branch `HP_MN_STA_Bleeding`. `OnRep_IsSprinting` memperbarui gerak dan play rate, sementara `Enable Camera Lag` dimatikan. |
| 2026-12-07 | 2 | Dokumen dibuat dengan desain locomotion Souls-like. |
| 2026-12-07 | 2 | **Ditulis ulang agar jelas:** tutorial dipisah menjadi **BAGIAN 1 (Langkah 1–12, ✅ KERJAKAN)**, INFO dipindah ke **BAGIAN 2**, troubleshooting ke **BAGIAN 3**, checklist ke **BAGIAN 4**. Ditambahkan legenda label dan peta jalan 12 langkah. |
| 2026-12-07 | 2 | **Langkah 1B ditambahkan & diterapkan via MCP:** animasi FIKIFOW punya root bone berjalan (Y 0→1287) dengan Enable Root Motion mati, menyebabkan teleport di preview Blend Space. Bulk set **Force Root Lock = True** pada 13 animasi + Loop True untuk Idle/Walk/Run, Loop False untuk Jump/Roll. |
| 2026-12-07 | 2 | **Langkah 5 diterapkan via MCP & didokumentasikan ulang:** di `BP_A_Locomotion` disambungkan `TryGetPawnOwner → Cast.Object → GetVelocity → VectorLengthXY → SetSpeed`, lalu `SetSpeed → SetDirection(0.0)`. Compile & save sukses. Dokumen diperjelas: pin Object wajib diisi (penyebab `ERROR!`) dan node yang dipakai `VectorLengthXY`, bukan `VSize 2D`. |
| 2026-12-08 | 2 | **Perjelas istilah "buat event":** ditambahkan glosarium `EnhancedInputAction <Nama>` + tabel pin `Started/Triggered/Completed`, Langkah 9–11 ditulis pin-demi-pin, troubleshooting node IA tidak muncul. |
| 2026-12-08 | 2 | **Langkah 9 diperbaiki via MCP:** `Set IsWalking` sebelumnya menyasar AnimBP (`/BP_A_Locomotion_C`) dan `Set Max Walk Speed` punya `self` kosong. Dibuat 3 variabel Bool di `BP_P_MrVictim`, node `Set IsWalking` diganti ke kategori `Locomotion`, ditambah `Get CharacterMovement → self`. Compile & save sukses. |
| 2026-12-08 | 2 | **Langkah 10 diperbaiki via MCP:** dihapus node `Set IsWalking` yatim (penyebab warning *pruned*), ditambahkan `Get IsWalking → NOT Boolean → Branch.Condition`, serta `Get CharacterMovement → self` pada node 600/400. Compile & save sukses. Dokumen Langkah 10 kini memuat langkah CharacterMovement & kondisi Branch. |
| 2026-12-08 | 2 | **Bug diperbaiki lewat MCP:** pin `IsRolling` pada node `Set IsRolling` di jalur `IA_Dodge` diubah `false` → `true` (`SetPinValue`), lalu `CompileBlueprint` + `SaveAsset` sukses. Ditambahkan baris status di Bagian B Langkah 11. |
| 2026-12-08 | 2 | **Langkah 11 poin 3 diperjelas setelah audit MCP:** flowchart `IA_Dodge` ditulis sesuai wiring nyata (`Branch` → **`else`** → roll), ditambahkan INFO dua cara setara (`else` vs `NOT` + `then`), peringatan `Set IsRolling` **harus `true`**, penjelasan `Time` timer = `ReturnValue` dari `Play Anim Montage`, dan 1 baris troubleshooting baru. |
| 2026-12-08 | 2 | **Langkah 11 poin 1 disesuaikan dengan UE 5.9 nyata:** Unreal menamai montage otomatis `<AnimName>_Montage` (jadi harus di-rename `AM_Roll` via **F2**), dan slot **sudah otomatis ada** sebagai track `DefaultGroup:DefaultSlot` — tidak ada field `Slot Name` yang perlu diisi. Ditambahkan cara menemukan slot di editor + syarat nama slot harus sama dengan node Slot di Anim Graph. |
| 2026-12-08 | 2 | **Langkah 11 poin 1 ditulis ulang untuk pemula:** ditambahkan lokasi persis `Anim_Player_Rolling` (`Content/3D_Animations/FIKIFOW_Souls_Locomotions/`), tabel pembeda **AnimSequence vs Anim Montage**, penjelasan kenapa Roll memakai Montage (bukan State Machine), urutan 9 sub-langkah pembuatan `AM_Roll` (klik kanan → Create → Create Anim Montage, Pick a Path, nama `AM_Roll`, set `Slot Name = DefaultSlot`, `Enable Auto Blend Out`), serta 5 baris troubleshooting montage. |
| 2026-12-08 | 2 | **Klarifikasi lokasi node di Langkah 10:** ditambahkan tabel pembagian "poin mana di node mana". Poin 1–5 di `EnhancedInputAction IA_Sprint`; poin 6 (clamp diagonal) dan 7 (gate `IsRolling`) di `EnhancedInputAction IA_Move`. Ditambahkan penjelasan kenapa gate tidak boleh di `IA_Sprint`. |
| 2026-12-08 | 2 | **Warna pin dijelaskan + Langkah 10 dilengkapi via MCP:** pin `ActionValue` merah di `IA_Sprint` ternyata wajar (`Value Type = Digital`, jadi bertipe Boolean). Ditambahkan tabel warna pin di glosarium. Gate yang belum ada dipasang: `IA_Move.Triggered → Branch(!IsRolling) → Add Movement Input` (Langkah 10 poin 7). Compile & save sukses. |
| 2026-12-08 | 2 | **Root motion diperbaiki lewat MCP (3 gejala sekaligus):** track `root` di 12 AnimSequence locomotion ditulis ulang jadi 0 di X/Y (perpindahan lama: run 1.287 cm, samping 853 cm, belakang 793 cm, walk 140 cm) sehingga badan tidak lagi keluar dari kapsul; `Anim_Player_Rolling` diberi root motion **0 → 300 cm (ease-out)** + `Enable Root Motion` ✓ supaya kapsul ikut bergerak dan kamera mengikuti. Semua aset disimpan. Dokumentasi ditambah bagian **🩹 Perbaikan Root Motion** + 3 baris troubleshooting + checklist DoD. |
| 2026-12-08 | 2 | **Clamp diagonal dipasang via MCP & dokumentasi diperjelas:** `VSize 2D` tidak ada di proyek. Dipakai `Vector2DLength → Min(Float, B=1.0) → SafeDivide → Multiply(ActionValue, faktor) → Break Vector 2D`. Input analog gamepad tetap dipertahankan. |

| 2026-12-08 | 2 | **Perbaikan Root Motion 2 via MCP:** (a) lari tersendat saat WASD saja karena Speed dasar 400 berada di tengah sample Walk 300 / Run 600 → 9 sample Run di `BP_A_BS_Locomotion` dipindah ke **510** (kecepatan alami animasi ±508 cm/s), dua `Set Max Walk Speed` 400 → **510**, default `Max Walk Speed` 300 → **510**. (b) Roll tidak pernah memakai root motion karena bone root skeleton = `SKM_Manny_Simple` (bukan `root`) → `Anim_Player_Rolling` dibuat **in-place total**, dorongan dipindah ke `Launch Character` (forward × 205) dengan `Ground Friction`/`Braking Deceleration` 0 selama roll dan dikembalikan di `FinishRoll`. Compile `BS_UP_TO_DATE`, uji PIE: velocity 205 bertahan, kapsul bergerak 205 cm/detik. |
| 2026-12-08 | 2 | **Perbaikan 3 via MCP — walk pelan & dua tipe dodge:** (a) `Anim_Player_Cowok_Jalan_Ke_Depan` panjangnya **1,333 s** dengan perpindahan 140 cm → kecepatan alami **105 cm/s**, jadi sample Walk di `BP_A_BS_Locomotion` dan `Set Max Walk Speed` pada `IA_Walk → Started` diturunkan **300 → 110** (kaki tidak selip, jalan terasa santai). (b) Dibuat `AM_DodgeMenunduk` dari `Anim_Player_DodgeMenunduk_WhileNotMoving` (0,6 s, slot `DefaultSlot`, auto blend out). Jalur `IA_Dodge` diberi Branch baru `Velocity XY > 10`: **bergerak → `AM_Roll`** (friksi 0 + `Launch Character` forward × 205 seperti sebelumnya), **diam → `AM_DodgeMenunduk`** (montage + timer `FinishRoll`, tanpa launch). Node baru: `GetVelocity`, `VectorLengthXY`, `Greater(>)`, `PlayAnimMontage` (dodge), `SetTimerByFunctionName` (dodge). Compile `BS_UP_TO_DATE`, semua aset disimpan. |
| 2026-12-08 | 2 | **Perbaikan Blend Out AM_Roll via MCP:** inspeksi menunjukkan `AM_Roll` punya 1 section `Default` (0 → 1,4667 s) yang sama panjang seluruh `Anim_Player_Rolling` (1,4667 s) — slide bukan section terpisah, melainkan pose tail roll. Penyebab overlap: blend-out `AlphaBlendArgs` pada `AM_Roll` bernilai `blend_time = 0,25 s` (HermiteCubic), sehingga pose tail masih ter-blend ke idle/standing ~0,25 s setelah montage selesai (padahal karakter sudah keluar dari state roll). Diperbaiki: property `blend_out` (AlphaBlend) `blend_time` di-set **0** lewat `get_editor_property('blend_out')` → `set_editor_property('blend_time', 0.0)` → `set_editor_property('blend_out', ...)`, lalu `EditorAssetLibrary.save_asset('/Game/3D_Animations/FIKIFOW_Souls_Locomotions/AM_Roll')`. Verifikasi ulang: `blend_time = 0,0`, `get_blend_out_args().blend_time = 0,0`; slot track `DefaultGroup:DefaultSlot` tidak punya blend-out property tersendiri. |

| 2026-12-08 | 2 | **Landing recovery 2 detik via MCP:** rantai `EventOnLanded` dilengkapi — `Set IsJumping(false)` → `Set IsRecovering(true)` → `Stop Movement Immediately` (self ← `Get Character Movement`) → `AM_JumpEnd` → `Delay 2.0` → `Set IsRecovering(false)`. `IA_Move` dan `IA_Jump` di-gate dengan Branch `NOT IsRecovering` agar tidak gliding dan tidak bisa spam lompat. Compile & save sukses, terverifikasi via MCP. Dokumentasi: Langkah 11 poin 5, 2 troubleshooting, 1 checklist. |

| 2026-12-08 | 2 | **Sprint Biasa vs Sprint Full diperjelas via MCP:** node Sprint Full `600 → 700` (Sprint Biasa tetap 510 di kecepatan alami animasi Run ±508 cm/s, jadi beda ±37% dan terasa). Kamera mundur sinematik: `SetIsSprinting.then → Set Target Arm Length` **450** (Triggered) / **320** (Completed), `self` ← `Get SpringArm`. Compile & save sukses, terverifikasi via MCP. Dokumentasi: nilai Langkah 9–10 disamakan dengan proyek (Walk 110 / Biasa 510 / Full 700), poin 5b kamera, **Panduan ubah kecepatan**, checklist. Catatan: cadence animasi Sprint Full masih rate 1.0 (sedikit skate, tertolong kamera mundur); cara PlayRate pin didokumentasikan sebagai opsi. |

| 2026-12-08 | 2 | **Kamera Sprint Full dibuat halus (interpolasi) via MCP:** node `Set Target Arm Length` langsung dihapus. Ditambahkan variabel `ArmLengthCurrent`/`ArmLengthTarget`, fungsi `UpdateArmLength` (`FInterpTo` DeltaTime 0.05 / InterpSpeed 10 → `SetArmLengthCurrent` → `SetTargetArmLength`; `NearlyEqual` ErrorTolerance 1.0 → `Clear Timer`), timer looping 0.05s dari jalur Sprint (target 450/320), dan inisialisasi 320 di BeginPlay. Tanpa `Event Tick`. Compile & save sukses, terverifikasi via MCP. Dokumentasi poin 5b ditulis ulang. |

| 2026-12-08 | 2 | **Base arm length disamakan ke 200 via MCP:** komponen SpringArm sudah 200, tapi inisialisasi BeginPlay masih hardcode 320 (menimpa komponen saat pertama play). Ketiga node BeginPlay `320 → 200`; `InterpSpeed` 10 → 15 agar target 450 lebih cepat tercapai saat Space ditahan (ingat: ketuk Space <0,2s tidak memicu Hold, jadi kamera tidak naik — harus ditahan). Compile & save sukses. Dokumentasi poin 5b, tabel panduan, checklist disamakan. |

| 2026-12-08 | 2 | **Base arm length satu sumber via MCP:** nilai 200 tidak lagi diketik di banyak node. BeginPlay kini membaca `GetTargetArmLength` dari komponen SpringArm sekali ke variabel `BaseArmLength`, lalu `SetArmLengthCurrent`/`SetArmLengthTarget`/`SetTargetArmLength` (inisialisasi) dan target jalur `Completed` semuanya membaca `Get BaseArmLength`. Mengubah base cukup di Details komponen. Compile & save sukses, terverifikasi via MCP. Dokumentasi poin 5b–d, tabel panduan, checklist disamakan. |

| 2026-12-08 | 2 | **Bug "jalan sendiri setelah roll" diperbaiki via MCP:** penyebabnya sisa kecepatan `Launch Character` setelah `FinishRoll` (AnimBP memilih animasi dari kecepatan, jadi sisa velocity = terlihat jalan/sprint tanpa tombol). Dihapus timer `StopRollSlide` (dulu mengembalikan friksi 0,35 s sebelum roll selesai → roll berhenti di tengah animasi) beserta node matematikanya, lalu `Launch Character.then` disambungkan langsung ke timer `FinishRoll`. `FinishRoll` ditutup **`Stop Movement Immediately`** (self ← `Get Character Movement`) setelah friksi 8 / braking 1800. Compile & save sukses. Sampling PIE dua skenario: lepas WASD di tengah roll → velocity 287 → **0** tepat di akhir roll (jarak berhenti, animSpeed 0); WASD ditahan → 0 → 450 dalam ±0,35 s. Dokumentasi: alur `IA_Dodge` + `FinishRoll`, catatan timer, troubleshooting, checklist, angka launch 205 → 275 (sesuai aset). |

| 2026-12-08 | 2 | **Akar bug ditemukan: PlayRate vs panjang aset.** `ReturnValue` dari `Play Anim Montage` = panjang **aset** (1,4667 dtk), bukan durasi setelah `InPlayRate`. Dengan `InPlayRate` 1,5 animasi selesai 0,98 dtk tapi lock roll tetap 1,47 dtk → 0,49 dtk terakhir karakter meluncur dengan animasi lari setelah montage habis (terlihat "jalan sendiri" walau WASD dilepas). Perbaikan via MCP: variabel float **`RollPlayRate`** (kategori `Locomotion`, CDO default **1.0**) → `Get RollPlayRate` disambungkan ke `InPlayRate` kedua `Play Anim Montage`, dan node **Divide** (`ReturnValue ÷ RollPlayRate`) → `Time` kedua timer `FinishRoll`. Uji PIE: rate 1.0 lock ±1,45 dtk; rate 1.5 lock ±0,95 dtk (sama dengan durasi animasi), velocity 0 tepat di akhir. Compile & save sukses. |

| 2026-12-08 | 2 | **Sisa "dua langkah" setelah roll diperbaiki via MCP:** `AM_Roll` punya `blend_out` **BlendTime = 0.25** (HermiteCubic). Setelah montage habis, pose roll masih dicampur ke pose locomotion 0,25 dtk; frame pertama campuran memakai pose lari karena `Speed` baru 0 sesudah roll selesai → terlihat 1–2 langkah walau kapsul diam. Diperbaiki: `blend_out.blend_time` di-set **0.0** lalu `save_asset(..., only_if_is_dirty=False)` sukses (terverifikasi `BlendTime=0.000000`). Dokumentasi: peringatan di Langkah 11 poin 1, troubleshooting, checklist. |

| 2026-12-08 | 2 | **Sisa "dua langkah" tuntas — akar sebenarnya di AnimBP.** Pengukuran PIE resolusi 0,02 dtk menunjukkan `Speed` AnimBP masih **283** pada frame roll berakhir (dihitung dari `Get Velocity` = dorongan `Launch Character`), lalu jatuh ke 0 satu frame kemudian; blend space di bawah montage sepanjang roll sedang memutar **siklus lari**, sehingga saat montage lepas pose lari tampil 1–2 frame (tulang kaki bergerak 45 & 42 unit, lalu 0). Perbaikan via MCP di `BP_A_Locomotion` EventGraph: rantai sekarang `Cast → Set Speed → Set Direction → Branch` dengan kondisi `Get Is Rolling` (**`Class 'BP PMrVictim'`**, `self` ← pin `As BP P Mr Victim`) → True → `Set Speed = 0.0`. Tidak ada perubahan di `BP_P_MrVictim` dan tidak ada `Event Tick`. Verifikasi PIE: jalan/sprint `Speed` = velocity (450); selama roll `Speed` = **0**; roll dengan W ditahan → setelah roll naik 0 → 351 dan kaki hanya 1 frame peralihan pose. Compile & `save_asset` sukses. Dokumentasi: Langkah 5 poin 9–10 + rangkuman kabel + kotak ⚠️, troubleshooting, checklist. |

### Langkah berikutnya (Milestone 3)

1. `BPAC_Stamina` — stamina untuk Sprint, Roll, dan serangan.
2. `BPAC_Health` + `BPI_Damageable`.
3. Event Dispatcher `OnStaminaChanged` / `OnHealthChanged` ke UI (tanpa polling).
4. `DA_PlayerStats` untuk HP, stamina cost, dan kecepatan (keluar dari hardcode).

---

# Sprint PlayRate Blend Space (2026-12-12)

## Konsep Dasar

PlayRate blend space = pengali kecepatan pemutaran animasi locomotion di dalam
`Locomotion_BP_A_BS`. Saat **full sprint** (Space ditahan) animasi diputar lebih cepat
(**1.2**) supaya kaki tidak "skate" di kecepatan 700. Saat sprint biasa / berjalan / diam
dipakai **1.0**. Kedua angka disimpan sebagai variabel supaya mudah di-tuning.

## Nilai yang Mudah Diatur

Semua di `MrVictim_BP_C` → **My Blueprint → Variables** (kategori `Locomotion`):

| Variabel | Default | Fungsi |
|---|---|---|
| `LocomotionPlayRate_Normal` | **1.0** | PlayRate untuk sprint biasa / walk / idle |
| `LocomotionPlayRate_FullSprint` | **1.2** | PlayRate saat Space ditahan (full sprint) |
| `LocomotionPlayRate` | 1.0 | Nilai aktif yang dibaca AnimBP (jangan diubah manual) |

Mau animasi full sprint lebih cepat? Cukup ubah default `LocomotionPlayRate_FullSprint`
(mis. 1.3). Mau sprint biasa juga lebih cepat? Ubah `LocomotionPlayRate_Normal`.

## Alur Logika

```
IA_Sprint Triggered -> Branch -> MaxWalkSpeed 700 -> IsSprinting=true
                                -> LocomotionPlayRate = LocomotionPlayRate_FullSprint
IA_Sprint Completed -> MaxWalkSpeed 450 -> IsSprinting=false
                                -> LocomotionPlayRate = LocomotionPlayRate_Normal

Locomotion_BP_A (EventGraph, BlueprintUpdateAnimation)
   Cast MrVictim_BP_C -> Set PlayRate = LocomotionPlayRate

Locomotion_BP_A (AnimGraph)
   BlendSpacePlayer.PlayRate  <- Get PlayRate
```

## Langkah Praktis

1. Buka `MrVictim_BP_C` → tambahkan 3 variabel float di atas.
2. Di `IA_Sprint` **Triggered** (setelah `MaxWalkSpeed 700` + `Set IsSprinting true`),
   tambahkan `Set LocomotionPlayRate` dengan nilai dari `Get LocomotionPlayRate_FullSprint`.
3. Di `IA_Sprint` **Completed** (setelah `MaxWalkSpeed 450` + `Set IsSprinting false`),
   tambahkan `Set LocomotionPlayRate` dengan nilai dari `Get LocomotionPlayRate_Normal`.
4. Buka `Locomotion_BP_A` → tambah variabel float `PlayRate` (default 1.0).
5. Di **EventGraph**, sisipkan `Set PlayRate` di rantai setelah cast, dengan nilai
   `Get LocomotionPlayRate` dari hasil cast.
6. Di **AnimGraph**, klik node blend space → **Details → Show Pin for Properties →
   centang `PlayRate`** → sambungkan `Get PlayRate` ke pin `PlayRate`.

## Catatan Performa Low-Spec

- Tidak ada Tick baru: nilai diubah hanya saat event input Sprint berubah (press/release).
- AnimBP membaca satu float dari cast yang memang sudah ada tiap update.
- Tidak ada property binding, tidak ada material baru.

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Animasi tidak berubah cepat saat sprint | Pin `PlayRate` BS belum diaktifkan / belum tersambung | Details node BS → centang `PlayRate`, sambungkan `Get PlayRate` |
| PlayRate menjadi 0 (animasi beku) | Default variabel `PlayRate`/`LocomotionPlayRate` = 0 | Set default 1.0 di ketiga variabel |
| Idle ikut cepat saat menahan Space | Kondisi hanya `IsSprinting` | Tambahkan syarat kecepatan > ambang sebelum set 1.2 |
| Walk sambil menahan Space jadi cepat | `IsSprinting` tetap true saat walk | Matikan `IsSprinting` saat `IA_Walk` Started, atau gate dengan `IsWalking` |
| Compile error "Target must have a connection" | Getter `LocomotionPlayRate` tidak disambung ke output cast | Sambungkan `As Mr Victim BP C` → `self` getter |

## Checklist Definition of Done

- [x] 3 variabel playrate di `MrVictim_BP_C` dengan nama jelas.
- [x] `IA_Sprint` Triggered/Completed mengubah `LocomotionPlayRate`.
- [x] Pin `PlayRate` blend space tersambung ke `Get PlayRate` AnimBP.
- [x] PIE terverifikasi: sprint = 1.2 (char & anim), lepas = 1.0.
- [x] Compile bersih untuk `MrVictim_BP_C` dan `Locomotion_BP_A`.
