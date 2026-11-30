# Seguridad de la distribución

## Reporte de vulnerabilidades

No abras un issue público con detalles explotables. Envía un correo o mensaje privado
al titular del proyecto con:

- versión de la app y Android;
- pasos para reproducir;
- impacto y evidencia;
- si el fallo afecta licencias, datos del negocio, firma o descarga.

No publiques tokens, códigos de licencia, datos de clientes ni capturas con datos
personales.

## Reglas del canal de descarga

- Solo se publica `SimpleNegocio-v2.1.0.apk` firmada y su SHA-256 (`SHA256SUMS.txt`).
- La app admin (`com.simplenegocio.admin`) **nunca** se publica.
- El código fuente y las claves de firma permanecen privados.
- Cada release debe incluir `version.json` con `versionCode`, `versionName`, `sha256`,
  `size` y URL de descarga.
- Si el SHA-256 no coincide, el archivo se considera no confiable.

## Verificación

```bash
sha256sum SimpleNegocio-v2.1.0.apk
apksigner verify --print-certs SimpleNegocio-v2.1.0.apk
```

Huella del certificado:

```text
72:E4:0C:F9:15:B0:BC:1E:D9:8A:51:D3:70:56:D2:E2:38:E7:F9:CD:FC:83:0F:A4:C5:14:C6:3E:19:E5:B2
```

## Alcance

Este repositorio no acepta Pull Requests ni issues. Es un canal de distribución, no
un repositorio de desarrollo.
