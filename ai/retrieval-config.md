# Retrieval & RAG Configuration

Estrategia recomendada para construir un pipeline de RAG sobre `capitalizarme_BI`. No hay implementación todavía; este documento es la especificación normativa para cuando se construya.

---

## 1. Principios

1. **Cada H2 es un chunk natural.** La estructura del repositorio fue diseñada así.
2. **Frontmatter siempre se anexa al chunk** como prefijo de contexto.
3. **No mezclar capas en una misma consulta** salvo si el cliente lo pide explícitamente.
4. **Citas siempre devueltas** con `id` y `last_reviewed` para que el consumidor sepa la frescura.

---

## 2. Estrategia de chunking

### Chunk primario
- Una sección H2 = un chunk.
- Si una H2 supera ~1.500 tokens, dividir por H3.
- Si una H2 es muy corta (< 100 tokens), agrupar con su predecesora bajo el H1.

### Prefijo de contexto (obligatorio en cada chunk)
```
[id: <id>] [type: <type>] [layer: <layer>] [geo: <geo_scope>] [last_reviewed: <date>] [confidence: <c>]
# <title del documento>
## <título de la sección>

<contenido>
```

### Anexo de fuentes
La sección `## Fuentes` se mantiene aparte como un chunk especial con metadata `chunk_role: sources`, vinculado al `id` del documento principal. Permite que el retriever devuelva citas exactas con las afirmaciones.

---

## 3. Embeddings recomendados

Sin compromiso de implementación; estas son recomendaciones por nivel de inversión:

| Nivel | Modelo de embedding | Razón |
|---|---|---|
| Bajo costo, buena calidad | `text-embedding-3-small` o `voyage-3-lite` | Buena calidad multilenguaje, costo bajo. |
| Calidad alta | `text-embedding-3-large` o `voyage-3` | Mejor retrieval semántico en español técnico. |
| Open-source on-prem | `bge-m3` o `e5-large-multilingual` | Soberanía de datos. |

Dimensiones recomendadas: 1024–1536. Mayor no implica mejor para este dominio.

---

## 4. Metadata filtrable

Cada chunk debe llevar al menos estos campos como metadata filtrable en el vector store:

- `id` (string)
- `title` (string)
- `type` (enum)
- `layer` (enum: evergreen | dynamic | operational)
- `status` (enum)
- `last_reviewed` (date)
- `expires_on` (date | null)
- `geo_scope` (array de strings)
- `tags` (array de strings)
- `confidence` (enum)
- `chunk_role` (enum: body | sources | summary)

---

## 5. Reglas de re-indexación

- Reindexar al merge de cualquier PR que modifique:
  - El cuerpo de un documento publicado.
  - El frontmatter (excepto `last_reviewed` sin cambio sustantivo).
- Marcar como `stale` (sin eliminar) cualquier chunk cuyo `expires_on` haya pasado.
- Al `archived`: mantener el chunk pero con flag para excluirlo de retrievals por defecto.

---

## 6. Patrones de consulta sugeridos

### Búsqueda con frescura forzada
```
filter: layer=dynamic AND expires_on > today AND geo_scope contains <slug>
```

### Búsqueda conceptual
```
filter: type IN (knowledge, concept)
```

### Búsqueda operacional (broker preparando reunión)
```
filter: type=playbook AND tags contains <objection-handling|first-investor|…>
```

### Búsqueda por comuna
```
filter: geo_scope contains <slug>, ordered_by last_reviewed desc
```

---

## 7. Reranking (opcional)

Si se observa precisión baja, agregar reranker (`cohere-rerank-3`, `voyage-rerank-2`, etc.) sobre top-K=50 → top-N=8. La estructura de chunks lo soporta sin cambios.

---

## 8. Hybrid retrieval

Para queries con términos técnicos (ej. "DFL 2", "UF", "Ñuñoa") combinar BM25 + denso. La librería del repo (tags + `geo_scope`) facilita un filtro previo barato antes del cómputo vectorial.

---

## 9. Pendientes para implementación

- `ai/frontmatter-schema.json` derivado del MD.
- `tools/index_repo.py` (futuro) que recorra y chunkee.
- Validación de chunk size por documento al hacer PR.
- Endpoint o notebook de evaluación de calidad de retrieval con queries doradas.
