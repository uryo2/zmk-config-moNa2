# moNa2 KiCad PCB データ & 発注ガイド

リポジトリ内の公式3Dモデル（`model/case/topplate-2.3mf`, `model/case/case-2.3mf`）および ZMK ファームウェア定義（`config/boards/shields/moNa2/`）に準拠した、**左右別基板（`moNa2_L` / `moNa2_R`）** の KiCad 7 設計データおよび JLCPCB 向けガーバーデータです。

---

## 1. ディレクトリ構成

| パス | 内容 |
| --- | --- |
| `pcb/moNa2_L/moNa2_L.kicad_pro` | 左手基板 KiCad プロジェクト |
| `pcb/moNa2_L/moNa2_L.kicad_sch` | 左手基板 回路図（22キー + EC11ロータリーエンコーダ） |
| `pcb/moNa2_L/moNa2_L.kicad_pcb` | 左手基板 PCBレイアウト（2層配線済み・未配線0） |
| `pcb/moNa2_L/moNa2_L_gerber.zip` | **左手基板 JLCPCB 発注用ガーバー/ドリル ZIP** |
| `pcb/moNa2_R/moNa2_R.kicad_pro` | 右手基板 KiCad プロジェクト |
| `pcb/moNa2_R/moNa2_R.kicad_sch` | 右手基板 回路図（20キー + PMW3610 7ピン L字コンスルー） |
| `pcb/moNa2_R/moNa2_R.kicad_pcb` | 右手基板 PCBレイアウト（2層配線済み・未配線0） |
| `pcb/moNa2_R/moNa2_R_gerber.zip` | **右手基板 JLCPCB 発注用ガーバー/ドリル ZIP** |

---

## 2. 基板仕様

- **層数**: 2層基板（`F.Cu` / `B.Cu`）
- **外形寸法**: 約 114.1mm × 87.8mm（`topplate-2.3mf` 外形からケース収容用に 0.25mm 内側オフセット、XIAO 搭載部を基板延長済み）
- **キーピッチ**: 17.05mm 狭ピッチ（42キー：左 22 / 右 20）
- **キースイッチ**: Kailh Choc v1 / Choc v2 (Lofree) 両対応ホットスワップソケット
  - 同一スイッチ位置に Choc v1 用（上側）と Choc v2/Lofree 用（下側・180°反転）のソケットパッドを併設し、基板内で電気接続済みです。使用するスイッチに合わせて片方のソケットのみはんだ付けしてください。
- **MCU**: Seeed Studio XIAO nRF52840 × 2（裏面 `BAT+`/`BAT-`・`NFC1`/`NFC2` 接続用に roBa 式の大きな `Edge.Cuts` 開口窓＋フチ配置スルーホールを装備し、裏からハンダごてを当てて直接接続可能）
- **トラックボール接続 (`J_TB`)**: 右手 `SW20` 左側に **トッププレート外側へ突き出す専用タブ（幅 3.25mm）** を設け、そこに **7ピン L字コンスルー（2.54mmピッチ・縦向き、Pin 1 四角パッドが上側）** を配置（トッププレート非干渉、`torabo-spacer.stl` 固定穴に整列）
- **M2 ネジ穴**: 左右各 5箇所（Ø2.3mm NPTH、`case-2.3mf` ボス位置一致）
- **電源スイッチ**: 左右のケース側壁ポケット（`Y = -9.5mm` 付近）に揃えて配置

---

## 3. ピンアサイン（ZMK 定義 / roBa・COROPIT 互換 7ピン L字コンスルー準拠）

### 共通（Row / 電源）
| 信号 | XIAO ピン | nRF52840 | 用途 |
| --- | --- | --- | --- |
| `ROW0` | D1 | P0.03 | マトリクス Row 0（ダイオード K 側） |
| `ROW1` | D2 | P0.28 | マトリクス Row 1 |
| `ROW2` | D3 | P0.29 | マトリクス Row 2 |
| `ROW3` | D6 | P1.11 | マトリクス Row 3 |
| `BAT_P` | 裏面 `BAT+` | - | 電源スイッチ `SW_PWR` 経由でバッテリー `+` |
| `GND` | `GND` / 裏面 `BAT-` | - | バッテリー `-` / 共通 GND |

### 左手 (`moNa2_L`)
| 信号 | XIAO ピン | nRF52840 | 用途 |
| --- | --- | --- | --- |
| `COL0`〜`COL3` | D10, D9, D8, D7 | P1.15〜P1.12 | マトリクス Col 0〜3 |
| `COL4` | 裏面 `NFC2` | P0.10 | マトリクス Col 4 |
| `COL5` | 裏面 `NFC1` | P0.09 | マトリクス Col 5 |
| `ENC_A` / `ENC_B` | D5 / D0 | P0.05 / P0.02 | EC11 エンコーダ A/B（C は GND） |

### 右手 (`moNa2_R`)
| 信号 | XIAO ピン | nRF52840 | 用途 |
| --- | --- | --- | --- |
| `COL0`〜`COL3` | D10, D9, D8, D7 | P1.15〜P1.12 | マトリクス Col 6〜9 (`col-offset = 6`) |
| `COL4` | 裏面 `NFC2` | P0.10 | マトリクス Col 10 |
| `J_TB` Pin 1 (`SCLK`, 四角・上) | D5 | P0.05 | PMW3610 SPI SCLK |
| `J_TB` Pin 2 (`NCS`) | 裏面 `NFC1` | P0.09 | PMW3610 SPI CS |
| `J_TB` Pin 3 (`GND`) | `GND` | - | PMW3610 GND |
| `J_TB` Pin 4 (`3V3`) | `3V3` | - | PMW3610 電源 3.3V |
| `J_TB` Pin 5 (`NC`) | NC | - | 未接続（roBa / PMW3610 互換） |
| `J_TB` Pin 6 (`SDIO`) | D4 | P0.04 | PMW3610 3線SPI SDIO (MOSI/MISO) |
| `J_TB` Pin 7 (`MOT`, 下) | D0 | P0.02 | PMW3610 MOTION (IRQ) |

---

## 4. 必要部品リスト（BOM・両手分）

| 部品 | 数量 | 備考 |
| --- | --- | --- |
| Seeed Studio XIAO nRF52840 | 2 | BLE 対応版 |
| Kailh ホットスワップソケット (Choc v1 または Choc v2 用) | 42 | 17mm 狭ピッチ |
| ダイオード `1N4148W` (SOD-123) | 42 | 裏面 (`B.Cu`) 実装、カソード帯をシルク印に合わせる |
| ロープロファイル ロータリーエンコーダ `EC11` | 1 | 左手 `ENC1` |
| PMW3610 トラックボール読み取り基板 + 7ピン L字コンスルー | 1 | 右手 `J_TB`（2.54mm 7P 縦向き・左向き差し込み） |
| スライドスイッチ `MSK12C02` (1P2T 横向き SMD) | 2 | 電源スイッチ `SW_PWR`（裏面 `B.Cu` 実装・位置決め穴付き） |
| バッテリーコネクタ `S2B-PH-SM4-TB` (JST PH 2pin SMD 横向き) | 2 | `J_BAT`（XIAO 真裏・ケース底面専用ポケットに収容） |
| LiPo バッテリー (3.7V, 保護回路付き) | 2 | ケース底面ポケット（約 70×25mm）に収まる薄型品 |
| M2 ネジ / スペーサー | 10 | ケース固定用 |

---

## 5. JLCPCB への発注手順

1. [JLCPCB](https://jlcpcb.com/) の「Order Now」を開く。
2. `pcb/moNa2_L/moNa2_L_gerber.zip` をアップロードし、ガーバービューアで外形・穴・シルクを確認する。
3. 推奨パラメータ（基本デフォルトでOK）:
   - **Base Material**: FR-4
   - **Layers**: 2
   - **PCB Thickness**: `1.6 mm`
   - **Surface Finish**: `HASL (with lead)` または `LeadFree HASL`（こだわりがあれば `ENIG`）
   - **PCB Color**: お好みの色（黒・白・緑など）
   - **PCB Qty**: `5`（最小ロット）
4. カートに追加し、同様に `pcb/moNa2_R/moNa2_R_gerber.zip` もアップロードしてカートに追加する。

> [!NOTE]
> 発注前にご自身の環境の KiCad（7 / 8）で `moNa2_L.kicad_pcb` および `moNa2_R.kicad_pcb` を開き、**デザインルールチェック（DRC）** と **使用する PMW3610 モジュール基板のピン配列・ケースとの干渉** を最終確認してから発注することをおすすめします。
