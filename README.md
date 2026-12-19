# Control de nivel de un tanque con PID en un PLC S7-1200

Un PLC Siemens S7-1200 simulado en PLCSIM regula con un PID el nivel de agua del tanque de la escena *Level Control* de Factory I/O, y una HMI en WinCC muestra el nivel, la consigna y la apertura de la válvula en tiempo real.

Práctica de Automatización Industrial, Ingeniería Mecatrónica, IPN UPIIH. Proyecto individual.

<p align="center">
  <img src="docs/capturas/hmi_runtime.jpg" width="80%" alt="HMI en ejecución: nivel actual 138 cm, valor deseado 135 cm, válvula de llenado al 55 %"/>
</p>

```
 Potenciómetro (SP) ─┐
                     ▼
                ┌─────────┐   ┌────────────┐   ┌──────────────┐
          ┌──►  │   PID   │──►│ Válvula de │──►│    Tanque    │──┬──► HMI WinCC
          │  −  │ (OB30)  │   │  llenado   │   │ (Factory I/O)│  │
          │     └─────────┘   └────────────┘   └──────────────┘  │
          └────────────── regleta de nivel (PV) ◄────────────────┘
```

> El archivo del proyecto de TIA Portal se quedó en la computadora del laboratorio; este repositorio trae las capturas y el reporte. Abajo están los pasos y las direcciones para volver a armarlo.

## Requisitos

- TIA Portal V16 con STEP 7 y WinCC
- S7-PLCSIM (V16)
- Factory I/O 2.4 con la escena **Level Control**

## Entradas y salidas

Son las direcciones que usa el driver *Siemens S7-1200/1500* de Factory I/O:

| Señal | Tipo | Dirección |
|---|---|---|
| Start / Reset / Stop | Entrada digital | `%I100.0`, `%I100.1`, `%I100.2` |
| Regleta del nivel de agua | Entrada analógica | `%IW300` |
| Flujómetro | Entrada analógica | `%IW302` |
| Valor deseado (potenciómetro) | Entrada analógica | `%IW304` |
| Válvula de llenado | Salida analógica | `%QW400` |
| Válvula de descarga | Salida analógica | `%QW402` |
| Display del valor deseado | Salida analógica | `%QW404` |
| Display del nivel | Salida analógica | `%QW406` |

Las analógicas de Factory I/O van de 0 a 27648.

## Cómo armarlo

1. **TIA Portal:** crea un proyecto con un S7-1200 y, en las propiedades de la CPU, activa *Permitir acceso vía comunicación PUT/GET*.
2. **OB1:**
   - Segmento 1: la llamada a la función que comunica el PLC con Factory I/O.
   - Segmento 2: arranque y paro con enclavamiento (Start, Stop, Reset).
   - Segmento 3: cada señal analógica pasa por `NORM_X` → `SCALE_X` → `CONV`. De 0–27648 a un real de 0 a 1, de ahí a centímetros (0 a 300) o a porcentaje (0 a 100), y de vuelta a entero para los displays y la HMI.
3. **PID:** un bloque `PID_Compact` en un OB de interrupción cíclica (**OB30**). Va ahí y no en el OB1 porque la parte integral y la derivativa necesitan un tiempo de muestreo constante. Entrada: el nivel en cm. Consigna: el potenciómetro. Salida: la válvula de llenado.
4. **HMI:** una pantalla en WinCC con el nivel, la consigna y la apertura de la válvula, ligadas a las variables del PLC.
5. Compila, carga el programa en PLCSIM y arranca la CPU en RUN.
6. **Factory I/O:** abre *Level Control*, elige el driver *Siemens S7-1200/1500* con PLCSIM, asigna los sensores y actuadores a las direcciones de la tabla y presiona Play.
7. Presiona Start en la escena y mueve el potenciómetro: el PID abre la válvula y el nivel sube a la vez en Factory I/O y en la HMI.

## Resultado

En la prueba final el nivel quedó en **138 cm** con una consigna de **135 cm** y la válvula al **55 %**: 3 cm de error, el 1 % del rango del tanque.

<p align="center">
  <img src="docs/capturas/segmento_3.jpg" width="48%" alt="Segmento 3 del OB1: NORM_X, SCALE_X y CONV para consigna, nivel y válvula"/>
  <img src="docs/capturas/driver_factoryio.jpg" width="48%" alt="Driver S7-1200/1500 de Factory I/O con la asignación de sensores y actuadores"/>
</p>

## Si algo no funciona

- **Factory I/O no se conecta a PLCSIM:** falta activar PUT/GET en la CPU, o PLCSIM no está en RUN.
- **El nivel no se mueve aunque el PID está activo:** revisa en el driver que la válvula de llenado esté en `%QW400`.
- **La HMI marca valores sin sentido:** probablemente falta pasar el valor por `NORM_X` y `SCALE_X`; las analógicas llegan de 0 a 27648, no en centímetros.

## Estructura

```
docs/capturas/                    fotos de la pantalla: HMI, escena, driver y segmentos del OB1
docs/reporte_control_nivel_pid.pdf
```

## Documentación

El [reporte técnico](docs/reporte_control_nivel_pid.pdf) explica el PID, el tratamiento de las señales analógicas, la configuración del driver, cada segmento del OB1, el diseño de la HMI y las observaciones sobre el programa.
