# ISPD 2018 Initial Detailed Routing Contest 測資

來源：[ISPD 2018 Contest on Initial Detailed Routing](https://www.ispd.cc/contests/18/index.html)（Cadence 主辦）。2026-12-05 從官方網站下載，內容沒有修改。

每個測資是一個 `.tgz`，裡面有三個檔案：`*.input.lef`（技術與元件）、`*.input.def`（擺好的設計）、`*.input.guide`（global routing guide）。`ispd18_sample.tgz` 另附一個好的解和一個壞的解，方便測試評分流程。

| 檔案 | 大小（bytes） |
|---|---|
| `benchmarks/ispd18_sample.tgz`、`ispd18_sample2.tgz`、`ispd18_sample3.tgz` | 7,009／8,192／33,548 |
| `benchmarks/ispd18_test1.tgz` | 353,875 |
| `benchmarks/ispd18_test2.tgz` | 2,709,586 |
| `benchmarks/ispd18_test3.tgz` | 2,698,171 |
| `benchmarks/ispd18_test4.tgz` | 6,902,501 |
| `benchmarks/ispd18_test5.tgz` | 7,993,881 |
| `benchmarks/ispd18_test6.tgz` | 12,262,041 |
| `benchmarks/ispd18_test7.tgz` | 20,325,045 |
| `benchmarks/ispd18_test8.tgz` | 20,557,119 |
| `benchmarks/ispd18_test9.tgz` | 21,065,742 |
| `benchmarks/ispd18_test10.tgz` | 22,971,791 |
| `docs/metric_and_ranking.pdf`（評分方式） | 431,703 |
| `docs/ISPD18_contest_result.pdf`（比賽結果） | 3,359,472 |

## 使用

```bash
cd ISPD2018
sha256sum -c SHA256SUMS
mkdir -p ispd18_test1 && tar -xzf benchmarks/ispd18_test1.tgz -C ispd18_test1
```

## 沒有收錄的檔案

- `ispd18eval.tgz`：官方評分工具包，屬於第三方程式，不放在公開 repo。
- LEF/DEF 參考手冊：Cadence 的文件。

## 用到這套測資的研究

- 用 offline RL（CQL）選 detailed routing cost weight 的論文：訓練用了其中 7 個測資。
- ICCAD 2019 global routing contest：比賽測資包含 ISPD 2018 和 ISPD 2019 的測資。
