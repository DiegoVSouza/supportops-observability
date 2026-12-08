# Plan

1. Copy `artifacts/evidence/service-availability-recheck-023/run-services.py` to `artifacts/evidence/service-integration-027/` with namespace `p03-service-027-20261208` and evidence paths updated.
2. `python scripts/check_fast.py`; then run the copied runner with `PYTHONUTF8=1`; save outputs and exit codes.
3. If PASS, change the feature status to `PASS_LOCAL_SPAN_PRIVACY; PASS_LOCAL_SERVICE_INTEGRATION; PRODUCTION_EXPORTER_RELIABILITY_PENDING` and append to `progress.md`; commit.

allowed_write_paths: `.planning/phases/027-service-integration-status/**`, `artifacts/evidence/service-integration-027/**`, `docs/harness/{feature_list.json,progress.md}`.

forbidden_changes: runtime code, tests, other phases' evidence, Fly, live providers.
