# playbooks/

Capa **operacional**: cómo actúa el broker. Guiones, pasos, objeciones.

> **Diferencia con `knowledge/investor-psychology/`**: aquí están los **scripts y procedimientos**; allá vive la teoría.

---

## Subcarpetas

| Carpeta | Para qué |
|---|---|
| [`advisory/`](./advisory/) | Conducción de la asesoría por tipo de cliente y etapa. |
| [`client-communication/`](./client-communication/) | Scripts, follow-ups, manejo de objeciones, comunicación escrita. |
| [`deal-process/`](./deal-process/) | Operativa desde lead a escritura. |
| [`financing-guidance/`](./financing-guidance/) | Cómo orientar al cliente para escoger producto hipotecario. |
| [`tax-guidance/`](./tax-guidance/) | Guías para escenarios tributarios comunes. |
| [`risk-management/`](./risk-management/) | Gestión de riesgo del portafolio del inversionista. |

---

## Reglas

- Plantilla: [`../templates/playbook.md`](../templates/playbook.md).
- ID: `playbook-<area>-<slug>`.
- `layer: operational`.
- `review_cadence: semiannual` por defecto.
- Cada playbook declara **cuándo usar** y **cuándo NO usar**.
- Toda objeción tiene respuesta con dato/fuente del repositorio.

---

## Importante: no es asesoría personalizada

Los playbooks son guías generales. **No constituyen asesoría tributaria, legal o financiera personalizada.** Cuando una situación lo amerite, el playbook debe explícitamente indicar derivar a contador, abogado o asesor certificado.
