# prompts/data-extraction/

Prompts que **convierten fuentes institucionales** en datos estructurados listos para `data/`.

## Prompts sugeridos por fuente

### BCCh

- `bcch-uf-extract.md` — UF mensual desde la base estadística.
- `bcch-tpm-history.md` — historial TPM.
- `bcch-ipom-summary.md` — extracción de mensajes clave del IPoM.

### INE

- `ine-ipc-monthly.md` — IPC mensual con desagregación si aplica.
- `ine-censo-vivienda.md` — extracción de variables de vivienda del censo.

### CMF

- `cmf-tasas-hipotecarias.md` — tasas promedio publicadas por CMF.
- `cmf-estados-financieros-banco.md` — extracción específica de un banco.

### SII

- `sii-circular-extract.md` — resumen estructurado de circular o oficio.
- `sii-avaluo-fiscal.md` — captura de avalúo fiscal con metadata.

### Portales de mercado

- `toctoc-comuna-snapshot.md` — KPIs de comuna desde Toctoc.
- `portal-inmobiliario-listings-comuna.md` — agregación de listados de venta/arriendo.

### CChC / Minvu

- `cchc-oferta-departamentos-rm.md`
- `minvu-permisos-edificacion.md`

## Output esperado

- YAML o CSV listo para versionar bajo `data/`.
- Header con `id`, `source`, `last_updated`, `expires_on`.
- Reportar **inconsistencias detectadas** entre dato extraído y otras fuentes ya en el repo.
- Nunca inventar datos: si falta, marcar `null` y razón.

Vacío al inicio.
