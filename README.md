# Control de nivel de un tanque con PID en un PLC S7-1200

Un **PLC Siemens S7-1200** regula el nivel de agua de un tanque con un **PID**. El proceso es un gemelo virtual en **Factory I/O** y el operador lo ve en una **HMI SIMATIC** que se actualiza en tiempo real.

Práctica de Automatización Industrial, Ingeniería Mecatrónica, IPN UPIIH.

<p align="center">
  <img src="docs/capturas/hmi_runtime.jpg" width="80%" alt="HMI en ejecución: nivel actual 138 cm, valor deseado 135 cm, válvula de llenado al 55 %"/>
</p>

## Cómo funciona

```
 Potenciómetro (SP) ─┐
                     ▼
                ┌─────────┐   ┌────────────┐   ┌──────────────┐
          ┌──►  │   PID   │──►│ Válvula de │──►│    Tanque    │──┬──► HMI SIMATIC
          │  −  │ (OB30)  │   │  llenado   │   │ (Factory I/O)│  │
          │     └─────────┘   └────────────┘   └──────────────┘  │
          │                                        ▲ descarga    │
          └────────────── regleta de nivel (PV) ◄────────────────┘
```

- **OB1, segmento 1:** llama a la función del driver que comunica el PLC con Factory I/O.
- **OB1, segmento 2:** arranque y paro con enclavamiento.
- **OB1, segmento 3:** cada señal analógica pasa por `NORM_X` → `SCALE_X` → `CONV`: de 0 a 27648 a un real entre 0 y 1, después a centímetros (0 a 300) o a porcentaje (0 a 100), y de vuelta a entero para los displays y la HMI.
- **PID:** va en un OB de interrupción cíclica y no en el OB1, porque la parte integral y la derivativa necesitan un tiempo de muestreo constante.

<p align="center">
  <img src="docs/capturas/segmento_3.jpg" width="80%" alt="Segmento 3 del OB1: NORM_X, SCALE_X y CONV para consigna, nivel y válvula"/>
</p>

## Entradas y salidas

| Señal | Tipo | Dirección |
|---|---|---|
| Start / Reset / Stop | Digital in | `%I100.0` a `%I100.2` |
| Regleta del nivel de agua | Analógica in | `%IW300` |
| Flujómetro | Analógica in | `%IW302` |
| Valor deseado (potenciómetro) | Analógica in | `%IW304` |
| Válvula de llenado | Analógica out | `%QW400` |
| Válvula de descarga | Analógica out | `%QW402` |
| Displays de valor deseado y de nivel | Analógica out | `%QW404`, `%QW406` |

## Resultado

Al arrancar, el PID abre la válvula de llenado y el agua sube a la vez en Factory I/O y en la HMI. En la prueba final el nivel quedó en **138 cm** con una consigna de **135 cm** y la válvula al **55 %**: un error de 3 cm, el 1 % del rango del tanque.

<p align="center">
  <img src="docs/capturas/factoryio_tanque.jpg" width="48%" alt="Escena Level Control en Factory I/O"/>
  <img src="docs/capturas/driver_factoryio.jpg" width="48%" alt="Driver S7-1200/1500 de Factory I/O con la asignación de sensores y actuadores"/>
</p>

## Herramientas

TIA Portal V16 (STEP 7 y WinCC), PLCSIM, Factory I/O 2.4 con la escena *Level Control* y su driver Siemens S7-1200/1500.

Las imágenes son fotografías de la pantalla del laboratorio; el archivo del proyecto de TIA Portal se quedó en esa computadora.

## Documentación

El [reporte técnico](docs/reporte_control_nivel_pid.pdf) explica el PID, el tratamiento de señales analógicas, la configuración del driver, cada segmento del OB1, el diseño de la HMI y las observaciones sobre el programa.
