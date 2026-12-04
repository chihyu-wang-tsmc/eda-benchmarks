# ICCAD 2004 IBM 混合尺寸擺放測資（IBM-MSwPins）

來源：[ICCAD04 Mixed-size Placement Benchmarks](https://vlsicad.eecs.umich.edu/BK/ICCAD04bench/)（GSRC Bookshelf，作者 Saurabh Adya、Igor Markov、Shubhyant Chaturvedi）。2026-12-05 從密西根大學官方頁下載，內容沒有修改。

IBM-MSwPins 是 ISPD 2002 IBM 混合尺寸擺放測資的改良版，macro 有非方形的長寬比，每個 cell 和 macro 都有接腳位置。兩包都含 ibm01–ibm18 共 18 個設計。

| 檔案 | 內容 | 大小（bytes） | 存放方式 |
|---|---|---|---|
| `ibmMSWpinsICCAD04Bench_LEFDEF.tar.gz` | 每個設計的 `.lef`、`.def`、`.aux` 和一個 `_script.se` 腳本 | 48,017,513 | 完整檔 |
| `ibmMSWpinsICCAD04Bench_BOOKSHELF.tar.gz` | 每個設計的 Bookshelf 檔（`.nodes`、`.nets`、`.pl`、`.scl`、`.wts`、`.aux`） | 55,819,375 | 切成 2 份 |

## 使用

```bash
cd ICCAD2004_IBM
cat ibmMSWpinsICCAD04Bench_BOOKSHELF.tar.gz.part* > ibmMSWpinsICCAD04Bench_BOOKSHELF.tar.gz
sha256sum -c SHA256SUMS
mkdir -p lefdef bookshelf
tar -xzf ibmMSWpinsICCAD04Bench_LEFDEF.tar.gz -C lefdef
tar -xzf ibmMSWpinsICCAD04Bench_BOOKSHELF.tar.gz -C bookshelf
```

## 和其他 repo 裡的 IBM 測資

- [VeoPlace_benchmarks](https://github.com/chihyu-wang-tsmc/VeoPlace_benchmarks) 的 ChiPFormer 測資包只有 ibm01–06（Bookshelf）。
- [MacroPlacement](https://github.com/chihyu-wang-tsmc/MacroPlacement/tree/no-datasets) 的 `Testcases/ICCAD04/` 是轉成 Circuit Training protobuf 格式的版本，沒有 ibm05（ibm05 沒有 macro）。
- 這裡是官方原始版，ChipDiffusion 用的就是 LEF/DEF 版的 ibm01–18。

## 沒有收錄的檔案

- 同一頁的 Faraday 測資（`FARADAY_ICCAD04Bench.tar.gz`）：①～⑥ 的研究都沒有用到。
- 頁面上的論文 PDF：屬於期刊和會議的出版品。
