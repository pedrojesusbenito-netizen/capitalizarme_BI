# data/rental-yields/

Tablas comparativas de yields por tipología y comuna.

## Archivos esperados

- `rm-residential-yields.csv` — Yield bruto y neto agregado por comuna de RM.
- `tipology-comparison.csv` — Yields por tipología (1D1B, 2D1B, 2D2B, 3D2B) comparados entre comunas seleccionadas.

## Convención CSV

Encabezados ASCII, en inglés:

```
comuna_slug,tipology,price_uf_per_m2,monthly_rent_clp,yield_gross_pct,yield_net_pct,sample_size,as_of
```

- `as_of` en ISO `YYYY-MM-DD`.
- `yield_net_pct` con metodología explícita en el README local de cada CSV (qué descuenta).

## Reglas

- Toda fila tiene `as_of`. Snapshots distintos van en archivos distintos (mensual o trimestral).
- Documentar supuestos en un `.md` complementario cuando la metodología no sea trivial.

Vacío al inicio.
