# Plan Técnico: Arquitectura de `Elevador PIC18F4550`

> Traduce `specs/spec.md` a una arquitectura de 3 capas (Hardware, Firmware e Interfaz), respetando `specs/constitution.md`.

---

## 1. Arquitectura General (3 Capas)

```
┌─────────────────────────────────────────┐
│  Capa 1: Hardware / Simulación Proteus  │
│  - PIC18F4550 (INTOSC 8 MHz)            │
│  - LCD 16x2 (LM016L) + Teclado 4x4      │
│  - Botones SUBIR/BAJAR + 9 LEDs + Buzzer│
└───────────────────┬─────────────────────┘
                    │ Pines digitales (Ports A, B, C, D, E)
┌───────────────────▼─────────────────────┐
│  Capa 2: Firmware en C (MPLAB X / XC8)  │
│  - firmware/LOGIC_TEST.c + config.h     │
│  - Algoritmo LOOK colectivo (E1..E3)    │
│  - Máscara de bits (UP | DOWN | DEST)   │
│  - Cola FIFO para ESPERA_DEST           │
│  - UART 9600 bps no bloqueante (RX ISR) │
└───────────────────┬─────────────────────┘
                    │ Serial UART 9600 bps (COMPIM / USB-TTL)
┌───────────────────▼─────────────────────┐
│  Capa 3: Interfaz Gráfica en Python     │
│  - interfaz/interfaz_elevador.py        │
│  - Cola serializada de envío            │
│  - Visualización en vivo (cabinas,      │
│    puertas, colas y costos LOOK)        │
│  - Modo Simulación Local independiente  │
└─────────────────────────────────────────┘
```

---

## 2. Mapa de Archivos Clave

| Archivo | Rol en el sistema |
|---|---|
| `firmware/config.h` | Bits de configuración del `PIC18F4550` (`INTOSC 8MHz`, `LVP=OFF`, `MCLRE=OFF`). |
| `firmware/LOGIC_TEST.c` | Lógica principal: escaneo de teclado 4x4, botones de pasillo, máquina de estados de 3 elevadores, despacho LOOK, temporizador de puertas (4.5 s), emergencia y UART. |
| `firmware/Elevador_PIC18F4550.hex` | Binario compilado listo para cargar en Proteus 8 (`proteus/Elevador_v2.pdsprj`) o grabar con PICkit 3. |
| `interfaz/interfaz_elevador.py` | Interfaz de monitoreo y control en vivo vía puerto serial o simulación local. |
| `interfaz/simulador_elevador.py` | Simulador físico completo (LCD 16x2 + 9 LEDs + teclado) en Python. |
| `docs/hardware_lcd.md` | Lista exacta de materiales y tabla de asignación de pines del PIC18F4550. |

---

## 3. Decisiones Técnicas Relevantes
- **Máscara de bits por piso (`BIT_UP | BIT_DOWN | BIT_DEST`):** Permite representar varias peticiones en un mismo piso con memoria mínima en un microcontrolador de 8 bits.
- **UART por interrupción (`64 B` RX / `256 B` TX no bloqueante):** Evita perder comandos durante ráfagas de peticiones y garantiza que el PIC siga funcionando si nadie escucha el puerto serial (**EC-2 / EC-4**).
- **Modo Simulación Local en Python:** Permite demostrar y probar el algoritmo LOOK, las colas y la interfaz sin necesidad de tener Proteus o la protoboard conectados.

---

## 4. Estrategia de Pruebas
1. **Pruebas funcionales en simulación local (`interfaz_elevador.py`):** Verificar **CA-1** (piso fuera de rango), **CA-2** (despacho LOOK), **CA-3** (encolado múltiple) y **CA-4** (emergencia `*`).
2. **Pruebas integradas en Proteus 8:** Cargar `firmware/Elevador_PIC18F4550.hex` en `proteus/Elevador_v2.pdsprj` a `8 MHz`, probar LCD, teclado 4x4, LEDs, buzzer y comunicación `COMPIM` + `com0com` con la GUI Python.
3. **Pruebas de estrés de borde:** Enviar ráfagas de llamadas y cambiar `N` de `12` a `6` en vivo para verificar poda segura de paradas (**EC-2 / EC-3**).
