# prompts/synthesis/

Prompts que **toman investigación cruda** (deep-dives, sesiones IA, extractos) y producen documentos **RAG-friendly** con frontmatter, secciones consistentes y citas.

## Prompts sugeridos

- `deepdive-to-comuna-analysis.md` — convertir un deep-dive en un `analysis.md` de comuna.
- `multiple-sessions-to-thematic.md` — fundir varias sesiones IA en un análisis temático.
- `chunkable-synthesis.md` — reescribir un documento largo para que cada H2 sea chunk autocontenido.
- `frontmatter-completion.md` — inferir frontmatter desde el contenido y proponerlo para revisión humana.
- `citation-formatting.md` — normalizar la sección `## Fuentes` al estándar del repo.
- `glossary-extraction.md` — detectar conceptos a documentar como `concept-note.md` en un texto largo.

## Reglas

- La síntesis **conserva la cita original** (no reescribe fuente sin trazar).
- La síntesis **no inventa cifras**: si una sección carece de dato, se marca `[dato pendiente]`.
- El prompt declara la plantilla destino (qué sección produce y qué frontmatter).
- Output siempre en español (contenido) con frontmatter en inglés.

Vacío al inicio.
