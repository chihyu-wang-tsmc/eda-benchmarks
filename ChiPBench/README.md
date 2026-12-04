# ChiPBench 資料集（NeurIPS 2025 版，20 個設計）

來源：Hugging Face [MIRA-Lab/ChiPBench-D](https://huggingface.co/datasets/MIRA-Lab/ChiPBench-D)，revision `7dbe2a0a6af5b72017c323cf74b30dbcb7814baf`。程式碼在 [MIRALab-USTC/ChiPBench](https://github.com/MIRALab-USTC/ChiPBench)。2026-12-05 下載，原始資料共 366 個檔案、2,679,665,462 bytes，每個檔案都用 Hugging Face 提供的 SHA-256 核對過，內容沒有修改。

授權：BSD-3-Clause（資料集卡片標示）。

ChiPBench 是 NeurIPS 2025 Datasets and Benchmarks Track 的論文，用 20 個開源設計、NanGate45 製程和 OpenROAD 完整流程，評估 AI 擺放演算法對最終 PPA 的影響。

## 每個設計的內容

```
<設計名稱>/
├── def/pre_place.def       # 完成 floorplan，macro 和 standard cell 都還沒擺
├── def/macro_placed.def    # macro 已用 OpenROAD 的 Hier-RTLMP 擺好，standard cell 還沒擺
├── lef/                    # 這個設計用的 LEF
├── lib/                    # 這個設計用的 LIB
├── <設計名稱>.v             # 合成後的 netlist
└── constraint.sdc          # 時序限制
```

每個設計都正好有這兩個 DEF。各設計的檔案數不同，是因為 macro（記憶體）的 LEF／LIB 數量不同。

## 檔案

每個設計打包成一個 `designs/<設計名稱>.tar.gz`（解開後是 `<設計名稱>/`），都小於 49 MiB，不用分割。

| 設計 | 原始檔案數 | 原始大小（bytes） | 壓縮後（bytes） |
|---|---|---|---|
| `ariane133` | 9 | 162,177,640 | 11,405,525 |
| `ariane136` | 9 | 165,851,708 | 11,649,809 |
| `ariane81` | 19 | 144,261,513 | 10,673,285 |
| `bp` | 17 | 492,751,401 | 18,009,986 |
| `bp68` | 45 | 245,840,782 | 11,505,395 |
| `bp_be` | 13 | 49,606,945 | 4,514,464 |
| `bp_be12` | 19 | 39,571,369 | 3,924,170 |
| `bp_fe` | 13 | 32,483,563 | 3,348,688 |
| `bp_fe38` | 21 | 30,725,743 | 3,214,048 |
| `bp_multi` | 19 | 162,917,223 | 9,814,272 |
| `bp_multi57` | 43 | 145,535,279 | 9,154,219 |
| `dft68` | 15 | 38,685,959 | 3,731,738 |
| `ethernet` | 9 | 32,182,113 | 3,382,569 |
| `isa_npu` | 13 | 499,352,633 | 22,053,831 |
| `mor1kx` | 21 | 108,426,141 | 5,642,658 |
| `or1200` | 21 | 30,667,481 | 3,046,219 |
| `swerv_wrapper` | 13 | 80,901,087 | 7,469,892 |
| `swerv_wrapper43` | 19 | 81,334,246 | 7,447,246 |
| `VeriGPU` | 11 | 59,059,100 | 5,707,640 |
| `vga_lcd` | 13 | 77,315,249 | 7,768,020 |

其他檔案：

- `HF_README.md`：原始資料集卡片。
- `chipbench_meta_data.json`、`download_dataset.py`：原始的 Croissant 中繼資料和下載腳本。
- `MANIFEST.tsv`：原始 366 個檔案的路徑、大小和 SHA-256。

## 使用

```bash
cd ChiPBench
sha256sum -c SHA256SUMS
mkdir -p data && for t in designs/*.tar.gz; do tar -xzf "$t" -C data; done
```

解開後的 `data/` 和 Hugging Face 上的目錄結構相同，可以對照 `MANIFEST.tsv` 核對每個檔案。

## 版本注意

ChiPBench 的 arXiv v2（2024 年 12 月）列的 20 個設計和 NeurIPS 版不一樣（例如 8051、CAN-Bus、picorv、serv、sha256、toygpu），這裡收的是 NeurIPS 版，EGGPlacer 用的也是這一版。
