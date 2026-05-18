---
id: prompt-deep-research-comuna-baseline
title: Prompt — Baseline de investigación profunda por comuna
type: prompt
layer: operational
status: draft
created: 2026-05-18
last_reviewed: 2026-05-18
authors: [pedro-benito]
ai_assisted: false
ai_models: [perplexity-deep-research, gpt-5, gemini-2.5-pro]
sources: []
tags: [ai-prompt, comuna-analysis]
related: [intel-comuna-nunoa-001]
geo_scope: [chile]
review_cadence: semiannual
---

# Prompt — Baseline de investigación profunda por comuna

## Objetivo

Generar el cuerpo de investigación crudo y citado que alimenta un `intelligence/comunas/<slug>/analysis.md`. Cubre contexto urbano, Plan Regulador, conectividad, mercado de venta, mercado de arriendo, drivers de plusvalía, proyectos en curso, riesgos y perfil de inversionista — todo con fuentes Tier 1/2 verificables.

## Audiencia / destino del output

Broker analista que después correrá [`../synthesis/deepdive-to-comuna-analysis.md`](../synthesis/deepdive-to-comuna-analysis.md) para producir el análisis publicable. La salida cruda se archiva en `research/deep-dives/YYYY-MM-DD-baseline-{{comuna}}.md` y la sesión IA en `research/ai-sessions/`.

## Modelo recomendado

- **Preferido:** `perplexity-deep-research`.
- **Alternativo:** `gpt-5` (modo deep research) o `gemini-2.5-pro` (deep research).
- **Razón:** acceso nativo a web search, citación por defecto, mejor cobertura de fuentes municipales chilenas (Plan Regulador, Toctoc, Portal Inmobiliario, INE, CCHC, MINVU).

## Modo de uso

- **Modo:** deep research con web search.
- **Herramientas requeridas:** web search.
- **Iteraciones esperadas:** una ronda principal + 1-2 rondas de refinamiento para huecos detectados.

## Variables

| Variable | Tipo | Ejemplo | Notas |
|---|---|---|---|
| `{{comuna}}` | string | `cerrillos` | slug según `NAMING_CONVENTIONS.md` §4 |
| `{{comuna_nombre}}` | string | `Cerrillos` | nombre display |
| `{{region}}` | string | `rm` | slug de región |
| `{{fecha_corte}}` | date | `2026-05-18` | ISO, fecha de corte de datos |

## Prompt

```
Eres analista de mercado inmobiliario residencial en Chile. Necesito un baseline de investigación profundo sobre la comuna {{comuna_nombre}} (Región {{region}}), con fecha de corte {{fecha_corte}}. El output será sintetizado posteriormente en un análisis institucional, por lo que cada cifra requiere fuente Tier 1 (institución oficial: BCCh, INE, SII, CMF, MINVU, Municipalidad) o Tier 2 (operador de mercado consolidado: Toctoc, Portal Inmobiliario, CChC).

Produce el documento en español, en formato Markdown, con las siguientes secciones (en este orden):

# Baseline {{comuna_nombre}} — {{fecha_corte}}

## 1. Ficha resumen
- Población actual y proyectada (INE).
- Superficie (km²).
- NSE dominante (ABC1 / C1a / C1b / C2 / C3 / D / mixto), con fuente.
- Distancia al CBD (Costanera Center y/o Apoquindo) en km y en minutos hora valle.

## 2. Contexto urbano y Plan Regulador
- Plan Regulador Comunal vigente: año de promulgación y última modificación. Citar ordenanza específica.
- Densidad permitida, alturas máximas por zona, uso de suelo principal.
- Modificaciones aprobadas o en consulta pública con horizonte de implementación.
- Equipamiento clave: colegios, salud, áreas verdes, comercio.

## 3. Conectividad e infraestructura
- Metro: líneas y estaciones operativas, en construcción o proyectadas (citar EFE/Metro de Santiago/MOP).
- Vías estructurantes: autopistas y ejes principales.
- Proyectos viales o de transporte público en curso con horizonte de entrega.

## 4. Mercado de venta
Para cada tipología (1D1B, 2D1B, 2D2B, 3D2B, casa estándar) reportar:
- UF/m² promedio y mediana, con rango y N de la muestra.
- Fuente y fecha de extracción.

Adicionalmente:
- Evolución de precios últimos 5 años (% acumulado).
- Stock activo, oferta nueva últimos 12 meses, meses de absorción.

## 5. Mercado de arriendo
Para cada tipología:
- Canon mediano en CLP/mes y CLP/m².
- Fuente y fecha.

Adicionalmente:
- Yield bruto estimado por tipología.
- Vacancia observada (% o días en mercado).
- Perfil predominante de arrendatario.

## 6. Plusvalía esperada
- Drivers presentes (Metro, cambio de Plan Regulador, polo comercial, renovación urbana, infraestructura pública).
- Comparables históricos: comunas que pasaron por dinámica similar y % de plusvalía 5 años.
- Escenario base / optimista / conservador a 5 años, con supuestos explícitos.

## 7. Perfil de inversionista que conviene
- Segmentos que se benefician (first-investor, rentista, plusvalía, mixto).
- Segmentos que conviene evitar y por qué.

## 8. Riesgos específicos
- Sobreoferta (con cifras de stock vs absorción).
- Normativo (modificaciones potenciales del Plan Regulador).
- Social / seguridad (citar fuente oficial: SPD, INE, Carabineros).
- Iliquidez (días en mercado, profundidad de demanda).

## 9. Proyectos relevantes en curso
Tabla: nombre, inmobiliaria, tipo (edificio / casas / mixto), unidades, fecha de entrega estimada, UF/m² de lanzamiento si público.

## 10. Indicadores clave (snapshot)
Tabla resumen con los KPIs que entrarán en `data/comunas/{{comuna}}.yaml`: precio UF/m² depto nuevo, arriendo 2D1B mediano, yield bruto, vacancia, stock activo.

## 11. Tesis preliminar
Un párrafo (máx. 6 frases) con la tesis para broker.

## 12. Datos faltantes / huecos
Enumerar explícitamente qué no pudiste verificar y por qué.

## 13. Fuentes
Lista numerada [1], [2], [3]... con: institución, URL específica, fecha de acceso ({{fecha_corte}}).

Reglas duras:
- Cada cifra cuantitativa lleva número de cita [N] inline.
- No uses expresiones como "se estima", "aproximadamente", "según diversas fuentes" sin cita.
- Si un dato no está disponible públicamente, decláralo en la sección 12, no lo inventes.
- Mínimo 3 fuentes Tier 1/2 independientes en total.
- Plan Regulador: citar ordenanza con año y URL del PDF municipal cuando exista.
- Precios de mercado: preferir Toctoc / Portal Inmobiliario sobre listados aislados de portales no especializados.
- Si conoces solo el rango de un dato, repórtalo como rango, no como puntual.
```

## Cómo procesar la salida

1. Guardar la respuesta cruda en `research/deep-dives/{{fecha_corte}}-baseline-{{comuna}}.md` con frontmatter de `templates/research-deep-dive.md`.
2. Registrar la sesión en `research/ai-sessions/{{fecha_corte}}-{{modelo}}-baseline-{{comuna}}.md` con frontmatter de `templates/ai-research-session.md`.
3. Verificar muestreo aleatorio de 5 citas: abrir URL, confirmar que el dato citado aparece en la página, confirmar fecha.
4. Pasar el deep-dive verificado al prompt [`../synthesis/deepdive-to-comuna-analysis.md`](../synthesis/deepdive-to-comuna-analysis.md) para generar el `intelligence/comunas/{{comuna}}/analysis.md`.
5. Crear `data/comunas/{{comuna}}.yaml` a partir de la sección 10.

## Criterios de aceptación de la salida

- [ ] Las 13 secciones presentes y en orden.
- [ ] ≥ 3 fuentes Tier 1/2 independientes en la sección 13.
- [ ] Cada cifra cuantitativa con `[N]` inline.
- [ ] Plan Regulador citado con año y URL.
- [ ] Sección 12 explícita (no vacía si hubo huecos; "ninguno detectado" si genuinamente no hubo).
- [ ] Ninguna afirmación prospectiva sin supuesto declarado.
- [ ] Tabla de proyectos con al menos las columnas requeridas (puede estar vacía si genuinamente no hay proyectos relevantes, pero entonces declararlo).
- [ ] Comparables históricos en sección 6 con % de plusvalía y horizonte.

## Ejemplos de uso

### Ejemplo 1 — Cerrillos
- **Entrada:** `{{comuna}}=cerrillos`, `{{comuna_nombre}}=Cerrillos`, `{{region}}=rm`, `{{fecha_corte}}=2026-05-18`.
- **Salida esperada:** baseline cubriendo Línea 6, Portal Bicentenario / Ciudad Parque Bicentenario, transformación ex-aeropuerto, mix NSE C2/C3/D, eje conexión General Velásquez / Camino a Melipilla.
- **Sesión de referencia:** `research-session-20260518-cerrillos-baseline` (a crear al ejecutar).

## Limitaciones conocidas

- `perplexity-deep-research` tiende a citar listados de portales no especializados cuando la fuente Tier 2 (Toctoc, Portal Inmobiliario por filtro de comuna) no es directamente accesible — verificar la sección 4 y 5 manualmente.
- Datos de stock CCHC suelen estar 1 trimestre rezagados; declarar el trimestre exacto del dato.
- Plan Regulador: los sitios municipales chilenos pueden tener PDFs sin texto seleccionable; el modelo puede confundir años de promulgación con años de modificación. Verificar manualmente.
- Vacancia en arriendo: rara vez es un dato oficial; suele ser estimación operacional. Tratar como confianza media salvo que cite fuente CChC o INE.

## Cambios

- 2026-05-18: creación inicial.
