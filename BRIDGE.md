# Android Knowledge Bridge

Base URL:
`https://raw.githubusercontent.com/cucurleya/Tsubasa-AI-Knowledge/main/`

## Bootstrap
1. GET `manifest.json`.
2. Validar `schemaVersion` y `knowledgeVersion`.
3. Leer solo índices de datasets necesarios.
4. Descargar registros/imágenes bajo demanda.
5. Verificar HTTP status, JSON, tamaño y hash SHA-256 cuando el manifiesto publique hashes.
6. Guardar en caché privada Android y conservar la última copia válida.

## Reglas del cliente
- Nunca asumir que un índice no vacío significa que todos sus registros están verificados.
- Respetar `verificationStatus`, `verifiedAt`, `source` y `license`.
- Si no hay red, usar caché y mostrar su fecha.
- No enviar capturas de pantalla del usuario al repositorio.
- No incluir tokens ni credenciales en URLs.
- No entrenar ni actualizar pesos del modelo con datos remotos sin validación y consentimiento técnico.

## Reconocimiento visual
El catálogo de unidades puede aportar referencias de imagen si su redistribución está autorizada. La app debe generar embeddings normalizados con un modelo local, comparar por similitud y rechazar resultados por debajo del umbral calibrado. La identificación final debe incluir confianza y permitir “desconocido”. La mera descarga de imágenes no constituye entrenamiento.
