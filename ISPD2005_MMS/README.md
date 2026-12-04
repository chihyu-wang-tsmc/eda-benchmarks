# MMS（Modern Mixed-Size）擺放測資，DREAMPlace 修改版

MMS 測資由 Jackey Z. Yan、Natarajan Viswanathan、Chris Chu 在 DAC 2009 提出，從 ISPD 2005／2006 擺放測資改成 macro 可以移動的版本。原作者的下載點已經找不到，這裡收的是 [DREAMPlace](https://github.com/limbo018/DREAMPlace) README 提供的修改版：macro 可移動、I/O pad 固定。2026-12-05 從 DREAMPlace README 連結的 Dropbox 下載，內容沒有修改。

| 檔案 | 內容 | 大小（bytes） | 存放方式 |
|---|---|---|---|
| `mms_mod.zip` | 16 個設計的 Bookshelf 檔：adaptec1–5、bigblue1–4、newblue1–7 | 346,163,611 | 切成 7 份 |

壓縮檔裡有 4 個原檔就帶著的 vim 暫存檔（`.swp`），可以忽略。

## 使用

```bash
cd ISPD2005_MMS
cat mms_mod.zip.part* > mms_mod.zip
sha256sum -c SHA256SUMS
unzip mms_mod.zip            # 解出 mms/adaptec1/ … mms/newblue7/
```

## 用到這套測資的研究

- MacroDiff+（IJCAI 2026）：用其中 8 個設計（adaptec1–4、bigblue1–4）。它的 README 要求的目錄結構是 `benchmarks/mms/adaptec1/…`，和這包解開後相同；另外還需要原始 ISPD 2005 測資來判斷哪些是 macro，原始版在 [VeoPlace_benchmarks](https://github.com/chihyu-wang-tsmc/VeoPlace_benchmarks) 的 ChiPFormer 測資包裡。
