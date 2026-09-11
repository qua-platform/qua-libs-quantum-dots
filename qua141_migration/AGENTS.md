# AGENTS.md — Quantum-Dots migration

```
export QCA_MODALITY="Quantum-Dots"
uv run python ../qua-libs-core/qua141_migration/migrate_amp_to_amplitude_scale.py --repo . --modality "$QCA_MODALITY" --dry-run
```

See `../qua-libs-core/qua141_migration/docs/qua-1.4.0-migration-runbook.md`.


## Keep-manual

Baking, PSB, Fast 2D, and QDAC control sequences typically need a human pass after the bulk migrators.
