# Frontmatter Schema

Esquema canónico para el frontmatter YAML de **todo documento Markdown** del repositorio. Validar contra este esquema antes de publicar.

---

## Esquema completo

```yaml
---
# === Identidad ===
id: <stable-id>                      # str, único, estable (ver NAMING_CONVENTIONS §5)
title: <Título humano>               # str, en español
type: knowledge | research | data | intelligence | playbook | prompt | concept
layer: evergreen | dynamic | operational
status: draft | review | published | archived

# === Temporalidad ===
created: 2026-05-18                  # ISO date, obligatorio
last_reviewed: 2026-05-18            # ISO date, obligatorio (puede igualar a created)
expires_on: 2026-11-18               # ISO date, OBLIGATORIO si layer == dynamic

# === Autoría ===
authors: [pedro-benito]              # lista, kebab-case slugs
ai_assisted: true                    # bool
ai_models: [claude-opus-4-7]         # lista de slugs de modelos usados
                                     # valores aceptados: claude-opus-4-7, claude-sonnet-4-6,
                                     # claude-haiku-4-5, gpt-5, gpt-5-mini, gemini-2.5-pro,
                                     # perplexity-deep-research, otros (kebab-case)

# === Fuentes y trazabilidad ===
sources: [bcch, sii, toctoc]         # tags cortos de fuente; expandir en sección ## Fuentes
session_ref: research-session-20260518-tasa-bcch   # ID opcional de sesión IA asociada

# === Clasificación ===
tags: [first-buyer, dfl-2, rate-sensitive]   # vocabulario controlado: ai/tags.yaml
related: [concept-uf, intel-comuna-nunoa-001] # cross-refs por id estable
confidence: alta | media | baja      # obligatorio si hay afirmaciones prospectivas
geo_scope: [chile, rm, las-condes]   # jerárquico de mayor a menor

# === Extensiones por tipo ===
# (campos opcionales aplicables solo a ciertos types)
data_format: yaml | csv | json       # solo si type == data
expires_action: refresh | archive    # acción al vencer expires_on
review_cadence: monthly | quarterly | semiannual | annual | as-needed
---
```

---

## Reglas de validación

1. **Campos obligatorios siempre**:
   `id`, `title`, `type`, `layer`, `status`, `created`, `last_reviewed`, `authors`, `ai_assisted`, `tags`, `geo_scope`.
2. **Obligatorios condicionales**:
   - `expires_on` si `layer == dynamic`.
   - `ai_models` no vacía si `ai_assisted == true`.
   - `confidence` si el cuerpo contiene proyecciones o estimaciones.
   - `session_ref` recomendado cuando `ai_assisted == true` y el contenido es sustancial.
3. **Inmutables tras publicación**: `id`, `created`.
4. **Listas siempre como YAML flow** (`[a, b, c]`) para una mejor lectura por humanos en diffs cortos; las listas largas pueden usar formato block.
5. **Fechas**: ISO `YYYY-MM-DD` sin hora.
6. **Slugs**: kebab-case ASCII; sin tildes ni eñes.

---

## Valores admitidos

### `type`
- `knowledge` — pieza de conocimiento perenne (vive en `knowledge/`).
- `research` — investigación cruda fechada (vive en `research/`).
- `data` — dataset estructurado (vive en `data/`).
- `intelligence` — síntesis analítica (vive en `intelligence/`).
- `playbook` — guía operacional (vive en `playbooks/`).
- `prompt` — prompt reutilizable (vive en `prompts/`).
- `concept` — nota atómica de glosario (vive en `knowledge/concepts/`).

### `layer`
- `evergreen` — cambia rara vez; revisión periódica.
- `dynamic` — datos o análisis temporales; requiere `expires_on`.
- `operational` — playbooks; revisión semestral.

### `status`
- `draft` — en construcción.
- `review` — listo para revisión.
- `published` — publicado y citable.
- `archived` — superado; conserva valor histórico.

### `confidence`
- `alta` — triangulación con ≥ 2 fuentes Tier 1/2.
- `media` — 1 fuente Tier 1/2 o triangulación parcial.
- `baja` — fuentes Tier 3 o síntesis IA sin verificación independiente.

---

## Ejemplo mínimo (knowledge perenne)

```yaml
---
id: knowledge-tax-dfl2-overview
title: DFL 2 — beneficios tributarios para viviendas económicas
type: knowledge
layer: evergreen
status: published
created: 2026-05-18
last_reviewed: 2026-05-18
authors: [pedro-benito]
ai_assisted: false
sources: [sii, biblioteca-congreso]
tags: [dfl-2, tax]
related: [concept-dfl2]
confidence: alta
geo_scope: [chile]
---
```

## Ejemplo mínimo (intelligence dinámica)

```yaml
---
id: intel-comuna-nunoa-001
title: Análisis de comuna — Ñuñoa
type: intelligence
layer: dynamic
status: draft
created: 2026-05-18
last_reviewed: 2026-05-18
expires_on: 2026-11-18
authors: [pedro-benito]
ai_assisted: true
ai_models: [claude-opus-4-7, perplexity-deep-research]
sources: [bcch, ine, toctoc, portal-inmobiliario, cchc, minvu]
session_ref: research-session-20260518-nunoa-baseline
tags: [comuna-analysis, plusvalia-driver, first-investor]
related: [concept-plusvalia, knowledge-urban-plan-regulador]
confidence: media
geo_scope: [chile, rm, nunoa]
review_cadence: semiannual
expires_action: refresh
---
```

---

## Validación automática (futuro)

El esquema está diseñado para ser validable por JSON Schema o `frontmatter` lib en una GitHub Action. Cuando se implemente, este documento será la especificación normativa y se acompañará de `ai/frontmatter-schema.json` derivado.
