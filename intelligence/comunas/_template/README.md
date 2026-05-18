# intelligence/comunas/_template/

Carpeta de referencia. Contiene la plantilla en su ubicación canónica para que copiar una nueva comuna sea trivial.

Al crear una comuna nueva:

```bash
cp -r intelligence/comunas/_template intelligence/comunas/<slug>
# luego renombrar/edit los archivos y completar frontmatter
```

La plantilla maestra vive en [`../../../templates/comuna-analysis.md`](../../../templates/comuna-analysis.md); este folder simplemente la replica cuando se materialice.

Vacío hasta que se decida sembrar un ejemplo.
