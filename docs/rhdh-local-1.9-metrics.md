# RHDH Local 1.9 が公開する Prometheus メトリクス

> 対象: `quay.io/rhdh-community/rhdh:1.9` を rhdh-local の `compose.yaml` で起動した構成
> 本ドキュメントは `redhat-developer/rhdh` の `release-1.9` ブランチ (コミット `9b89d4e6afb2a016ec02122a231d9922cbc67a70`) のソースを根拠としている。

## 1. 概要

RHDH 1.9 は **OpenTelemetry SDK + Prometheus Exporter** によってメトリクスを公開する。エンドポイントはコンテナ内部の `http://0.0.0.0:9464/metrics` (Prometheus エクスポーターの既定ポート) で、`app-config.yaml` 側のメトリクス用設定は不要 (計装はコンテナイメージ内の `instrumentation.js` で完結している)。

ただし `rhdh-local` の既定 [`compose.yaml`](https://github.com/redhat-developer/rhdh-local/blob/main/compose.yaml) は **9464 番ポートを公開していない**。ホスト側から `/metrics` を取得するには、後述の手順 (4 章) のいずれかが必要になる。

## 2. 対象バージョンと依存

| 項目 | 値 |
| --- | --- |
| イメージ | `quay.io/rhdh-community/rhdh:1.9` (`default.env` の `RHDH_IMAGE` 既定値) |
| 最新パッチ | 1.9.4 (2026-04 時点) |
| 計装ファイル | [`packages/backend/src/instrumentation.js`](https://github.com/redhat-developer/rhdh/blob/9b89d4e6afb2a016ec02122a231d9922cbc67a70/packages/backend/src/instrumentation.js) |
| 起動方法 | Dockerfile `ENTRYPOINT` で `node --require ./instrumentation.js packages/backend ...` |
| Backstage backend-defaults | 0.13.3 |
| `@opentelemetry/sdk-node` | 0.57.2 |
| `@opentelemetry/exporter-prometheus` | 0.57.2 |
| `@opentelemetry/auto-instrumentations-node` | 0.58.1 |
| `@opentelemetry/instrumentation-runtime-node` | 0.14.0 |
| `@opentelemetry/host-metrics` | 0.36.0 |
| `@opentelemetry/api` | 1.9.0 |
| `@opentelemetry/sdk-metrics` | 1.30.1 |

## 3. メトリクス公開の仕組み

### 3.1 計装スタック

`instrumentation.js` (release-1.9 で確認済み) は以下の通り:

```js
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { RuntimeNodeInstrumentation } = require('@opentelemetry/instrumentation-runtime-node');
const { PrometheusExporter } = require('@opentelemetry/exporter-prometheus');
const { HostMetrics } = require('@opentelemetry/host-metrics');
const { metrics } = require('@opentelemetry/api');

// Metrics will be exported to localhost:9464/metrics
const prometheus = new PrometheusExporter();
const sdk = new NodeSDK({
  metricReader: prometheus,
  instrumentations: [
    getNodeAutoInstrumentations(),
    new RuntimeNodeInstrumentation(),
  ],
});
sdk.start();

const hostMetrics = new HostMetrics({ meterProvider: metrics.getMeterProvider() });
hostMetrics.start();
```

ポイント:

- 旧来の `prom-client` / `express-prom-bundle` は **使用していない**。RHDH のソースを `grep` しても `metrics.createCounter` 等の独自 OTel 計装は無く、`prom-client` 由来の `catalog_*` メトリクス (例: `catalog_stitched_entities_count`) は**この経路では出力されない**点に注意。
- `PrometheusExporter` の既定リッスンアドレスは `0.0.0.0:9464` (パス `/metrics`)。`OTEL_EXPORTER_PROMETHEUS_HOST` / `OTEL_EXPORTER_PROMETHEUS_PORT` で上書き可能。
- `auto-instrumentations-node` は既定で `instrumentation-fs` と `instrumentation-host-metrics` を除外している (`@opentelemetry/auto-instrumentations-node/src/utils.ts` 参照)。`HostMetrics` は本コード側で別途明示的に start している。
- 主要な自動計装: `http`, `express`, `dns`, `net`, `pg`, `knex`, `pino`/`winston`, `runtime-node`, ほか多数。

### 3.2 Backstage コア側のメトリクス

Backstage backend (`backend-defaults` 0.13.3 や `plugin-catalog-backend` 3.2.0 など) は `MetricsService` (OTel Meter ラッパー) を通じてカタログ・スキャフォルダ・スケジューラ等の指標を OTel に登録する。これらは `instrumentation.js` 経由で同一の `MeterProvider` に紐付くため、`PrometheusExporter` から取得できる。

例 (upstream の現行コードから抽出):

| OTel 名 | Prometheus 名 (※ 変換規則 → 3.3) | プラグイン |
| --- | --- | --- |
| `catalog.processed.entities.count` (Counter) | `catalog_processed_entities_count_total` | catalog-backend |
| `catalog.processing.duration` (Histogram, sec) | `catalog_processing_duration_*` | catalog-backend |
| `catalog.processors.duration` (Histogram, sec) | `catalog_processors_duration_*` | catalog-backend |
| `catalog.processing.queue.delay` (Histogram, sec) | `catalog_processing_queue_delay_*` | catalog-backend |
| `catalog.stitched.entities.count` (Counter) | `catalog_stitched_entities_count_total` | catalog-backend (stitching) |
| `catalog.stitching.duration` (Histogram, sec) | `catalog_stitching_duration_*` | catalog-backend (stitching) |
| `catalog_entities_count` (ObservableGauge) | `catalog_entities_count` | catalog-backend (database) |
| `scaffolder.task.count` (Counter) | `scaffolder_task_count_total` | scaffolder-backend |
| `scaffolder.task.duration` (Histogram) | `scaffolder_task_duration_*` | scaffolder-backend |
| `scaffolder.step.count` (Counter) | `scaffolder_step_count_total` | scaffolder-backend |
| `scaffolder.step.duration` (Histogram) | `scaffolder_step_duration_*` | scaffolder-backend |
| `backend_tasks.task.runs.count` (Counter) | `backend_tasks_task_runs_count_total` | backend-defaults (scheduler) |
| `backend_tasks.task.runs.duration` (Histogram, sec) | `backend_tasks_task_runs_duration_*` | backend-defaults (scheduler) |
| `backend_tasks.task.runs.started` (Gauge, sec) | `backend_tasks_task_runs_started` | backend-defaults (scheduler) |
| `backend_tasks.task.runs.completed` (Gauge, sec) | `backend_tasks_task_runs_completed` | backend-defaults (scheduler) |

> 注: 上の名前は upstream `master` から抽出した。`backend-defaults@0.13.3` / `catalog-backend@3.2.0` 時点でも同名・同型の計装が存在することは [`progressTracker.ts`](https://github.com/backstage/backstage/blob/master/plugins/catalog-backend/src/stitching/progressTracker.ts) と [`DefaultCatalogProcessingEngine.ts`](https://github.com/backstage/backstage/blob/master/plugins/catalog-backend/src/processing/DefaultCatalogProcessingEngine.ts) のコメントから確認できるが、新規メトリクスが追加されている可能性は否定できない。**最終確定は 6 章の実測で行う**こと。
>
> なお同コード内には旧 `prom-client` 系の `catalog_processed_entities_count` (Counter) / `catalog_processing_duration_seconds` (Summary) なども `DEPRECATED` コメント付きで残っているが、RHDH 1.9 の `instrumentation.js` は `prom-client` の registry を expose しないため `:9464/metrics` には**現れない**。

### 3.3 OTel → Prometheus の命名変換ルール

`@opentelemetry/exporter-prometheus` の `PrometheusSerializer` ([source](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-exporter-prometheus/src/PrometheusSerializer.ts)) が適用する変換:

- 名前: `[^a-zA-Z0-9_:]` を `_` に置換し、連続する `_` を畳む。実質「ドット → アンダースコア」と理解してよい。
- Counter (Monotonic Sum): 末尾に `_total` を付与。
- Histogram: `_bucket` / `_sum` / `_count` の系列を生成。
- ユニット: **メトリック名にサフィックスは付与されない**。`# UNIT <name> seconds` の注釈行のみが追加される (Prometheus 標準の `_seconds`/`_bytes` suffix とは異なる)。
- リソース属性は `target_info{job=..., instance=...}` という単一の `gauge` で公開される。スコープ情報は `otel_scope_*` ラベルが付与される。

## 4. rhdh-local で `/metrics` を取得する方法

rhdh-local 既定の `compose.yaml` は `7007:7007` と `127.0.0.1:9229:9229` のみ公開しており、**9464 は publish されていない**。以下のいずれかで取得する。

### 4.1 方法 A: コンテナ内部から `docker compose exec` で取得 (推奨)

`compose.yaml` を変更せずに済む。

```bash
# 1. クローン
git clone https://github.com/redhat-developer/rhdh-local.git
cd rhdh-local
git rev-parse HEAD                                   # 再現用にコミット SHA をメモ

# 2. 起動 (初回は dynamic-plugins のインストール完了まで数分かかる)
docker compose up -d
until curl -fsS http://localhost:7007/healthcheck >/dev/null 2>&1; do sleep 3; done

# 3. メトリクス取得 (アイドル時)
docker compose exec -T rhdh bash -lc \
  'node -e "require(\"http\").get(\"http://localhost:9464/metrics\", r => r.pipe(process.stdout))"' \
  > /tmp/metrics-idle.txt
```

`wget` / `curl` がイメージに無いケースを想定して Node でフェッチしている。バイナリの有無に依らず確実。

### 4.2 方法 B: `compose.yaml` を編集して 9464 を publish

`rhdh` サービスの `ports:` に `"127.0.0.1:9464:9464"` を追記すれば、ホストから直接 `curl http://127.0.0.1:9464/metrics` で取得できる。Prometheus を `host.docker.internal` 経由で scrape する場合などに便利。

```yaml
  rhdh:
    ...
    ports:
      - "7007:7007"
      - "127.0.0.1:9229:9229"
      - "127.0.0.1:9464:9464"   # 追記
```

### 4.3 方法 C: Prometheus サイドカーを compose に追加

恒常的に集めるなら `prom/prometheus` を同じ compose ネットワーク内に追加し、`scrape_configs` で `rhdh:9464` を targets に指定するのが素直 (Docker Compose 内では DNS でサービス名解決できるためポート公開不要)。`rhdh` 本体パッケージにも参考用 [`prometheus.yml`](https://github.com/redhat-developer/rhdh/blob/release-1.9/packages/backend/prometheus.yml) と `start:prometheus` スクリプトがある。

## 5. メトリクス分類 (源泉ベース)

実機で取得可能なメトリクスを、出典パッケージごとに分類する。型・命名は OTel 仕様 (semconv) と `PrometheusSerializer` の変換ルールから機械的に導出した。

### 5.1 Host metrics (`@opentelemetry/host-metrics` 0.36.0)

[semconv 定義](https://github.com/open-telemetry/opentelemetry-js-contrib/blob/main/packages/host-metrics/src/semconv.ts)。

| OTel 名 | Prometheus 名 | 型 | 主なラベル | 内容 |
| --- | --- | --- | --- | --- |
| `process.cpu.time` | `process_cpu_time_total` | counter (sec) | `process.cpu.state` | プロセスの CPU 使用累計時間 (user/system) |
| `process.cpu.utilization` | `process_cpu_utilization` | gauge | `process.cpu.state` | プロセス CPU 使用率 |
| `process.memory.usage` | `process_memory_usage` | gauge (bytes) | - | プロセスメモリ常駐量 |
| `system.cpu.time` | `system_cpu_time_total` | counter (sec) | `system.cpu.state`, `system.cpu.logical_number` | ホスト CPU 累計時間 (idle/user/system/nice/iowait/interrupt 等) |
| `system.cpu.utilization` | `system_cpu_utilization` | gauge | 同上 | ホスト CPU 使用率 |
| `system.memory.usage` | `system_memory_usage` | gauge (bytes) | `system.memory.state` (`used`/`free`) | ホスト物理メモリ使用量 |
| `system.memory.utilization` | `system_memory_utilization` | gauge | 同上 | ホスト物理メモリ使用率 |
| `system.network.errors` | `system_network_errors_total` | counter | `system.device`, `network.io.direction` | NIC エラー累計 |
| `system.network.io` | `system_network_io_total` | counter (bytes) | 同上 | NIC 送受信バイト累計 |

### 5.2 Node.js Runtime (`@opentelemetry/instrumentation-runtime-node` 0.14.0)

[semconv 定義](https://github.com/open-telemetry/opentelemetry-js-contrib/blob/main/packages/instrumentation-runtime-node/src/semconv.ts)。

| OTel 名 | Prometheus 名 | 型 |
| --- | --- | --- |
| `nodejs.eventloop.delay.max` | `nodejs_eventloop_delay_max` | gauge (sec) |
| `nodejs.eventloop.delay.mean` | `nodejs_eventloop_delay_mean` | gauge (sec) |
| `nodejs.eventloop.delay.min` | `nodejs_eventloop_delay_min` | gauge (sec) |
| `nodejs.eventloop.delay.p50` | `nodejs_eventloop_delay_p50` | gauge (sec) |
| `nodejs.eventloop.delay.p90` | `nodejs_eventloop_delay_p90` | gauge (sec) |
| `nodejs.eventloop.delay.p99` | `nodejs_eventloop_delay_p99` | gauge (sec) |
| `nodejs.eventloop.delay.stddev` | `nodejs_eventloop_delay_stddev` | gauge (sec) |
| `nodejs.eventloop.time` | `nodejs_eventloop_time` | counter (sec) |
| `nodejs.eventloop.utilization` | `nodejs_eventloop_utilization` | gauge (0-1) |
| `v8js.gc.duration` | `v8js_gc_duration_*` (`bucket`/`sum`/`count`) | histogram (sec) |
| `v8js.memory.heap.limit` | `v8js_memory_heap_limit` | gauge (bytes) |
| `v8js.memory.heap.used` | `v8js_memory_heap_used` | gauge (bytes) |
| `v8js.memory.heap.space.size` | `v8js_memory_heap_space_size` | gauge (bytes) |
| `v8js.memory.heap.space.available_size` | `v8js_memory_heap_space_available_size` | gauge (bytes) |
| `v8js.memory.heap.space.physical_size` | `v8js_memory_heap_space_physical_size` | gauge (bytes) |

GC 系列とヒープスペース系列は `v8js.gc.type` (`major`/`minor`/`incremental`/`weakcb`) や `v8js.heap.space.name` (`new_space`/`old_space`/`code_space`/`map_space`/`large_object_space`/`new_large_object_space`/`code_large_object_space` 等) のラベルで分かれる。

### 5.3 HTTP 計装 (`@opentelemetry/instrumentation-http` via auto-instrumentations 0.58.1)

[HTTP 計装ソース](https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-instrumentation-http/src/http.ts)。

| OTel 名 | Prometheus 名 | 型 | 備考 |
| --- | --- | --- | --- |
| `http.server.duration` | `http_server_duration_*` | histogram (**ms**) | 旧 semconv (既定で出力) |
| `http.client.duration` | `http_client_duration_*` | histogram (**ms**) | 旧 semconv (既定で出力) |
| `http.server.request.duration` | `http_server_request_duration_*` | histogram (sec) | 新 stable semconv。`OTEL_SEMCONV_STABILITY_OPT_IN=http` または `http/dup` が必要 |
| `http.client.request.duration` | `http_client_request_duration_*` | histogram (sec) | 同上 |

主なラベル (旧 semconv): `http.method`, `http.status_code`, `http.route` (server のみ), `net.peer.name` 等。新 semconv では `http.request.method`, `http.response.status_code`, `url.scheme`, `network.protocol.version` などに置き換わる。

> 既定 (`OTEL_SEMCONV_STABILITY_OPT_IN` 未設定) では **旧 semconv のみ** が出力される。

### 5.4 その他自動計装

`auto-instrumentations-node@0.58.1` には `instrumentation-{express,koa,hapi,dns,net,pg,knex,pino,winston,grpc,...}` などが含まれる。多くは**スパン (trace) のみ**を生成し、メトリクスは出さない。`/metrics` 上で確認できるのは現状 HTTP と Runtime/Host だけになる場合が多い。実際に出力されるかは 6 章の実測で確認すること。

### 5.5 PrometheusExporter 自身が出力するメタ系列

- `target_info{job, instance, service_name, service_version, ...}` (gauge=1) — リソース属性をラベル化したもの。
- `otel_scope_info{otel_scope_name, otel_scope_version, otel_scope_schema_url}` (gauge=1) — Meter スコープごと。
- 各メトリック行に `otel_scope_name` ラベルが自動付与される。

### 5.6 RHDH 固有の追加メトリクス (Scorecard プラグイン他)

RHDH 1.9 で導入された **Scorecard プラグイン** は、メトリクスを**Backstage カタログ DB に永続化**する設計であって、Prometheus エンドポイント (`:9464/metrics`) には系列を追加**しない** ([参考: Red Hat 1.9 Scorecards ドキュメント](https://docs.redhat.com/en/documentation/red_hat_developer_hub/1.9/html-single/evaluate_project_health_using_scorecards/index))。スコアの値や収集状況は Scorecard UI / API 経由で参照する。

RBAC・Orchestrator・Bulk Import など他の RHDH 同梱プラグインのソースを `grep -r "metrics.create"` で確認した限り、`:9464/metrics` に新規系列を追加するものは無かった (release-1.9 時点)。`packages/backend/src/instrumentation.js` 以外に独自の計装登録は存在しない。

## 6. 実測フェーズ (手元で実行する手順)

4 章で取得した `/metrics` 生出力を `docs/samples/` に保存し、本ドキュメント 5 章の表と突き合わせて確定すること。雛形コマンド:

```bash
# 取得 → サンプル保存
mkdir -p docs/samples
docker compose -f /path/to/rhdh-local/compose.yaml exec -T rhdh bash -lc \
  'node -e "require(\"http\").get(\"http://localhost:9464/metrics\", r => r.pipe(process.stdout))"' \
  > docs/samples/metrics-idle.txt

# UI を一通り叩いた後にもう一度取得
for i in $(seq 1 30); do
  curl -sf http://localhost:7007/api/catalog/entities >/dev/null || true
  curl -sf 'http://localhost:7007/api/search/query?term=test' >/dev/null || true
done
sleep 5
docker compose -f /path/to/rhdh-local/compose.yaml exec -T rhdh bash -lc \
  'node -e "require(\"http\").get(\"http://localhost:9464/metrics\", r => r.pipe(process.stdout))"' \
  > docs/samples/metrics-after-traffic.txt

# 出現メトリクスの一覧
grep -E '^# (HELP|TYPE|UNIT) ' docs/samples/metrics-after-traffic.txt | sort -u
```

機微情報 (token / secret / password) が含まれないかを `grep -iE 'token|secret|password' docs/samples/*.txt` で念のため確認する。

## 7. 既知の制約と注意点

- **認証なしで公開される**。9464 を外部に晒す場合はリバースプロキシ + 認証が必須。Prometheus / Grafana Agent を同一 compose ネットワーク内に置く構成 (4.3) が安全。
- **マルチプロセス前提の集計には未対応**。Backstage backend を複数レプリカで動かす場合、各プロセスがそれぞれ `:9464` を持つため、Prometheus 側で集約する。
- **OTel ↔ Prometheus 命名規則の差**。`unit: 'seconds'` を指定しても Prometheus 名に `_seconds` サフィックスは付かない。Backstage コード内のコメント等にある「`catalog_processing_duration_seconds`」は旧 prom-client 系列の名前であって、本エンドポイントには現れない。
- **`OTEL_SEMCONV_STABILITY_OPT_IN`** を設定すると HTTP メトリクスの旧 / 新 semconv 切替が可能。新規構築なら `http/dup` で両方出してダッシュボードを移行するのが定石。
- **`OTEL_EXPORTER_PROMETHEUS_HOST` / `OTEL_EXPORTER_PROMETHEUS_PORT`** で 9464 番ポートを変更できる。

## 8. Prometheus からの scrape 例

`rhdh-local` と同じ compose ネットワーク内に Prometheus を置く場合の最小設定:

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: rhdh
    static_configs:
      - targets: ['rhdh:9464']
```

compose に追記する場合:

```yaml
  prometheus:
    image: docker.io/prom/prometheus:latest
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
```

## 9. 参考資料

- RHDH release-1.9 計装ソース: <https://github.com/redhat-developer/rhdh/blob/9b89d4e6afb2a016ec02122a231d9922cbc67a70/packages/backend/src/instrumentation.js>
- rhdh-local: <https://github.com/redhat-developer/rhdh-local>
- Red Hat Developer Hub 1.9 Monitoring and Logging: <https://docs.redhat.com/en/documentation/red_hat_developer_hub/1.9/html/monitoring_and_logging/> (Red Hat サブスクリプション認証が必要)
- Red Hat Developer Hub 1.9 Scorecards: <https://docs.redhat.com/en/documentation/red_hat_developer_hub/1.9/html-single/evaluate_project_health_using_scorecards/index>
- OpenTelemetry JS Prometheus Exporter (命名変換): <https://github.com/open-telemetry/opentelemetry-js/tree/main/experimental/packages/opentelemetry-exporter-prometheus>
- `@opentelemetry/host-metrics` semconv: <https://github.com/open-telemetry/opentelemetry-js-contrib/blob/main/packages/host-metrics/src/semconv.ts>
- `@opentelemetry/instrumentation-runtime-node` semconv: <https://github.com/open-telemetry/opentelemetry-js-contrib/blob/main/packages/instrumentation-runtime-node/src/semconv.ts>
- `@opentelemetry/instrumentation-http`: <https://github.com/open-telemetry/opentelemetry-js/blob/main/experimental/packages/opentelemetry-instrumentation-http/src/http.ts>
- Backstage カタログ計装 (現行 master): [`progressTracker.ts`](https://github.com/backstage/backstage/blob/master/plugins/catalog-backend/src/stitching/progressTracker.ts), [`DefaultCatalogProcessingEngine.ts`](https://github.com/backstage/backstage/blob/master/plugins/catalog-backend/src/processing/DefaultCatalogProcessingEngine.ts), [`PluginTaskSchedulerImpl.ts`](https://github.com/backstage/backstage/blob/master/packages/backend-defaults/src/entrypoints/scheduler/lib/PluginTaskSchedulerImpl.ts)
