# パラメータと変数の一覧

[![効用モデル](https://img.shields.io/badge/%F0%9F%93%90%20%E5%8A%B9%E7%94%A8%E3%83%A2%E3%83%87%E3%83%AB-utility__model.md-1F365C?style=for-the-badge&logoColor=white)](utility_model.md)
[![パラメータ](https://img.shields.io/badge/%F0%9F%93%8B%20%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF-parameters.md-1E6B52?style=for-the-badge&logoColor=white)](parameters.md)
[![モデル](https://img.shields.io/badge/%E2%9A%99%EF%B8%8F%20%E3%83%A2%E3%83%87%E3%83%AB-EkiHome__min.model-C0392B?style=for-the-badge&logoColor=white)](EkiHome_min.model)
[![ホーム](https://img.shields.io/badge/%F0%9F%8F%A0%20%E3%83%9B%E3%83%BC%E3%83%A0-README.md-6B7280?style=for-the-badge&logoColor=white)](README.md)
[![参考文献](https://img.shields.io/badge/%F0%9F%93%9A%20%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE-references.md-7C3AED?style=for-the-badge&logoColor=white)](references.md)

---

`EkiHome_min.model`（artisoc 4.2.1）の全パラメータ・全変数を、簡単な日本語でまとめました。

---

## 1. パラメータ（パネルで動かせる 7 つ）

| パネル名 | 変数 | 意味 | 既定値 | 範囲 | 実験で振る |
|---|---|---|---|---|---|
| `beta_T` | `Universe.beta_T` | 待ち時間の重み | **1.0** | 1 固定 | ✗ |
| `beta_S` | `Universe.beta_S` | 社会習慣の重み | 0.1 | **0 / 0.1 / 1 / 2 / 3** | **✓** |
| `beta_H` | `Universe.beta_H` | 習慣の重み（平均） | 0.0 | **0 / 0.1 / 1 / 2 / 3** | **✓** |
| `ノイズ` | `Universe.lam` | 気まぐれの度合い | 0.4 | 0.1 〜 1 | ✗（固定） |
| `乗客数` | `Universe.HitoNum2` | 旅客の総数 | 70 | 10 〜 200 | ✗（固定） |
| `初期の右立ち人数` | `Universe.initRight` | 開始時に右に立っている人数 | 0 | 0 〜 18 | ✓（実験 D） |
| `初期の左立ち人数` | `Universe.initLeft` | 開始時に左に立っている人数 | 0 | 0 〜 18 | ✓（実験 D） |

**`beta_T` を動かすのは、ノイズを動かすのと同じ意味になります**（比しか効かないため）。実験では 1 のままにしてください。

---

## 2. 集計用の変数（自動で計算される）

### 2.1 人数のカウント

| 変数 | 意味 | 更新する場所 |
|---|---|---|
| `nStandConv` | エスカレーター上で**右**に立っている人数 | `count_state()` |
| `nStandDev` | エスカレーター上で**左**に立っている人数 | `count_state()` |
| `nWaitConv` | **右**の列に並んでいる人数 | `count_state()` |
| `nWaitDev` | **左**の列に並んでいる人数 | `count_state()` |

### 2.2 累計

| 変数 | 意味 |
|---|---|
| `nBorn` | これまでに作った旅客の数 |
| `nBoarded` | これまでに乗車した人数 |
| `n_decide` | 意思決定した人数（1 人 1 回） |
| `n_switch` | **左を選んだ**人数 |

### 2.3 記録・割合

| 変数 | 意味 | 単位 |
|---|---|---|
| `conv_max` | **右**の列の最大人数 | 人 |
| `dev_max` | **左**の列の最大人数 | 人 |
| `shareDev` | 今この瞬間の左の割合（＝逸脱率 $p$） | % |
| `shareDevMax` | 左の割合の最大値（乗客 5 人以上のときだけ記録） | % |
| `shareDecide` | 累積の採用率（`n_switch / n_decide`） | % |
| `seed0` | 実行開始時の乱数シード（再現用） | — |

> **注意：** `conv_max` / `dev_max` は「実際に列を作った人の最大数」です。列が空の車道に 1 人だけ来た場合は、並ばずにそのまま乗るので数えられません（`dev_max = 0` になりえます）。

---

## 3. エージェントの変数

### 3.1 旅客（`Universe.platform.旅客`）

| 変数 | 型 | 意味 |
|---|---|---|
| `seq` | Integer | 生成順の番号（列の順番を決める） |
| `beta_H_i` | Double | **この人の習慣の強さ $H_i$**。生成時に 1 回だけ抽選 |
| `lane` | Integer | 選んだ車道。**1 = 右（慣行側）、0 = 左（逸脱側）** |
| `decided` | Boolean | もう意思決定したか（1 回きり） |
| `queued` | Boolean | もう列に並んだか |

**`beta_H_i` の作り方：**

```artisoc
one.beta_H_i = Universe.beta_H * (0.5 + Rnd())
```

$\beta_H$ の **0.5 倍〜1.5 倍**に一様に散らばります（平均は $\beta_H$、変動係数 29%）。

**標準の変数**（artisoc が自動で持つ）：`ID`、`X`、`Y`、`Layer`、`Direction`

### 3.2 乗客（`Universe.escalator.乗客`）

| 変数 | 意味 |
|---|---|
| `X` | **車道**。0 = 左（逸脱側）、1 = 右（慣行側） |
| `Y` | **段**。0 が乗り口、19 が最上段 |
| `ID`, `Layer`, `Direction` | 標準の変数 |

**`X` と `Y` だけで状態が分かります。** 上る動きは `set_escalator()` が全員の `Y` を +1 します。

---

## 4. 空間

| 空間 | 大きさ | 境界 | 使い方 |
|---|---|---|---|
| `platform` | **60 × 7** | `!Loop`（端で止まる） | 旅客が X=0 から X=55 へ歩く |
| `escalator` | **2 × 20** | `Loop` | X が車道、Y が段 |

**通路の位置：**

| 車道 | 待機列の行 |
|---|---|
| 右（慣行側） | `Y = 5` |
| 左（逸脱側） | `Y = 1` |

---

## 5. 固定の定数（コードに直接書いてある）

| 項目 | 値 | 場所 |
|---|---|---|
| 1 段進む間隔 | **8 ステップ** | `If (GetCountStep() mod 8) == 0 Then` |
| 旅客の生成間隔 | **3 ステップに 1 人** | `If (GetCountStep() mod 3) == 0 Then` |
| 意思決定の位置 | **X = 30** | `If My.decided == False And 30 <= My.X Then` |
| 列に着く位置 | **X = 55** | `If My.X < 55 Then` |
| 列の上限 | **40 人**（X = 15 まで） | `If ahead < 40 Then` |
| 乗車できる条件 | 同じ車道の **Y = 0 と Y = 1 が両方空いている** | `If one.Y <= 1 Then` |
| 乗客が消える条件 | **Y ≥ 20** | `If GetHeightSpace(...) <= My.Y Then` |
| 初期立ち人数の上限 | **18 人** | `If 18 < Universe.initRight Then` |
| 暴走よけ | **20000 ステップ**で強制終了 | `If 20000 < GetCountStep() Then` |
| 1 ステップの時間 | **0.1 秒** | `GetCountStep() * 0.1` |

**ここから決まる時間：**

| 項目 | 計算 | 値 |
|---|---|---|
| 1 段の所要時間 | 8 × 0.1 | **0.8 秒** |
| **乗車ゲート（1 人）** | 2 段 × 0.8 | **1.6 秒** |
| **1 車道の処理能力** | 1 / 1.6 | **0.625 人/秒 ＝ 37.5 人/分** |
| **2 車道の処理能力** | 2 / 1.6 | **1.25 人/秒 ＝ 75 人/分** |
| 乗車時間 | 20 段 × 0.8 | **16.0 秒** |
| 歩く時間 | 55 歩 × 0.1 | **5.5 秒** |
| 生成にかかる時間 | 70 人 × 3 × 0.1 | **21.0 秒** |

---

## 6. CSV の列（17 列）

`min_result.csv` に追記されます。列名は `min_result_header.csv` にあります。

| # | 列名 | 内容 | 単位 |
|---|---|---|---|
| 1 | `seed` | 乱数シード（再現用） | — |
| 2 | `initRight` | 初期の右立ち人数 | 人 |
| 3 | `initLeft` | 初期の左立ち人数 | 人 |
| 4 | `beta_T` | 待ち時間の重み | — |
| 5 | `beta_S` | 社会習慣の重み | — |
| 6 | `beta_H` | 習慣の重み | — |
| 7 | `lam` | ノイズ | — |
| 8 | `HitoNum2` | 乗客数 | 人 |
| 9 | `step` | 終了までのステップ数 | step |
| 10 | `sec` | 秒（= step × 0.1） | 秒 |
| 11 | `n_decide` | 意思決定した人数 | 人 |
| 12 | `n_switch` | 左を選んだ人数 | 人 |
| 13 | `p_adopt` | 採用率（= n_switch / n_decide） | 0〜1 |
| 14 | `conv_max` | 右の列の最大人数 | 人 |
| 15 | `dev_max` | 左の列の最大人数 | 人 |
| 16 | `nBoarded` | 乗車した人数（完走確認） | 人 |
| 17 | `shareDevMax` | 左の割合の最大値 | % |

**主指標は `p_adopt` です。** `conv_max` / `dev_max` は検算に使えます。

---

## 7. 記号との対応

| 数式 | 変数 |
|---|---|
| $p$ | `shareDev / 100`（または `nStandDev / (nStandConv + nStandDev)`） |
| $Q_C$ | `nWaitConv / visAll` |
| $Q_D$ | `nWaitDev / visAll` |
| $H_i$ | `beta_H_i` |
| $d$ | 常に 0（全員が慣行側の習慣） |
| $\beta_S$ | `beta_S` |
| $\beta_T$ | `beta_T` |
| $\beta_H$ | `beta_H` |
| $\lambda$ | `lam` |
| $\Delta V$ | `dU`（`lam` で割った形） |
| $P(D)$ | `pR` |

---

## 8. 動かす順番（実験の設計）

| 実験 | 固定するもの | 振るもの |
|---|---|---|
| **A（基準）** | `beta_T=1, lam=0.4, 乗客数=70` | `beta_S=0, beta_H=0` |
| **B（習慣）** | `beta_S=0` | `beta_H = 0 / 0.1 / 1 / 2 / 3` |
| **C（規範）** | `beta_H=0` | `beta_S = 0 / 0.1 / 1 / 2 / 3` |
| **D（初期状態）** | `beta_S=1, beta_H=1` | `initRight / initLeft` を変える |

**`min_result.csv` を削除してから**実行してください（追記式のため）。

---

[⬆ ページ先頭へ](#パラメータと変数の一覧)　|　[🏠 ホーム](README.md)
