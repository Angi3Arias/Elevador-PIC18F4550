# AGENTS.md — Reglas para Agentes de IA y Contribuidores (`Elevador PIC18F4550`)

Este proyecto sigue **Spec-Driven Development (SDD)**. Antes de editar el firmware en C (`firmware/LOGIC_TEST.c`), la interfaz Python (`interfaz/interfaz_elevador.py`) o el proyecto de Proteus (`proteus/Elevador_v2.pdsprj`), lee:

- `specs/constitution.md` — Principios de hardware, seguridad y arquitectura.
- `specs/spec.md` — Reglas de negocio de los 3 elevadores, casos borde y criterios de aceptación.
- `specs/plan.md` — Arquitectura de 3 capas (Hardware, Firmware, Interfaz) y protocolo UART.
- `specs/tasks.md` — Tareas implementadas y pendientes.

## Reglas obligatorias
1. **Spec primero:** Cualquier cambio en controles del teclado (`A/B/C/D/#/*`), tiempos de puerta o rango de pisos (`N = 4..20`) debe reflejarse primero en `specs/spec.md`.
2. **Seguridad primero (Paro de Emergencia):** La tecla `*` siempre debe tener prioridad máxima: congela los 3 elevadores de inmediato, activa los LEDs rojos y el buzzer (`RB5`) hasta reactivación explícita.
3. **Respetar el mapeo de pines:** No cambiar asignaciones de pines del `PIC18F4550` en `firmware/LOGIC_TEST.c` sin actualizar `docs/hardware_lcd.md` y `specs/plan.md`.
4. **UART no bloqueante:** El firmware del PIC debe seguir operando normalmente en LCD, teclado y LEDs aunque el puerto serial (`UART 9600 bps`) esté desconectado.
5. **Sincronía Firmware ↔ Interfaz Python:** El formato de comandos y el número de pisos `N` deben mantenerse sincronizados entre `firmware/LOGIC_TEST.c` e `interfaz/interfaz_elevador.py` (recortando paradas fuera de rango si cambia `N`).
