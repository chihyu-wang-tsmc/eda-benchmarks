# PDAgent-Bench（開源版）

評估 LLM／VLM agent 做 VLSI 實體設計（後段）能力的 benchmark。

- 論文：[PDAGENT-BENCH: Characterizing, Grounding, and Architecting LLM/VLM Agents for VLSI Physical Design](https://arxiv.org/abs/2606.17253)（arXiv 2606.17253）
- 官方 leaderboard：[fenggev56/PDAGENT-BENCH](https://github.com/fenggev56/PDAGENT-BENCH)（[網頁版](https://fenggev56.github.io/PDAGENT-BENCH/)）
- 資料來源：Hugging Face [fenggev566/PDAgent-Bench_open](https://huggingface.co/datasets/fenggev566/PDAgent-Bench_open)，revision `794fbb0c3fdf8613ac7384dd5262d67f902986ee`（2026-09-21 最後更新）

2026-12-06 下載，原始資料共 131 個檔案、619,046,872 bytes。大檔用 Hugging Face 提供的 SHA-256 核對，小檔用 git blob ID 核對，全部一致，內容沒有修改。

## 內容

| 資料夾 | 內容 | 題數 | 評分方式 |
|---|---|---|---|
| `basic/` | 實體設計基礎知識問答（floorplan、placement、CTS、routing、timing、power、DRC） | 90 | 10 分制評分規則（LLM 評審） |
| `root-opti/` | 根據實際流程的症狀找出原因並提出修正 | 21 | 10 分制評分規則 |
| `report/` | 讀 Innovus、ICC2 等工具報告（多模態，附件是 `report/images/` 裡的 PDF） | 11 | 10 分制評分規則 |
| `sta/` | 靜態時序分析短答題（7 題附 `sta/images/` 裡的 PNG） | 11 | 字串比對 |
| `PlaceReasoner-Bench/` | 全流程 macro placement：8 個開源設計 × 1:1、2:1 兩種長寬比，共 16 個任務，用 Yosys、OpenROAD、Nangate45、FakeRAM 2.0 跑完整流程後看繞線後 PPA | 16 | 繞線後 PPA |

官方完整版共 343 題（論文寫 353 題），另外還有 Formal Verification、ECO、兩家商用 P&R 工具的指令產生題，共 210 題。這幾類都是寫商用工具的指令，開源版沒有收錄。

## 檔案

QA 的四個資料夾照原樣存放。`PlaceReasoner-Bench/` 的每個設計打包成一個 `.tar.gz`，解開後是 `<設計名稱>/`，和 Hugging Face 上的目錄結構相同。

| 設計 | 壓縮後（bytes） |
|---|---|
| `ariane133.tar.gz` | 10,582,336 |
| `ariane81.tar.gz` | 9,878,702 |
| `bp_be.tar.gz` | 4,245,537 |
| `bp_fe.tar.gz` | 3,168,104 |
| `ethernet.tar.gz` | 3,190,057 |
| `swerv_wrapper.tar.gz` | 6,883,351 |
| `vga_lcd.tar.gz` | 7,327,109 |
| `VeriGPU.tar.gz` | 5,413,498 |

每個設計有 gate-level netlist（`.v`）、`constraint.sdc`、`lef/`、`lib/`、`def/`（`1_1_u60_floorplan.def` 和 `2_1_floorplan.def`）和 `*_macro_clusters.txt`。

其他檔案：

- `HF_README.md`、`PlaceReasoner-Bench/README.md`：原始的資料集說明。`basic_benchmark.json` 的格式有個特例（81 個元素包含 90 題），讀法寫在 `HF_README.md`。
- `MANIFEST.tsv`：原始 130 個檔案的路徑、大小、SHA-256，以及在這裡存成哪個檔。
- `SHA256SUMS`：這個資料夾裡每個檔案的 SHA-256。

## 使用

```bash
cd PDAgent-Bench
sha256sum -c SHA256SUMS
for t in PlaceReasoner-Bench/*.tar.gz; do tar -xzf "$t" -C PlaceReasoner-Bench; done
```

## 授權

資料集標示為 `other`（mixed-open-source）。QA 題目是作者原創；`PlaceReasoner-Bench/` 的設計檔來自開源的 MacroPlacement 測資、Nangate45 open cell library 和 FakeRAM 2.0，各自有上游的授權條款。作者說明這些元件都是開源、可以再散布的，但建議再散布前查看各上游專案的條款。

## 和其他測資的關係

PlaceReasoner-Bench 的 8 個設計名稱和 [ChiPBench](https://github.com/chihyu-wang-tsmc/eda-benchmarks/tree/main/ChiPBench) 20 個設計中的 8 個相同（ariane133、ariane81、bp_be、bp_fe、ethernet、swerv_wrapper、VeriGPU、vga_lcd），但這裡的 floorplan 是 PlaceReasoner-Bench 自己做的：60% 利用率、1:1 和 2:1 兩種長寬比，並附 macro cluster 檔。

[OpenLayout](https://github.com/chihyu-wang-tsmc/OpenLayout)（PDAgent-Bench 作者的 OpenROAD 多 agent 實體設計流程，已 fork 到這個帳號）用的測資是 Hugging Face [fenggev566/PlaceReasoner-Bench](https://huggingface.co/datasets/fenggev566/PlaceReasoner-Bench)（revision `10492f7`）。它的 108 個設計檔和這裡 `PlaceReasoner-Bench/` 壓縮檔裡的逐位元相同，只有 `README.md` 是較新的版本。要跑 OpenLayout 時，把這 8 個壓縮檔解到 OpenLayout 的 `Benchmark/PlaceReasoner-Bench/` 就可以：

```bash
for t in PDAgent-Bench/PlaceReasoner-Bench/*.tar.gz; do tar -xzf "$t" -C OpenLayout/Benchmark/PlaceReasoner-Bench; done
```
