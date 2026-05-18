# intelligence/

Capa de **análisis sintetizado**. Toma conocimiento perenne + datos + investigación cruda y produce vistas accionables por comuna, segmento, producto o tema.

> **Layer**: `dynamic`. Todo documento aquí lleva `expires_on`.

---

## Subcarpetas

| Carpeta | Para qué |
|---|---|
| [`comunas/`](./comunas/) | Un análisis por comuna (subcarpeta por slug). |
| [`segments/`](./segments/) | Arquetipos de inversionista. |
| [`financing-products/`](./financing-products/) | Análisis por producto hipotecario y banco. |
| [`thematic/`](./thematic/) | Temas transversales (Metro L7, reforma X, etc.). |

---

## Distinción con `knowledge/`

- `knowledge/` = cómo funciona el instrumento o concepto (perenne).
- `intelligence/` = qué pasa con un caso específico hoy (dinámico).

Ejemplo:
- `knowledge/financing/`: qué es un mutuo endosable.
- `intelligence/financing-products/`: producto X del banco Y con CAE de hoy.

## Distinción con `data/`

- `data/` = números estructurados, fuente única de verdad.
- `intelligence/` = interpretación y narrativa basada en esos números.

---

## Reglas

- Toda pieza cita su(s) fuente(s) en `data/` o en `research/source-extracts/`.
- `expires_on` obligatorio.
- `confidence` obligatorio.
- Cross-link a documentos relacionados vía `related: [<id>]`.
