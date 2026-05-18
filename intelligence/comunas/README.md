# intelligence/comunas/

Análisis por comuna. **Una subcarpeta por comuna**, con slug ASCII.

## Estructura por comuna

```
intelligence/comunas/<slug>/
├── analysis.md            # documento principal (de templates/comuna-analysis.md)
├── notes/                 # notas operativas, observaciones de campo (opcional)
└── media/                 # capturas, mapas (opcional, respetando .gitignore)
```

## Plantilla canónica

[`_template/`](./_template/) contiene la versión vigente de la plantilla `comuna-analysis.md` aplicada como ejemplo de uso. **No es una comuna real**; sirve de referencia.

## Reglas

- Slug según [`../../NAMING_CONVENTIONS.md`](../../NAMING_CONVENTIONS.md) §4.
- `id` del analysis principal: `intel-comuna-<slug>-001`, incrementar el sufijo `-NNN` solo si hay reescritura completa.
- Cada `analysis.md` debe vincular al snapshot estructurado correspondiente en `data/comunas/<slug>.yaml`.
- Revisión semestral por defecto.

## Comunas piloto sugeridas (Hito 2)

- `nunoa`
- `las-condes`
- `providencia`
- `estacion-central`
- `la-florida`
