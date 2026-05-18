# ROADMAP.md

Hoja de ruta del repositorio `capitalizarme_BI`. Vive en gobernanza porque es un documento operativo, no de contenido.

> Esta hoja de ruta es deliberadamente liviana. La prioridad es construir contenido de calidad antes que tooling.

---

## Hito 0 — Fundación (este PR)

- [x] Estructura de carpetas en capas.
- [x] Documentos raíz: README, CONTRIBUTING, RESEARCH_METHODOLOGY, NAMING_CONVENTIONS, DOCUMENTATION_STANDARDS, GLOSSARY.
- [x] Plantillas en `templates/`.
- [x] Esqueleto de prompts en `prompts/`.
- [x] Esquema de frontmatter y vocabulario de tags.
- [x] Plantilla de PR.

---

## Hito 1 — Conocimiento perenne base (primeros 4–6 semanas)

Objetivo: cubrir los conceptos atómicos y frameworks que se referencian en todo análisis posterior.

- [ ] `knowledge/concepts/`: las ~25 entradas críticas del [`GLOSSARY.md`](../GLOSSARY.md) (UF, UTM, IPC, TPM, CAE, DFL 2, plusvalía, yield, vacancia, Plan Regulador, mutuo endosable/no endosable, etc.).
- [ ] `knowledge/legal-tax/`: panorama tributario chileno para inversionista inmobiliario residente y no residente.
- [ ] `knowledge/financing/`: panorama del mercado hipotecario (productos, tipos de tasa, requisitos típicos).
- [ ] `knowledge/rental-market/`: Ley 18.101, contratos, garantías, reajustabilidad.
- [ ] `knowledge/macroeconomics/`: cómo leer un Informe de Política Monetaria, transmisión de TPM a tasa hipotecaria.
- [ ] `knowledge/urban-development/`: drivers de plusvalía, ciclo de plan regulador, equipamiento.
- [ ] `knowledge/investor-psychology/`: marco básico de asesoría conductual.

---

## Hito 2 — Inteligencia de comunas piloto (siguientes 6–10 semanas)

Objetivo: probar el flujo end-to-end con un subconjunto representativo.

- [ ] Análisis completos para 5 comunas piloto (sugerencia: Ñuñoa, Las Condes, Providencia, Estación Central, La Florida).
- [ ] Datasets correspondientes en `data/comunas/`.
- [ ] Sesiones de IA correspondientes en `research/ai-sessions/`.
- [ ] Refinar la plantilla `comuna-analysis.md` con aprendizajes.

---

## Hito 3 — Librería de prompts poblada (paralelo a Hito 2)

- [ ] Al menos 3 prompts por sublibrería de `prompts/`.
- [ ] Prompts de extracción de datos verificados con CMF, SII, BCCh, Toctoc, Portal Inmobiliario.
- [ ] Documento `prompts/README.md` con doctrina de uso multi-modelo.

---

## Hito 4 — Playbooks operacionales (paralelo a Hito 2)

- [ ] Top 5 playbooks de advisory (perfilamiento, primera reunión, presentación de tesis, manejo de objeciones, cierre).
- [ ] Top 3 playbooks de tax-guidance (escenarios más frecuentes).
- [ ] Top 3 playbooks de financing-guidance (primera vivienda, segunda con DFL2, refinanciamiento).

---

## Hito 5 — Datos estructurados y refresco mensual

- [ ] `data/indicators/`: series mensuales de UF, IPC, TPM con script de refresco manual documentado.
- [ ] `data/sources.yaml` completo y mantenido.
- [ ] Convención de "snapshot" mensual de mercado en `research/market-reports/`.

---

## Hito 6 — Automatización ligera (cuando el contenido lo justifique)

- [ ] GitHub Action: validación de frontmatter contra esquema.
- [ ] GitHub Action: detección de `expires_on` vencidos → issue automático.
- [ ] GitHub Action: lint Markdown.
- [ ] Script de indexación para RAG (ver `ai/retrieval-config.md`).

---

## Hito 7 — Colaboración multi-broker (cuando haya volumen)

- [ ] `CODEOWNERS` para asignar revisores por carpeta.
- [ ] Onboarding doc detallado para nuevos contribuyentes.
- [ ] Cadencia formal de revisión trimestral por capa.

---

## Anti-hito (cosas que **no** se harán todavía)

- App web, dashboards, frontends → fuera de alcance.
- Migración a Notion u otro tooling → explícitamente descartado.
- Datos propietarios de clientes → este repo es **no transaccional**.
- Recomendaciones financieras personalizadas → este repo es **referencial**.
