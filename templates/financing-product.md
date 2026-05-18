---
id: intel-financing-<bank-slug>-<product-slug>
title: <Banco> — <Producto hipotecario>
type: intelligence
layer: dynamic
status: draft
created: <YYYY-MM-DD>
last_reviewed: <YYYY-MM-DD>
expires_on: <YYYY-MM-DD>
authors: [<author-slug>]
ai_assisted: <true|false>
ai_models: []
sources: [cmf, <banco>]
tags: [mortgage, mortgage-product, rate-sensitive]
related: []
confidence: <alta|media|baja>
geo_scope: [chile]
review_cadence: quarterly
---

# <Banco> — <Producto hipotecario>

## Institución

- **Banco / institución:** <nombre>
- **Tipo de institución:** <banco | cooperativa | mutuaria | otra>
- **Producto:** <nombre comercial>
- **Tipo de mutuo:** <endosable | no endosable | letras hipotecarias>
- **Última verificación:** <YYYY-MM-DD>
- **Fecha de simulación de referencia:** <YYYY-MM-DD>

## Perfil teórico de comparación

> Para que comparativos sean justos, usar SIEMPRE el mismo perfil teórico:

- **Valor propiedad:** UF 5.000
- **Pie:** 20% (UF 1.000)
- **Monto a financiar:** UF 4.000
- **Plazo:** 25 años
- **Renta líquida titular:** $2.000.000
- **Acreditante único, sin codeudor.**

## Tasa, CAE y costos

| Métrica | Valor | Notas |
|---|---|---|
| Tasa nominal anual (UF) |  |  |
| CAE |  |  |
| Dividendo mensual (UF) |  |  |
| Dividendo mensual (CLP referencial) |  | a UF de la fecha |
| Comisión apertura |  |  |
| Gastos notariales y CBR estimados |  |  |
| Seguro desgravamen mensual |  | incluido/no incluido en CAE |
| Seguro incendio y sismo mensual |  | incluido/no incluido en CAE |

## Plazos y pie

- **Plazo mínimo / máximo:** <años>
- **Pie mínimo aceptado:** <%>
- **LTV máximo:** <%>

## Requisitos típicos

- <Renta líquida mínima por monto a financiar>
- <Antigüedad laboral mínima>
- <Score / comportamiento financiero>
- <Edad máxima al término del crédito>
- <Documentación requerida>

## Ventajas

- <Ventaja 1>
- <Ventaja 2>

## Restricciones / desventajas

- <Restricción 1>
- <Restricción 2>

## Casos donde aplica especialmente bien

- <Perfil 1>
- <Perfil 2>

## Casos donde no aplica

- <Perfil 1>
- <Perfil 2>

## Comparación con productos similares

<Vincular a otros documentos `intel-financing-*` por `related` y resumir diferencias clave.>

## Banderas para verificar antes de recomendar

- [ ] CAE confirmado contra simulador del banco en la fecha actual.
- [ ] Seguros declarados en CAE.
- [ ] Verificada compatibilidad con DFL 2 si aplica.
- [ ] Confirmada disponibilidad para extranjeros si aplica.

## Fuentes

[1] CMF, ..., acceso <YYYY-MM-DD>.
[2] Simulador <banco>, ..., acceso <YYYY-MM-DD>.
