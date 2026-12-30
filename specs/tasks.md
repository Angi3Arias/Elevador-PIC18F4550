# Tasks: Historial de Implementación y Mejoras (`Elevador PIC18F4550`)

> Tareas trazables a `specs/spec.md` y `specs/plan.md`.

## Implementado (v2 — Versión Display LCD)
- [x] **T1 — Diseño de hardware y mapeo de pines:** Definir conexiones para `PIC18F4550`, `LM016L` (LCD 16x2), teclado 4x4, botones `SUBIR`/`BAJAR`, 9 LEDs, buzzer 5 V y `UART` (`docs/hardware_lcd.md`).
- [x] **T2 — Firmware base y algoritmo LOOK (`firmware/LOGIC_TEST.c`):** Implementar máquina de estados de 3 elevadores, cálculo de costo colectivo, validación de rango (`ERROR:No existe!`) y paro de emergencia (`*`).
- [x] **T3 — Encolado múltiple y resiliencia ante ráfagas:** Agregar ventana de 4.5 s reiniciable para destinos múltiples, máscara de bits (`BIT_UP | BIT_DOWN | BIT_DEST`), cola FIFO y UART no bloqueante por interrupción.
- [x] **T4 — Interfaz gráfica en vivo (`interfaz/interfaz_elevador.py`):** Mostrar animación de puertas, degradado por orden de petición, carriles de colas, diagrama LOOK en vivo y modo simulación local.
- [x] **T5 — Documentación técnica y simulación Proteus v2:** Incluir proyecto `proteus/Elevador_v2.pdsprj`, datasheets oficiales y guías (`docs/tutorial_proteus.md`, `interfaz/GUIA_CONEXION.md`).
- [x] **T6 — Reorganización del repositorio y Spec-Driven Development (SDD):** Reestructurar carpetas limpias (`firmware/`, `interfaz/`, `proteus/`, `docs/`, `datasheets/`, `specs/`), agregar `README.md`, `AGENTS.md` y corregir enlaces relativos.

## Próximas Mejoras (Backlog v2.1)
- [ ] **T7 — Pruebas unitarias automatizadas en Python (`pytest`):** Extraer la lógica del algoritmo LOOK del simulador local y agregar tests automáticos para **CA-1, CA-2, CA-3 y CA-4**.
- [ ] **T8 — Especificación formal del protocolo serial:** Documentar una tabla exacta de tramas/comandos `TX`/`RX` entre `LOGIC_TEST.c` e `interfaz_elevador.py` dentro de `specs/plan.md`.
