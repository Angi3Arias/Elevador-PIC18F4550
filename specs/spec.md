# Spec: Sistema de Control Multi-Usuario de 3 Elevadores (`Elevador PIC18F4550`)

- **Estado:** Implementado (v2 — Versión Display LCD + Interfaz en Vivo)
- **Proyecto:** `Elevador PIC18F4550`
- **Relacionado con:** `specs/constitution.md`

---

## 1. Problema y Objetivo
Diseñar y simular un sistema de control realista para **3 elevadores (`E1`, `E2`, `E3`)** en un edificio configurable de **4 a 20 pisos** (por defecto `N = 12`), que coordine peticiones simultáneas de varios usuarios, reduzca tiempos de espera y permita monitorear todo tanto en hardware físico/Proteus como en una interfaz gráfica en tiempo real.

---

## 2. Actores y Controles
- **Usuario en pasillo:** Selecciona su piso (`A` + piso + `#`) y presiona botón físico `SUBIR` (`RA4`) o `BAJAR` (`RA5`).
- **Usuario en cabina:** Ingresa uno o varios pisos destino (`0–9` + `#`), puede abrir/extender puerta (`B`), cerrar puerta para partir de inmediato (`C`), borrar un dígito (`D`) o activar paro de emergencia (`*`).
- **Operador / Observador (Interfaz Python):** Visualiza en vivo cabinas, puertas, colas activas, cálculo de costo LOOK y puede cambiar `N` (4 a 20 pisos) o usar modo simulación local.

---

## 3. Requisitos Funcionales
1. **Selección y validación de piso (`A` + piso + `#`):**
   - Al teclear `A`, el usuario introduce su piso actual (`1..N`) y confirma con `#`. En este paso todavía no se mueve ningún elevador.
2. **Despacho óptimo colectivo (Algoritmo LOOK):**
   - Al presionar `SUBIR` o `BAJAR`, el sistema evalúa el costo de los **3 elevadores** (libres y en movimiento) y asigna la llamada al que llegará más rápido (si un elevador ya va en esa dirección y pasa por ese piso, lo recoge de paso).
3. **Abordaje y encolado múltiple de destinos:**
   - Al llegar, la cabina abre puerta (LED amarillo parpadeando) y espera al menos un destino (`0–9` + `#`).
   - Tras el primer destino, abre una ventana de **~4.5 segundos** (reiniciable al teclear o pulsar `B`) para que otros usuarios que subieron juntos agreguen sus destinos, o bien cierren de inmediato con `C`.
4. **Indicadores físicos en hardware:**
   - Pantalla LCD 16x2 (`LM016L`), 9 LEDs (Verde = Sube, Amarillo = Puerta/Espera, Rojo = Baja por cada elevador) y buzzer de 5 V (`RB5`) al llegar o en emergencia.
5. **Paro de emergencia (`*`):**
   - Congela de inmediato los 3 elevadores, hace parpadear los 3 LEDs rojos y activa el buzzer hasta que se vuelve a presionar `*` para reanudar el servicio.
6. **Telemetría e interfaz gráfica (`UART 9600 bps`):**
   - Envía el estado en tiempo real a `interfaz_elevador.py` mostrando colas, animaciones de puertas y diagrama de decisión del algoritmo LOOK.

---

## 4. Casos Borde (Edge Cases)
- **EC-1 (Piso fuera de rango):** Si un usuario ingresa `0` o un piso mayor que `N`, la LCD muestra `ERROR:No existe!` y no se encola ninguna parada inválida.
- **EC-2 (Los 3 elevadores ocupados / ráfaga de llamadas):** Ninguna llamada se rechaza; se asigna a la cola del elevador con menor costo y se protege el buffer serial (recepción por interrupción).
- **EC-3 (Cambio dinámico de `N` pisos):** Si se reduce `N` desde la interfaz (ej. de 12 a 8 pisos), el sistema recorta de forma segura cualquier parada pendiente por encima del nuevo máximo.
- **EC-4 (Sin interfaz Python conectada):** Si no hay conexión serial activa en Proteus o físico, el PIC18F4550 sigue operando normalmente sin bloquearse.

---

## 5. Criterios de Aceptación (Given / When / Then)
- **CA-1 (Validación de piso):** *Dado* un edificio configurado en `N = 12`, *cuando* el usuario teclea `A`, `15`, `#`, *entonces* la LCD muestra `ERROR:No existe!` y ningún elevador se mueve.
- **CA-2 (Despacho inteligente en ruta):** *Dado* `E1` subiendo del piso 2 al 10 y `E2` detenido en el piso 12, *cuando* un usuario en el piso 5 presiona `SUBIR`, *entonces* el algoritmo LOOK asigna la parada a `E1` por menor costo.
- **CA-3 (Encolado múltiple):** *Dado* que `E1` abrió puertas para recoger usuarios, *cuando* un usuario teclea `7#` y 2 segundos después otro teclea `10#`, *entonces* ambos pisos quedan en la cola de `E1` antes de cerrar puertas.
- **CA-4 (Paro de emergencia):** *Dado* uno o más elevadores en movimiento, *cuando* se presiona `*`, *entonces* todos se detienen de inmediato, parpadean los 3 LEDs rojos y suena el buzzer hasta presionar `*` nuevamente.

---

## 6. Fuera de Alcance (Out of Scope)
- Control de motores físicos de alta potencia / etapa de potencia AC real (el alcance es lógica embebida, indicadores LED/LCD, simulación en Proteus y telemetría serial).
- Autenticación de usuarios por tarjeta RFID o acceso biométrico en cabina.
