# Workflow CI/CD

Archivo: `.github/workflows/status-check.yml`

## Disparadores
- Manual (`workflow_dispatch`) con inputs:
  - `send_channels` → `none | telegram | teams | both`
  - `dry_run` → `true/false` (previsualización sin enviar)
  - `also_text` → opcional (compatibilidad; el preview ya guarda TXT siempre)
- Programado:
  - `30 6 * * *` (verano CEST) y `30 7 * * *` (invierno CET) → 08:30 Madrid

## Jobs
### `vendors` (matriz)
- Recorre: `netskope, proofpoint, qualys, aruba, imperva, cyberark, trendmicro, guardicore`
- Ejecuta `run_vendor.py --vendor <name>`
- Exporta summary JSON: `.github/out/vendors/<name>.json`
- Sube un artefacto por vendor `vendor-<name>`

### `digest`
- Descarga todos los artefactos `vendor-*` (merge)
- Construye `.github/out/digest_data.json` con `scripts/build_digest_data.py`
- Ejecuta:
  ```bash
  python run_digest.py \
    --text-template templates/dora_email.txt \
    --html-template templates/dora_email.html \
    --data .github/out/digest_data.json \
    --channels "$CHANNELS"
