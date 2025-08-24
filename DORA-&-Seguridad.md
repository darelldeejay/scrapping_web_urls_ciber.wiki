# DORA & Seguridad

## Objetivo
El informe diario apoya la **resiliencia operativa digital** y el seguimiento de terceros ICT, facilitando:
- Registro trazable (timestamps en **UTC**, fuente y enlace).
- Clasificación de severidad según criterios internos (Critical/High/Medium/Low).
- “Observación clave” y “Recomendaciones operativas” para toma de decisiones.

## Cumplimiento
- Conserva enlaces a **fuentes oficiales** (status pages).
- Tiempos en UTC estandarizados.
- Digest consolidado (texto/HTML) y notificación por canales internos.

## Seguridad de Secrets
- Gestionar tokens únicamente en **GitHub Secrets**.
- No imprimir tokens/logs en consola.
- Revisar periódicamente permisos del webhook de Teams y Bot de Telegram.

## Privacidad y Términos
- Respetar Términos de Uso de cada status page.
- Limitar scraping a información pública.
- No almacenar datos de usuarios finales.
