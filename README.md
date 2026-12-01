# エスカレーター立ち位置選択モデル — ドキュメント

エスカレーターの「片側空け」が、なぜ維持されるのかを調べるためのマルチエージェントシミュレーション（artisoc 4.2.1）のドキュメントです。

## 中身

| ファイル | 内容 |
|---|---|
| [utility_model.md](utility_model.md) | **効用モデルの完全な展開**。数式の導出を 1 行ずつ説明 |
| [parameters.md](parameters.md) | **全パラメータ・全変数の一覧**。値と意味と更新場所 |
| [EkiHome_min.model](EkiHome_min.model) | **artisoc 4.2.1 のモデルファイル本体** |

## モデルの概要

**対象：** すでに「歩かずに立ち止まる」と決めた人の、左右の選択だけを見ます。

**選択肢：**

- **慣行側 C**（convention）… みんなが立つ側。大阪では**右**
- **逸脱側 D**（deviation）… 空けている側。大阪では**左**

**効用：**

$$
U_{C,i} = V_{C,i} + \epsilon_{C,i},
\qquad
U_{D,i} = V_{D,i} + \epsilon_{D,i}
$$

$$
V_{C,i} = \beta_S (1 - p_i) - \beta_T Q_C - \beta_H H_i d
$$

$$
V_{D,i} = \beta_S p_i - \beta_T Q_D - \beta_H H_i (1 - d)
$$

**効用差：**

$$
\Delta V_i
= \beta_S (2p_i - 1) +
\beta_T (Q_C - Q_D) +
\beta_H H_i (2d - 1)
$$

**選択確率：**

$$
P_i(D) = \frac{1}{1 + \exp\left(-\dfrac{\Delta V_i}{\lambda}\right)}
$$

## 3 つの要因

| 要因 | 記号 | 意味 | 効く向き |
|---|---|---|---|
| 待ち時間 | $\beta_T$ | 列が長い側を避ける | **空いている側へ** |
| 習慣 | $\beta_H$ | 習慣と違う側に移るコスト | **慣行側に固定** |
| 社会習慣 | $\beta_S$ | 周りの多い側に合わせる | **多数派に固定** |

**$\beta_T$ は 1 に固定**します。$\beta$ は比しか意味を持たないため、1 つを基準にしないと値が決まりません。

## 実験の設計

| 実験 | 固定 | 振る |
|---|---|---|
| A（基準） | $\beta_T=1,\ \lambda=0.4$、乗客 70 人 | $\beta_S = 0,\ \beta_H = 0$ |
| B（習慣） | $\beta_S = 0$ | $\beta_H = 0 / 0.1 / 1 / 2 / 3$ |
| C（規範） | $\beta_H = 0$ | $\beta_S = 0 / 0.1 / 1 / 2 / 3$ |
| D（初期状態） | $\beta_S = 1,\ \beta_H = 1$ | 初期の立ち人数 |

## 実行方法

1. artisoc 4.2.1 で `EkiHome_min.model` を開く
2. パネルでパラメータを設定
3. 実行
4. `min_result.csv` に 1 行追記される（列名は `min_result_header.csv`）

**`min_result.csv` を削除してから**次の条件に進んでください（追記式のため）。

## 出力の見方

| 指標 | 意味 | 使い方 |
|---|---|---|
| `p_adopt` | 左を選んだ人の割合 | **主指標** |
| `conv_max` / `dev_max` | 左右の列の最大人数 | 検算（内橋論文と同じ指標） |
| `sec` | 全降車時間 | 効率の比較 |
| `shareDevMax` | 左の割合の最大値 | 広がりの補助指標 |

## 出典

- **McFadden, D. (1974).** "Conditional Logit Analysis of Qualitative Choice Behavior." In P. Zarembka (ed.), *Frontiers in Econometrics*, Academic Press, pp. 105–142.
- **内橋夏実 (2020).** 駅ホームでのエスカレーター行列シミュレーション.

## 注意

**このモデルとパラメータは探索的なものであり、構造推定による値ではありません。** 「$\beta_S = 1.2$ と推定された」とは言えません。言えるのは「この範囲では $\beta_H$ が効いた」までです。
