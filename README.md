# T1 formatted payloads from PTSP data — Labels as KPI

## Key correction

The `Labels` column in the task CSV is treated as KPI mapping, not as required skills.
For example:

- `2026.01.Golive` → `KPI_2026_01_GOLIVE`
- `2026.01.Phatsinh` → `KPI_2026_01_PHATSINH`
- `2026.02.Trienkhai` → `KPI_2026_02_TRIENKHAI`

If one task has multiple labels, it receives multiple entries in `task.kpiImpacts`.

## Files generated

- `t1_cycle_payload.json` → body for `POST /api/v1/kpi/cycles`
- `t1_kpi_definitions_payload.json` → body for `POST /api/v1/kpi/definitions`
- `t1_kpi_targets_payload.json` → body for `POST /api/v1/kpi/targets`
- `t1_tasks_batch_payload.json` → body for `POST /api/v1/tasks/batch`
- `t1_resources_batch_payload.json` → body for `POST /api/v1/resources/batch`
- `t1_pre_assignment_actual_payload.json` → body for `POST /api/v1/simulation/pre-assignment`
- `t1_assignment_finalize_draft_payload.json` → draft body for `POST /api/v1/assignment/finalize`
- `t1_payloads_from_ptsp_data.json` → all endpoint payloads in one file
- `t1_kpi_label_mapping.csv` → mapping from raw Labels to generated KPI codes
- `t1_task_assignment_mapping.csv` → mapping of pseudo task IDs to original task codes, assignee, labels, and KPI codes
- `t1_resource_mapping.csv` → mapping of generated resource IDs to PTSP employees

## Summary

- Source task CSV used: `(C.csv`
- Duplicate task CSV ignored: `(C (1).csv)` because it is identical to `(C.csv)`
- Source role CSV used: `PTSP_ROLES(PTSP_ROLE).csv`
- Tasks formatted: 56
- Resources formatted: 64
- Actual assignment scenario rows: 56
- Unique normalized KPI codes: 10
- Total task-KPI links: 90
- Generated cycleId used in all payloads: `CYCLE_FIN2026_PIV`

## Mapping rules

1. `Labels` is split by comma. Each label becomes one KPI.
2. KPI code format: `KPI_` + uppercase slug of the label. Example: `2026.01.Golive` → `KPI_2026_01_GOLIVE`.
3. KPI definition formula is `completed_tasks_with_label(label) / total_tasks_with_label(label) * 100`.
4. KPI target value is `100.0`, because each label represents a delivery/implementation/completion target for that month/type.
5. For each KPI, linked task weights sum to 1. If a KPI has N linked tasks, each task gets `weight = 1/N` for that KPI.
6. `requiredSkills` is inferred from assignee role and task text, but no longer from `Labels`.
7. `Reporter` is preserved inside task `description` and in the mapping CSV, because the current T1 task schema has no direct `reporter` field.
8. `Status` is preserved inside task `description` and mapping CSV, because the current `POST /tasks/batch` request schema does not define an initial status field.
