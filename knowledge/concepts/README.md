# knowledge/concepts/

**Notas atómicas de glosario.** Una idea = un archivo. Capa **perenne**.

Cada nota se crea desde [`../../templates/concept-note.md`](../../templates/concept-note.md) y se enlaza desde [`../../GLOSSARY.md`](../../GLOSSARY.md).

## Por qué notas atómicas

1. **Reutilizable**: cualquier deep-dive, comuna o playbook puede linkear a un concepto sin repetirlo.
2. **RAG-friendly**: una nota = un chunk semánticamente denso.
3. **Mantenible**: si una norma cambia, se actualiza un solo archivo.

## Reglas

- `id`: `concept-<slug>`.
- `type: concept`, `layer: evergreen`.
- Slug en `kebab-case` ASCII (sin tildes ni eñes).
- Máximo 2 páginas impresas. Si crece más, dividir.
- Toda nota cierra con `## Fuentes`.

## Estado actual

Vacío. Las ~50 entradas del [`GLOSSARY.md`](../../GLOSSARY.md) se irán creando según el Hito 1 del [`ROADMAP.md`](../../governance/ROADMAP.md).
