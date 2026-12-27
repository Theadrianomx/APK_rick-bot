# APK_rick-bot

Actualizaciones de **Rick Bot Local**: el bot de WhatsApp que vive en el teléfono de Adriano.

La app consulta `version.json` en este repo y, si hay una versión nueva, descarga las partes de `partes/`, las une, verifica tamaño y huella SHA-256, y abre el instalador de Android. Sesión, configuración e imágenes viven solo en el teléfono; aquí solo viaja la APK pública, sin datos ni sesión.

- Versión actual: **v1.1** (versionCode 11)
- Tamaño APK: 69276434 bytes
- SHA-256: `b3a1f246f08a4a55acb95794c4673ca3fc4e67d69dc84d9261514c28f78b5f0f`

## Publicar una versión nueva

1. Construir la APK con la misma llave de firma y versionCode mayor.
2. Dividirla en base64 en partes de texto menores de 16 MiB en `partes/`.
3. Subir primero las partes y al final `version.json` actualizado (versionCode, versionName, size, sha256, notas, partes), para que la app nunca vea una versión a medias.
