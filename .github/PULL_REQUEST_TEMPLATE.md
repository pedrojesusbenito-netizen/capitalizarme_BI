# Pull Request

## Resumen del cambio

<!-- 1-3 frases: qué cambia y por qué. -->

## Capa afectada

- [ ] `knowledge/` (perenne)
- [ ] `research/` (point-in-time, append-only)
- [ ] `data/` (dinámica, estructurada)
- [ ] `intelligence/` (sintetizada, dinámica)
- [ ] `playbooks/` (operacional)
- [ ] `prompts/`
- [ ] `templates/` / `governance/` / `ai/` / docs raíz

## Checklist de calidad

- [ ] Frontmatter YAML válido y completo según [`ai/frontmatter-schema.md`](../ai/frontmatter-schema.md).
- [ ] `id`, `created`, `last_reviewed` poblados.
- [ ] `expires_on` poblado si la capa es `dynamic`.
- [ ] `confidence` declarado si hay afirmaciones prospectivas.
- [ ] Carpeta y nombre cumplen [`NAMING_CONVENTIONS.md`](../NAMING_CONVENTIONS.md).
- [ ] Sección `## Fuentes` con URL y fecha de acceso para toda cifra.
- [ ] Si usó IA: sesión registrada en `research/ai-sessions/YYYY-MM-DD-<slug>.md`.
- [ ] Tags usados existen en `ai/tags.yaml` (o este PR los agrega).
- [ ] Cross-links como rutas relativas, sin links rotos.
- [ ] Si es cambio material: entrada agregada en [`governance/CHANGELOG.md`](../governance/CHANGELOG.md).

## Fuentes principales

<!-- Lista de fuentes Tier 1/2 usadas. -->

## Notas para el revisor

<!-- Supuestos, limitaciones, decisiones tomadas. -->
