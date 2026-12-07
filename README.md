# eda-benchmarks-part6（CircuitNet 3.0 後半）

[eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks) 裡的 `CircuitNet3/`（CircuitNet 3.0，ICLR 2026，RTL／netlist 階段的時序和功耗預測資料）約 1.03 GB。為了給有大小限制的鏡像工具下載，分成兩個 repo：

- [eda-benchmarks-part5](https://github.com/chihyu-wang-tsmc/eda-benchmarks-part5)（約 514 MB）：`CircuitNet3/circuitNetv3.zip.part00`–`part09` 和說明檔
- 這個 repo（約 519 MB）：`part10`–`part20` 和同一份說明檔

兩個都下載後，這樣組回原始 zip：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/eda-benchmarks-part5.git
git clone --depth 1 https://github.com/chihyu-wang-tsmc/eda-benchmarks-part6.git
cd eda-benchmarks-part5/CircuitNet3
cat circuitNetv3.zip.part* ../../eda-benchmarks-part6/CircuitNet3/circuitNetv3.zip.part* > circuitNetv3.zip
sha256sum -c SHA256SUMS
unzip -q circuitNetv3.zip      # 解出 circuitNetv3/，約 14.5 GB
```

資料來源、內容和授權（Apache-2.0）寫在 [`CircuitNet3/README.md`](CircuitNet3/README.md)。
