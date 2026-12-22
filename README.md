# ¡Allá tú! — Cloudflare Worker

Panel interactivo instalable con 22 cajas, tablero de premios y reinicio. Configurado para Cloudflare Workers Static Assets.

## Despliegue
1. Conecta este repositorio a Cloudflare Workers Builds.
2. Usa `wrangler deploy` como comando de despliegue.
3. No configures un directorio de salida de Pages: es un Worker con Static Assets.
4. Abre la URL HTTPS del Worker y usa la opción de instalación de Chrome.

La PWA incluye manifiesto e indicador de service worker para uso sin conexión tras la primera visita.
