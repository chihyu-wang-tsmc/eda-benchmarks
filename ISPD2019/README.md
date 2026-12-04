# ISPD 2019 Initial Detailed Routing Contest 測資

來源：[ISPD 2019 Contest on Initial Detailed Routing](https://www.ispd.cc/contests/19/index.htm)（Cadence 主辦）。2026-12-05 從官方網站下載，內容沒有修改。

和 2018 年相比，2019 年加入更多進階繞線規則，測資也更大。每個 `.tgz` 解開後是一個同名資料夾，裡面有 `*.input.lef`、`*.input.def` 和 global routing guide。`ispd19_sample.tgz` 另附一個好的解和一個壞的解。`ispd19_test1.tgz` 裡有兩個官方原檔就帶著的 vim 暫存檔（`.swp`），可以忽略。

| 檔案 | 大小（bytes） | 存放方式 |
|---|---|---|
| `benchmarks/ispd19_sample.tgz`～`ispd19_sample4.tgz` | 7,473／7,746／33,509／69,500 | 完整檔 |
| `benchmarks/ispd19_test1.tgz` | 356,430 | 完整檔 |
| `benchmarks/ispd19_test2.tgz` | 7,112,772 | 完整檔 |
| `benchmarks/ispd19_test3.tgz` | 657,028 | 完整檔 |
| `benchmarks/ispd19_test4.tgz` | 8,727,783 | 完整檔 |
| `benchmarks/ispd19_test5.tgz` | 1,607,228 | 完整檔 |
| `benchmarks/ispd19_test6.tgz` | 17,969,094 | 完整檔 |
| `benchmarks/ispd19_test7.tgz` | 43,230,928 | 完整檔 |
| `benchmarks/ispd19_test8.tgz` | 65,571,154 | 切成 2 份 |
| `benchmarks/ispd19_test9.tgz` | 109,408,596 | 切成 3 份 |
| `benchmarks/ispd19_test10.tgz` | 110,760,644 | 切成 3 份 |
| `docs/metrics_and_ranking.pdf`（評分方式） | 768,521 | 完整檔 |
| `docs/ISPD19_contest_result.pdf`（比賽結果） | 40,469,134 | 完整檔 |

## 使用

GitHub 單檔上限是 100 MiB，所以超過 49 MiB 的檔案切成了 49 MiB 的分割檔，先接回來再核對：

```bash
cd ISPD2019/benchmarks
for f in ispd19_test8 ispd19_test9 ispd19_test10; do cat $f.tgz.part* > $f.tgz; done
cd .. && sha256sum -c SHA256SUMS
tar -xzf benchmarks/ispd19_test1.tgz     # 解出 ispd19_test1/
```

## 沒有收錄的檔案

- `ispd19eval.tgz`：官方評分工具包，屬於第三方程式，不放在公開 repo。
- LEF/DEF 參考手冊：Cadence 的文件。

## 用到這套測資的研究

- 用 offline RL（CQL）選 detailed routing cost weight 的論文：拿 test1–10 當測試集（論文表格列了其中 9 個）。
- ICCAD 2019 global routing contest：比賽測資包含 ISPD 2018 和 ISPD 2019 的測資。
