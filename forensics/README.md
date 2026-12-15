```
FORENSICS(7)              Manuel-1312 field notes               FORENSICS(7)

forensics - análisis de discos, memoria y tráfico
```

# Forense digital

Esta carpeta guarda cada imagen y script que uso cuando analizo discos, memorias o tráfico.
Para cada artefacto anoto:

1. El comando de captura (`dd`, `dc3dd`, `DumpIt`, `LiME`).
2. El hash calculado y dónde lo guardé (`reports/forensics/hash.txt`).
3. El contexto (por qué capturé esa VM, qué incidente estaba investigando).

Los subdirectorios `disk/` y `memory/` explican el flujo preciso y los kit tools listan
comandos y notas sobre cada ejecución. Siempre preservo la cadena de custodia en
`forensics/chain-of-custody.md` y enlazo el documento desde los casos relevantes.

> [!NOTE]
> Cada captura debe acompañarse de su hash y su contexto. Sin esos dos datos la evidencia
> pierde valor forense y no podrás referenciarla en informes posteriores.

---

## Comandos utilizados

- `dd if=/dev/sdb of=forensics/disk/images/server.img bs=4M conv=sync,noerror`.
- `./LiME -f forensics/memory/mem-20260327.raw -d /tmp`.
- `volatility3 -f forensics/memory/mem-20260327.raw windows.pslist`.

---

## Técnicas aplicadas

- Hashing inmediato después de cada captura y comparación con `hashdeep`.
- Análisis gradual: primero disco con Autopsy, luego memoria con Volatility.

---

## Recomendaciones personales

> [!TIP]
> - Guarda las copias de hash en `reports/forensics/` y documenta qué herramienta produjo cada valor.
> - Si usas VMs, conserva un snapshot previo y anota qué cambios introduciste antes de capturar.

---

*Volver al [índice principal](../README.md)*

<sub>Manuel Sánchez Brito · Murcia · 2026 · notas de estudio, no un producto</sub>
