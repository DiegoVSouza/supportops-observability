# Verify

Status: COMPLETE. Local service integration verified on 2026-12-08; production exporter reliability remains PENDING (status token `PRODUCTION_ACCEPTANCE_PENDING`, already translated by the P07 seal).

| Check | Result | Evidence |
|---|---|---|
| Fast gate | PASS, exit 0 | `artifacts/evidence/service-integration-027/check-fast.txt`, `check-fast-exit-code.txt` |
| Attempt 1 | stopped in preflight, exit 1: `postgres:17.11-alpine3.24` not cached; nothing started | `attempt1/` |
| Attempt 2 | stopped in preflight, exit 1: `python:3.13.12-slim` not cached; nothing started | `attempt2/` |
| Image pulls | pinned tags pulled, exit 0 | `image-pull.txt`, `image-pull-exit-code.txt` |
| Attempt 3: locked fake full gate with services | PASS, exit 0: `result=PASS; failures=0; incomplete=none`; three synthetic traces (slow_tool, agent_loop, cost_spike), dashboard, four firing alerts | `run/check-full.txt`, `run-services-output.txt`, `run-services-exit-code.txt` |
| Docker hygiene | cleanup exit 0; prior containers/networks/volumes/images preserved; no phase container left; 0 provider calls | `service-result.json`, `inventory-before.json`, `inventory-after.json` |
