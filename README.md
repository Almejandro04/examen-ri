# Recuperación de información con NFCorpus y SciFact

## Evaluación con Haystack en Jupyter

[Notebook ejecutado](Recuperacion_Haystack.ipynb) con BM25 y TF-IDF coseno.
Evalúa primero NFCorpus y luego SciFact con todas las consultas de `qrels/test.tsv`.
Los dos corpus están en `datos/` en formato BEIR. [Fuente de SciFact](https://github.com/beir-cellar/beir#datasets)

Abre el notebook desde la raíz del proyecto en Jupyter, instala las dependencias
en el kernel con `%pip install -r requirements-haystack.txt` y ejecuta todas las celdas.
Se verificó con Python 3.14.

## Servicio web del examen

La API permite buscar en 3.633 documentos con BM25 y TF-IDF.

- [Notebook ejecutado](Examen_RI.ipynb)
- [Servicio web público](https://examen-ri-servicio.vercel.app/)
- [Disponibilidad del servicio](https://examen-ri-servicio.vercel.app/health) (`GET /health`)

La búsqueda se envía a `POST /search` con `Content-Type: application/json`.

```json
{"query":"DHA","model":"bm25","top_k":10}
```

El campo `model` admite `bm25` y `tfidf`.
