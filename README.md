# BALDI-PS3

Base inicial de un proyecto homebrew de Baldi's Basics para PS3, pensado para PSL1GHT y una compilación de raylib compatible con PS3.

## Estado real del proyecto

Este ZIP es un **prototipo inicial**, no un port completo del juego original ni un PKG listo para instalar. Incluye:
- estructura del proyecto;
- Makefile basado en el que compartiste;
- código C de una pequeña demo 2D de exploración;
- movimiento del jugador y persecución sencilla de Baldi;
- carga opcional de texturas PNG;
- carpetas preparadas para tus recursos.

## Texturas que podés agregar

Copiá tus imágenes a `data/textures/` con estos nombres:

- `player.png` — personaje del jugador (opcional);
- `baldi.png` — Baldi (opcional);
- `floor.png` — textura de suelo (opcional).

Si no existen, el prototipo dibuja figuras de colores como reemplazo.

**Usá solamente imágenes, sonidos y otros recursos que tengas derecho a utilizar.** Este proyecto no incluye assets originales de Baldi.

## Requisitos de compilación

1. PSL1GHT y sus herramientas deben estar instalados.
2. `PSL1GHT` debe apuntar a la carpeta del SDK.
3. `PORTLIBS` debe apuntar a portlibs para PS3.
4. Debe existir una compilación de **raylib compatible con PS3/RSX** dentro de esas portlibs.

La presencia de `-lraylib` en el Makefile no instala raylib. Una versión normal de raylib para Windows/Linux no sirve automáticamente para PS3.

## Compilación

Desde el entorno PS3DEV:

```bash
make
make pkg
```

Los objetivos y reglas de empaquetado dependen de la instalación de PSL1GHT/ppu_rules. No se puede garantizar un PKG instalable hasta validar esas herramientas y las bibliotecas.

## Controles del prototipo

- Flechas / WASD: mover al jugador.
- Baldi se acerca lentamente al jugador.
- ESC: salir (si el backend lo soporta).

El mapeo a DualShock 3 y la cámara 3D todavía no están implementados.

## Próximas etapas

1. Validar el toolchain y raylib para PS3.
2. Probar que el prototipo compile y arranque.
3. Implementar entrada del DualShock 3.
4. Crear mapa escolar, aulas, puertas y cuadernos.
5. Añadir audio y lógica de juego.
6. Preparar el PKG y publicar una Release.

## Identificador

`BLDP00001` es un identificador provisional. Cambialo si ya existe en otro proyecto tuyo.
