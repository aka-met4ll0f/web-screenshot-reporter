# web-screenshot-reporter

![CI](https://github.com/aka-met4ll0f/web-screenshot-reporter/actions/workflows/ci.yml/badge.svg)
![Tipo](https://img.shields.io/badge/Tipo-Automation-orange)

## Descripción
Script para capturar pantallas web por lote y generar un índice HTML navegable.

## Scripts incluidos
- `web_screenshot_report.sh`: toma capturas de pantalla y crea un visor web simple.

## Resumen rápido
| Script | Entrada | Salida | Uso típico |
|---|---|---|---|
| `web_screenshot_report.sh` | Lista de hosts + carpeta destino | Capturas `.png` + `index.html` | Evidencia visual de superficies web |

## Requisitos
- Bash en Linux.
- Comando `webscreenshot` disponible en PATH.

## Uso
1. Da permisos de ejecución:
   - `chmod +x web_screenshot_report.sh`
2. Ejecuta el script:
   - `./web_screenshot_report.sh hosts.txt salida_screens`
3. Abre el resultado:
   - `salida_screens/index.html`

## Autor
- Autor: **met4ll0f**
- GitHub: `https://github.com/aka-met4ll0f`

## Aviso legal
Usar solo con permisos del propietario del objetivo o en laboratorio/CTF. El creador no se hace responsable por el mal uso.
