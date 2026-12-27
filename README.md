# APK_rick-bot

Actualizaciones de **Rick Bot Local**: el bot de WhatsApp que vive en el teléfono de Adriano.

La app consulta `version.json` en este repo y, si hay una versión nueva, descarga las partes de `partes/`, las une, verifica tamaño y huella SHA-256, y abre el instalador de Android. Sesión, configuración e imágenes viven solo en el teléfono; aquí solo viaja la APK pública, sin datos ni sesión.

- Versión actual: **v1.3** (versionCode 13)
- Tamaño APK: 69292818 bytes
- SHA-256: `72adf9e2e0f80c230d222d4e6081e7672a6b5094a54e9c7ac13503eacfd36713`

## Publicar una versión nueva

1. Construir la APK con la misma llave de firma y versionCode mayor.
2. Dividirla en base64 en partes de texto de 4.000.000 de caracteres (partes mayores dieron HTTP 413 en el conector) en `partes/`.
3. Subir primero las partes y al final `version.json` actualizado (versionCode, versionName, size, sha256, notas, partes), para que la app nunca vea una versión a medias.
