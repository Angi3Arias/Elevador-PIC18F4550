# Constitution — Principios del Proyecto `Elevador PIC18F4550`

> Reglas permanentes que guían el diseño de hardware, firmware e interfaz gráfica del sistema *Elevador PIC18F4550*.

## 1. Principios de Ingeniería (Hardware + Software)
- **Seguridad ante todo:** Un sistema físico/embebido nunca debe ignorar un paro de emergencia (`*`) ni quedarse en un estado inválido.
- **No perder peticiones:** Incluso si los 3 elevadores están ocupados o llegan varias llamadas en ráfaga, el sistema las encola de forma ordenada y nunca las descarta silenciosamente.
- **Operación independiente (Fail-Safe):** Si la interfaz de escritorio en Python no está conectada al puerto serial, el microcontrolador `PIC18F4550` debe seguir controlando los elevadores y la pantalla LCD sin bloquearse.
- **Spec-Anchored:** Toda modificación importante al comportamiento de despacho, teclado o protocolo serial se documenta primero en `specs/spec.md`.

## 2. Estándares Técnicos
- **Determinismo en el despacho:** La asignación de elevadores sigue reglas claras y reproducibles basadas en costo y dirección (**algoritmo LOOK colectivo**), evitando movimientos innecesarios.
- **Validación de entradas en el borde:** Todo piso tecleado fuera de `1..N` se rechaza de inmediato con aviso claro en la LCD (`ERROR:No existe!`).
- **Comunicación serial protegida:** Recepción por interrupción y transmisión sin solapamiento de bytes a `9600 bps`.

## 3. Verificación y Reproducibilidad
- El sistema debe poder probarse de dos formas: en **Proteus 8 / hardware físico** (`.hex` compilado en MPLAB X) y en **modo Simulación Local** desde `interfaz_elevador.py`.
- La documentación de pines y tutoriales debe coincidir con el código real en `firmware/LOGIC_TEST.c`.
