# UMA 模型權重（uma-s-1p1）

UMA 是 Meta FAIR Chemistry 的通用原子模型，可以快速計算分子的能量和受力。[tsfinder](https://github.com/chihyu-wang-tsmc/tsfinder) 的行程二（`search`）可以用它篩選過渡態候選，指令是 `--surface uma`。

權重有 1.17 GB，超過 GitHub 單檔 100 MB 的上限，所以切成 14 塊放在 `parts/`，內容沒有修改。

| 檔案 | 用途 |
|---|---|
| `parts/` | 模型權重 `uma-s-1p1.pt` 的分塊，共 1,173,759,575 bytes |
| `references/` | 元素參考能量，fairchem 載入模型時需要 |
| `install.py` | 合併分塊、核對校驗碼，並放進 fairchem 的快取 |
| `LICENSE`、`USE_POLICY.md` | 授權條款與使用規範 |

## 安裝

在 Linux 或 WSL 執行，需要 Python 3.8 以上，不用安裝其他套件：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/UMA-checkpoint
cd UMA-checkpoint
python3 install.py
```

模型會放到 `~/.cache/fairchem`，已有的檔案不會被覆蓋。過程約需 4 GB 空間。

## 在 tsfinder 使用

`HF_HUB_OFFLINE=1` 會讓程式只用本機檔案，不連線到 HuggingFace：

```bash
export HF_HUB_OFFLINE=1
uv run --no-sync --with fairchem-core==2.21.0 python -m tsfind.cli search rxn4_ring6_open_33 --surface uma --device cuda --out out/uma
```

要先在同一個 `--out` 跑過 `endpoints`。`fairchem-core` 請用 2.21.0。

## 來源與授權

| 項目 | 內容 |
|---|---|
| 來源 | HuggingFace [facebook/UMA](https://huggingface.co/facebook/UMA)，版本 `8ef2cf78aad94956227a2dc7d59051a73b4a35ce` |
| SHA-256（合併後的權重） | `07068e9c76702ca173d13155095f2117c1b327ec228557e64cd2709c777b824a` |
| 授權 | FAIR Chemistry License v1，全文在 `LICENSE` |

- 使用這些檔案就要遵守 `LICENSE` 和 `USE_POLICY.md`。
- 再提供給別人時，要沿用同樣的條款，並附上 `LICENSE`。
- 發表研究結果時，要註明使用了這個模型。

各分塊的 SHA-256 在 `SHA256SUMS`。
