# prompts/

Librería de prompts reutilizables para flujos asistidos por IA. **Una fuente de verdad** sobre cómo le pedimos cosas a los modelos.

> Política: prompts vacíos al scaffold inicial — solo la doctrina y el esquema. Se irán poblando según el [`ROADMAP.md`](../governance/ROADMAP.md) Hito 3.

## Estado actual

Primera siembra (2026-05-18):

| Prompt | Sub-librería | Uso |
|---|---|---|
| [`deep-research/comuna-baseline.md`](./deep-research/comuna-baseline.md) | deep-research | Baseline de investigación profunda por comuna; alimenta `intelligence/comunas/<slug>/analysis.md`. |
| [`deep-research/producto-hipotecario-benchmark.md`](./deep-research/producto-hipotecario-benchmark.md) | deep-research | Benchmark de un producto hipotecario con perfil teórico canónico. |
| [`synthesis/deepdive-to-comuna-analysis.md`](./synthesis/deepdive-to-comuna-analysis.md) | synthesis | Convierte un deep-dive verificado en `intelligence/comunas/<slug>/analysis.md` válido. |
| [`data-extraction/bcch-uf-monthly.md`](./data-extraction/bcch-uf-monthly.md) | data-extraction | Refresco mensual de `data/indicators/uf-monthly.yaml`. |
| [`meta/staleness-detector.md`](./meta/staleness-detector.md) | meta | Identifica documentos vencidos o próximos a vencer. |
| [`meta/missing-citations.md`](./meta/missing-citations.md) | meta | Audita un documento e identifica afirmaciones sin cita. |

Próximos prompts (planificados, no creados aún): `comuna-one-pager` (advisory-drafting), `cmf-rates-extract` (data-extraction), `contradiction-finder` (meta).

---

## Sub-librerías

| Carpeta | Propósito |
|---|---|
| [`deep-research/`](./deep-research/) | Preguntas de investigación profunda para Perplexity / Claude / Gemini (modos de deep research). |
| [`synthesis/`](./synthesis/) | Síntesis RAG-friendly: toma investigación cruda y produce documentos con frontmatter y citas. |
| [`advisory-drafting/`](./advisory-drafting/) | Borradores de artefactos client-facing: brief, one-pager de comuna, comparativos. |
| [`data-extraction/`](./data-extraction/) | Extracción estructurada desde fuentes institucionales (CMF, SII, BCCh, Toctoc, Portal Inmobiliario). |
| [`meta/`](./meta/) | Prompts que mantienen el repo mismo: detectar staleness, contradicciones, proponer tags. |

---

## Plantilla canónica

Todo prompt sigue [`../templates/prompt.md`](../templates/prompt.md). Frontmatter `type: prompt`.

## Convenciones

- Variables entre dobles llaves: `{{comuna}}`, `{{fecha_corte}}`, `{{modelo}}`, etc.
- Toda variable está declarada en la sección "Variables" de la plantilla.
- Cada prompt declara modelo preferido (`claude-opus-4-7`, `gpt-5`, `gemini-2.5-pro`, `perplexity-deep-research`, etc.) y por qué.
- Toda salida procesable indica criterios de aceptación.
- Cuando un prompt requiere herramientas (`web search`, `code`), se indica explícitamente.

## Multimodelo

Algunos prompts producen mejores resultados en un modelo específico. La práctica recomendada es:

1. Ejecutar en al menos dos modelos cuando el output es crítico.
2. Comparar y consolidar.
3. Registrar ambas sesiones en `research/ai-sessions/`.

## Evaluación

Cuando un prompt se use con frecuencia, mantener una sección "Cambios" en su archivo con la evolución y por qué.

## No incluir en prompts

- Datos personales de clientes.
- Información financiera privada.
- Credenciales o claves API.
- Texto literal de fuentes Tier 1 si no es necesario (referenciar por URL).
