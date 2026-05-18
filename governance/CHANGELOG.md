# CHANGELOG.md

Cambios materiales al repositorio `capitalizarme_BI`. No registra cada edición trivial — para eso está git. Sí registra:

- Cambios estructurales (carpetas, convenciones, esquema de frontmatter).
- Adición o archivo de documentos publicados.
- Revisiones periódicas con cambios sustantivos.
- Decisiones de gobernanza.

Formato: bloques cronológicos descendentes (más reciente arriba). Cada entrada con fecha ISO, autor, capa y resumen.

---

## 2026-05-18 — Seed librería de prompts (6 prompts)

**Autor:** pedro-benito
**Capa:** prompts
**Resumen:** primera siembra de la librería de prompts. Cubre deep-research (baseline de comuna, benchmark hipotecario), síntesis (deep-dive → análisis de comuna), data-extraction (UF mensual BCCh) y meta (detector de staleness, detector de afirmaciones sin cita). Pre-requisito para el pilot end-to-end de Cerrillos.
**IDs afectados:**
- `prompt-deep-research-comuna-baseline`
- `prompt-deep-research-producto-hipotecario-benchmark`
- `prompt-synthesis-deepdive-to-comuna-analysis`
- `prompt-data-extraction-bcch-uf-monthly`
- `prompt-meta-staleness-detector`
- `prompt-meta-missing-citations`

Cambios menores asociados:
- `NAMING_CONVENTIONS.md` §4: agregada entrada `Cerrillos → cerrillos` (próxima comuna pilot).
- `prompts/README.md`: párrafo "Estado actual" listando los 6 prompts sembrados.

---

## 2026-05-18 — Fundación

**Autor:** pedro-benito
**Capa:** estructura
**Resumen:** creación inicial del repositorio. Estructura por capas (`knowledge`, `research`, `data`, `intelligence`, `playbooks`, `prompts`, `templates`, `governance`, `ai`). Documentos raíz fundacionales. Plantillas completas. Esqueleto de librerías de prompts. Esquema de frontmatter y vocabulario controlado de tags.

---

<!--
Plantilla para futuras entradas:

## YYYY-MM-DD — <Título corto>

**Autor:** <slug>
**Capa:** <knowledge | research | data | intelligence | playbooks | prompts | estructura | gobernanza>
**Resumen:** <1-3 frases>
**IDs afectados:** <lista de ids o "—">
**Enlaces:** <PR, issue, doc>

-->
