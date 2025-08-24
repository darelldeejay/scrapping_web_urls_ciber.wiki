# Plantillas & Notificaciones

## Canales
- **Telegram** → se envía **texto plano** (resumen completo).
- **Teams** → se envía **bloque HTML** “pegable” (correo corporativo).

## Plantillas
- `templates/dora_email.txt` (texto)
- `templates/dora_email.html` (HTML con estilos inline-friendly)

### Variables soportadas (principales)
- `FECHA_UTC`, `HORA_MUESTREO_UTC`, `VENTANA_UTC`
- `NUM_PROVEEDORES`, `INC_NUEVOS_HOY`, `INC_ACTIVOS`, `INC_RESUELTOS_HOY`, `MANTENIMIENTOS_HOY`
- `OBS_CLAVE`
- `DETALLES_POR_VENDOR_TEXTO` ← salida consolidada de todos los vendors (**siempre mostrada, aunque no haya incidentes**)
- `LISTA_FUENTES_CON_ENLACES` (HTML) y `LISTA_FUENTES_TXT` (lista plana)
- `IMPACTO_CLIENTE_SI_NO`, `ACCION_SUGERIDA`, `FECHA_SIGUIENTE_REPORTE`
- `SALUDO_LINEA` (Buenos días/tardes/noches según hora UTC)
- `FIRMA_HTML`

> Si algún valor no llega desde el `digest_data.json`, `run_digest.py` inyecta defaults vacíos para no romper el render.

## Vista previa (artefactos)
Al ejecutar en *preview*:
- `subject.txt` → asunto final
- `text_body.txt` → versión texto completo
- `email.html` → HTML final renderizado
- `html_block.md` → el mismo HTML envuelto en bloque ```html para ver en GitHub

## Reglas de estilo
- Evitar “— 0 incident(s)”.
- Mantener **inglés** original en sitios que aportan mensajes/estados (p.ej., Aruba).
- Tiempos a **UTC**.
