# CONTRIBUTING.md

Guía para aportar al repositorio `capitalizarme_BI`. Lea también [`RESEARCH_METHODOLOGY.md`](./RESEARCH_METHODOLOGY.md), [`NAMING_CONVENTIONS.md`](./NAMING_CONVENTIONS.md) y [`DOCUMENTATION_STANDARDS.md`](./DOCUMENTATION_STANDARDS.md).

---

## 1. Principios

1. **Calidad sobre cantidad.** Un documento citado y datado vale más que diez sin fuente.
2. **Una sola fuente de verdad por hecho.** Si un dato vive en `data/`, no lo dupliques en un análisis: referencia por `id` o ruta relativa.
3. **Datado o no existe.** Todo documento dinámico declara `last_reviewed` y `expires_on`.
4. **La IA asiste, no reemplaza.** Toda síntesis IA queda registrada en `research/ai-sessions/` con prompt y modelo.
5. **Append-only en `research/`.** Una vez fechada, una salida de investigación no se edita: se complementa.

---

## 2. Modelo de ramas

- `main` — protegida. Solo merges vía PR aprobado.
- Ramas temáticas (kebab-case con prefijo):
  - `research/<slug>` — nueva investigación o deep-dive.
  - `intel/<slug>` — nueva o actualización de análisis sintetizado.
  - `playbook/<slug>` — playbook nuevo o cambio operativo.
  - `knowledge/<slug>` — agregar/actualizar conocimiento perenne.
  - `data/<slug>` — nuevos datasets o actualizaciones.
  - `meta/<slug>` — cambios a estructura, convenciones, plantillas, prompts.

Ejemplo: `intel/nunoa-q2-2026`, `playbook/objeciones-tasa-alta`, `data/uf-monthly-update`.

---

## 3. Flujo para crear un documento

1. Identifica la capa correcta (`knowledge` / `research` / `data` / `intelligence` / `playbooks`).
2. Copia desde `templates/` el esqueleto correspondiente.
3. Completa el **frontmatter YAML** según [`ai/frontmatter-schema.md`](./ai/frontmatter-schema.md).
   - Asigna un `id` estable (ver `NAMING_CONVENTIONS.md`).
   - Define `geo_scope`, `tags`, `confidence`.
4. Escribe el contenido en español; respeta los encabezados de la plantilla.
5. Cita toda afirmación factual (sección `## Fuentes`).
6. Si el cambio es material, registra una entrada en [`governance/CHANGELOG.md`](./governance/CHANGELOG.md).
7. Abre un PR usando [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md).

---

## 4. Reglas de fuentes

Todo dato cuantitativo o normativo va con una fuente verificable. Ver `RESEARCH_METHODOLOGY.md` para la jerarquía.

- Si el origen es una **fuente institucional** (BCCh, CMF, SII, INE, Minvu), guarda el extracto crudo en `research/source-extracts/` antes de citarlo.
- Si el origen es una **conversación con IA**, guarda la sesión en `research/ai-sessions/` antes de sintetizar.
- Si no encuentras fuente, marca la afirmación con `[sin fuente verificada]` y `confidence: baja`.

---

## 5. Reglas de fechado

| Capa | `created` | `last_reviewed` | `expires_on` |
|---|---|---|---|
| `knowledge/` (evergreen) | obligatorio | obligatorio | opcional |
| `research/` (point-in-time) | obligatorio | no aplica (append-only) | no aplica |
| `data/` (dynamic) | obligatorio | obligatorio | **obligatorio** |
| `intelligence/` (dynamic) | obligatorio | obligatorio | **obligatorio** |
| `playbooks/` (operational) | obligatorio | obligatorio | opcional |

Recomendación de `expires_on`:
- Indicadores macro: 90 días.
- Análisis de comuna: 6 meses.
- Análisis de producto financiero: 3 meses.
- Conocimiento legal/tributario: 12 meses.

---

## 6. Estilo

- Español neutro y profesional. Tutea solo en guiones de cliente cuando sea apropiado.
- Sin comillas inteligentes (`"` y `'` rectos).
- Sin emojis salvo solicitud explícita.
- Frases cortas; párrafos de ≤ 4 líneas. Cada sección H2 debe ser autocontenida (chunk-friendly).
- Unidades obligatorias: UF, CLP, %, m², pp, p.b.
- Acrónimos siempre con desarrollo en la primera mención: "DFL 2 (Decreto con Fuerza de Ley N°2)".
- Linkea términos definidos a `knowledge/concepts/<term>.md` en la primera mención del documento.

---

## 7. Registro de trabajo asistido por IA

Cada vez que IA contribuya con contenido material:

1. Antes de empezar, copia `templates/ai-research-session.md` a `research/ai-sessions/YYYY-MM-DD-<slug>.md`.
2. Pega el prompt utilizado y declara modelo y configuración (`claude-opus-4-7`, `gpt-5`, `gemini-2.5`, `perplexity-deep-research`, etc.).
3. Pega la transcripción cruda o un resumen verificable de la salida.
4. Indica `confidence` y limitaciones detectadas.
5. La síntesis final va al documento destino (`intelligence/`, `knowledge/`, etc.) con `ai_assisted: true` y `ai_models: [...]` en su frontmatter.

---

## 8. Revisión de PR

Cada PR debe cumplir:

- [ ] Frontmatter válido y completo según el esquema.
- [ ] Carpeta y nombre conforme a `NAMING_CONVENTIONS.md`.
- [ ] Fuentes citadas en la sección `## Fuentes`.
- [ ] Si es contenido dinámico: `last_reviewed` y `expires_on` poblados.
- [ ] Si usó IA: sesión registrada en `research/ai-sessions/`.
- [ ] Si introduce un tag nuevo: PR a `ai/tags.yaml` incluido o referenciado.
- [ ] CHANGELOG actualizado si el cambio es material.

---

## 9. Errores comunes a evitar

- Duplicar datos entre `data/` e `intelligence/`. Referencia, no copies.
- Editar archivos de `research/` después de fechados. En su lugar, crea uno nuevo y enlaza.
- Mezclar conocimiento perenne con snapshots de mercado (separación estricta entre `knowledge/` y `intelligence/`).
- Usar un slug de comuna inconsistente (`nunoa` vs `ñuñoa` vs `nu-noa`).
- Omitir `expires_on` en contenido dinámico.
- Citar IA como fuente primaria (siempre triangular con fuente institucional).
