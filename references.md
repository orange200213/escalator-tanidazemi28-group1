# 参考文献

本研究で参照した文献の一覧です。

[![効用モデル](https://img.shields.io/badge/%F0%9F%93%90%20%E5%8A%B9%E7%94%A8%E3%83%A2%E3%83%87%E3%83%AB-utility__model.md-1F365C?style=for-the-badge&logoColor=white)](utility_model.md)
[![パラメータ](https://img.shields.io/badge/%F0%9F%93%8B%20%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF-parameters.md-1E6B52?style=for-the-badge&logoColor=white)](parameters.md)
[![モデル](https://img.shields.io/badge/%E2%9A%99%EF%B8%8F%20%E3%83%A2%E3%83%87%E3%83%AB-EkiHome__min.model-C0392B?style=for-the-badge&logoColor=white)](EkiHome_min.model)
[![ホーム](https://img.shields.io/badge/%F0%9F%8F%A0%20%E3%83%9B%E3%83%BC%E3%83%A0-README.md-6B7280?style=for-the-badge&logoColor=white)](README.md)
[![参考文献](https://img.shields.io/badge/%F0%9F%93%9A%20%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE-references.md-7C3AED?style=for-the-badge&logoColor=white)](references.md)

---

---

## 本文で引用している文献

### 1. 内橋夏実（2020）駅ホームでのエスカレーター行列シミュレーション

シミュレータの土台。列の最大人数・全降車時間の比較指標もここから。

<https://mas.kke.co.jp/wp-content/uploads/2020/03/uchihashi_paper.pdf>

### 2. McFadden, D. (1974) Conditional Logit Analysis of Qualitative Choice Behavior

選択確率のロジット。効用 `U = V + ε`（p.108）、二択の式 (15)（p.112）、スケールの正規化（p.111 注 4、p.112）。

In: Zarembka, P., Ed., *Economic Theory and Mathematical Economics*, Academic Press, New York, NY, 105–142.

<https://eml.berkeley.edu/reprints/mcfadden/zarembka.pdf>

### 3. 山影進（2007）人工社会構築指南：artisoc によるマルチエージェント・シミュレーション入門

シミュレータの実装（artisoc）の参考書。

<https://www.kke.co.jp/aboutus/publication/10894>

### 4. 東京大学・羽藤研究室（2013）第3回 交通分析の基礎

ロジットモデルと効用理論の基礎。

<https://www.bin.t.u-tokyo.ac.jp/startup13/test/ito.pdf>

### 5. 産経新聞（2025/5/20）大阪流エスカレーター「左空け」つい訪日客も　誕生から半世紀超、万博会場のマナー道半ば

大阪の「右立ち・左空け」の成り立ちと、万博での観察。

<https://www.sankei.com/article/20250520-I47T6QLR6JLXNHHA5HHANNKPICU/>

### 6. 日本経済新聞（2014）エスカレーター、関西なぜ「右立ち」（謎解きクルーズ）阪急電鉄の呼びかけ契機　大阪万博で浸透？

関西で右立ちが広まった経緯。

<https://www.nikkei.com/article/DGXLASIHO2H08_T01C14A2AA1P00/>

### 7. 大竹哲士・岸本達也（2017）鉄道駅におけるエスカレータ上の歩行行動に関する研究

首都圏 8 駅の実測。両側立ちの効率性。

<https://www.jstage.jst.go.jp/article/journalcpij/52/3/52_263/_article/-char/ja/>

---

## 補足資料

### 8. Filippidis et al. (2025) Assessing the impact of rider-only escalator etiquette

buildingEXODUS によるシミュレーション。密度が高いとき両側立ちが優位。

<https://www.sciencedirect.com/science/article/pii/S0925753525002899?via%3Dihub>

### 9. BBC News (2016) Holborn Tube's standing-only escalators

ロンドン Holborn 駅の実地実験。吞吐量が約 30% 向上。

<https://www.bbc.com/news/uk-england-london-35354471>

### 10. 埼玉県 令和7年度 埼玉県政世論調査

駅の立ち止まり率 76.9%。条例施行後の実態。

<https://www.pref.saitama.lg.jp/documents/270450/07gaiyoubann.pdf>

---

## 文献とモデルの対応

| モデルの要素 | 根拠にした文献 |
|---|---|
| 効用 `U = V + ε`、ロジット | McFadden (1974)、羽藤研究室 (2013) |
| 列の長さ・全降車時間の指標 | 内橋 (2020) |
| 立ち止まり率 76.9% | 埼玉県 令和7年度 県政世論調査 |
| 左右の慣習の成り立ち | 産経新聞 (2025)、日本経済新聞 (2014) |
| 両側立ちの効率性 | 大竹・岸本 (2017)、Filippidis et al. (2025)、BBC (2016) |
| artisoc の実装 | 山影 (2007) |

---

[⬆ 先頭へ戻る](#参考文献)　|　[🏠 ホーム](README.md)
