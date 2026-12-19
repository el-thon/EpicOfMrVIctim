# Panduan Rename & Pemetaan Animasi Locomotion (UE 5.9)

Dokumen ini berisi pemetaan titik koordinat pada **Blend Space 2D** beserta terjemahan nama file ke Bahasa Indonesia (menggunakan format tanpa spasi/`_` agar aman dan rapi saat di-import ke Unreal Engine 5.9).

----

## 1. Kategori Idle (Baris Speed = `0`)
Semua titik pada baris `Speed = 0` (dari sudut `-180°` hingga `+180°`) menggunakan satu animasi yang sama:

* **`Idle`** (`M_Neutral_Stand_Idle_Loop.FBX`)
  * **Rename Bahasa Indonesia:** `Anim_Player_Cowok_Idle.FBX`

---

## 2. Kategori Walk / Jalan (Baris Speed = `300`)

| Sudut (Direction) | Nama di Diagram | Kode File Asli | Rename Bahasa Indonesia |
| :--- | :--- | :--- | :--- |
| **`0°`** | `Walk_F` | `M_Neutral_Walk_Loop_F.FBX` | `Anim_Player_Cowok_Jalan_Ke_Depan.FBX` |
| **`+45°`** | `Walk_FR` | `M_Neutral_Walk_Loop_FR.FBX` | `Anim_Player_Cowok_Jalan_Ke_Depan_Miring_Kanan.FBX` |
| **`-45°`** | `Walk_FL` | `M_Neutral_Walk_Loop_FL.FBX` | `Anim_Player_Cowok_Jalan_Ke_Depan_Miring_Kiri.FBX` |
| **`+90°`** | `Walk_RR` *(Strafe R)* | `M_Neutral_Walk_Loop_RR.FBX` | `Anim_Player_Cowok_Jalan_Samping_Kanan.FBX` |
| **`-90°`** | `Walk_LL` *(Strafe L)* | `M_Neutral_Walk_Loop_LL.FBX` | `Anim_Player_Cowok_Jalan_Samping_Kiri.FBX` |
| **`+135°`** | `Walk_BR` | `M_Neutral_Walk_Loop_BR.FBX` | `Anim_Player_Cowok_Jalan_Ke_Belakang_Miring_Kanan.FBX` |
| **`-135°`** | `Walk_BL` | `M_Neutral_Walk_Loop_BL.FBX` | `Anim_Player_Cowok_Jalan_Ke_Belakang_Miring_Kiri.FBX` |
| **`-180°` & `+180°`** | `Walk_B` | `M_Neutral_Walk_Loop_B.FBX` | `Anim_Player_Cowok_Jalan_Ke_Belakang.FBX` |

---

## 3. Kategori Run / Lari (Baris Speed = `600`)

| Sudut (Direction) | Nama di Diagram | Kode File Asli | Rename Bahasa Indonesia |
| :--- | :--- | :--- | :--- |
| **`0°`** | `Run_F` | `M_Neutral_Run_Loop_F.FBX` | `Anim_Player_Cowok_Lari_Ke_Depan.FBX` |
| **`+45°`** | `Run_FR` | `M_Neutral_Run_Loop_FR.FBX` | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kanan.FBX` |
| **`-45°`** | `Run_FL` | `M_Neutral_Run_Loop_FL.FBX` | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kiri.FBX` |
| **`+90°`** | `Run_RR` *(Strafe R)* | `M_Neutral_Run_Loop_RR.FBX` | `Anim_Player_Cowok_Lari_Samping_Kanan.FBX` |
| **`-90°`** | `Run_LL` *(Strafe L)* | `M_Neutral_Run_Loop_LL.FBX` | `Anim_Player_Cowok_Lari_Samping_Kiri.FBX` |
| **`+135°`** | `Run_BR` | `M_Neutral_Run_Loop_BR.FBX` | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kanan.FBX` |
| **`-135°`** | `Run_BL` | `M_Neutral_Run_Loop_BL.FBX` | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kiri.FBX` |
| **`-180°` & `+180°`** | `Run_B` | `M_Neutral_Run_Loop_B.FBX` | `Anim_Player_Cowok_Lari_Ke_Belakang.FBX` |

---

## 4. Kategori Locomotion Tambahan (Di Luar Blend Space 2D)
Animasi berikut dipasang pada **State Machine** di *Animation Blueprint* (bukan di dalam grid Blend Space):

* **Lompat (Jump Start):** `Anim_Player_Cowok_Lompat.FBX`
* **Melayang (Jump Loop / Fall):** `Anim_Player_Cowok_Melayang.FBX`
* **Mendarat (Landing):** `Anim_Player_Cowok_Landing.FBX`
* **Berguling (Rolling / Dodge):** `Anim_Player_Cowok_Rolling.FBX` *(diputar via Anim Montage saat tombol Dodge ditekan)*
* **Dodge Menunduk (diam):** `Anim_Player_DodgeMenunduk_WhileNotMoving` *(diputar via `AM_DodgeMenunduk` — hanya saat tombol Dodge ditekan ketika karakter diam)*

---

## 5. Pengaturan Sumbu Blend Space 2D (UE 5.9)
* **Horizontal Axis (`Direction`):**
  * Minimum Axis Value: `-180.0`
  * Maximum Axis Value: `180.0`
  * Grid Divisions: `8`
  * **Wrap Input:** **Centang (`True`)** *(wajib agar transisi dari `-180°` ke `+180°` mulus)*
* **Vertical Axis (`Speed`):**
  * Minimum Axis Value: `0.0`
  * Maximum Axis Value: `600.0`
  * Grid Divisions: `2`

> ℹ️ **Nilai sampel yang dipakai proyek sekarang:** Idle `0`, Walk **`110`**, Run **`510`**.
> Angka ini = kecepatan alami animasinya (Walk 140 cm ÷ 1,333 s, Run 1.287 cm ÷ 2,53 s), supaya
> kaki tidak selip saat karakter bergerak.