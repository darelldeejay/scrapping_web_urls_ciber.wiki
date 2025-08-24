# Scrapping WEB · Monitor DORA de terceros ICT

Bienvenido al Wiki del proyecto. Este repositorio realiza **scraping** de páginas de estado de proveedores ICT, normaliza los datos y envía un **resumen diario** por Telegram/Teams con plantillas pensadas para requisitos **DORA**.

**Características clave**
- Selenium (Chrome headless) + BeautifulSoup para scraping resiliente
- Normalización por vendor en `vendors/` (código aislado y mantenible)
- **Notificaciones**: Telegram (texto) y Microsoft Teams (bloque HTML)
- **Digest diario** con plantilla TXT/HTML (copiable/pegable)
- **CI GitHub Actions** con cron 08:30 Madrid (CET/CEST)
- Artefactos: vista previa del mail (subject, text, HTML)

**Estado actual**
- Scraping por vendor + normalización
- Envío compacto por vendor
- Digest diario consolidado con salidas TXT/HTML
- Vista previa segura (sin envío) para validaciones

---

## Enlaces rápidos
- [[Instalación y Puesta en Marcha]]
- [[Arquitectura del Proyecto]]
- [[Vendors Soportados y Reglas]]
- [[Plantillas & Notificaciones]]
- [[Workflow CI/CD]]
- [[Añadir un nuevo Vendor]]
- [[Troubleshooting & FAQ]]
- [[DORA & Seguridad]]

