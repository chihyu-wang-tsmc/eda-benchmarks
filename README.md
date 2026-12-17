# eda-benchmarks

EDA／IC 實體設計（擺放、繞線）公開測資的總索引。較早放好的測資各自在獨立的 repo；之後新增的資料集直接放在這個 repo 的子資料夾，兩種都列在下面。

所有測資都是從官方或原作者公開的位置下載，內容沒有修改，各 repo 都附有 `SHA256SUMS` 可以核對。

## 測資一覽

| 測資 | 內容 | Repo | 存放方式 | 下載大小 |
|---|---|---|---|---|
| ISPD 2014 比賽 | Detailed Routing-Driven Placement（Mentor Graphics）：擺放結果交給商用詳細繞線器實際繞線評分 | [ISPD2014_benchmarks](https://github.com/chihyu-wang-tsmc/ISPD2014_benchmarks) | 一般 git，大檔切成 49 MiB 分割檔 | 約 139 MB |
| ISPD 2015 比賽 | Blockage-Aware Detailed Routing-Driven Placement（Mentor Graphics）：延續 2014，加入 fence region、擺放阻擋區與固定 macro | [ISPD2015_benchmarks](https://github.com/chihyu-wang-tsmc/ISPD2015_benchmarks) | 一般 git，大檔切成 49 MiB 分割檔 | 約 221 MB |
| ISPD 2024 比賽 | GPU/ML-Enhanced Large Scale Global Routing（NVIDIA） | [part1](https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part1)、[part2](https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part2)、[part3](https://github.com/chihyu-wang-tsmc/ISPD2024_benchmarks-lfs-part3) | Git LFS，整包 tar.zst 切成 26 份 | 約 2.57 GB（解壓後約 46 GB） |
| ISPD 2025 比賽 | Performance-Driven Large Scale Global Routing（NVIDIA） | [part1](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part1)、[part2](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part2)、[part3](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part3)、[part4](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part4) | Git LFS，整包 zip 切成 33 份 | 約 3.27 GB |
| ISPD 2026 比賽 | Post-Placement Buffering and Sizing（UCSD、復旦大學、POSTECH）：detailed placement 後做 buffering 和 gate sizing，改善時序並修正 ERC 違規；ASAP7 7nm，8 個公開和 4 個 hidden 測資（約 1.5 萬到 140 萬個 instance），另附比賽用的 ASAP7 LEF／lib | [ISPD2026_benchmarks](https://github.com/chihyu-wang-tsmc/ISPD2026_benchmarks) | 一般 git，大檔切成 49 MiB 分割檔 | 約 431 MB（測資解壓後約 3.87 GB） |
| VeoPlace 論文 | Macro placement：ChiPFormer 測資包（ISPD 2005 adaptec1–4、bigblue1–4，ICCAD 2004 ibm01–06，Bookshelf 格式）、ICCAD 2015 superblue 8 個設計（DREAMPlace） | [VeoPlace_benchmarks](https://github.com/chihyu-wang-tsmc/VeoPlace_benchmarks) | 一般 git，大檔切成 49 MiB 分割檔 | 約 673 MB |
| MacroPlacement（TILOS） | Macro placement：ariane133／136、BlackParrot bp_quad、MemPool，含 NanGate45、ASAP7、SKY130HD 流程；`no-datasets` 分支還有 Circuit Training 格式的 ICCAD 2004 ibm01–18（缺 ibm05）和 CT-Ariane 的 X2／X4 放大版 | 見下方「MacroPlacement 的拆法」 | 一般 git | — |
| CircuitNet 2.0（14nm） | ML 預測測資（ICLR 2024，官方名稱 CircuitNet-N14）：壅塞特徵收全部 8 個設計（共 10,798 個佈局樣本），IR drop、net delay 圖特徵、時序特徵三類只收最小的設計 Vortex-small（96 個佈局樣本），另含 8 個設計的 LEF、RTL、netlist 和 graph 資訊；BSD-3-Clause | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part1)～[part63](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part63)（每個設計在哪幾個 repo 見各 repo 的 README） | 一般 git，大檔切成 49 MiB 分割檔，每個 repo 約 0.5 GB | 約 30.68 GB（原始全套約 568 GB） |
| CircuitNet 1.0（28nm） | ML 預測測資（IEEE TCAD 2023，官方名稱 CircuitNet-N28）：官方壅塞和 DRC 兩個任務需要的特徵與標籤（10,242 個佈局樣本，6 個 RISC-V 設計變體），以及官方腳本沒用到的兩個額外標籤：global routing 的 utilization-based 水平／垂直壅塞圖（part22～part23）、依違規類型分開的 DRC 圖 DRC_seperated（part24），和一個額外特徵：early global routing 的 utilization-based 水平／垂直壅塞圖（part25～part26）；另含 LEF、netlist、graph 資訊和官方前處理腳本；BSD-3-Clause | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part1)、[part2](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part2)、[part3](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part3)、[part4](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part4)、[part5](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part5)、[part6](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part6)、[part7](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part7)、[part8](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part8)、[part9](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part9)、[part10](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part10)、[part11](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part11)、[part12](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part12)、[part13](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part13)、[part14](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part14)、[part15](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part15)、[part16](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part16)、[part17](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part17)、[part18](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part18)、[part19](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part19)、[part20](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part20)、[part21](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part21)、[part22](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part22)、[part23](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part23)、[part24](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part24)、[part25](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part25)、[part26](https://github.com/chihyu-wang-tsmc/CircuitNet1_benchmarks-part26) | 一般 git，大檔切成 49 MiB 分割檔，每個 repo 約 0.5 GB | 約 12.48 GB（原始全套約 271 GB） |
| CircuitNet 1.0 place 後的 DEF（28nm） | CircuitNet-N28 在 place 階段輸出的 DEF，共 21 包（官方說明每包 500 個 DEF，部分名稱和數值因 NDA 處理過）；讀 DEF 要用的 LEF 在 CircuitNet1_benchmarks-part1；BSD-3-Clause | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part1)～[part105](https://github.com/chihyu-wang-tsmc/CircuitNet1_placeDEF-part105)（每包在哪幾個 repo 見各 repo 的 README） | 一般 git，每包切成 49 MiB 分割檔，每個 repo 約 0.5 GB | 約 53.07 GB（route 後的 DEF 約 117 GB 沒收） |
| CircuitNet 2.0 place 後的 DEF（14nm） | CircuitNet-N14 全部 8 個設計在 place 階段輸出的 DEF，共 10,790 個，每個 DEF 各自 gzip（官方檔案有一個放錯設計的 DEF，也有不少內容相同的 DEF，見各 repo 的 README）；讀 DEF 要用的 14nm LEF 在 CircuitNet2_benchmarks-part1；BSD-3-Clause | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part1)～[part96](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part96)（每個設計在哪幾個 repo 見各 repo 的 README） | 一般 git，大檔切成 49 MiB 分割檔，每個 repo 約 0.5 GB | 約 44.51 GB（route 後的 DEF 沒收；官方 DEF 壓縮檔共約 233 GB） |
| CircuitNet-ISPD15 | ML 預測測資（CircuitNet 官方 Google Drive 上的 ISPD 2015 版，官網下載頁沒有列出）：ISPD 2015 比賽 14 個設計、533 個佈局樣本（utilization 0.7～0.9）的 routability 特徵與壅塞圖（cell density、macro、RUDY、net density，以及 early global routing 和 global routing 的水平／垂直 overflow、utilization 圖）、每個樣本的 DEF（抽查的 DEF 大部分 net 已帶繞線），和 16 個設計的 graph 資訊；讀 DEF 要用的 LEF 在 ISPD2015_benchmarks；BSD-3-Clause | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part1)～[part38](https://github.com/chihyu-wang-tsmc/CircuitNet-ISPD15_benchmarks-part38)（每個檔案在哪幾個 repo 見各 repo 的 README） | 一般 git，大檔切成 49 MiB 分割檔，每個 repo 約 0.5 GB | 約 19.11 GB（原始全套約 23.79 GB，instance_placement 兩包約 4.68 GB 沒收） |

還原指令寫在各 repo 的 README。用 Git LFS 的 repo 要先安裝 Git LFS 並執行一次 `git lfs install`，否則 clone 下來只會是指標檔。

## 這個 repo 裡的資料集

| 子資料夾 | 內容 | 用到的研究 | 下載大小 |
|---|---|---|---|
| [`ISPD2018/`](ISPD2018) | ISPD 2018 Initial Detailed Routing Contest：test1–10 和 3 個 sample | offline RL（CQL）選 detailed routing cost weight（訓練） | 約 122 MB |
| [`ISPD2019/`](ISPD2019) | ISPD 2019 Initial Detailed Routing Contest：test1–10 和 4 個 sample | 同上（測試） | 約 407 MB |
| [`ICCAD2004_IBM/`](ICCAD2004_IBM) | ICCAD 2004 IBM-MSwPins 官方原始版 ibm01–18，LEF/DEF 和 Bookshelf 各一包 | ChipDiffusion | 約 104 MB |
| [`ISPD2005_MMS/`](ISPD2005_MMS) | MMS 混合尺寸擺放測資（DREAMPlace 修改版，macro 可移動）16 個設計 | MacroDiff+ | 約 346 MB |
| [`ChiPBench/`](ChiPBench) | ChiPBench NeurIPS 2025 版 20 個設計（NanGate45，DEF／LEF／LIB／netlist／SDC），BSD-3-Clause | ChiPBench、EGGPlacer | 約 164 MB（原始 2.68 GB） |
| [`PDAgent-Bench/`](PDAgent-Bench) | PDAgent-Bench 開源版：133 題實體設計問答，加上 PlaceReasoner-Bench 16 個全流程 macro placement 任務 | PDAgent-Bench 論文（arXiv 2606.17253） | 約 53 MB |
| [`ISPD2010_CNS/`](ISPD2010_CNS) | ISPD 2010 High Performance Clock Network Synthesis Contest（CTS）：8 個官方測資（981–2,249 個 clock sink）和 11 個 Intel 衍生的額外測資 | Contango 2.0（ICCAD 2010） | 約 3 MB |
| [`CircuitNet3/`](CircuitNet3) | CircuitNet 3.0（ICLR 2026）：RTL、DC 合成的 netlist，以及每個 cell 的時序特徵（slew、delay、AT、slack）和總功耗標籤；2,004 個原始設計加 8,301 個擴增變體，沒有 layout，Apache-2.0 | CircuitNet 3.0 論文（RTL／netlist 階段的時序、功耗預測） | 約 1.03 GB（解壓後約 14.5 GB） |

每個子資料夾都有自己的 README，寫了來源、下載日期、內容、還原指令和沒有收錄的檔案。

這 8 套也另外拆成六個較小的 repo，內容完全相同，方便只下載需要的部分，或給有大小限制的鏡像工具使用。CircuitNet 3.0 的分割檔分在 part5、part6 兩個 repo，兩個都要下載才能組回：

- [eda-benchmarks-part1](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part1)（繞線，約 528 MB）：`ISPD2018/`、`ISPD2019/`
- [eda-benchmarks-part2](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part2)（擺放，約 614 MB）：`ICCAD2004_IBM/`、`ISPD2005_MMS/`、`ChiPBench/`
- [eda-benchmarks-part3](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part3)（約 53 MB）：`PDAgent-Bench/`
- [eda-benchmarks-part4](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part4)（CTS，約 3 MB）：`ISPD2010_CNS/`
- [eda-benchmarks-part5](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part5)（時序／功耗預測，約 514 MB）：`CircuitNet3/` 的 `part00`–`part09` 和說明檔
- [eda-benchmarks-part6](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part6)（時序／功耗預測，約 519 MB）：`CircuitNet3/` 的 `part10`–`part20` 和說明檔

## 還缺的測資

- **ICCAD 2019 global routing contest**（GR-Evolve 用到）：官方下載連結已經失效（404）。比賽測資包含 ISPD 2018 和 ISPD 2019 的測資，這兩套已經在上面。
- 沒有公開檔案、無法補齊：Kahng 等人 ISPD 2026 agentic 論文 partitioning 用的 hypergraph 檔、Kahng v3 用的 GF12 製程平台（本來就不公開）、ChipDiffusion／EGGPlacer 的合成訓練資料（用程式產生，沒有提供下載）。

## MacroPlacement 的拆法

上游 [TILOS-AI-Institute/MacroPlacement](https://github.com/TILOS-AI-Institute/MacroPlacement) 整個 repo 很大，所以 fork 的 [`no-datasets` 分支](https://github.com/chihyu-wang-tsmc/MacroPlacement/tree/no-datasets)只留程式與評估工具，測資和 enablement 拆到 5 個 repo：

| Repo | 內容 |
|---|---|
| [Ariane](https://github.com/chihyu-wang-tsmc/Ariane) | ariane133、ariane136 的 RTL，以及 NanGate45、ASAP7、SKY130HD 流程 |
| [BlackParrot](https://github.com/chihyu-wang-tsmc/BlackParrot) | bp_quad 的 RTL，以及 NanGate45、ASAP7 流程 |
| [MemPool](https://github.com/chihyu-wang-tsmc/MemPool) | mempool 的 RTL，以及 mempool_tile、mempool_group 流程 |
| [CT-Ariane](https://github.com/chihyu-wang-tsmc/CT-Ariane) | FormatTranslators（LEF/DEF 與 Circuit Training protobuf 互轉）和 Plc_client 用的 Ariane 測試資料 |
| [Enablements_FlowUtils](https://github.com/chihyu-wang-tsmc/Enablements_FlowUtils) | NanGate45、ASAP7、SKY130HD 的 LEF／LIB／QRC，以及 `Flows/util`、`Flows/scripts`、`Flows/figures` |

5 個 repo 的檔案都放在 `MacroPlacement/` 底下，路徑和上游相同。把它們疊回 `no-datasets` 分支，就能組回含全部測資的 MacroPlacement：

```bash
git clone --depth 1 --single-branch -b no-datasets https://github.com/chihyu-wang-tsmc/MacroPlacement.git
for r in Ariane BlackParrot MemPool CT-Ariane Enablements_FlowUtils; do
  git clone --depth 1 https://github.com/chihyu-wang-tsmc/$r.git
  cp -r $r/MacroPlacement/. MacroPlacement/
done
```

拆分的對照表在 `no-datasets` 分支的 `SUBSET.md`。

## Git LFS 用量

ISPD 2024 和 2025 用 Git LFS 存放，共約 5.44 GiB（2024：2.39 GiB、2025：3.04 GiB）。GitHub Free 帳號的 Git LFS 免費額度是 10 GiB 儲存與每月 10 GiB 下載流量。

- 任何人下載這些公開 repo 的 LFS 檔案，流量都算在這個帳號。完整下載一次兩屆約用掉 5.4 GiB，所以每個月只夠完整下載一次。
- 流量用完後（預算設 0 元時），當月的 LFS 下載會被擋住，下個月才恢復。
- 儲存空間還剩約 4.5 GiB 可以給之後用 LFS 的資料集。用量可在 GitHub 帳號設定的帳單（Billing）頁面查看。

## 新增資料集的規則

1. 每個資料集一個子資料夾，名稱用「來源＋年份＋題目」，例如 `ICCAD2023_ProblemB/`。
2. 子資料夾內放：原始檔（不修改）、`SHA256SUMS`、`README.md`（來源網址、下載日期、內容表、還原指令、沒有收錄的檔案）。
3. 單檔超過 49 MiB 就切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……），用一般 git 存放。GitHub 單檔上限是 100 MiB，超過 50 MiB 會出現警告。
4. 單次 push 不超過 2 GB；整個 repo 盡量維持在 5 GB 以內。超過約 1 GB 的資料集改用 Git LFS（先確認上面的額度）或另開 repo。
5. 有授權限制（例如只限學術使用）的檔案、第三方程式和他人的文件不收錄，只在 README 註明到哪裡下載。

```
eda-benchmarks/
├── README.md              ← 這份總索引
└── <資料集名稱>/           ← 例如 ICCAD2023_ProblemB/
    ├── README.md
    ├── SHA256SUMS
    └── 原始檔或 .partNN 分割檔
```

## 相關

- [OpenROAD-flow-scripts](https://github.com/chihyu-wang-tsmc/OpenROAD-flow-scripts)（fork）：OpenROAD 的 RTL-to-GDS 流程腳本，內含多個開源設計與平台設定。
- [OpenLayout](https://github.com/chihyu-wang-tsmc/OpenLayout)（fork，GPL-3.0）：PDAgent-Bench 作者的 OpenROAD 多 agent 實體設計流程。它用的 PlaceReasoner-Bench 測資就是 `PDAgent-Bench/PlaceReasoner-Bench/`，使用方式寫在 [`PDAgent-Bench/README.md`](PDAgent-Bench/README.md)。

最後更新：2026-12-17
