---
id: prompt-meta-staleness-detector
title: Prompt — Detector de documentos vencidos o próximos a vencer
type: prompt
layer: operational
status: draft
created: 2026-05-18
last_reviewed: 2026-05-18
authors: [pedro-benito]
ai_assisted: false
ai_models: [claude-opus-4-7, gpt-5]
sources: []
tags: [ai-prompt]
related: []
geo_scope: [chile]
review_cadence: semiannual
---

# Prompt — Detector de documentos vencidos o próximos a vencer

## Objetivo

Producir una lista priorizada de documentos del repo que ya están vencidos (`expires_on < hoy`) o lo estarán dentro de una ventana definida, clasificados por criticidad, con acción sugerida. Alimenta un issue mensual de "refresco pendiente".

## Audiencia / destino del output

Owner del repo / broker editor. La salida se pega como cuerpo de un issue de GitHub o queda en `governance/staleness-reports/YYYY-MM.md`.

## Modelo recomendado

- **Preferido:** `claude-opus-4-7`.
- **Alternativo:** `gpt-5`.
- **Razón:** procesa el listado estructurado de frontmatter y devuelve la priorización razonada sin necesidad de web search. Ambos modelos sirven; preferir Claude por adherencia al output schema.

## Modo de uso

- **Modo:** chat normal.
- **Herramientas requeridas:** ninguna (el inventario se le entrega como input).
- **Iteraciones esperadas:** una.

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{fecha_corte}}` | date | `2026-05-18` | "hoy" para el cálculo |
| `{{ventana_dias}}` | int | `30` | días hacia adelante considerados "próximo a vencer" |
| `{{inventory}}` | bloque | ver abajo | tabla con `id`, `path`, `layer`, `last_reviewed`, `expires_on`, `confidence` |

### Cómo construir `{{inventory}}` (offline, antes de invocar el prompt)

Listar todos los `.md` del repo con frontmatter y producir un bloque tipo:

```
id | path | layer | last_reviewed | expires_on | confidence
intel-comuna-cerrillos-001 | intelligence/comunas/cerrillos/analysis.md | dynamic | 2026-05-18 | 2026-11-18 | media
data-uf-monthly | data/indicators/uf-monthly.yaml | dynamic | 2026-05-18 | 2026-06-18 | alta
...
```

Cuando exista la GitHub Action de Hito 6, este bloque se generará automáticamente.

## Prompt

```
Eres analista de gobernanza documental. Te entrego un inventario de documentos del repositorio capitalizarme_BI, cada uno con su frontmatter relevante. La fecha de corte es {{fecha_corte}} y la ventana de "próximo a vencer" es {{ventana_dias}} días.

Tu tarea: clasificar cada documento por criticidad y proponer acción.

Definiciones de criticidad:
- **alta**: documento vencido (`expires_on < {{fecha_corte}}`) Y `layer == dynamic`. Estos documentos contienen información que probablemente ya es incorrecta.
- **media**: documento que vence en los próximos {{ventana_dias}} días, O documento vencido con `layer != dynamic`, O documento con `confidence: baja` cuya `last_reviewed` tenga más de 180 días.
- **baja**: documento `layer == evergreen` cuya `last_reviewed` tenga más de 365 días, O documento `layer == operational` cuya `last_reviewed` tenga más de 180 días.
- **ignorar**: documento con `expires_on > {{fecha_corte}} + {{ventana_dias}}` y dentro de cadencia.

Acciones sugeridas (elegir UNA por documento):
- `refresh-data` — re-correr la extracción/prompt asociado.
- `re-research` — re-correr deep-research por cambios materiales.
- `review-only` — releer y bumpear `last_reviewed` sin cambios sustantivos.
- `archive` — el documento ya no aplica; mover a estado `archived`.
- `escalate` — caso ambiguo, requiere decisión humana.

Output: tabla Markdown priorizada (criticidad alta primero, luego media, luego baja), con esta estructura exacta:

| id | path | criticidad | dias_desde_o_hasta_vencimiento | accion_sugerida | razonamiento |
|---|---|---|---|---|---|
| <id> | <path> | alta | -45 (vencido hace 45 días) | refresh-data | Es dynamic y la fuente publica mensualmente; re-correr el prompt asociado. |

Reglas:
- `dias_desde_o_hasta_vencimiento`: negativo si ya venció, positivo si vence en el futuro, "n/a" si no tiene `expires_on`.
- `razonamiento`: una frase, concreta, accionable.
- No incluir documentos en criticidad "ignorar".
- Si dos documentos están empatados en criticidad, ordenar por días vencidos (más vencido primero).
- Al final, agregar una sección "## Resumen ejecutivo" con: total documentos analizados, número en cada criticidad, top 3 prioridades.

Inventario:
{{inventory}}
```

## Cómo procesar la salida

1. Crear un issue de GitHub mensual con el título `[staleness] YYYY-MM — N alta, M media` y la salida como cuerpo.
2. Alternativamente, guardar en `governance/staleness-reports/YYYY-MM.md` con frontmatter mínimo.
3. Por cada documento de criticidad alta, abrir tarea concreta (issue o entry en `governance/CHANGELOG.md` cuando se actúe).

## Criterios de aceptación de la salida

- [ ] Tabla con las 6 columnas indicadas.
- [ ] Documentos ordenados: alta → media → baja, y dentro de cada nivel por días vencidos.
- [ ] Sin documentos de criticidad "ignorar".
- [ ] `dias_desde_o_hasta_vencimiento` numérico (con signo) o `n/a`.
- [ ] Sección "Resumen ejecutivo" presente con conteos y top 3.

## Ejemplos de uso

### Ejemplo 1 — Corrida mensual de mantenimiento
- **Entrada:** `{{fecha_corte}}=2026-06-01`, `{{ventana_dias}}=30`, `{{inventory}}=<bloque generado offline>`.
- **Salida esperada:** tabla priorizada que probablemente liste `data-uf-monthly` como alta (si no se refrescó), y comunas analizadas en noviembre 2025 como media.

## Limitaciones conocidas

- El modelo no puede acceder al repo; depende íntegramente del inventario que le entregamos. Si el inventario está incompleto, la salida estará incompleta.
- No verifica si la fuente de un dato realmente cambió — solo razona en función de `expires_on` y cadencia. Para verificación de cambios reales en la fuente, usar otro prompt (futuro: `source-change-detector`).
- Si el campo `last_reviewed` está mal mantenido en el frontmatter, las recomendaciones de criticidad media (basadas en antigüedad) pueden ser engañosas — la disciplina de actualizar `last_reviewed` es prerrequisito.

## Cambios

- 2026-05-18: creación inicial.
