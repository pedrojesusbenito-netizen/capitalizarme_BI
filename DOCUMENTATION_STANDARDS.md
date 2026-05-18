# DOCUMENTATION_STANDARDS.md

Estándares de redacción y estructura para todo Markdown del repositorio. Complementa [`NAMING_CONVENTIONS.md`](./NAMING_CONVENTIONS.md) y [`RESEARCH_METHODOLOGY.md`](./RESEARCH_METHODOLOGY.md).

---

## 1. Anatomía de un documento

```
1. Frontmatter YAML  (obligatorio)
2. # H1 título       (obligatorio, exacto al `title` del frontmatter)
3. Cuerpo            (secciones H2 / H3 según plantilla)
4. ## Fuentes        (obligatorio para todo documento factual)
```

---

## 2. Frontmatter YAML

Esquema completo en [`ai/frontmatter-schema.md`](./ai/frontmatter-schema.md). Resumen mínimo obligatorio:

```yaml
---
id: <stable-id>
title: <Título humano>
type: knowledge | research | data | intelligence | playbook | prompt | concept
layer: evergreen | dynamic | operational
status: draft | review | published | archived
created: YYYY-MM-DD
last_reviewed: YYYY-MM-DD
expires_on: YYYY-MM-DD            # si layer == dynamic
authors: [<nombre>]
ai_assisted: true | false
ai_models: [claude-opus-4-7, gpt-5, gemini-2.5, perplexity-deep-research]
sources: [<short-source-tag>]
tags: [<tag-controlado>]
related: [<id>]
confidence: alta | media | baja
geo_scope: [chile, rm, <slug>]
---
```

Reglas:
- Llaves en inglés; valores en español cuando son contenido (ej. `title`).
- `id` jamás cambia tras publicación.
- `expires_on` obligatorio para `layer: dynamic`; opcional para otros.
- `confidence` obligatorio si el documento contiene afirmaciones prospectivas.

---

## 3. Higiene estructural

- **Un solo H1** por archivo, en línea 1 después del frontmatter.
- **H2 = unidad de chunk**. Cada H2 debe ser autocontenido (un lector que solo vea esa sección debe entender el punto).
- H3 para subdivisiones; evitar H4 salvo en plantillas complejas.
- Saltos de línea: una línea en blanco entre secciones; dos no aportan nada.
- Listas: `-` para no ordenadas; `1.` `2.` `3.` para ordenadas.
- Tablas: siempre con encabezado, alineadas con `|`.
- Bloques de código: triple backtick con lenguaje cuando aplique (`yaml`, `json`, `csv`, `text`).

---

## 4. Estilo de redacción

- **Español neutro, profesional, sin coloquialismos** salvo en guiones de cliente.
- **Frases cortas**: idealmente ≤ 25 palabras.
- **Párrafos cortos**: ≤ 4 líneas.
- **Voz activa preferente**: "El broker analiza..." en vez de "Se analiza...".
- **Específico antes que abstracto**: "12,5% anual" mejor que "tasa alta".
- **Sin redundancia ni relleno**: cada frase debe agregar información.
- **Sin emojis** salvo solicitud explícita.

---

## 5. Números, unidades y monedas

- Toda cifra incluye unidad: UF, CLP, USD, %, m², pp (puntos porcentuales), p.b. (puntos base), años.
- Conversiones: si una cifra se enuncia en UF, ofrece el equivalente CLP **solo** cuando se cite snapshot fechado (y guarda el valor UF usado).
- Rangos: "entre 8% y 9%", no "8-9%" salvo en tablas.
- Porcentajes en prosa con coma decimal: `12,5%`. En YAML/CSV: punto decimal, sin signo.
- Cifras grandes: `1.250.000` (separador de miles con punto) en prosa; `1250000` en datos.

---

## 6. Citas y fuentes

Esquema único válido:

1. En el cuerpo, marca la afirmación con `[1]`, `[2]`, etc.
2. En la sección `## Fuentes` al final del documento, lista correlativa:

```markdown
## Fuentes

[1] BCCh, "Base de datos estadísticos — UF", https://si3.bcentral.cl/..., acceso 2026-05-18.
[2] SII, "Circular N°45 de 2024", https://www.sii.cl/..., acceso 2026-05-18.
[3] Toctoc, "Reporte de mercado RM Q1 2026", PDF interno, acceso 2026-05-12.
```

Reglas:
- URL siempre completa y verificable.
- Fecha de acceso obligatoria.
- Documentos no-web: indica formato y, si corresponde, ubicación en `research/source-extracts/`.

---

## 7. Términos definidos

- En la primera mención de un término de glosario, linkear:
  - `[UF](../knowledge/concepts/uf.md)`, `[DFL 2](../knowledge/concepts/dfl2.md)`, `[plusvalía](../knowledge/concepts/plusvalia.md)`.
- Si el concepto aún no existe en `knowledge/concepts/`, abre PR para crearlo en el mismo cambio o en uno previo. No linkear a archivos inexistentes.

---

## 8. Confianza y proyecciones

Toda afirmación prospectiva o estimación lleva etiqueta explícita en línea:

> Se proyecta una compresión de yields de 50 p.b. en 12 meses (**confianza: media**).

`confidence` en frontmatter aplica al **documento como un todo**; las etiquetas inline aplican a una afirmación específica.

---

## 9. Limitaciones y supuestos

Toda sección analítica termina (o el documento incluye sección dedicada) con un párrafo "Limitaciones y supuestos":

- Qué datos están incompletos.
- Qué supuestos se hicieron y por qué.
- Qué escenarios no se modelaron.

---

## 10. Chunk-friendliness para RAG

Para que cada H2 funcione bien como chunk:

1. **No referencias anafóricas** entre secciones ("como vimos arriba..."). Repite el contexto si es necesario.
2. **Glosas mínimas**: define acrónimos al primer uso dentro de cada sección si es un término técnico crítico.
3. **Cifras autocontenidas**: si una cifra requiere un supuesto, enúncialo en la misma sección.
4. **Cierre de sección**: una frase de síntesis cuando ayuda al lector (y al embedding).

---

## 11. Errores comunes

- Frontmatter incompleto (sin `id`, sin `created`, sin `confidence`).
- Cifras sin unidad ni fuente.
- Linkear términos a archivos inexistentes.
- Encabezados desalineados entre frontmatter `title` y `# H1`.
- Secciones que dependen del contexto previo (rompe chunking).
- Citas a URL acortadas o pastebins sin captura en `research/source-extracts/`.
- Etiquetar `confidence: alta` sin triangulación.
