# Baldi's Basics PS3 Legacy — patch notes

## Correcciones aplicadas

- Corregido `string_char_at()` en `scripts/problem.gml`: GameMaker usa índices basados en 1, no en 0.
- Corregido `scripts/negative_input.gml` para evitar el índice 0 y los signos negativos duplicados.
- La pantalla de advertencia ahora acepta `X` o `Start` en PS3, en lugar de aceptar únicamente `Start`.
- La pantalla de título también acepta `X` o `Start`.
- La cámara inicial usa `global.player_angle`.
- La distancia de renderizado queda limitada entre 1 y 17.

## Estado del port

Este repositorio contiene el proyecto fuente de GameMaker Studio 1.4 y recursos del juego. Incluye configuración PS3 y un flujo visual de loader, pero no incluye un toolchain PS3 reproducible ni un PKG final.

El archivo `datafiles/boot/load.elf` es un marcador de texto, no un ELF ejecutable real. La DLL `extensions/GMSched/gmsched.dll` es una extensión Windows x86 utilizada para ajustar el scheduler en builds que no son PS3; no constituye un runtime PS3.

Para generar una build PS3 real todavía se necesita el entorno AcidPS3/GMS4PS3 compatible, junto con su runner, herramientas de empaquetado y configuración de identificadores PS3.

## Pruebas realizadas

- XML de recursos revisado después de las modificaciones.
- Referencias de escenas, objetos y scripts conservadas.
- No se pudo ejecutar una compilación porque GameMaker Studio 1.4 y el toolchain PS3 no están instalados en este entorno.
