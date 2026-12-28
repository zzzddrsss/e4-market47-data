# e4-market47-data

E4 47 维（19 横截面 + 28 市场聚合）的**每日只读产物**。本仓只放产物，不含代码与基底。

- `latest.json`：指针（`as_of` / `file` / `bytes` / `caliber_fingerprint`），端上轮询这个文件即可
- `daily/<as_of>.json`、`daily/<as_of>.json.gz`：最新一份当日产物（几十 KB）
- `manifest.json`：历史日产物索引（含 sha256），用于版本核对与回溯（不再按天数裁剪）
- 历史归档：旧日期产物在每次发布后自动移入公开归档仓 `zzzddrsss/json-data`
  （`e4-market47-data/daily/<as_of>.json` 及 `.gz`）永久保存；本仓 `daily/` 只保留最新一份

口径指纹 `caliber_fingerprint` 与端上不一致时应拒绝参与动作判定，只作为背景信息。
