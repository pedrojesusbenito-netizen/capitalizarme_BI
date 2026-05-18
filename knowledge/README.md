# knowledge/

Capa de **conocimiento perenne**: frameworks, leyes, fundamentos. Cambia lento.

> Regla: si una pieza requiere refrescarse cada pocos meses, **no pertenece aquí** — pertenece a `intelligence/` o `data/`.

---

## Carpetas

| Carpeta | Cubre |
|---|---|
| [`legal-tax/`](./legal-tax/) | Marco tributario y legal chileno aplicable a inversión inmobiliaria. |
| [`financing/`](./financing/) | Estructuras hipotecarias, tipos de tasa, productos, requisitos generales. |
| [`rental-market/`](./rental-market/) | Ley 18.101, contratos, garantías, fundamentos del mercado de arriendo. |
| [`macroeconomics/`](./macroeconomics/) | UF, IPC, TPM, transmisión monetaria, lectura de IPoM. |
| [`urban-development/`](./urban-development/) | Plan Regulador, normativa urbanística, drivers de plusvalía. |
| [`investor-psychology/`](./investor-psychology/) | Sesgos, heurísticas, marcos de asesoría conductual. |
| [`concepts/`](./concepts/) | Notas atómicas (una por término del [`GLOSSARY.md`](../GLOSSARY.md)). |

---

## Estilo

- Frontmatter `type: knowledge` o `type: concept`.
- `layer: evergreen`.
- `review_cadence: annual` o `quarterly` según volatilidad regulatoria.
- Sin `expires_on` por defecto (es perenne); declarar uno solo si hay sunset normativo conocido.

---

## Cómo escribir aquí

1. Copia desde `templates/concept-note.md` para conceptos atómicos.
2. Para piezas más largas (panoramas), usa una variante del template que mejor encaje, manteniendo frontmatter `type: knowledge`.
3. Cita normativa: ley + año + artículo, o circular SII + número + año.
4. Recuerda linkear desde `GLOSSARY.md` al crear una nota nueva.
