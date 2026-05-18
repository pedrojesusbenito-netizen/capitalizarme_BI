# data/indicators/

Series temporales de indicadores macroeconómicos chilenos.

## Archivos esperados

- `uf-monthly.yaml` — UF cierre mensual (CLP por UF).
- `uf-daily.csv` — UF diaria (opcional, si se decide trackear).
- `ipc-monthly.yaml` — IPC variación mensual y a/a.
- `tpm-monthly.yaml` — TPM histórica.
- `imacec-monthly.yaml` — IMACEC.
- `tipo-cambio-clp-usd.yaml` — Observado mensual.

## Convención de schema (ejemplo UF)

```yaml
id: data-uf-monthly
description: Serie mensual de UF (cierre de mes)
unit: CLP por UF
source: bcch
last_updated: 2026-05-18
expires_on: 2026-06-18
series:
  - month: 2026-04
    value: 39456.12
  - month: 2026-05
    value: 39612.78
```

## Refresco

Mensual al cierre. Si se construye un script de ingesta, vivirá en `tools/` (creado cuando exista).

Vacío al inicio.
