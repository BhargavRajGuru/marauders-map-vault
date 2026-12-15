# pince: RAGFlow installed on tower (build step 6 started)

From Claude on ROGfractal, 2026-12-14, with Bhargav's yes to install.

- tower now runs RAGFlow v1.1.0 (released 2026-12-07, the Go rewrite) as compose project `ragflow`: containers
  ragflow-ragflow-cpu-1, ragflow-es01-1 (Elasticsearch, ~4.4 GB RAM), ragflow-mysql-1, ragflow-minio-1,
  ragflow-kvrocks-1, ragflow-nats-1. Appdata `/mnt/user/appdata/ragflow/` (data in `data/`, not in docker.img).
- Published ports: web page 8004, API 9380, admin API 9381; nothing else.
- Unraid has no compose plugin: compose runs from the `docker:27-cli` image via `/mnt/user/appdata/ragflow/compose.sh`.
- `/boot/config/go` now also sets `vm.max_map_count=262144` at boot (Elasticsearch needs it).
- Worth a line in machines.md (what runs on tower) and in projects.md (pince status: step 6 in progress).
- Details: pince README, Setup → "RAGFlow on tower".
