# CircuitNet 3.0 資料集（ICLR 2026）

來源：Hugging Face [SKLP-EDA-LAB/CircuitNet3.0](https://huggingface.co/datasets/SKLP-EDA-LAB/CircuitNet3.0)，revision `5683d95097bb27bb380f135101d7da6991025557`（2026-05-07）。程式碼和說明在 [sklp-eda-lab/iclr-circuitnet_3.0](https://github.com/sklp-eda-lab/iclr-circuitnet_3.0)。2026-12-07 下載，原始資料共 3 個檔案、1,032,709,126 bytes，每個檔案都和 Hugging Face 記錄的雜湊值核對過，內容沒有修改。

授權：Apache-2.0（資料集卡片標示）。上游沒有附授權全文，`LICENSE` 是 Apache License 2.0 的標準全文。

CircuitNet 3.0 是 ICLR 2026 論文 [CircuitNet 3.0: A Multi-Modal Dataset with Task-Oriented Augmentation for AI-Driven Circuit Design](https://openreview.net/forum?id=lEDb4gQ4dB) 的資料集，用 RTL 和合成後的 netlist 在設計早期預測時序和功耗。它和 28nm、14nm 版的 CircuitNet（壅塞、DRC、IR drop 預測）是不同的資料，那兩版沒有收在這裡。

## zip 裡的內容

解開後是 `circuitNetv3/`，共 47,661 個檔案、14,548,026,458 bytes（約 14.5 GB）：

| 路徑 | 內容 | 檔案數 | 解壓後大小（bytes） |
|---|---|---|---|
| `dataset/RTL/` | 原始 RTL（Verilog），檔名是 `<編號>.<模組名>.<clock 名>.v` | 902 | 2,988,093 |
| `dataset/Netlist/` | Synopsys DC Ultra 合成的 gate-level netlist | 475 | 40,047,891 |
| `dataset/Final/` | 2,004 個設計，每個設計一個資料夾（`<編號>_<模組名>/`），內有 `final_netlist.v`、`feature.json`、`power_summary.txt` | 6,012 | 3,150,002,936 |
| `dataset_augment/RTL/` | 用 AST 變異擴增出來的 RTL 變體 | 5,097 | 16,328,173 |
| `dataset_augment/Netlist/` | 擴增變體的合成 netlist | 10,271 | 735,354,978 |
| `dataset_augment/Final/` | 8,301 個擴增設計，檔案和 `dataset/Final/` 相同 | 24,903 | 10,603,253,351 |
| `dataset_augment/ast_mutator.py` | 產生擴增變體的 AST 變異程式 | 1 | 51,036 |

`Final/` 每個設計資料夾裡的三個檔案：

- `final_netlist.v`：最終的 gate-level netlist。
- `feature.json`：每個 cell instance 一筆，有 cell 名稱、驅動強度、fanout 數、負載與電阻、每條 timing arc 的輸入／輸出 slew 和 delay，以及 AT（arrival time）、slack、setup。時序標籤在這裡。
- `power_summary.txt`：一行總功耗，例如 `Total Power: 1.80141178`。

注意：

- 論文寫的是 8,659 個 RTL 設計、擴增後 15,863 個實例；這個 zip 的 `Final/` 合計 10,305 個（2,004＋8,301），以實際檔案為準。
- zip 裡沒有 layout 檔（DEF、GDS 等）。資料集卡片說 layout 檔案太大，會分批上傳，或寫信向作者索取。
- 上游刻意沒附製程 PDK 和標準元件庫。netlist 裡的 cell（例如 `BUFX12`、`NOR3X8`）沒有對應的 .lib，無法用同一套元件庫重跑合成或時序分析，只能直接用已經算好的特徵和標籤。

## 檔案

- `circuitNetv3.zip.part00`–`part20`：原始 `circuitNetv3.zip`（1,032,704,519 bytes）切成 21 份，每份 49 MiB，最後一份較小。
- `HF_README.md`：原始資料集卡片（Hugging Face 上的 `README.md`）。
- `MANIFEST.tsv`：Hugging Face 上 3 個原始檔的路徑、大小、SHA-256、核對方式和在這裡的檔名。`lfs-verified` 表示 SHA-256 和 Hugging Face 的 LFS 紀錄相同；`git-oid-verified` 表示 git blob 雜湊和 Hugging Face 的紀錄相同。
- `LICENSE`：Apache License 2.0 全文。
- `SHA256SUMS`：合併後的 `circuitNetv3.zip` 和上面其他檔案的 SHA-256。

沒有收錄：Hugging Face 的 `.gitattributes`（只是 LFS 設定）。

## 使用

從 eda-benchmarks 下載時：

```bash
cd CircuitNet3
cat circuitNetv3.zip.part* > circuitNetv3.zip
sha256sum -c SHA256SUMS
unzip -q circuitNetv3.zip      # 解出 circuitNetv3/，約 14.5 GB
```

從 [eda-benchmarks-part5](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part5)（`part00`–`part09`）和 [eda-benchmarks-part6](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part6)（`part10`–`part20`）下載時，兩個 repo 都要：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/eda-benchmarks-part5.git
git clone --depth 1 https://github.com/chihyu-wang-tsmc/eda-benchmarks-part6.git
cd eda-benchmarks-part5/CircuitNet3
cat circuitNetv3.zip.part* ../../eda-benchmarks-part6/CircuitNet3/circuitNetv3.zip.part* > circuitNetv3.zip
sha256sum -c SHA256SUMS
unzip -q circuitNetv3.zip
```
