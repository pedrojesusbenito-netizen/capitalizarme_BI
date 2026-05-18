---
id: prompt-deep-research-producto-hipotecario-benchmark
title: Prompt — Benchmark de producto hipotecario
type: prompt
layer: operational
status: draft
created: 2026-05-18
last_reviewed: 2026-05-18
authors: [pedro-benito]
ai_assisted: false
ai_models: [perplexity-deep-research, claude-opus-4-7]
sources: []
tags: [ai-prompt, mortgage, mortgage-product, rate-sensitive]
related: []
geo_scope: [chile]
review_cadence: semiannual
---

# Prompt — Benchmark de producto hipotecario

## Objetivo

Producir el dataset homogéneo (tasa, CAE, dividendo, costos asociados, requisitos) de un producto hipotecario específico, usando el **perfil teórico canónico** del repo. Sale a un `intelligence/financing-products/<bank>-<product>.md` siguiendo [`../../templates/financing-product.md`](../../templates/financing-product.md).

## Audiencia / destino del output

Broker comparando alternativas de financiamiento para un cliente. Output va a `research/deep-dives/{{fecha_simulacion}}-mortgage-{{banco}}-{{producto}}.md` y luego se sintetiza al template de producto.

## Modelo recomendado

- **Preferido:** `perplexity-deep-research`.
- **Alternativo:** `claude-opus-4-7` con web search.
- **Razón:** la información oficial vive en el simulador del banco + sitio CMF; ambos requieren navegación web. Perplexity es más eficiente en consultas a CMF y a páginas de bancos chilenos.

## Modo de uso

- **Modo:** deep research con web search.
- **Herramientas requeridas:** web search; si el simulador es interactivo, registrar inputs y screenshot del resultado.
- **Iteraciones esperadas:** una principal + verificación cruzada CMF.

## Perfil teórico canónico (no es variable — es constante)

Coherente con [`../../templates/financing-product.md`](../../templates/financing-product.md):

- Valor propiedad: UF 5.000
- Pie: 20% (UF 1.000)
- Monto a financiar: UF 4.000
- Plazo: 25 años
- Renta líquida titular: $2.000.000
- Acreditante único, sin codeudor.

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{banco}}` | string | `banco-de-chile` | slug del banco/institución |
| `{{banco_nombre}}` | string | `Banco de Chile` | nombre display |
| `{{producto}}` | string | `hipotecario-no-endosable` | slug del producto comercial |
| `{{producto_nombre}}` | string | `Hipotecario No Endosable` | nombre comercial |
| `{{fecha_simulacion}}` | date | `2026-05-18` | ISO, fecha exacta de la simulación |

## Prompt

```
Necesito un benchmark homogéneo del producto hipotecario "{{producto_nombre}}" de {{banco_nombre}} en Chile, simulado al {{fecha_simulacion}}, para el siguiente perfil teórico FIJO (no cambiar):

- Valor propiedad: UF 5.000
- Pie: 20% (UF 1.000)
- Monto a financiar: UF 4.000
- Plazo: 25 años
- Renta líquida titular: $2.000.000
- Acreditante único, sin codeudor.

Tarea: visita el simulador oficial de {{banco_nombre}} para "{{producto_nombre}}" e ingresa exactamente ese perfil. Si el simulador exige otros parámetros (edad, profesión, situación laboral), declárelo y usa valores razonables y constantes (38 años, contrato indefinido, dependiente).

Produce el output en Markdown con esta estructura exacta:

# Benchmark hipotecario — {{banco_nombre}} — {{producto_nombre}} — {{fecha_simulacion}}

## Identificación
- Banco/institución: {{banco_nombre}}
- Producto comercial: {{producto_nombre}}
- Tipo de mutuo: <endosable | no endosable | letras hipotecarias>
- URL del simulador: <URL exacta>
- Fecha y hora de simulación: {{fecha_simulacion}}
- Inputs adicionales usados: <listar todos>

## Resultado de simulación

| Métrica | Valor | Notas |
|---|---|---|
| Tasa nominal anual (UF) |  |  |
| CAE |  |  fuente del cálculo (simulador / página oficial / CMF) |
| Dividendo mensual (UF) |  |  |
| Dividendo mensual (CLP referencial) |  | UF de referencia: <valor> al {{fecha_simulacion}} |
| Comisión de apertura |  |  |
| Gastos notariales y CBR estimados |  |  |
| Seguro desgravamen mensual |  | incluido/no incluido en CAE |
| Seguro incendio y sismo mensual |  | incluido/no incluido en CAE |
| Total dividendo + seguros (CLP) |  | suma realmente desembolsada |

## Plazos y pie
- Plazo mínimo / máximo del producto: <años>
- Pie mínimo aceptado por el banco para este producto: <%>
- LTV máximo: <%>

## Requisitos declarados por el banco
- Renta mínima exigida: <CLP o UF>
- Antigüedad laboral mínima: <meses>
- Restricciones de edad al término del crédito: <años>
- Otros: <DICOM, codeudor, etc.>

## Cobertura geográfica y de tipo de propiedad
- Comunas/regiones donde el producto está disponible.
- Tipos de propiedad financiables (depto, casa, oficina, terreno) y restricciones (DFL 2 sí/no, segunda vivienda sí/no, propiedad nueva vs usada).

## Verificación cruzada
- Tasa publicada en informe mensual CMF más reciente para este producto/banco (si disponible): <valor y fecha>.
- Diferencia entre tasa simulador y tasa CMF: <delta y posible explicación>.

## Observaciones
- Variaciones de tasa por perfil (LTV menor, plazo menor, renta superior): <si el simulador lo permite, reportar 1-2 alternativas>.
- Promociones o condiciones especiales vigentes al {{fecha_simulacion}}.

## Fuentes
[1] {{banco_nombre}}, simulador, URL exacta, acceso {{fecha_simulacion}}.
[2] CMF, ..., acceso {{fecha_simulacion}}.
[3] ...

Reglas duras:
- La CAE debe provenir del simulador oficial del banco o de la página oficial del producto, no de un agregador.
- Si seguros desgravamen/incendio/sismo están incluidos en la CAE oficial, decláralo explícitamente; si están fuera, repórtalos como costo adicional.
- Si el simulador del banco no es accesible para el modelo (login, captcha), reporta "no accesible" y entrega lo que sí pudiste verificar desde fuentes oficiales (página del producto, hoja resumen, informe CMF).
- No estimes la tasa: o la obtienes del simulador, o la dejas como "no verificada".
- UF de referencia para conversión a CLP: usar valor BCCh del {{fecha_simulacion}} y citarla.
```

## Cómo procesar la salida

1. Guardar respuesta en `research/deep-dives/{{fecha_simulacion}}-mortgage-{{banco}}-{{producto}}.md`.
2. Registrar sesión en `research/ai-sessions/`.
3. Verificar: abrir URL del simulador, ingresar el mismo perfil, validar que tasa/CAE/dividendo coinciden ± 0,05 pp / ± UF 0,2.
4. Si verificación falla, descartar la corrida y re-ejecutar.
5. Sintetizar a `intelligence/financing-products/{{banco}}-{{producto}}.md` con el template.

## Criterios de aceptación de la salida

- [ ] URL exacta del simulador presente.
- [ ] Tasa, CAE, dividendo y seguros reportados con unidad explícita.
- [ ] Inclusión/exclusión de seguros en CAE declarada.
- [ ] UF de referencia citada con valor y fuente BCCh.
- [ ] Tipo de mutuo (endosable / no endosable / letras) explícito.
- [ ] Comparación CMF presente o "no aplicable" justificado.
- [ ] Si simulador no accesible, declaración explícita y fuentes oficiales alternativas usadas.

## Ejemplos de uso

### Ejemplo 1 — Banco de Chile, Hipotecario No Endosable
- **Entrada:** `{{banco}}=banco-de-chile`, `{{producto}}=hipotecario-no-endosable`, `{{fecha_simulacion}}=2026-05-18`.
- **Salida esperada:** tabla con tasa nominal en UF, CAE, dividendo UF/CLP, distinción clara de seguros, verificación contra CMF.

## Limitaciones conocidas

- Simuladores chilenos suelen requerir RUT real para mostrar tasa preferencial; el modelo no puede ingresarlo. El valor reportado es **tasa pizarra**, no tasa preferencial — declararlo siempre.
- La CAE puede variar día a día con el costo de fondos del banco — el snapshot tiene fecha precisa y validez corta.
- CMF publica con rezago; la verificación cruzada usualmente compara con datos del mes anterior.
- Algunos simuladores incluyen un componente comercial en la cuota que no es propiamente "tasa hipotecaria" (ej. seguro adicional empaquetado); el modelo puede confundirlo.

## Cambios

- 2026-05-18: creación inicial.
