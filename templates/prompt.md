---
id: prompt-<library>-<slug>
title: Prompt — <Título corto>
type: prompt
layer: operational
status: draft
created: <YYYY-MM-DD>
last_reviewed: <YYYY-MM-DD>
authors: [<author-slug>]
ai_assisted: <true|false>
ai_models: [claude-opus-4-7]
sources: []
tags: [ai-prompt]
related: []
geo_scope: [chile]
review_cadence: semiannual
---

# Prompt — <Título corto>

## Objetivo

<¿Qué resultado debe producir este prompt? ¿Qué documento del repo alimenta?>

## Audiencia / destino del output

<Broker preparando una reunión / sistema RAG / cliente final / documento sintético en `intelligence/`...>

## Modelo recomendado

- **Preferido:** `<claude-opus-4-7 | gpt-5 | gemini-2.5-pro | perplexity-deep-research>`
- **Alternativo:** `<otro>`
- **Razón:** <una frase>.

## Modo de uso

- **Modo:** <chat normal | deep research | tool-use con web search | agentic>
- **Herramientas requeridas:** <web search | code | retrieval interno>
- **Iteraciones esperadas:** <una | varias rondas>

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{comuna}}` | string | `nunoa` | slug según `NAMING_CONVENTIONS.md` §4 |
| `{{fecha_corte}}` | date | `2026-05-18` | ISO |
| `{{...}}` |  |  |  |

## Prompt

```
<...prompt literal con {{variables}}...>
```

## Cómo procesar la salida

1. <Verificar X contra fuente Tier 1/2>.
2. <Mapear secciones a la plantilla destino>.
3. <Registrar la sesión en `research/ai-sessions/`>.

## Criterios de aceptación de la salida

- [ ] <Estructura esperada presente>
- [ ] <Cifras con fuente>
- [ ] <Sin afirmaciones sin sustento>
- [ ] <Idioma y tono correctos>

## Ejemplos de uso

### Ejemplo 1
- **Entrada:** <variables>
- **Salida esperada:** <esquema>
- **Sesión de referencia:** <id de sesión>

## Limitaciones conocidas

- <Tipo de error frecuente del modelo en este prompt>
- <Necesidad de verificación humana en X>

## Cambios

- <YYYY-MM-DD: cambio realizado y por qué>
