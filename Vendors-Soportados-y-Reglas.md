# Vendors Soportados y Reglas

A cada vendor le aplicamos reglas de negocio para evitar falsos positivos y homogeneizar notificaciones.

## Akamai (Guardicore)
- Vista compacta por grupos:
  - Si **todos** los hijos están *Operational* → "Grupo Operational".
  - Si **alguno** no lo está → listar solo esos hijos con su estado.
- "Incidents today" con la última actualización del día.
- Manejo de páginas pesadas: timeout + `window.stop()`; errores a Telegram truncados.

## Netskope
- Secciones: “Open Incidents” + “Past Incidents (Previous 15 days)”.
- Evita falsos “activos” si están **Resolved** en el timeline.
- Inicio = primer **Investigating** / **Identified**; Fin = **Resolved** (si existe).
- Últimos 15 días + deduplicación por URL/título.

## Proofpoint
- Banner “Current Incidents” (habitual: “No current identified incidents”).
- Si un día publicaran incidencias: solo entran ítems con patrón `Incident ####` para evitar ruido.

## Qualys
- Histórico mensual (página “History”).
- Descarta títulos que empiezan por `[Scheduled]` o “Scheduled maintenance”.
- Conversión de rangos horarios a **UTC**.

## Aruba (Aruba Central)
- “Mensaje del día” + estado por componentes/regiones.
- Confirma explícitamente si todo está **Operational**.
- **No** traducimos textos funcionales del sitio (se conservan en inglés).

## Imperva
- Lista de **componentes no-operacionales** + POPs afectados (si aplica).
- Incidentes **solo de hoy**; muestra “Overall status” si todo está en verde.
- Evita frases tipo “— 0 incident(s)”.

## CyberArk
- Banner “All Systems Operational”.
- “Incidents today” sin repetir fechas ni mostrar “— 0 incident(s)”.

## Trend Micro (Cloud One + Vision One)
- Extrae `sspDataInfo` desde `<script>`, filtra por producto.
- Agrupa por incidente y toma la **última actualización de hoy**.
- Notificación **combinada** en un único mensaje (dos bloques).
- Tiempos a UTC; tolera JSON “imperfecto”.

---

> Para detalles técnicos de parseo, ver el código en `vendors/*.py`. 
