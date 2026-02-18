## Docs
- [[KV Memo|docs-KV_MEMO]]
- [[HLD|docs-HLD]]
- [[LLD|docs-LLD]]
- [[Protocol|docs-PROTOCOL]]
- [[Deployment|docs-DEPLOYMENT]]
- [[Benchmarks|docs-BENCHMARKS]]

---

## Source Overview
- [[Main|src-main]]

### common/
- [[status.h|src-common-status]]
- [[config.h|src-common-config]]
- [[logger.h|src-common-logger]]
- [[time.h|src-common-time]]

### protocol/
- [[buffer.h|src-protocol-buffer]]
- [[request.h|src-protocol-request]]
- [[response.h|src-protocol-response]]
- [[framing.h|src-protocol-framing]]
- [[parser.h|src-protocol-parser]]
- [[serializer.h|src-protocol-serializer]]

### net/
- [[tcp_server.h|src-net-tcp_server]]
- [[connection.h|src-net-connection]]
- [[connection_manager.h|src-net-connection_manager]]

### server/
- [[server_app.h|src-server-server_app]]
- [[dispatcher.h|src-server-dispatcher]]
- [[thread_pool.h|src-server-thread_pool]]
- [[command_registry.h|src-server-command_registry]]
- [[command_handler.h|src-server-command_handler]]
- [[request_context.h|src-server-request_context]]

### core/
- [[kv_engine.h|src-core-kv_engine]]
- [[shard_manager.h|src-core-shard_manager]]
- [[shard.h|src-core-shard]]
- [[entry.h|src-core-entry]]
- [[lru_cache.h|src-core-lru_cache]]
- [[ttl_index.h|src-core-ttl_index]]

### eviction/
- [[ttl_manager.h|src-eviction-ttl_manager]]
- [[eviction_manager.h|src-eviction-eviction_manager]]
- [[memory_tracker.h|src-eviction-memory_tracker]]

### metrics/
- [[metrics_registry.h|src-metrics-metrics_registry]]
- [[latency_tracker.h|src-metrics-latency_tracker]]
- [[metrics_snapshot.h|src-metrics-metrics_snapshot]]

### client/
- [[kv_client.h|src-client-kv_client]]
- [[kv_cli.cpp|src-client-kv_cli]]

---

## Tests
- [[Protocol Tests|tests-test_protocol]]
- [[KV Tests|tests-test_kv]]
- [[Concurrency Tests|tests-test_concurrency]]

---

## Scripts
- [[run_server.sh|scripts-run_server]]
- [[benchmark.sh|scripts-benchmark]]
- [[load_test.py|scripts-load_test]]
