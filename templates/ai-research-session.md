---
id: research-session-<YYYYMMDD>-<slug>
title: Sesión IA — <tema>
type: research
layer: dynamic
status: published
created: <YYYY-MM-DD>
last_reviewed: <YYYY-MM-DD>
authors: [<author-slug>]
ai_assisted: true
ai_models: [<modelo-1>, <modelo-2>]
sources: []
tags: [ai-session]
related: []
geo_scope: [chile]
---

# Sesión IA — <tema>

> **Naturaleza**: registro append-only de una sesión de IA. **No se edita** una vez publicada. Si la sesión continúa, abrir una nueva sesión enlazada en `related`.

## Objetivo

<¿Qué pregunta se buscaba responder? ¿Qué decisión apoya?>

## Audiencia

<Broker / cliente / investigación interna.>

## Modelo y configuración

- **Modelo(s):** `<claude-opus-4-7 | gpt-5 | gemini-2.5-pro | perplexity-deep-research | otro>`
- **Modo:** <chat | deep research | tool-use | agentic>
- **Herramientas habilitadas:** <web search, code, etc.>
- **Parámetros relevantes:** <temperatura si aplica, top_p, etc.>

## Prompt utilizado

<Pegado literal del prompt. Si se usó plantilla, referenciar `prompts/<libreria>/<archivo>.md` y listar variables sustituidas.>

```
<...prompt literal...>
```

## Iteraciones

<Si hubo varias rondas, listarlas brevemente con qué se preguntó y qué se obtuvo.>

## Transcripción cruda (resumida)

<Pegado o resumen verificable de la salida. Para transcripciones muy largas, conservar lo esencial y guardar la versión completa en `research/source-extracts/` si es relevante para auditoría.>

## Hallazgos verificables

| Afirmación | Fuente declarada por la IA | Verificada por humano | Notas |
|---|---|---|---|
|  |  | sí/no |  |
|  |  | sí/no |  |

## Hallazgos no verificados

<Afirmaciones que la IA hizo sin fuente o cuya verificación quedó pendiente.>

## Síntesis breve

<3-5 frases con la conclusión usable. Esto es lo que migra al documento destino.>

## Documento destino

<ID o ruta del documento sintético donde se incorporó esta sesión.>

## Limitaciones detectadas

<Errores, alucinaciones, sesgos del modelo.>

## Próximos pasos

- <triangulación con fuente Tier 1>
- <nueva sesión con prompt refinado>
