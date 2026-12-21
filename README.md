# e4-market47-data

E4 47 维（19 横截面 + 28 市场聚合）的**每日只读产物**。本仓只放产物，不含代码与基底。

- `latest.json`：指针（`as_of` / `file` / `bytes` / `caliber_fingerprint`），端上轮询这个文件即可
- `daily/<as_of>.json`、`daily/<as_of>.json.gz`：当日产物（几十 KB）
- `manifest.json`：近 30 天索引（含 sha256），用于版本核对与回溯

口径指纹 `caliber_fingerprint` 与端上不一致时应拒绝参与动作判定，只作为背景信息。
