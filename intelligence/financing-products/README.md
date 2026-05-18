# intelligence/financing-products/

Análisis de productos hipotecarios específicos por banco. **Capa dinámica**: las tasas y CAE cambian.

- Plantilla: [`../../templates/financing-product.md`](../../templates/financing-product.md)
- ID: `intel-financing-<bank-slug>-<product-slug>`
- `expires_on`: 3 meses por defecto.

## Por qué separar de `knowledge/financing/`

`knowledge/financing/` describe **el instrumento** (qué es un mutuo endosable, qué incluye un CAE, cómo se calcula el dividendo).
Aquí vive el **producto comercial vigente** (BCI Hipotecario Plus al 18 de mayo de 2026).

## Convención de comparación

Para que comparativos sean justos, todos los análisis usan el **mismo perfil teórico** declarado en la plantilla:

- Valor propiedad: UF 5.000
- Pie: 20% (UF 1.000)
- Plazo: 25 años
- Renta líquida: $2.000.000

## Reglas

- Toda mención a tasa o CAE incluye **fecha de simulación**.
- Verificar siempre contra simulador oficial del banco (no usar resúmenes de prensa).
- Si CAE incluye o no seguros: declararlo explícitamente.

Vacío al inicio.
