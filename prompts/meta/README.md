# prompts/meta/

Prompts que **mantienen el repositorio mismo**. Detectan obsolescencia, contradicciones, falta de citas, tags faltantes.

## Prompts sugeridos

- `staleness-detector.md` — recorrer documentos con `expires_on` próximo o vencido y proponer prioridad de refresco.
- `contradiction-finder.md` — comparar dos documentos sobre el mismo objeto (ej. dos análisis de Ñuñoa) y detectar contradicciones cuantitativas o de tesis.
- `missing-citations.md` — detectar afirmaciones numéricas sin cita.
- `tag-proposer.md` — proponer tags faltantes o sinónimos para consolidar el vocabulario controlado.
- `glossary-gap-detector.md` — encontrar términos del repo que aparecen ≥ N veces y aún no tienen `concept-note`.
- `frontmatter-validator.md` — validar frontmatter contra `ai/frontmatter-schema.md`.
- `chunk-quality-evaluator.md` — evaluar si cada H2 de un documento funciona como chunk autocontenido.
- `repo-onboarding-summary.md` — generar un onboarding personalizado para un nuevo contribuyente.

## Reglas

- Estos prompts ejecutan **sobre el contenido del propio repo** — útiles para auditorías periódicas.
- Idealmente compatibles con un futuro pipeline automatizado (GitHub Action).
- Output como issue, PR o reporte en `governance/CHANGELOG.md`.

Vacío al inicio.
