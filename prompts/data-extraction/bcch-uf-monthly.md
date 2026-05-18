---
id: prompt-data-extraction-bcch-uf-monthly
title: Prompt — Extracción UF mensual desde BCCh
type: prompt
layer: operational
status: draft
created: 2026-05-18
last_reviewed: 2026-05-18
authors: [pedro-benito]
ai_assisted: false
ai_models: [claude-opus-4-7, perplexity-deep-research]
sources: []
tags: [ai-prompt]
related: []
geo_scope: [chile]
review_cadence: semiannual
---

# Prompt — Extracción UF mensual desde BCCh

## Objetivo

Producir un YAML válido para `data/indicators/uf-monthly.yaml` (serie mensual de UF, valor de cierre de mes en CLP), tomando los valores oficiales del Banco Central de Chile. Reproducible, citable, sin interpolación.

## Audiencia / destino del output

Mantenimiento mensual del dataset que alimenta todos los cálculos de conversión UF↔CLP en el repo. Salida directa a `data/indicators/uf-monthly.yaml`.

## Modelo recomendado

- **Preferido:** `claude-opus-4-7` con web search.
- **Alternativo:** `perplexity-deep-research`.
- **Razón:** la extracción requiere navegación y producción estructurada estricta. Claude es más conservador con formato YAML y declara explícitamente cuando un dato no se puede verificar; Perplexity es válido como cross-check.

## Modo de uso

- **Modo:** tool-use con web search.
- **Herramientas requeridas:** web search.
- **Iteraciones esperadas:** una; en uso mensual incremental, una corrida agrega solo el mes nuevo.

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{fecha_desde}}` | date | `2024-01-01` | ISO, inicio de la serie a extraer |
| `{{fecha_hasta}}` | date | `2026-05-18` | ISO, fin (usualmente hoy) |
| `{{fecha_ejecucion}}` | date | `2026-05-18` | ISO, fecha de la corrida (va en `last_updated`) |

## Prompt

```
Necesito construir un dataset YAML de la serie mensual de la Unidad de Fomento (UF) de Chile, con valores de CIERRE DE MES en CLP, desde {{fecha_desde}} hasta {{fecha_hasta}}, según el Banco Central de Chile.

Pasos:

1. Consulta la fuente oficial del BCCh: la Base de Datos Estadísticos (https://si3.bcentral.cl) para la serie UF. Si la página oficial cambió, busca "valor UF cierre mes Banco Central Chile" y prioriza un dominio bcentral.cl.

2. Para cada mes en el rango [{{fecha_desde}}, {{fecha_hasta}}]:
   a. Obtener el valor UF del último día calendario del mes.
   b. Si el último día calendario es no hábil, BCCh igual publica el valor diario de la UF — usar exactamente el del último día calendario, no del último día hábil.
   c. Si el mes está en curso ({{fecha_hasta}} cae dentro del mes), reportarlo como "no cerrado" y NO incluirlo en `series`.

3. Produce el output como YAML EXCLUSIVAMENTE, sin texto adicional fuera del bloque, en esta estructura literal:

```yaml
id: data-uf-monthly
description: Serie mensual de UF (cierre de mes)
unit: CLP por UF
source: bcch
source_url: <URL específica de la consulta BCCh usada>
last_updated: {{fecha_ejecucion}}
expires_on: <{{fecha_ejecucion}} + 1 mes, ISO>
series:
  - month: YYYY-MM
    value: <number con 2 decimales>
  - month: YYYY-MM
    value: <number con 2 decimales>
  # ... un item por mes cerrado en el rango
gaps_detected: []   # lista de meses que no pudiste verificar; vacía si ninguno
notes: |
  <texto breve: cualquier observación relevante — cambio de página BCCh, valores que requirieron verificación cruzada, etc. Una a tres frases.>
```

Reglas duras:
- Solo valores de cierre de mes; NO interpolar; NO usar promedios mensuales; NO usar valor de inicio de mes.
- `value` con 2 decimales (formato BCCh).
- `source_url` debe ser la URL específica usada para la consulta (no la homepage bcentral.cl).
- Si un mes no se pudo verificar, agregar `YYYY-MM` a `gaps_detected` y omitirlo de `series`.
- Si detectas que la página oficial cambió de URL, declárelo en `notes`.
- No agregues ningún campo fuera del schema.
- El output debe ser parseable por un parser YAML estándar — verifica indentación.
```

## Cómo procesar la salida

1. Copiar el bloque YAML a `data/indicators/uf-monthly.yaml` (sobreescribir).
2. Validar con `python -c "import yaml; yaml.safe_load(open('data/indicators/uf-monthly.yaml'))"` o `yq`.
3. Hacer spot-check: tomar 3 meses aleatorios del output, abrir BCCh y confirmar valor exacto.
4. Si `gaps_detected` no está vacío, abrir issue para verificación manual.
5. Registrar la sesión en `research/ai-sessions/`.
6. Actualizar `last_updated` y `expires_on` se hacen automáticamente desde las variables del prompt.

## Criterios de aceptación de la salida

- [ ] YAML parseable, sin texto fuera del bloque.
- [ ] Todos los campos del schema presentes en el orden indicado.
- [ ] `source: bcch` y `source_url` apuntando a bcentral.cl.
- [ ] `value` con 2 decimales para todos los items.
- [ ] Spot-check de 3 meses coincide ± 0,01 con BCCh.
- [ ] Mes en curso no incluido en `series`.
- [ ] `gaps_detected` declarado (puede ser `[]`).
- [ ] `notes` no vacío si hubo cualquier ambigüedad.

## Ejemplos de uso

### Ejemplo 1 — Inicialización
- **Entrada:** `{{fecha_desde}}=2024-01-01`, `{{fecha_hasta}}=2026-05-18`, `{{fecha_ejecucion}}=2026-05-18`.
- **Salida esperada:** ~28 items en `series` (enero 2024 a abril 2026 cerrados; mayo 2026 omitido por estar en curso), `expires_on: 2026-06-18`.

### Ejemplo 2 — Refresco mensual
- **Entrada:** `{{fecha_desde}}=2024-01-01`, `{{fecha_hasta}}=2026-06-30`, `{{fecha_ejecucion}}=2026-07-01`.
- **Salida esperada:** ítem adicional para `2026-05` y `2026-06`.

## Limitaciones conocidas

- BCCh ocasionalmente publica con rezago el valor del último día del mes; si la corrida es muy temprano en el mes siguiente, puede faltar. Re-correr al día 3-5 del mes nuevo.
- El sitio si3.bcentral.cl tiene URLs con parámetros de sesión; al citarla, conviene capturar el código de serie en lugar de URL completa con sesión.
- El modelo a veces confunde valor diario con valor mensual promedio — la regla "último día calendario" es explícita por eso.
- Para meses muy antiguos (>5 años) las URLs pueden diferir; el prompt está pensado para refresco continuo, no extracción histórica masiva.

## Cambios

- 2026-05-18: creación inicial.
