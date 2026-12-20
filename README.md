# Tsubasa AI Knowledge

Base de conocimiento pública para Tsubasa AI Assistant (Captain Tsubasa: Dream Team).

## Propósito
Este repositorio funciona como almacenamiento externo versionado. La aplicación Android consulta `manifest.json`, descarga índices y obtiene los registros e imágenes que necesita. No incorpora el catálogo completo dentro del APK.

## Estado actual
- Puente de lectura: contrato inicial definido en `manifest.json`.
- Catálogos: estructura preparada; todavía no contienen una importación masiva verificada.
- Fuente comunitaria principal: Sunagitsune Dream Team.
- Reconocimiento visual: requiere imágenes de referencia utilizables y un modelo de embeddings validado; este repositorio por sí solo no entrena una red neuronal.

## Estructura
- `manifest.json`: versión y rutas de los conjuntos de datos.
- `schema/`: contratos JSON.
- `data/players.json`: personajes.
- `data/units/index.json`: cartas/unidades individuales.
- `data/events/index.json`: eventos.
- `data/banners/index.json`: banners.
- `data/recommendations/index.json`: recomendaciones, cuando la fuente las publique o exista una metodología propia verificable.

## Consumo desde Android
La app debe consultar el manifiesto desde la rama principal, validar la versión y descargar solo los índices/archivos necesarios. Debe guardar una caché local y conservar la última versión válida cuando no haya conexión.

## Integridad y atribución
Cada registro debe incluir fuente y fecha de verificación. No introducir capturas, inventarios privados, IDs de cuenta ni credenciales. No afirmar que un dato está verificado si no se pudo contrastar.
