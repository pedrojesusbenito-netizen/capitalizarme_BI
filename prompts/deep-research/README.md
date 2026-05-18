# prompts/deep-research/

Prompts para investigación profunda multi-fuente. Pensados para:

- **Perplexity** (modo Deep Research).
- **Claude** (modo agentic con web search).
- **Gemini** (Deep Research).
- **ChatGPT** (Deep Research / Pro).

## Prompts sugeridos para Hito 3

- `comuna-baseline.md` — investigación inicial completa de una comuna chilena.
- `legal-update-tributaria.md` — actualización ante una reforma o circular SII reciente.
- `producto-hipotecario-benchmark.md` — comparativo multibanco de un producto.
- `impacto-infraestructura-publica.md` — efecto de una obra (Metro, autopista) sobre comunas.
- `multifamily-landscape.md` — mapeo del mercado multifamily institucional.
- `ciclo-tasa-y-absorcion.md` — relación TPM ↔ tasa hipotecaria ↔ absorción.
- `gentrificacion-detector.md` — señales tempranas de gentrificación en un polígono.
- `arrendatario-perfil-cambio.md` — cambios en el perfil de arrendatario en una comuna.

## Output esperado (común)

- Resumen ejecutivo de 5 frases.
- Hallazgos numerados con cita por hallazgo.
- Cifras siempre con unidad y fecha.
- Sección "Fuentes" con URL y fecha de acceso por cada cita.
- Identificación explícita de qué quedó sin verificar.

## Flujo

1. Copia `templates/prompt.md` → `prompts/deep-research/<slug>.md`.
2. Llena variables, modelo, criterios de aceptación.
3. Ejecuta y guarda transcripción en `research/ai-sessions/`.
4. Verifica cifras críticas contra Tier 1/2 (extracto en `research/source-extracts/`).
5. Sintetiza a `research/deep-dives/` o directamente a `intelligence/`.

Vacío al inicio.
