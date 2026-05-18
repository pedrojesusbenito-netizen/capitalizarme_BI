---
id: prompt-meta-missing-citations
title: Prompt — Detector de afirmaciones sin cita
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

# Prompt — Detector de afirmaciones sin cita

## Objetivo

Auditar un documento `.md` del repo y producir una lista de afirmaciones que carecen de cita o fuente, priorizadas por severidad, con sugerencia del tipo de fuente Tier 1 o Tier 2 que correspondería.

## Audiencia / destino del output

Editor (broker) revisando antes de cambiar `status: draft → review` o `review → published`. La salida se usa como checklist de correcciones; no se commitea al repo.

## Modelo recomendado

- **Preferido:** `claude-opus-4-7`.
- **Alternativo:** `gpt-5`.
- **Razón:** detección lingüística y clasificación; Claude es más conservador (menos falsos positivos en afirmaciones que ya tienen cita implícita).

## Modo de uso

- **Modo:** chat normal.
- **Herramientas requeridas:** ninguna; el documento se entrega como input.
- **Iteraciones esperadas:** una, eventualmente segunda con foco en severidad alta.

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{document_path}}` | string | `intelligence/comunas/cerrillos/analysis.md` | ruta del documento auditado |
| `{{document_content}}` | bloque | contenido del archivo | se pega entre `<DOC>...</DOC>` |

## Prompt

```
Audita el siguiente documento del repositorio capitalizarme_BI ({{document_path}}) e identifica afirmaciones que carecen de cita o fuente verificable.

Definiciones de severidad:
- **alta**: afirmación cuantitativa (número, porcentaje, fecha, tasa, dimensión) o normativa (artículo legal, ordenanza, fallo) SIN cita inline `[N]` ni mención de fuente en el párrafo.
- **media**: afirmación cualitativa con generalización ("el mercado está saturado", "los inversionistas prefieren X") sin sustento.
- **baja**: opinión razonada que el documento presenta como tal ("a juicio del autor", "tesis del broker") — no requiere cita pero conviene marcarla.

Reglas:
- No marcar afirmaciones que SÍ tienen cita `[N]` o que están dentro de una sección "Tesis" / "Limitaciones" / "Supuestos" donde la naturaleza editorial está declarada.
- Reportar ubicación por número de línea aproximado (o sección y posición relativa si no puedes contar líneas).
- Sugerir tipo de fuente apropiada según el tipo de afirmación:
  - Macroeconómica / monetaria → BCCh
  - Demografía / IPC → INE
  - Tributario → SII
  - Bancos / hipotecas → CMF
  - Vivienda nueva / oferta → CCHC
  - Plan Regulador → Municipalidad de la comuna
  - Precios mercado residencial → Toctoc, Portal Inmobiliario
  - Subsidios / política habitacional → MINVU
  - Seguridad / criminalidad → SPD, Carabineros, Fiscalía

Output: tabla Markdown:

| linea_aprox | seccion | afirmacion (cita corta) | severidad | sugerencia_de_fuente |
|---|---|---|---|---|
| 142 | Plusvalía / Drivers | "se espera plusvalía de 25% en 5 años" | alta | Comparables Toctoc + tesis histórica de Línea 6 |
| ... |  |  |  |  |

Después de la tabla, agregar:

## Resumen
- Total afirmaciones auditadas (aproximado): N
- Severidad alta: X
- Severidad media: Y
- Severidad baja: Z
- Recomendación global: <una frase: bloquear publicación / corregir antes de review / publicar con revisiones menores>

<DOC>
{{document_content}}
</DOC>

Salida: solo la tabla y el resumen, sin preámbulo.
```

## Cómo procesar la salida

1. Tratar severidad alta como bloqueante para `status: published`.
2. Por cada fila, agregar cita inline `[N]` o reescribir el párrafo. Si la afirmación no se puede sustentar, removerla o moverla a "Limitaciones y supuestos".
3. No commitear la salida del prompt; usarla como checklist de la sesión de edición.

## Criterios de aceptación de la salida

- [ ] Tabla con las 5 columnas indicadas.
- [ ] No incluye afirmaciones que ya tienen cita `[N]`.
- [ ] No marca como sin-cita las opiniones de las secciones declaradamente editoriales (Tesis, Limitaciones).
- [ ] Sección "Resumen" presente con conteos y recomendación.
- [ ] Cada severidad alta tiene una sugerencia de fuente concreta (no "alguna fuente oficial").

## Ejemplos de uso

### Ejemplo 1 — Pre-review de análisis de comuna
- **Entrada:** `{{document_path}}=intelligence/comunas/cerrillos/analysis.md`, `{{document_content}}=<contenido pegado>`.
- **Salida esperada:** lista de ~5-15 afirmaciones a citar; recomendación "corregir antes de review".

## Limitaciones conocidas

- El modelo a veces marca como sin-cita afirmaciones que tienen cita más adelante en el mismo párrafo. Verificar antes de exigir corrección.
- No verifica que la cita existente sea correcta — solo si existe; el prompt complementario (futuro: `citation-verifier`) hace eso.
- Severidad alta puede sobreestimarse en documentos con muchas tablas: si una tabla tiene su fuente declarada en pie de tabla, el modelo puede no asociarla con cada celda. Aceptable.
- Sugerencia de fuente asume mercado chileno; en documentos con escope internacional, las sugerencias deben reinterpretarse.

## Cambios

- 2026-05-18: creación inicial.
