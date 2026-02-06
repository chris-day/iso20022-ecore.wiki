# Pruning & Dry-Run

Pruning lets you keep or remove classes before exporting a new instance file.

## Dry-run (metamodel only)

```bash
emf-read \
  --ecore /var/software/input/ISO20022.ecore \
  --include-classes BusinessComponent,BusinessAssociationEnd \
  --exclude-classes BusinessProcess \
  --prune-dry-run \
  --prune-dry-run-json /tmp/prune_preview.json
```

Dry-run reports:

- selected/pruned classes
- pruned containment features
- pruned reference features

## Export filtered instance

```bash
emf-read \
  --ecore /var/software/input/ISO20022.ecore \
  --instance /var/software/input/20250424_ISO20022_2013_eRepository.iso20022 \
  --export-instance /tmp/filtered.iso20022 \
  --include-classes BusinessComponent,BusinessAssociationEnd \
  --exclude-classes BusinessProcess \
  --prune-strip-refs
```
