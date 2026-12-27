# APK_rick-bot

Actualizaciones de **Rick Bot Local**: el bot de WhatsApp que vive en el teléfono de Adriano.

La app consulta `version.json` en este repo y, si hay una versión nueva, descarga las partes de `partes/`, las une, verifica tamaño y huella SHA-256, y abre el instalador de Android. Sesión, configuración e imágenes viven solo en el teléfono; aquí solo viaja la APK pública, sin datos ni sesión.

- Versión actual: **v1.5** (versionCode 15)
- Tamaño APK: 69473169 bytes
- SHA-256: `d8deca6f2e1a9fb9c5051dd465bf72519d60e447d796c3ddccc859c00b50fdfb`

## Publicar una versión nueva

1. Construir la APK con la misma llave de firma y versionCode mayor.
2. Dividirla en base64 en partes de texto de 4.000.000 de caracteres (partes mayores dieron HTTP 413 en el conector) en `partes/`.
3. Subir primero las partes y al final `version.json` actualizado (versionCode, versionName, size, sha256, notas, partes), para que la app nunca vea una versión a medias.
