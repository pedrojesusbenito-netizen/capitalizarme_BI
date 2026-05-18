# Templates

Plantillas Markdown canónicas para cada tipo de documento. **Copia, no edites estos archivos directamente** salvo PR `meta/<slug>` para evolucionar la plantilla.

| Plantilla | Para | Capa destino |
|---|---|---|
| `research-deep-dive.md` | Investigación profunda sobre un tema | `research/deep-dives/` |
| `market-report.md` | Snapshot periódico de mercado | `research/market-reports/` |
| `source-extract.md` | Extracto crudo de una fuente | `research/source-extracts/` |
| `ai-research-session.md` | Registro de una sesión de IA | `research/ai-sessions/` |
| `comuna-analysis.md` | Análisis sintetizado de una comuna | `intelligence/comunas/<slug>/` |
| `investor-segment.md` | Perfil de segmento de inversionista | `intelligence/segments/` |
| `financing-product.md` | Análisis de un producto hipotecario | `intelligence/financing-products/` |
| `thematic-analysis.md` | Análisis transversal por tema | `intelligence/thematic/` |
| `playbook.md` | Guía operacional para broker | `playbooks/<area>/` |
| `concept-note.md` | Nota atómica de glosario | `knowledge/concepts/` |
| `prompt.md` | Prompt reutilizable | `prompts/<libreria>/` |

---

## Uso

1. Identifica la plantilla correcta.
2. Copia el archivo al destino con el nombre adecuado (ver [`../NAMING_CONVENTIONS.md`](../NAMING_CONVENTIONS.md)).
3. Completa el frontmatter siguiendo [`../ai/frontmatter-schema.md`](../ai/frontmatter-schema.md).
4. Rellena cada sección. Si una sección no aplica, conserva el encabezado con la nota "No aplica" y razón breve. No elimines secciones de la plantilla sin razón explícita.
5. Sigue [`../DOCUMENTATION_STANDARDS.md`](../DOCUMENTATION_STANDARDS.md).
