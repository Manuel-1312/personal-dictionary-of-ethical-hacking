```
PYTHON-WEB(7)             Manuel-1312 field notes              PYTHON-WEB(7)

python-web - inventario y análisis web ligero
```

# Python: web helpers

Aquí van las utilidades Python orientadas a inventario y análisis web ligero. No sustituyen a Burp, ZAP o scanners grandes; sirven para automatizar pequeñas tareas repetitivas.

## Scripts actuales
- `http_headers_probe.py` → consulta objetivos HTTP/HTTPS y exporta cabeceras defensivas clave.
- `dir_bruteforce_report.py` → convierte resultados de `ffuf` en reportes Markdown o CSV.
- `web_screenshot_manifest.py` → indexa capturas web y crea un manifiesto CSV.

## Recomendaciones
- Guarda resultados en `automation/reporting/` o en notas de caso si el script se usa dentro de una validación web.
- Si luego añades más herramientas web, merece la pena separar `inventory/`, `fuzzing/` y `screenshots/`.

<sub>Manuel Sánchez Brito · Murcia · 2026 · notas de estudio, no un producto</sub>
