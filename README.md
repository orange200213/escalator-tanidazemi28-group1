# エスカレーター立ち位置選択モデル — ドキュメント

[![効用モデル](https://img.shields.io/badge/%F0%9F%93%90%20%E5%8A%B9%E7%94%A8%E3%83%A2%E3%83%87%E3%83%AB-utility__model.md-1F365C?style=for-the-badge&logoColor=white)](utility_model.md)
[![パラメータ](https://img.shields.io/badge/%F0%9F%93%8B%20%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF-parameters.md-1E6B52?style=for-the-badge&logoColor=white)](parameters.md)
[![モデル](https://img.shields.io/badge/%E2%9A%99%EF%B8%8F%20%E3%83%A2%E3%83%87%E3%83%AB-EkiHome__min.model-C0392B?style=for-the-badge&logoColor=white)](EkiHome_min.model)
[![ホーム](https://img.shields.io/badge/%F0%9F%8F%A0%20%E3%83%9B%E3%83%BC%E3%83%A0-README.md-6B7280?style=for-the-badge&logoColor=white)](README.md)
[![参考文献](https://img.shields.io/badge/%F0%9F%93%9A%20%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE-references.md-7C3AED?style=for-the-badge&logoColor=white)](references.md)

---


エスカレーターの「片側空け」が、なぜ維持されるのかを調べるためのマルチエージェントシミュレーション（artisoc 4.2.1）のドキュメントです。

> [!IMPORTANT]
> **📖 目次**
>
> | | ファイル | 内容 |
> |:---:|---|---|
> | 📐 | **[効用モデルの詳細](utility_model.md)** | 数式の導出を 1 行ずつ。U = V + ε からロジットまで |
> | 📋 | **[パラメータと変数](parameters.md)** | パネル 7 項目・全変数・CSV の 17 列 |
> | ⚙️ | **[モデルファイル](EkiHome_min.model)** | artisoc 4.2.1 本体 |
> | 📚 | **[参考文献](references.md)** | 引用文献 10 件と、モデルとの対応表 |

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
