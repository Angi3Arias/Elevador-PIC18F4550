# Elevador PIC18F4550 — Control Multi-Usuario de 3 Elevadores

Sistema completo de control de **3 elevadores inteligentes para edificios de 4 a 20 pisos** (por defecto `N = 12`), integrando **microcontrolador `PIC18F4550`**, **simulación electrónica (`Proteus 8` v2)**, **firmware en C (`MPLAB X / XC8`)** y una **interfaz gráfica en tiempo real en Python (`UART 9600 bps`)** con algoritmo de despacho colectivo **LOOK**.

---

## Documentación Spec-Driven Development (SDD)

Este repositorio organiza su diseño, reglas de seguridad y criterios de verificación bajo **Spec-Driven Development (SDD)**:

- **[AGENTS.md](./AGENTS.md)** — Reglas permanentes para agentes de IA y desarrolladores que modifiquen el repo.
- **[specs/constitution.md](./specs/constitution.md)** — Principios no negociables del sistema (hardware, seguridad y comunicación).
- **[specs/spec.md](./specs/spec.md)** — Especificación funcional de **Elevador PIC18F4550**, casos borde y criterios de aceptación (*Given/When/Then*).
- **[specs/plan.md](./specs/plan.md)** — Arquitectura de 3 capas (Hardware/Proteus, Firmware `PIC18F4550` e Interfaz Python vía UART).
- **[specs/tasks.md](./specs/tasks.md)** — Tareas completadas y mejoras pendientes.

---

## Estructura del Repositorio

| Carpeta | Contenido |
|---|---|
| **[specs/](./specs/spec.md)** | Especificación SDD completa (`constitution.md`, `spec.md`, `plan.md`, `tasks.md`). |
| **[firmware/](./firmware/README.md)** | Código fuente en C (`LOGIC_TEST.c`, `config.h`) y ejecutable compilado (`Elevador_PIC18F4550.hex`) para `PIC18F4550` a 8 MHz. |
| **[interfaz/](./interfaz/README.md)** | Interfaz gráfica en tiempo real (`interfaz_elevador.py`), simulador local (`simulador_elevador.py`) y [guía de conexión serial](./interfaz/GUIA_CONEXION.md). |
| **[proteus/](./proteus/)** | Proyecto de simulación electrónica en Proteus 8 — **Versión 2** (`Elevador_v2.pdsprj`, diagrama `.SVG` y netlist `.TXT`). |
| **[docs/](./docs/hardware_lcd.md)** | Documentación de hardware y pines (`hardware_lcd.md`), lista de componentes (`elementos_proteus.md`) y tutorial paso a paso (`tutorial_proteus.md`). |
| **[datasheets/](./datasheets/)** | Hojas de datos oficiales (`pic18f4550_datasheet.pdf`, `PICkit_3_User_Guide.pdf`). |

---

## Inicio Rápido (Interfaz Python en modo simulación local)

No necesitas el circuito físico ni Proteus abierto para probar el sistema:

```bash
cd interfaz
python interfaz_elevador.py
```
