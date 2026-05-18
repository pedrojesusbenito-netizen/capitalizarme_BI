# capitalizarme_BI

Repositorio institucional de **inteligencia de mercado y excelencia operacional** para brokers de inversión inmobiliaria en Chile. Mantenido por el equipo de Capitalizarme.com.

> **Propósito**: construir un activo de conocimiento de largo plazo —no documentación dispersa— que permita asesorar mejor, decidir mejor y, en el futuro, alimentar flujos asistidos por IA (RAG, búsqueda semántica, embeddings).

---

## 1. Qué es y qué no es

**Es**
- Un repositorio Markdown + Git, portable, ligero, versionado.
- Una base de conocimiento estructurada, citada y datada.
- Una fuente única de verdad para frameworks, playbooks y prompts.
- Una pieza diseñada desde el día uno para ser consumida por modelos de IA.

**No es**
- Un sistema operacional (no reemplaza CRM, ERP, ni planilla de cierres).
- Un blog ni un wiki abierto.
- Un dataset transaccional en tiempo real.
- Un sustituto del juicio profesional del broker.

---

## 2. Arquitectura en una mirada

El repositorio se organiza en **capas** según la naturaleza del contenido y su cadencia de actualización:

| Capa | Carpeta | Naturaleza | Cadencia |
|---|---|---|---|
| Conocimiento perenne | [`knowledge/`](./knowledge) | Frameworks, leyes, fundamentos | Revisión trimestral |
| Investigación cruda | [`research/`](./research) | Salidas datadas de investigación (humana o IA) | Append-only |
| Datos estructurados | [`data/`](./data) | Series, tablas, registros (CSV/YAML) | Mensual o según demanda |
| Inteligencia sintetizada | [`intelligence/`](./intelligence) | Vistas analizadas por comuna, segmento o tema | Versionada |
| Playbooks operativos | [`playbooks/`](./playbooks) | Cómo actúa el broker | Revisión semestral |
| Librería de prompts | [`prompts/`](./prompts) | Prompts reutilizables para IA | Append + refinamiento |
| Plantillas | [`templates/`](./templates) | Esqueletos Markdown por tipo de documento | Estable |
| Gobernanza | [`governance/`](./governance) | Roadmap, cadencia, changelog | Continuo |
| Configuración IA/RAG | [`ai/`](./ai) | Esquema de frontmatter, vocabulario controlado | Estable |

Regla mental: **conocimiento perenne ↔ datos dinámicos ↔ investigación inmutable ↔ acción operacional**. Cada hecho vive en una sola capa; las demás referencian por `id`.

---

## 3. Cómo navegar

- ¿Buscas un fundamento conceptual (DFL2, UF, plusvalía)? → [`knowledge/`](./knowledge) y [`knowledge/concepts/`](./knowledge/concepts).
- ¿Buscas el último análisis de una comuna? → [`intelligence/comunas/<slug>/`](./intelligence/comunas).
- ¿Buscas números actualizados (UF, TPM, yields)? → [`data/`](./data).
- ¿Buscas cómo conducir una asesoría o llamada? → [`playbooks/`](./playbooks).
- ¿Vas a hacer deep research con IA? → parte por [`prompts/deep-research/`](./prompts/deep-research) y guarda la sesión en [`research/ai-sessions/`](./research/ai-sessions).
- ¿Vas a crear un documento nuevo? → copia desde [`templates/`](./templates) y lee [`CONTRIBUTING.md`](./CONTRIBUTING.md).

---

## 4. Estándares de calidad

- Todo documento factual incluye **fuentes con fecha de acceso**.
- Todo numérico va con **unidad** (UF, CLP, %, m², pp).
- Toda afirmación dinámica lleva `last_reviewed` y `expires_on` en el frontmatter.
- Toda síntesis asistida por IA queda **registrada** en [`research/ai-sessions/`](./research/ai-sessions).
- La metodología completa vive en [`RESEARCH_METHODOLOGY.md`](./RESEARCH_METHODOLOGY.md).

---

## 5. Documentos fundacionales

- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — cómo aportar, ramas, revisión.
- [`RESEARCH_METHODOLOGY.md`](./RESEARCH_METHODOLOGY.md) — jerarquía de fuentes, reglas de evidencia, flujo IA.
- [`NAMING_CONVENTIONS.md`](./NAMING_CONVENTIONS.md) — nombres de archivos, carpetas, ids, tags.
- [`DOCUMENTATION_STANDARDS.md`](./DOCUMENTATION_STANDARDS.md) — frontmatter, estructura, citas, confianza.
- [`GLOSSARY.md`](./GLOSSARY.md) — índice de conceptos atómicos.
- [`governance/ROADMAP.md`](./governance/ROADMAP.md) — siguientes pasos.
- [`governance/REVIEW_CADENCE.md`](./governance/REVIEW_CADENCE.md) — qué se revisa y cuándo.
- [`ai/frontmatter-schema.md`](./ai/frontmatter-schema.md) — esquema YAML obligatorio.
- [`ai/tags.yaml`](./ai/tags.yaml) — vocabulario controlado de tags.

---

## 6. Diseñado para IA

El repositorio está estructurado para alimentar pipelines de RAG sin retrabajo:

- IDs estables por documento (`id` en frontmatter).
- Frontmatter YAML consistente en todos los archivos.
- Secciones con encabezados semánticos —chunkables por H2.
- Vocabulario controlado de tags y `geo_scope`.
- Separación estricta entre conocimiento perenne y datos dinámicos.

Ver [`ai/retrieval-config.md`](./ai/retrieval-config.md) para la estrategia recomendada de chunking y embeddings.

---

## 7. Idioma y convenciones

- **Estructura** (carpetas, nombres de archivo, campos de frontmatter): inglés.
- **Contenido** (cuerpo, encabezados de sección dentro de documentos): español.
- Rationale: la estructura en inglés maximiza interoperabilidad con tooling y modelos; el contenido en español sirve al usuario final (broker chileno).

---

## 8. Versionado y uso

- Cambios materiales se registran en [`governance/CHANGELOG.md`](./governance/CHANGELOG.md).
- El historial fino vive en git.
- Uso interno de Capitalizarme.com. Todos los derechos reservados.

---

## 9. Estado actual

Esta es la **versión fundacional** del repositorio: estructura, plantillas vacías, convenciones y librerías de prompts en blanco. El contenido se irá poblando incrementalmente según el roadmap.
