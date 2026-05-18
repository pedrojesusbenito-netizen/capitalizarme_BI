# data/comunas/

KPIs estructurados por comuna. **Un archivo YAML por comuna**, nombrado con el slug del [`NAMING_CONVENTIONS.md`](../../NAMING_CONVENTIONS.md) §4.

## Schema sugerido

```yaml
id: data-comuna-<slug>-snapshot
description: KPIs estructurados de la comuna <Nombre>
comuna_slug: <slug>
comuna_name: <Nombre>
region: rm
last_updated: 2026-05-18
expires_on: 2026-11-18
sources: [toctoc, portal-inmobiliario, ine, cchc]

ficha:
  population: 0
  surface_km2: 0
  predominant_nse: <ABC1|C1a|C1b|C2|C3|D|mixto>
  cbd_distance_km: 0
  plan_regulador_year: 0

sale_market:
  uf_per_m2:
    departamento_1d1b:
      mean: 0
      median: 0
    departamento_2d1b:
      mean: 0
      median: 0
    departamento_2d2b:
      mean: 0
      median: 0
    departamento_3d2b:
      mean: 0
      median: 0
    casa_standard:
      mean: 0
      median: 0
  stock_units: 0
  months_of_absorption: 0

rental_market:
  monthly_rent_clp:
    departamento_1d1b:
      median: 0
    departamento_2d1b:
      median: 0
    departamento_2d2b:
      median: 0
  yield_gross_pct: 0
  yield_net_pct: 0
  vacancy_days_median: 0

notes: |
  <texto libre con observaciones del snapshot>
```

## Reglas

- Slug exacto según tabla canónica en `NAMING_CONVENTIONS.md`.
- Todos los precios numéricos en unidades consistentes con el schema (UF/m² o CLP).
- `expires_on` 6 meses por defecto.

Vacío al inicio.
