# RESEARCH_METHODOLOGY.md

Doctrina de investigación para el repositorio `capitalizarme_BI`. Aplica a todo contenido factual, sea producido manualmente o asistido por IA.

---

## 1. Objetivo

Producir conocimiento accionable para asesoría inmobiliaria de inversión en Chile, con un estándar de evidencia consistente, citado, datado y reproducible.

---

## 2. Jerarquía de fuentes

Toda afirmación factual se respalda en la fuente de mayor jerarquía disponible.

### Tier 1 — Fuentes institucionales primarias (preferentes)
- **BCCh** — Banco Central de Chile: UF, IPC, TPM, IMACEC, expectativas, EEE, EOF.
- **CMF** — Comisión para el Mercado Financiero: estados financieros, tasas, normativa bancaria.
- **SII** — Servicio de Impuestos Internos: circulares, oficios, normativa tributaria, avalúo fiscal.
- **INE** — Instituto Nacional de Estadísticas: censo, vivienda, empleo, IPC desagregado.
- **Minvu** — Ministerio de Vivienda y Urbanismo: subsidios, política habitacional, permisos.
- **Conservador de Bienes Raíces** — escrituras, gravámenes.
- **Municipalidades** — Plan Regulador Comunal, ordenanzas, permisos.
- **CChC** — Cámara Chilena de la Construcción: índices sectoriales, oferta inmobiliaria.

### Tier 2 — Fuentes especializadas verificables
- **Toctoc**, **Portal Inmobiliario**, **Yapo**, **Mercado Libre Inmuebles** — precios de oferta y arriendo.
- **GFK Adimark**, **CADEM** — estudios de mercado.
- Reportes de **bancos** (BCI, Santander, BancoEstado, etc.) sobre tasas y CAE.
- Reportes de **corretajes** institucionales (Colliers, JLL, Cushman, Engel & Völkers, Tinsa).

### Tier 3 — Prensa, blogs, reportes de terceros
- Diario Financiero, La Tercera, El Mercurio, Pulso.
- Blogs sectoriales (ej. Goplaceit, El Inversionista).
- Útiles para contextualizar, **no como única fuente** de un dato cuantitativo.

### Tier 4 — Síntesis generada por IA sin fuente verificable
- **Nunca** es fuente primaria.
- Se usa para hipotetizar, organizar, parafrasear, no para afirmar.

---

## 3. Reglas de evidencia

1. **Toda cifra cita.** Cada número en un documento publicable tiene una nota al pie o referencia en `## Fuentes`.
2. **Triangulación obligatoria** para afirmaciones que puedan mover una decisión de inversión: mínimo 2 fuentes independientes (idealmente una Tier 1 + una Tier 2).
3. **Trazabilidad.** El extracto crudo que respalda una cifra vive en `research/source-extracts/` con fecha de acceso.
4. **Reproducibilidad.** Si la afirmación viene de un cálculo, el método debe estar documentado en el mismo archivo o en `knowledge/`.
5. **Confianza explícita.** Toda proyección o juicio prospectivo lleva etiqueta `confidence: alta | media | baja`.

---

## 4. Reglas de recencia

| Tipo de dato | Vigencia aceptable | Acción al vencer |
|---|---|---|
| Indicadores macro (UF, IPC, TPM) | ≤ 90 días | Re-extraer y republicar |
| Precios de venta por comuna | ≤ 6 meses | Re-extraer; nuevo `intelligence/` |
| Precios de arriendo | ≤ 6 meses | Idem |
| Tasas y CAE bancarios | ≤ 90 días | Re-verificar |
| Normativa tributaria | ≤ 12 meses | Revisar circulares posteriores |
| Plan Regulador Comunal | Verificar versión vigente | Reemplazar análisis si hubo modificación |

Documentos vencidos deben marcarse `status: archived` y un sucesor debe enlazarlos vía `related`.

---

## 5. Flujo de trabajo con IA

El uso de IA es **bienvenido y registrado**.

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. Definir pregunta y audiencia (broker / cliente / interno)     │
│ 2. Elegir prompt desde prompts/deep-research/ (o crear uno nuevo)│
│ 3. Ejecutar en uno o más modelos:                                │
│      claude-opus-4-7 · gpt-5 · gemini-2.5 · perplexity-deep-r.   │
│ 4. Guardar transcripción en research/ai-sessions/YYYY-MM-DD-…md  │
│ 5. Verificar TODA cifra contra fuente Tier 1/2                   │
│ 6. Sintetizar al destino final (intelligence/ · knowledge/ · …)  │
│ 7. Cross-reference por `related` y `id`                          │
└──────────────────────────────────────────────────────────────────┘
```

**Reglas duras:**

- IA puede **proponer estructuras**, **redactar borradores**, **resumir fuentes**, **detectar contradicciones**.
- IA **no decide cifras** sin verificación humana.
- IA **no cita por sí misma**: el humano valida cada URL y fecha.
- Toda contribución IA materializa `ai_assisted: true` y la lista `ai_models`.

---

## 6. Sesgos y divulgación

En todo documento se declara:

- **Datos faltantes**: qué se intentó conseguir y no se obtuvo.
- **Supuestos**: cuando se estima, se enuncia el supuesto.
- **Conflictos de interés**: si la fuente es parte interesada (ej. broker vendiendo el proyecto que se analiza).
- **Confianza**: `alta` cuando hay triangulación; `media` cuando hay una sola fuente Tier 1/2; `baja` cuando solo hay fuentes Tier 3 o síntesis IA.

---

## 7. Validación cruzada

Cuando dos documentos sostienen afirmaciones distintas sobre el mismo hecho:

1. Abre un PR `meta/conflict-<slug>` que liste la contradicción.
2. Triangula con fuente adicional Tier 1.
3. Resuelve actualizando el documento con menor confianza o ambos si fue cambio temporal.
4. Registra en `governance/CHANGELOG.md`.

---

## 8. Reglas para investigación de comuna

1. Verifica Plan Regulador vigente en sitio municipal y/o sistema cartográfico oficial.
2. Cruza precios entre al menos dos portales (Portal Inmobiliario + Toctoc).
3. Confirma proyectos nuevos en CChC y/o Minvu.
4. Reporta vacancia y yields con metodología explícita (oferta vs. cierres).
5. Usa el template `templates/comuna-analysis.md` sin omitir secciones; si una sección no aplica, déjala con "No aplica" y razón.

---

## 9. Reglas para investigación financiera

1. CAE y tasa siempre obtenidos de simulador bancario oficial o publicación CMF.
2. Comparativos bancarios siempre con misma fecha de simulación y mismo perfil teórico (ej. UF 5.000, 80% financiamiento, 25 años, renta líquida $2.000.000).
3. Toda mención a producto vinculado (seguro desgravamen, incendio, sismo) debe declarar si está incluida en CAE.

---

## 10. Reglas para investigación tributaria

1. Cita circular o oficio SII por número y año.
2. Considera vigencia: muchas normas cambian con leyes anuales (reforma tributaria, ley de productividad, etc.).
3. Declara expresamente cuando la consulta requiere un contador o abogado tributarista.
4. No publiques recomendación tributaria personalizada — el repo es referencial.
