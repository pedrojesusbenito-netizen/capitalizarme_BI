---
id: prompt-synthesis-deepdive-to-comuna-analysis
title: Prompt — Síntesis de deep-dive a análisis de comuna
type: prompt
layer: operational
status: draft
created: 2026-05-18
last_reviewed: 2026-05-18
authors: [pedro-benito]
ai_assisted: false
ai_models: [claude-opus-4-7, gpt-5]
sources: []
tags: [ai-prompt, comuna-analysis]
related: [prompt-deep-research-comuna-baseline]
geo_scope: [chile]
review_cadence: semiannual
---

# Prompt — Síntesis de deep-dive a análisis de comuna

## Objetivo

Tomar un deep-dive verificado en `research/deep-dives/` y emitir un `intelligence/comunas/<slug>/analysis.md` válido contra [`../../templates/comuna-analysis.md`](../../templates/comuna-analysis.md): frontmatter completo, secciones idénticas, citas preservadas, sin cifras inventadas.

## Audiencia / destino del output

Repositorio: el archivo se commitea a `intelligence/comunas/{{comuna_slug}}/analysis.md`. El consumidor downstream es el broker y, eventualmente, un sistema RAG.

## Modelo recomendado

- **Preferido:** `claude-opus-4-7`.
- **Alternativo:** `gpt-5`.
- **Razón:** transformación estructurada larga con preservación literal de citas; Claude tiene mejor adherencia a esquemas Markdown extensos y menos riesgo de "rellenar" secciones sin soporte.

## Modo de uso

- **Modo:** chat normal (sin web search — toda la información debe venir del deep-dive de entrada).
- **Herramientas requeridas:** ninguna; lectura del deep-dive y del template como contexto.
- **Iteraciones esperadas:** una, con posible ronda de "completa estas secciones que dejaste como `[dato pendiente]` revisando si el deep-dive realmente las cubre".

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{deepdive_path}}` | string | `research/deep-dives/2026-05-18-baseline-cerrillos.md` | ruta relativa del deep-dive verificado |
| `{{comuna_slug}}` | string | `cerrillos` | slug §4 |
| `{{comuna_nombre}}` | string | `Cerrillos` | display |
| `{{region_slug}}` | string | `rm` | región |
| `{{author_slug}}` | string | `pedro-benito` | autor |
| `{{fecha_corte}}` | date | `2026-05-18` | created y last_reviewed del output |
| `{{session_ref}}` | string | `research-session-20260518-cerrillos-baseline` | id de la sesión IA del deep-dive |
| `{{confidence}}` | enum | `media` | `alta` \| `media` \| `baja` |

## Prompt

```
Eres editor analítico. Te entrego dos artefactos:

1. EL DEEP-DIVE (contenido de {{deepdive_path}}, pegado abajo entre <DEEPDIVE> ... </DEEPDIVE>).
2. EL TEMPLATE objetivo (contenido de templates/comuna-analysis.md, pegado abajo entre <TEMPLATE> ... </TEMPLATE>).

Tu tarea: producir un archivo Markdown completo que cumpla el TEMPLATE exactamente, usando solamente información presente en el DEEP-DIVE. No agregues conocimiento externo. No inventes cifras. Si una sección del template no tiene soporte en el deep-dive, escribe en su lugar `[dato pendiente]` y, debajo, una línea en cursiva explicando qué falta y dónde habría que buscarlo.

Reglas de frontmatter:
- `id: intel-comuna-{{comuna_slug}}-001`
- `title: Análisis de comuna — {{comuna_nombre}}`
- `type: intelligence`
- `layer: dynamic`
- `status: draft`
- `created: {{fecha_corte}}`
- `last_reviewed: {{fecha_corte}}`
- `expires_on: <{{fecha_corte}} + 6 meses, ISO>`
- `authors: [{{author_slug}}]`
- `ai_assisted: true`
- `ai_models: [<los modelos que aparezcan listados en el deep-dive>]`
- `sources: <lista de slugs de fuentes Tier 1/2 extraídos de la sección Fuentes del deep-dive>`
- `session_ref: {{session_ref}}`
- `tags: [comuna-analysis, <otros del vocabulario controlado relevantes — usar solo tags que figuren en ai/tags.yaml>]`
- `related: []` (vacío por ahora; se completa después en el PR de concept-notes)
- `confidence: {{confidence}}`
- `geo_scope: [chile, {{region_slug}}, {{comuna_slug}}]`
- `review_cadence: semiannual`
- `expires_action: refresh`

Reglas de cuerpo:
- Sigue el orden y los encabezados del TEMPLATE, sin agregar secciones nuevas y sin omitir secciones.
- Preserva las citas `[N]` con sus números exactamente como aparecen en el deep-dive. La sección final `## Fuentes` debe replicar la del deep-dive (URLs y fechas de acceso).
- Para las tablas (precios de venta, arriendo, escenarios, indicadores clave): solo llena celdas que tengan dato verificable en el deep-dive. Las celdas sin dato quedan vacías y, debajo de la tabla, una línea: "Celdas vacías: dato no disponible en el deep-dive de origen ({{deepdive_path}})."
- La sección "Tesis de inversión" tiene un máximo de 6 frases. Sintetiza, no copies la sección 11 del deep-dive textualmente.
- En "Limitaciones y supuestos": copia la sección 12 del deep-dive ("Datos faltantes / huecos") con redacción ajustada al template.
- Idioma del cuerpo: español. Frontmatter en inglés (claves) con valores como corresponde.

Verifica antes de entregar:
- Frontmatter parseable como YAML válido.
- Las 12 secciones del template presentes.
- Ninguna cifra fuera de las que aparecen en el deep-dive.
- Mínimo 3 entradas en `## Fuentes`.

<DEEPDIVE>
{contenido del archivo {{deepdive_path}}}
</DEEPDIVE>

<TEMPLATE>
{contenido de templates/comuna-analysis.md}
</TEMPLATE>

Output: solo el documento final, sin preámbulo ni comentarios fuera del archivo.
```

## Cómo procesar la salida

1. Guardar como `intelligence/comunas/{{comuna_slug}}/analysis.md`.
2. Validar frontmatter contra [`../../ai/frontmatter-schema.md`](../../ai/frontmatter-schema.md) (manual hasta que exista la GitHub Action de Hito 6).
3. Buscar `[dato pendiente]` en el archivo y decidir caso a caso: dejar pendiente, o iterar con el modelo si crees que el deep-dive sí lo cubre.
4. Crear `data/comunas/{{comuna_slug}}.yaml` con la sección "Indicadores clave (snapshot)".
5. Si aparecen tags fuera del vocabulario controlado, removerlos o agregarlos en un PR separado actualizando `ai/tags.yaml`.

## Criterios de aceptación de la salida

- [ ] Frontmatter YAML válido y completo.
- [ ] 12 secciones del template presentes y en orden.
- [ ] Sin cifras que no estén en el deep-dive.
- [ ] Citas `[N]` preservadas.
- [ ] `## Fuentes` con ≥ 3 entradas.
- [ ] Tesis de inversión ≤ 6 frases.
- [ ] `[dato pendiente]` usado donde corresponde — no celdas inventadas.
- [ ] Tags todos dentro del vocabulario de `ai/tags.yaml`.

## Ejemplos de uso

### Ejemplo 1 — Cerrillos
- **Entrada:** `{{deepdive_path}}=research/deep-dives/2026-05-18-baseline-cerrillos.md`, `{{comuna_slug}}=cerrillos`, `{{comuna_nombre}}=Cerrillos`, `{{region_slug}}=rm`, `{{author_slug}}=pedro-benito`, `{{fecha_corte}}=2026-05-18`, `{{session_ref}}=research-session-20260518-cerrillos-baseline`, `{{confidence}}=media`.
- **Salida esperada:** `intelligence/comunas/cerrillos/analysis.md` con frontmatter `id: intel-comuna-cerrillos-001`, `expires_on: 2026-11-18`, secciones completas y citas preservadas.

## Limitaciones conocidas

- El modelo tiende a "completar" tablas con valores plausibles cuando una celda queda vacía — la regla explícita de `[dato pendiente]` reduce esto, pero hay que verificar.
- Si el deep-dive cita por número `[3]` y entre la captura y la síntesis se reorganizan fuentes, los números pueden desalinearse. Por eso la regla de preservar la sección `## Fuentes` literal.
- Para deep-dives muy largos, Claude puede recortar la sección "Comparables históricos"; revisar que aparezca con datos cuando el deep-dive los provee.
- Vocabulario de tags: el modelo puede proponer tags razonables pero no controlados (ej. `metro-driven`); rechazarlos hasta que se agreguen al vocabulario.

## Cambios

- 2026-05-18: creación inicial.
