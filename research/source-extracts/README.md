# research/source-extracts/

Extractos literales de fuentes externas (Tier 1 y Tier 2) capturados para **trazabilidad y auditabilidad**.

- Plantilla: [`../../templates/source-extract.md`](../../templates/source-extract.md)
- Nombre: `YYYY-MM-DD-<fuente>-<slug>.md`
- ID: `research-extract-YYYYMMDD-<slug>`

## Por qué existen

Aunque la fuente original esté en línea, los enlaces se rompen y los documentos cambian. Cada cifra que aparece en `intelligence/` o `knowledge/` debe poder rastrearse al extracto literal aquí.

## Reglas

- **Literal**: copiar el texto/tabla tal cual. No interpretar.
- **Datar**: fecha de acceso obligatoria.
- **Origen claro**: URL completa + institución + título oficial.
- **No modificar** después de publicado. Si la fuente cambia, crear un nuevo extracto con fecha posterior.

## Archivos binarios

PDFs/Excels en general no se versionan (ver `.gitignore`). En su lugar:

- Copiar el fragmento relevante al `.md`.
- Conservar el binario en almacenamiento externo (drive interno) y referenciar.
- Si el documento es crítico y de tamaño razonable, considerar excepción explícita en `.gitignore`.

Vacío al inicio.
