# research/

Capa de **investigación cruda, datada y append-only**. La trazabilidad de cómo se generó el conocimiento.

> **Regla dura**: archivos publicados en `research/` no se editan. Si la realidad cambia o aparece nueva información, se crea un sucesor.

---

## Subcarpetas

| Carpeta | Para qué |
|---|---|
| [`deep-dives/`](./deep-dives/) | Investigaciones profundas y sintetizadas de un tema. |
| [`market-reports/`](./market-reports/) | Snapshots periódicos (mensuales / trimestrales) del mercado. |
| [`source-extracts/`](./source-extracts/) | Extractos literales de fuentes Tier 1/2 (para trazabilidad). |
| [`ai-sessions/`](./ai-sessions/) | Registro de sesiones con IA: prompt, modelo, transcripción. |

---

## Naming

- Archivos siempre datados: `YYYY-MM-DD-<slug>.md`.
- Ver [`../NAMING_CONVENTIONS.md`](../NAMING_CONVENTIONS.md).

---

## Flujo típico

```
Pregunta → Prompt (prompts/...) → Sesión IA (research/ai-sessions/) →
Verificación Tier 1/2 (research/source-extracts/) →
Deep-dive (research/deep-dives/) →
Síntesis en intelligence/ o knowledge/
```

Cada paso queda registrado en su archivo correspondiente.

---

## Estado actual

Vacío salvo este README y las subcarpetas.
