<div align="center">

# Consola Air Planter · LPC1769

**Firmware embebido para consola de control de sembradora neumática**

Unidad de control industrial de grado productivo, bare-metal, sobre NXP LPC1769 (ARM Cortex-M3), con interfaz LCD 20x4, red CAN estilo J1939, control de motores por PID y dosificación de semilla y fertilizante en tiempo real.

Español &nbsp;·&nbsp; [**English**](README.md)

![Lenguaje](https://img.shields.io/badge/lenguaje-C-00599C?style=flat-square)
![MCU](https://img.shields.io/badge/MCU-NXP%20LPC1769-02699C?style=flat-square)
![Núcleo](https://img.shields.io/badge/n%C3%BAcleo-ARM%20Cortex--M3-blue?style=flat-square)
![Protocolo](https://img.shields.io/badge/CAN-2.0B%20%2F%20estilo%20J1939-orange?style=flat-square)
![Build](https://img.shields.io/badge/build-LPCXpresso%20%2F%20MCUXpresso-lightgrey?style=flat-square)

</div>

---

## Descripción

**Consola Air Planter** es el firmware embebido que corre la consola del operador de una **sembradora neumática (air seeder)**. Lee el estado de la máquina a partir de sensores de velocidad, presión, RPM y fertilizante, acciona los motores de dosificación y las válvulas, aplica límites de seguridad y le da al operario una interfaz clara mediante un LCD monocromático y un teclado matricial.

El código está pensado de forma **modular y orientada a producto**: un pequeño planificador cooperativo, un diccionario de señales compartido con la capa CAN, una capa de abstracción de hardware (HAL) generada a partir de tablas de configuración y un conjunto de procesos de aplicación dedicados. Todo corre **bare-metal** sobre el LPC1769 con timers por software y watchdog.

> ~29.500 líneas de C distribuidas en 70 archivos fuente y 92 de cabecera.

---

## Características principales

| Área | Puntos destacados |
| --- | --- |
| **Lazo de control** | Planificador cooperativo determinista (entradas → proceso → salidas) con bucle principal totalmente no bloqueante y supervisión por watchdog |
| **Red** | CAN 2.0B con identificadores de 29 bits, modelo de señales PGN/SPN estilo J1939, address claiming, keep-alive, request/response, ACK/NACK y transporte fast-packet / multi-packet |
| **Sensado de velocidad** | Selección de doble fuente (radar **o** sensor de rueda), calibración por distancia y pulsos por vuelta configurables (compatible con motores Parker) |
| **Acondicionamiento de señal** | Filtros de mediana, Kalman y promedio móvil, descarte de picos (tope de 15 km/h) y limitación configurable de la variación para rechazar ruido |
| **Control de dosificación** | Cálculo de dosis de semilla y fertilizante según la velocidad real, con realimentación de corriente y RPM de motor y regulación por PID |
| **Diagnóstico y alarmas** | Gestor central de alarmas (desconexión de sensores, dosis baja, errores de flash, etc.) con indicación sonora/visual y secuenciado por ACK |
| **Configuración** | Parámetros persistentes en flash interna (IAP) / flash SPI: dosis, calibración, brillo, volumen, inversión de sensores, valores forzados |
| **HMI** | LCD 20x4 compatible HD44780 con gestor de ventanas propio, pantalla de arranque, asistentes de calibración y menús manejados por teclado matricial |
| **Capa de hardware** | Abstracción de E/S basada en tablas (digital, analógica, pulso/frecuencia, PWM) mapeada a pines físicos mediante tablas HAL generadas |
| **Reutilización** | La capa `Commons/` (CAN, diccionario, timers, HAL, filtros, PID) es agnóstica a la aplicación y se comparte entre productos |

---

## Arquitectura

```
                    ┌───────────────────────────────────────────┐
                    │              Aplicación                   │
                    │  Pantallas · Dosis · Velocidad · Alarmas   │
                    │  Control de motores · Fert. · Diagnóstico  │
                    └───────────────────┬───────────────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
┌───────▼────────┐            ┌─────────▼─────────┐           ┌─────────▼─────────┐
│ Process Manager │            │   Dictionary /    │           │  Alarm Manager     │
│  (planificador  │◄──────────►│   Global Vars     │◄─────────►│  (prioridades,     │
│   cooperativo)  │            │  (señales/vars)   │           │   secuencia ACK)   │
└───────┬────────┘            └─────────┬─────────┘           └─────────┬─────────┘
        │                               │                               │
┌───────▼───────────────────────────────▼───────────────────────────────▼─────────┐
│                      Capa de Comunicación / IO / HAL                              │
│   Gestor de red CAN · Gestor de mensajes ECU · PDU · Gestor de I/O · Tablas HAL  │
└───────┬─────────────────────────────────────────────────────────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────────────────────────┐
│                          Drivers de bajo nivel                                    │
│   CAN · ADC · PWM · Captura/Frecuencia · IRQ GPIO · SPI · UART · RTC · WDT · IAP  │
└───────┬─────────────────────────────────────────────────────────────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────────────────────────┐
│             NXP LPC1769 (Cortex-M3) + librerías chip/board de LPCOpen             │
└─────────────────────────────────────────────────────────────────────────────────┘
```

**Bucle principal** (`App/main.c`): `systemInit → initMain → init de drivers → initDefaultMem → flash → CAN → IO → diccionario → procesos`, y luego un bucle no bloqueante que lee entradas, ejecuta y post-procesa la lista de procesos, refresca salidas y atiende las colas de TX/RX de CAN.

---

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Lenguaje | C (C99), toolchain GNU ARM |
| Microcontrolador | NXP LPC1769 — ARM Cortex-M3 @ 120 MHz |
| SDK | LPCOpen — `lpc_chip_175x_6x` + `lpc_board_nxp_lpcxpresso_1769` |
| IDE | LPCXpresso / MCUXpresso (proyecto Eclipse CDT) |
| Red | CAN 2.0B, protocolo estilo J1939 (PGN/SPN, IDs de 29 bits) |
| Display | LCD de caracteres HD44780 20x4 |
| Almacenamiento | Flash interna (IAP) + flash SPI |
| Depuración | Consola de debug por UART, J-Link |

---

## Estructura del repositorio

```
ConsolaAirPlanter1769/
├── App/
│   ├── main.c                 # Punto de entrada y bucle principal cooperativo
│   ├── appProcess.c           # Registro de procesos de aplicación
│   ├── appConfigDef.h         # Flags de compilación (diagnóstico, buffer TX, …)
│   ├── appProcessDef.h        # Definiciones comunes y valores por defecto
│   ├── Admin/                 # Tablas de configuración generadas (CAN, IO, vars, alarmas)
│   └── AppProcess/            # Pantallas, dosis, velocidad, motor, fertilizante, alarmas
├── Commons/                   # Framework reutilizable, agnóstico al producto
│   ├── Communication/         # Base CAN, gestores de mensajes/red ECU, PDU
│   ├── Dictionary/            # Diccionario de señales/variables, diagnósticos
│   ├── Processes/             # Framework de procesos y planificador
│   ├── SpecificFunctions/     # PID, filtros, teclado, buzzer, gestor de ventanas
│   ├── LowIOTypes/            # Gestor de I/O y definiciones de tipos de E/S
│   ├── Hal/ Timers/ Utils/    # HAL, timers por software, memoria flash, debug, tipos
│   └── AlarmManager/          # Motor de alarmas y tablas
└── Drivers/
    ├── LowDrivers/            # CAN, ADC, PWM, captura, IRQ GPIO, SPI, UART, RTC, WDT, IAP
    ├── IOConfig/              # Mapeo de pines, configuración PWM/frecuencia, init del sistema
    ├── lcd.c/.h               # Driver de LCD HD44780
    ├── expanderIO.c/.h        # Driver de expansor de E/S
    └── flashSpi.c/.h          # Driver de flash SPI
```

---

## Comunicación CAN

El equipo habla un protocolo **inspirado en J1939** sobre CAN clásico:

- **Identificadores de 29 bits** con prioridad, PGN y dirección de origen.
- **Address claiming** y **keep-alive** para descubrimiento y vitalidad de nodos.
- Patrón **request / response** más handshaking **ACK/NACK**.
- **Diccionario de señales** donde cada PGN/SPN se describe una sola vez y se reutiliza en las capas de CAN, I/O y GUI.
- Transporte **fast-packet** y **multi-packet** para cargas mayores a 8 bytes.
- Grupos cubiertos: info/versión de ECU, dosificación, datos de motor, sensores de presión/RPM/velocidad, alarmas, comandos de calibración, valores forzados y diagnósticos.

---

## Cómo compilar

### Requisitos

- **LPCXpresso IDE** o **MCUXpresso IDE** (basados en Eclipse).
- Librerías LPCOpen para la familia LPC175x/6x:
  - `lpc_chip_175x_6x`
  - `lpc_board_nxp_lpcxpresso_1769`
- Un depurador **J-Link / LPC-Link** y la placa LPC1769.

### Compilación

1. Importar el proyecto `ConsolaAirPlanter1769` en LPCXpresso/MCUXpresso.
2. Verificar que los proyectos de librería LPCOpen (chip y board) estén en el workspace y vinculados.
3. Seleccionar la configuración **Debug** y compilar.
4. Grabar el `.hex` / `.bin` generado con J-Link (`script.jlink`) o el programador que uses.

Los flags de configuración (diagnóstico, buffer de TX CAN, modo de test, bootloader, trazas de debug) están en `App/appConfigDef.h`.

---

## Estado y hoja de ruta

- [x] Planificador cooperativo y framework de procesos
- [x] Stack CAN estilo J1939 con address claiming y ACK/NACK
- [x] Sensado de velocidad por radar y rueda, con calibración y filtrado
- [x] Dosificación de semilla/fertilizante con realimentación de motor
- [x] Gestión de alarmas y configuración persistente
- [x] Gestor de ventanas LCD 20x4 e interfaz por menús
- [ ] Tests unitarios host para la capa `Commons/`
- [ ] Capturas de pantalla y video demo corto

---

## Autor

**Mauro Pivetta** — Firmware embebido y automatización industrial

- GitHub: [@maurop25984](https://github.com/maurop25984)
- Email: [maurofpivetta@gmail.com](mailto:maurofpivetta@gmail.com)
- **GitHub:** [maurop25984](https://github.com/maurop25984)

---

## Licencia

Copyright © LEAF Agrotonic SRL. Todos los derechos reservados.
Este repositorio se comparte con fines de **portfolio y demostración**. El firmware es propietario; contactar al autor para licenciamiento o colaboración.
