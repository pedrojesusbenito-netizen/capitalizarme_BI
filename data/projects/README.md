# data/projects/

Datos por proyecto inmobiliario relevante (en preventa, en construcción, entregado recientemente).

## Schema sugerido

```yaml
id: data-project-<slug>
description: <Nombre del proyecto>
project_name: <Nombre comercial>
developer: <Inmobiliaria/constructora>
comuna_slug: <slug>
address: <dirección>
status: preventa | construccion | entregado
delivery_estimated: 2027-Q2
units_total: 0
units_available: 0
typologies:
  - name: 1D1B
    m2_useful: 0
    m2_total: 0
    price_uf_from: 0
    price_uf_to: 0
  - name: 2D1B
    m2_useful: 0
    m2_total: 0
    price_uf_from: 0
    price_uf_to: 0
amenities: []
last_updated: 2026-05-18
expires_on: 2026-08-18
sources: [developer-website, portal-inmobiliario]
notes: |
  <observaciones>
```

## Reglas

- Un archivo por proyecto.
- Slug del proyecto en `kebab-case` y único por desarrollador + comuna.
- Estados cambian → actualizar el mismo archivo con nuevo `last_updated`.
- Cuando un proyecto se entrega y deja de ser comercializable, mover a estado `entregado` o archivar.

Vacío al inicio.
