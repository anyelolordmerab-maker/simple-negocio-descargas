# Simple Negocio — Descargas oficiales

Este repositorio contiene **solo la APK firmada de la app cliente**, su SHA-256 y el
`version.json` que usa la app para actualizarse.

## Qué NO contiene

- Código fuente.
- APK de la app admin/maestra.
- Keystore, contraseñas de firma ni claves privadas.
- Tokens de Telegram, Cloudflare, GitHub o proveedores de IA.
- Base de datos de clientes o licencias.

## Descarga segura

1. Descarga `SimpleNegocio-v94.apk` desde **Releases** (no desde enlaces de terceros).
2. Verifica el SHA-256 publicado en el release y en `version.json`.
3. Comprueba la firma antes de instalar:

```bash
apksigner verify --print-certs SimpleNegocio-v94.apk
```

Huella SHA-256 del certificado de firma:

```text
72:E4:0C:F9:15:B0:BC:1E:D9:8A:51:D3:70:56:D2:E2:38:E7:F9:CD:FC:83:0F:A4:C5:14:C6:3E:19:E5:B2
```

La descarga pública **no activa una licencia**. La prueba de 15 días y los planes se
controlan dentro de la app; la licencia de pago se entrega por el bot oficial.

## Enlaces oficiales

- Releases: https://github.com/anyelolordmerab-maker/simple-negocio-descargas/releases/latest
- Web: https://aflyxai.pages.dev/descargar.html
- Bot de licencias: https://t.me/SimpleNegocio_bot

Si un enlace no coincide con esta huella, **no instales** y repórtalo en
`SECURITY.md`.

- v92: el PIN de apertura es opt-in; solo se pide si se configura en Ajustes.

- v94: gates de planes corregidos (GGUF local solo Pro/Premium) y descargas con borrado de parciales.
