# rhdh-metrics-research

Red Hat Developer Hub (RHDH) が公開する Prometheus メトリクスを、バージョンごとに調査して残すリポジトリ。

## ドキュメント

- [RHDH Local 1.9 が公開する Prometheus メトリクス](docs/rhdh-local-1.9-metrics.md)
  - 計装は OpenTelemetry SDK + Prometheus Exporter (`:9464/metrics`)
  - `rhdh-local` 既定 `compose.yaml` は 9464 を publish しないため `docker compose exec` 経由で取得する手順を記載
  - Host metrics / Node.js runtime / HTTP / Backstage コアの各メトリクスを源泉ベースで分類

## 実機ダンプの追加方法

`docs/rhdh-local-1.9-metrics.md` 6 章の手順で `/metrics` 出力を取得し、`docs/samples/metrics-*.txt` として追加する。実機出力と doc 5 章の表を突き合わせることで、本ドキュメントの内容を確定する。
