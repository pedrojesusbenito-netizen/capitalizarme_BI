# REVIEW_CADENCE.md

Cadencia de revisión por capa. Esta tabla es la fuente de verdad sobre cuándo cada tipo de contenido debe re-validarse.

---

## Tabla maestra

| Capa | Carpetas | Cadencia | Disparador adicional |
|---|---|---|---|
| Perenne | `knowledge/`, `knowledge/concepts/` | Trimestral | Cambio normativo relevante (reforma tributaria, ley sectorial). |
| Dinámica macro | `data/indicators/` | Mensual | Publicación BCCh / INE / SII / CMF. |
| Dinámica comuna | `data/comunas/`, `intelligence/comunas/` | Semestral | Cambio de Plan Regulador, gran proyecto urbano. |
| Dinámica financiera | `intelligence/financing-products/` | Trimestral | Cambio de TPM de ≥ 50 p.b., cambio de oferta bancaria. |
| Dinámica temática | `intelligence/thematic/` | Caso a caso | Hito en el tema (apertura de estación, fallo judicial, ley). |
| Operacional | `playbooks/` | Semestral | Feedback de campo, cambio de proceso interno. |
| Investigación | `research/` | No se revisa (append-only) | — |
| Prompts | `prompts/` | Semestral | Cambio de modelo o degradación detectada. |
| Templates / convenciones | `templates/`, `ai/`, raíz | Anual | Cambio mayor de metodología. |

---

## Mecánica

1. Cada `last_reviewed` en frontmatter se actualiza al pasar la revisión.
2. Si la revisión confirma vigencia sin cambios sustantivos: `last_reviewed = hoy`, `expires_on` se recalcula.
3. Si la revisión exige cambios materiales: nueva versión (`-vN` solo si reescritura completa) o edición incremental con entrada en `CHANGELOG.md`.
4. Si la revisión muestra obsolescencia: `status: archived` y `related` apunta al sucesor.

---

## Disparadores externos (heurísticas)

Disparar revisión anticipada cuando:

- BCCh modifica la TPM en ≥ 50 p.b. → revisar `intelligence/financing-products/`.
- INE publica nuevo IPC con sorpresa significativa → revisar contenido `rate-sensitive`.
- Se publica una reforma tributaria → revisar `knowledge/legal-tax/`.
- Una comuna cambia su Plan Regulador → revisar `intelligence/comunas/<slug>/`.
- Se inaugura una estación de Metro o tramo de autopista → revisar comunas afectadas y `intelligence/thematic/`.

---

## Cómo verificar contenido vencido

Convención hasta que exista automatización:

```bash
# Documentos con expires_on vencido (revisar manualmente):
grep -r "^expires_on:" --include="*.md" . | awk -F'expires_on: ' '{print $2}' | sort -u
```

Cuando se implemente la GitHub Action de validación (`Hito 6` en `ROADMAP.md`), la verificación será automática.

---

## Responsabilidades

Mientras el repositorio sea mantenido por un único contribuyente, todas las revisiones son responsabilidad del autor inicial.

Cuando se incorporen más brokers:

- Asignar `CODEOWNERS` por carpeta.
- Cada `owner` es responsable de cumplir la cadencia de su carpeta.
- Revisiones cruzadas obligatorias para cambios materiales en `knowledge/` y `playbooks/`.
