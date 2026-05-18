# NAMING_CONVENTIONS.md

Convenciones obligatorias para nombres de carpetas, archivos, ids, slugs y tags. Consistencia → trazabilidad → buena recuperación por IA.

---

## 1. Idioma

- **Estructura (carpetas, archivos, frontmatter, ids, tags)**: inglés.
- **Contenido (cuerpo del documento, encabezados internos)**: español.

---

## 2. Carpetas

- `kebab-case`, minúsculas, en inglés.
- Sin tildes, sin eñes, sin espacios.
- Singular para conceptos (`knowledge/`, `data/`), plural cuando es colección (`comunas/`, `playbooks/`).

Ejemplos válidos: `legal-tax/`, `rental-market/`, `urban-development/`, `deep-research/`.

---

## 3. Archivos

### Reglas generales
- `kebab-case.md`.
- Sin tildes, sin eñes, ASCII puro en el filename.
- Sin espacios ni mayúsculas.
- Extensiones: `.md` para documentos, `.yaml` para datos estructurados, `.csv` para tablas grandes.

### Archivos datados (investigación, snapshots, sesiones)
- Formato: `YYYY-MM-DD-<slug>.md`.
- Ejemplo: `2026-05-18-deep-dive-uf-projection.md`, `2026-05-18-perplexity-tasa-bccI.md`.

### Archivos versionados por rewrite
- Solo cuando hay reescritura sustancial: sufijo `-v2`, `-v3`, etc.
- Si solo es edición incremental, confiar en git.
- Ejemplo: `dfl2-overview-v2.md`.

### Archivos especiales
- `README.md` en cada carpeta no-vacía.
- `_template.md` (con guion bajo) para plantillas dentro de subcarpetas; orden alfabético hace que aparezcan primero.
- `.gitkeep` para mantener carpetas vacías cuando aún no hay README.

---

## 4. Slug de comuna

Reglas duras (la inconsistencia aquí rompe búsquedas):

- ASCII, minúsculas, sin tildes ni eñes.
- Espacios → guion.
- "La" / "El" / "Las" / "Los" se mantienen al inicio.
- "Ñ" → "n", "ñ" → "n".

Tabla canónica de comunas frecuentes:

| Comuna real | Slug |
|---|---|
| Ñuñoa | `nunoa` |
| Las Condes | `las-condes` |
| Lo Barnechea | `lo-barnechea` |
| Vitacura | `vitacura` |
| Providencia | `providencia` |
| Santiago Centro | `santiago` |
| Estación Central | `estacion-central` |
| San Miguel | `san-miguel` |
| La Florida | `la-florida` |
| Puente Alto | `puente-alto` |
| Maipú | `maipu` |
| Independencia | `independencia` |
| Recoleta | `recoleta` |
| Quilicura | `quilicura` |
| La Reina | `la-reina` |
| Macul | `macul` |
| Peñalolén | `penalolen` |
| Huechuraba | `huechuraba` |
| Cerrillos | `cerrillos` |
| Concón | `concon` |
| Viña del Mar | `vina-del-mar` |
| Valparaíso | `valparaiso` |
| Reñaca | `renaca` (subdivisión de Viña — preferir `vina-del-mar` salvo análisis específico) |

Para comunas no listadas, derive el slug aplicando las reglas y **agregue** la entrada al final de esta tabla en el mismo PR.

---

## 5. IDs estables (frontmatter `id`)

Toda contribución mayor lleva un `id` único, estable, citable. Formato:

```
<tipo>-<slug>[-<sufijo-numerico>]
```

Tipos:

- `concept-<slug>` — nota de glosario o concepto perenne (ej. `concept-uf`, `concept-dfl2`).
- `knowledge-<area>-<slug>` — pieza de conocimiento perenne (ej. `knowledge-tax-renta-presunta`).
- `data-<dataset>` — dataset estructurado (ej. `data-uf-monthly`, `data-comuna-nunoa-snapshot`).
- `intel-comuna-<slug>-NNN` — análisis sintetizado de comuna versionado (ej. `intel-comuna-nunoa-001`).
- `intel-segment-<slug>` — análisis de segmento (ej. `intel-segment-first-investor`).
- `intel-financing-<bank>-<product>` — análisis de producto financiero.
- `intel-thematic-<slug>` — tema transversal.
- `playbook-<area>-<slug>` — playbook (ej. `playbook-advisory-objecion-tasa-alta`).
- `prompt-<library>-<slug>` — prompt (ej. `prompt-deep-research-comuna-baseline`).
- `research-deepdive-<slug>` — deep-dive (ej. `research-deepdive-metro-l7-impact`).
- `research-session-YYYYMMDD-<slug>` — sesión IA.
- `research-report-YYYY-QN` — reporte de mercado periódico (ej. `research-report-2026-q2`).

Una vez asignado un `id`, no se cambia. Cualquier `related: [...]` en otro documento depende de su estabilidad.

---

## 6. Tags

- Vocabulario controlado vive en [`ai/tags.yaml`](./ai/tags.yaml).
- Para introducir un tag nuevo, abre un PR `meta/add-tag-<slug>` que actualice `ai/tags.yaml` **y** documente uso.
- Tags en inglés, kebab-case (`first-buyer`, `dfl-2`, `plusvalia-driver`, `rate-sensitive`).
- Mínimo 1, máximo 8 tags por documento.

---

## 7. Geo-scope

Campo `geo_scope` en frontmatter, lista jerárquica:

```yaml
geo_scope: [chile, rm, las-condes]
```

Niveles:

- `chile` — nacional.
- Región: `rm` (Metropolitana), `v` (Valparaíso), `viii` (Biobío), etc.
- Comuna: slug según tabla del §4.

Siempre incluir desde el nivel más alto al más específico.

---

## 8. Cross-links

- Solo rutas relativas (`../knowledge/concepts/uf.md`).
- Nunca URLs absolutas al repositorio.
- Texto del link descriptivo, no "click aquí".

---

## 9. Acrónimos y formato dentro del texto

- UF, IPC, TPM, CAE, IVA, DFL, NSE: mayúsculas.
- Monedas: "CLP", "UF", "USD". Cifras: separador de miles con punto, decimal con coma cuando el contexto sea local; sin separador y punto decimal en YAML/CSV.
- Fechas en prosa: "18 de mayo de 2026"; en frontmatter y filenames: `2026-05-18`.
- Porcentaje: `12,5%` en prosa, `12.5` en YAML/CSV (sin signo, columna lo declara).

---

## 10. Resumen mínimo

| Aspecto | Regla |
|---|---|
| Carpeta | inglés, kebab-case |
| Archivo | kebab-case ASCII; datados: `YYYY-MM-DD-slug.md` |
| Slug comuna | tabla §4 |
| ID | `<tipo>-<slug>[-NNN]`, estable |
| Tag | vocabulario controlado, inglés |
| Geo-scope | lista jerárquica `[chile, rm, slug]` |
| Link | relativo, descriptivo |
| Fecha | ISO en metadata, prosa en texto |
