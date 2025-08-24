# Instalación y Puesta en Marcha

## Requisitos
- Python 3.10
- Chromium + Chromedriver (el workflow los instala)
- Repositorio con esta estructura mínima:
common/ (browser.py, notify.py, format.py)
vendors/ (netskope, proofpoint, qualys, aruba, imperva, cyberark, trendmicro, guardicore)
scripts/build_digest_data.py
run_vendor.py
run_digest.py
templates/dora_email.txt
templates/dora_email.html
.github/workflows/status-check.yml
requirements.txt


## Instalación local (opcional)
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt


Nota: normalmente ejecutamos desde GitHub Actions. Local sólo para pruebas rápidas.

Secrets necesarios (en GitHub → Settings → Secrets and variables → Actions)

TELEGRAM_BOT_TOKEN

TELEGRAM_USER_ID

TEAMS_WEBHOOK_URL

Ejecutar scraping por vendor (local)
python run_vendor.py --vendor netskope
# Exportar JSON usado por el digest (fallback)
python run_vendor.py --vendor netskope --export-json .github/out/vendors/netskope.json

Construir y previsualizar el digest (sin enviar)
python scripts/build_digest_data.py --vendors-dir .github/out/vendors --out .github/out/digest_data.json

# Previsualización (no envía) — genera subject.txt, text_body.txt y email.html
NOTIFY_DRY_RUN=true python run_digest.py \
  --text-template templates/dora_email.txt \
  --html-template templates/dora_email.html \
  --data .github/out/digest_data.json \
  --channels both \
  --preview-out .github/out/preview


---

## 3) Página: **Arquitectura del Proyecto**

```markdown
# Arquitectura del Proyecto

## Módulos
- `vendors/` → un archivo por fabricante (código aislado y mantenible).
- `common/`
  - `browser.py` → arranque Selenium (Chrome headless).
  - `notify.py` → envío a Telegram/Teams (con corte de errores largos).
  - `format.py` → helpers de formato (cabeceras, listados, etc.).
- `run_vendor.py` → orquestador por vendor.
- `scripts/build_digest_data.py` → agrega JSON por vendor para el digest.
- `run_digest.py` → renderiza plantillas TXT/HTML y envía a canales.

## Flujo
1. Job matrix ejecuta cada vendor → envía mensaje “per-vendor”.
2. Cada ejecución exporta `.json` con un *summary* ligero (artefacto).
3. Job `digest` descarga todos los JSON, construye `digest_data.json`.
4. `run_digest.py` rellena plantillas:
   - **Telegram**: texto plano
   - **Teams**: bloque HTML copiable/pegable
5. En modo _preview_, se generan artefactos: `subject.txt`, `text_body.txt`, `email.html`.

## Programación (cron)
- 08:30 (Europa/Madrid) mediante dos reglas UTC:
  - `30 6 * * *` (verano, CEST)
  - `30 7 * * *` (invierno, CET)

## Robustez del scraping
- Esperas inteligentes y parseo resiliente a cambios leves de DOM.
- `SAVE_HTML=1` permite volcado temporal del HTML para ajuste de parsers.
- Páginas pesadas (p. ej. Akamai): timeout + `window.stop()` como fallback.

## Requisitos Python


selenium==4.20.0
requests
beautifulsoup4
python-dateutil