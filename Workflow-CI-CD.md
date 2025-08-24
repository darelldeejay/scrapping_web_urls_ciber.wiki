# Workflow CI/CD

Archivo: `.github/workflows/status-check.yml`

## Disparadores
- Manual (`workflow_dispatch`) con inputs:
  - `send_channels` → `none | telegram | teams | both`
  - `dry_run` → `true/false` (previsualización sin enviar)
  - `also_text` → opcional (compatibilidad; el preview ya guarda TXT siempre)
- Programado:
  - `30 6 * * *` (verano CEST) y `30 7 * * *` (invierno CET) → 08:30 Madrid

## Jobs
### `vendors` (matriz)
- Recorre: `netskope, proofpoint, qualys, aruba, imperva, cyberark, trendmicro, guardicore`
- Ejecuta `run_vendor.py --vendor <name>`
- Exporta summary JSON: `.github/out/vendors/<name>.json`
- Sube un artefacto por vendor `vendor-<name>`

### `digest`
- Descarga todos los artefactos `vendor-*` (merge)
- Construye `.github/out/digest_data.json` con `scripts/build_digest_data.py`
- Ejecuta:
  ```bash
  python run_digest.py \
    --text-template templates/dora_email.txt \
    --html-template templates/dora_email.html \
    --data .github/out/digest_data.json \
    --channels "$CHANNELS"
Si dry_run == true → añade --preview-out .github/out/preview y NO envía

Sube artefacto digest-preview con email.html, text_body.txt, subject.txt, html_block.md + digest_data.json

Variables/Flags útiles

NOTIFY_DRY_RUN=true (equivale a --preview-out)

SAVE_HTML=1 en job vendors para guardar HTML de página (útil depurar parsers)


---

## 7) Página: **Añadir un nuevo Vendor**

```markdown
# Añadir un nuevo Vendor

1. **Crear archivo** en `vendors/<nombre>.py`.
2. **Estructura mínima**:
   ```python
   from common.browser import start_driver
   from common.notify import send_telegram, send_teams
   from bs4 import BeautifulSoup

   URL = "https://status.vendor.com/"

   def run():
       driver = start_driver()
       try:
           driver.get(URL)
           html = driver.page_source
           soup = BeautifulSoup(html, "lxml")

           # TODO: extraer estado + incidentes (solo hoy si aplica)
           msg = "=== VENDOR ===\n..."

           print(msg)
           send_telegram(msg)
           send_teams(msg)
       finally:
           try: driver.quit()
           except: pass


Reglas:

Evita “— 0 incident(s)”

Tiempos a UTC

Mensajes compactos y consistentes con el resto

Export JSON para digest:

run_vendor.py ya soporta --export-json .github/out/vendors/<vendor>.json (se llama desde el workflow).

Añadir al workflow:

Incluye <vendor> en la matriz del job vendors.

Consejo: habilita SAVE_HTML=1 una ejecución para ver el DOM real y ajustar selectores.


---

## 8) Página: **Troubleshooting & FAQ**

```markdown
# Troubleshooting & FAQ

## Errores típicos
**1) `common/browser.py: make_driver() no disponible`**
- Causa: API del helper antigua. Asegúrate de usar `start_driver()` y que los vendors lo importan bien.

**2) `cannot import name 'start_driver' from 'common.browser'`**
- Causa: nombres inconsistentes. Revisa `common/browser.py` y vendors.

**3) `actions/upload-artifact ... 409 Conflict`**
- Ya existe un artefacto con el mismo nombre en el run. Solución:
  - Cambia el nombre o borra los artefactos del run previo.

**4) `Telegram ... Network is unreachable` en GitHub**
- Puede ser restricción temporal de egress.
- Usa `dry_run = true` para previsualizar hasta recuperar conectividad.
- Verifica `TELEGRAM_BOT_TOKEN` y `TELEGRAM_USER_ID`.

**5) El correo HTML “pega” todo en una línea**
- En `templates/dora_email.html` usamos `<pre class="mono" style="white-space:pre-wrap">` para respetar saltos.

**6) Fuentes listadas “como HTML” en texto**
- Para TXT usa `LISTA_FUENTES_TXT`.
- Para HTML usa `LISTA_FUENTES_CON_ENLACES` con `<li><a href="...">Nombre</a></li>`.

## Buenas prácticas
- No traducir textos funcionales de los vendors (ej., “Operational”).
- Cortar mensajes de error largos en notificaciones (ya lo hace `notify.py`).
- Mantener parsers defensivos: tolerar cambios leves del DOM.

