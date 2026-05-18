# data/

Capa de **datos estructurados y dinámicos**. CSV, YAML, JSON. Refrescables, datados, con `expires_on`.

> Regla: si un número se va a citar en varios documentos, **vive aquí** (una sola fuente de verdad). Los documentos analíticos lo referencian, no lo copian.

---

## Subcarpetas

| Carpeta | Contenido |
|---|---|
| [`indicators/`](./indicators/) | Series macro: UF, IPC, TPM, IMACEC, tipo de cambio. |
| [`comunas/`](./comunas/) | Un YAML por comuna con KPIs estructurados. |
| [`projects/`](./projects/) | Datos por proyecto inmobiliario relevante. |
| [`rental-yields/`](./rental-yields/) | Tablas de yields por tipología y comuna. |
| [`sources.yaml`](./sources.yaml) | Registro maestro de fuentes institucionales. |

---

## Formatos preferidos

- **YAML** para registros pequeños y semi-estructurados.
- **CSV** para series temporales y tablas largas.
- **JSON** solo si hay anidación profunda que YAML hace ilegible.

## Convenciones

- Codificación UTF-8.
- Decimales con punto (`12.5`), miles sin separador (`1250000`).
- Fechas ISO `YYYY-MM-DD`.
- Cada archivo lleva un `# header` o frontmatter mínimo con: `id`, `description`, `last_updated`, `source`, `expires_on`.

## Ejemplo de cabecera YAML

```yaml
# id: data-uf-monthly
# description: Serie mensual de UF (cierre de mes)
# last_updated: 2026-05-18
# expires_on: 2026-06-18
# source: bcch
# unit: CLP por UF
---
series:
  - month: 2026-04
    value: 39456.12
  - month: 2026-05
    value: 39612.78
```

## Cómo aportar

1. Consulta primero [`sources.yaml`](./sources.yaml) — la fuente que vas a usar debe estar registrada.
2. Si no está, agrégala en el mismo PR.
3. Documenta el método de extracción en `prompts/data-extraction/` o en un README local.
4. Si el dato proviene de scraping o cálculo, deja la sesión IA en `research/ai-sessions/`.
