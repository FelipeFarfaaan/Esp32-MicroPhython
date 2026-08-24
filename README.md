# ESP32 + MicroPython

Ficha técnica de referencia: arquitectura del SoC, GPIO, PWM, ADC, DAC, temporizadores, manejo de núcleos y gestión de energía. Pensada como material de estudio y consulta rápida durante el desarrollo con MicroPython.

![Platform](https://img.shields.io/badge/plataforma-ESP32--WROOM--32-0A3328?style=flat-square)
![Firmware](https://img.shields.io/badge/firmware-MicroPython-F2C14E?style=flat-square&labelColor=0A3328)
![Cores](https://img.shields.io/badge/CPU-Xtensa%20LX6%20x2-86E0C8?style=flat-square&labelColor=0A3328)
![Sleep](https://img.shields.io/badge/deep--sleep-10%20µA-D2793C?style=flat-square&labelColor=0A3328)

---

## Tabla de contenido

- [1. El chip y el intérprete](#1-el-chip-y-el-intérprete)
- [2. Arquitectura interna](#2-arquitectura-interna)
- [3. Mapa de pines (GPIO)](#3-mapa-de-pines-gpio)
- [4. PWM (LEDC)](#4-pwm-ledc)
- [5. ADC](#5-adc)
- [6. DAC](#6-dac)
- [7. Temporizadores](#7-temporizadores)
- [8. Manejo de los dos núcleos](#8-manejo-de-los-dos-núcleos)
- [9. Gestión de energía](#9-gestión-de-energía)
- [10. Errores clásicos](#10-errores-clásicos)

---

## 1. El chip y el intérprete

El ESP32 es un SoC de Espressif con Wi-Fi y Bluetooth integrados. MicroPython no reemplaza el hardware: se instala como firmware completo y expone los periféricos a través de módulos como `machine` y `esp32`.

### Hoja de datos, resumen

| Característica | Valor |
|---|---|
| CPU | Xtensa LX6 32-bit ×2 · 80 / 160 / 240 MHz |
| Rendimiento | ≈600 DMIPS |
| SRAM interna | 520 KB + 16 KB RTC |
| ROM | 448 KB (bootloader + libs) |
| Flash externa | QSPI hasta 16 MB (4 MB típico) |
| Wi-Fi | 802.11 b/g/n 2.4 GHz |
| Bluetooth | v4.2 BR/EDR + BLE |
| Alimentación | 3.0 – 3.6 V · **no tolera 5 V** |
| Temperatura | −40 a +85 °C |

### MicroPython en 4 pasos

1. Descarga el firmware `ESP32_GENERIC-*.bin` de [micropython.org](https://micropython.org/download/ESP32_GENERIC/).
2. Borra y graba la flash con `esptool`.
3. Conéctate al REPL por UART0 a 115200 baudios (Thonny, `mpremote`, PuTTY).
4. El chip ejecuta `boot.py` y después `main.py` en cada arranque.

```bash
# Grabar el firmware (una sola vez)
esptool.py --chip esp32 --port COM3 erase_flash
esptool.py --chip esp32 --port COM3 --baud 460800 \
  write_flash -z 0x1000 ESP32_GENERIC-v1.24.bin

# Trabajo diario
mpremote connect COM3 fs cp main.py :main.py
mpremote connect COM3 repl
```

### Módulos que más se usan

**Hardware**
- `machine` — Pin, PWM, ADC, DAC, Timer, I2C, SPI, UART, RTC, freq, deepsleep
- `esp32` — fuentes de despertar, particiones, NVS, temperatura interna
- `neopixel`, `onewire`, `dht` — drivers listos

**Sistema**
- `network` — WLAN, AP, LAN
- `time` — sleep, ticks_ms, ticks_diff
- `gc` — collect(), mem_free() para vigilar el heap (~100 KB libres)
- `_thread`, `asyncio` — concurrencia

**Rendimiento**
- El código se compila a bytecode; usa `mpy-cross` para precompilar y ahorrar RAM.
- Los decoradores `@micropython.native` y `@micropython.viper` aceleran bucles críticos.
- Para tiempos por debajo de ~50 µs, usa C o un periférico dedicado (RMT, PCNT).

> ⚠️ **Ojo:** MicroPython es interpretado. Un `Pin.value()` toma decenas de microsegundos; no esperes generar señales de MHz por software. Para eso están LEDC, RMT y los timers hardware.

---

## 2. Arquitectura interna

Dos CPU simétricas, tres dominios de memoria, una matriz de interrupciones y una matriz GPIO que permite enrutar casi cualquier periférico a casi cualquier pin.

### Procesamiento

| Bloque | Descripción |
|---|---|
| PRO_CPU (núcleo 0) | pila Wi-Fi / BT |
| APP_CPU (núcleo 1) | aplicación de usuario |
| Coprocesador ULP | FSM ~8 MHz, vive en deep-sleep |
| Caché | I-cache y D-cache propias por núcleo |
| Interrupciones | 71 fuentes → 32 slots por núcleo |
| Buses | crossbar AHB / APB (APB a 80 MHz) |
| Reloj base | cristal 40 MHz + PLL 320/480 MHz |

### Memoria

| Región | Tamaño | Nota |
|---|---|---|
| SRAM0 | 192 KB | parte como caché de instrucciones |
| SRAM1 | 128 KB | datos + instrucciones |
| SRAM2 | 200 KB | datos |
| RTC slow | 8 KB | **sobrevive al deep-sleep** |
| RTC fast | 8 KB | código de arranque rápido / ULP |
| eFuse | 1 kbit OTP | MAC, claves, Vref del ADC |
| PSRAM | opcional, hasta 8 MB | módulos WROVER |

### Periféricos integrados

**Analógicos**
- 2 × SAR ADC de 12 bits, 18 canales
- 2 × DAC de 8 bits
- 10 × sensor táctil capacitivo
- Sensor Hall y sensor de temperatura internos
- 2 × amplificador comparador analógico

**Digitales y buses**
- 4 × SPI · 2 × I²C · 2 × I²S · 3 × UART
- Host SD/SDIO/MMC y esclavo SDIO
- TWAI (CAN 2.0) · MAC Ethernet (PHY externo)
- LEDC 16 canales PWM · MCPWM ×2 para motores
- RMT 8 canales · PCNT 8 contadores

**Seguridad**
- Aceleradores AES, SHA-2, RSA, ECC y RNG por hardware
- Secure boot y cifrado de flash
- DMA en SPI, I²S, UART, SDIO, Ethernet y criptografía

> 🔧 **Matriz GPIO:** salvo el ADC, el DAC, los táctiles y la flash SPI —atados físicamente a pines concretos—, casi cualquier periférico digital se enruta a cualquier GPIO libre. Por eso I²C en 21/22 o SPI en 18/19/23 son convenciones, no obligaciones.

---

## 3. Mapa de pines (GPIO)

34 GPIO utilizables, numerados de 0 a 39 (no existen 20, 24 ni 28–31).

| Pin | Capacidades | Notas |
|---|---|---|
| IO0 | ADC2_1 · T1 · RTC | ⚠️ strapping BOOT — pull-up interno; a GND entra en modo descarga |
| IO1 | U0TXD | ⚠️ consola REPL — ocuparlo te deja sin terminal |
| IO2 | ADC2_2 · T2 · RTC | ⚠️ strapping — LED integrado en muchas placas |
| IO3 | U0RXD | ⚠️ consola REPL |
| IO4 | ADC2_0 · T0 · RTC | libre |
| IO5 | VSPI CS | ⚠️ strapping — emite pulsos PWM al arrancar |
| IO6–IO11 | flash SPI interna | 🚫 no usar: el chip deja de arrancar |
| IO12 | ADC2_5 · T5 · RTC · MTDI | ⚠️ strapping crítico — con pull-up externo el ESP32 no arranca |
| IO13 | ADC2_4 · T4 · RTC | libre |
| IO14 | ADC2_6 · T6 · RTC | pulsos PWM al arrancar |
| IO15 | ADC2_3 · T3 · RTC · MTDO | ⚠️ strapping — a GND silencia el log de arranque |
| IO16 | U2RXD | ⚠️ ocupado por la PSRAM en módulos WROVER |
| IO17 | U2TXD | ⚠️ ocupado por la PSRAM en WROVER |
| IO18 | VSPI CLK | libre |
| IO19 | VSPI MISO | libre |
| IO21 | I²C SDA (convención) | libre |
| IO22 | I²C SCL (convención) | libre |
| IO23 | VSPI MOSI | libre |
| IO25 | DAC1 · ADC2_8 · RTC | única salida analógica real |
| IO26 | DAC2 · ADC2_9 · RTC | segunda salida analógica |
| IO27 | ADC2_7 · T7 · RTC | libre |
| IO32 | ADC1_4 · T9 · RTC | ADC1: funciona con Wi-Fi |
| IO33 | ADC1_5 · T8 · RTC | ADC1: funciona con Wi-Fi |
| IO34 | ADC1_6 · RTC | ⚠️ solo entrada, sin pull interno |
| IO35 | ADC1_7 · RTC | ⚠️ solo entrada, sin pull interno |
| IO36 | ADC1_0 · SENSOR_VP | ⚠️ solo entrada |
| IO39 | ADC1_3 · SENSOR_VN | ⚠️ solo entrada |

### Límites eléctricos

| Parámetro | Valor |
|---|---|
| Nivel alto de entrada | V<sub>IH</sub> ≥ 0.75 · VDD |
| Nivel bajo de entrada | V<sub>IL</sub> ≤ 0.25 · VDD |
| Corriente por pin | 20 mA recomendada · 40 mA máx. |
| Fuerza de salida | seleccionable 5 / 10 / 20 / 40 mA |
| Pull-up / pull-down | ≈45 kΩ internos (no en 34–39) |
| Tolerancia 5 V | ninguna — usa divisor o level shifter |

### GPIO desde MicroPython

```python
from machine import Pin
import micropython
micropython.alloc_emergency_exception_buf(100)

led = Pin(2, Pin.OUT)
led.value(1); led.off(); led.on()

boton = Pin(15, Pin.IN, Pin.PULL_UP)

def flanco(p):          # corre como ISR
    micropython.schedule(reporta, p)

boton.irq(trigger=Pin.IRQ_FALLING, handler=flanco)

# Más corriente de salida (drive 0..3 = 5..40 mA)
Pin(25, Pin.OUT, drive=Pin.DRIVE_3)
```

> 💡 **Regla de oro del cableado:** si tu circuito no necesita nada especial, empieza por 4, 13, 14, 18, 19, 21, 22, 23, 25, 26, 27, 32 y 33. Deja 0, 2, 5, 12 y 15 para el final y nunca toques 6–11.

---

## 4. PWM (LEDC)

El periférico LEDC genera la señal por hardware: una vez configurado, el CPU queda libre y la señal no se ve afectada por el intérprete.

### LEDC en cifras

| Parámetro | Valor |
|---|---|
| Canales | 16 = 8 alta velocidad + 8 baja |
| Temporizadores | 4 por grupo (canales los comparten) |
| Resolución | 1 a 20 bits |
| Reloj fuente | APB 80 MHz · REF_TICK 1 MHz · RTC 8 MHz |
| Frecuencia | &lt;1 Hz hasta 40 MHz |
| Extra | fade por hardware; el grupo lento sigue vivo en light-sleep |

La resolución y la frecuencia comparten el mismo reloj:

```
bits ≤ log₂(80 MHz / f_PWM)
```

1 kHz → 16 bits · 10 kHz → 13 bits · 78 kHz → 10 bits · 312 kHz → 8 bits

### PWM desde MicroPython

```python
from machine import Pin, PWM

# LED con atenuación suave
led = PWM(Pin(2), freq=1000)
led.duty_u16(32768)      # 50 % — escala 0..65535
led.duty(512)            # API vieja, 10 bits: 0..1023

# Servo SG90: 50 Hz, pulso de 1 a 2 ms
servo = PWM(Pin(13), freq=50)
servo.duty_u16(3277)     # 1.0 ms →   0°
servo.duty_u16(4915)     # 1.5 ms →  90°
servo.duty_u16(6554)     # 2.0 ms → 180°

# Ancho de pulso explícito
PWM(Pin(14), freq=20000).duty_ns(25000)

led.deinit()             # libera el canal
```

### Cómo elegir la frecuencia

| Aplicación | Frecuencia típica | Por qué |
|---|---|---|
| LED / iluminación | 500 Hz – 5 kHz | Por encima del parpadeo visible; 1 kHz es buen punto de partida |
| Servo de posición | 50 Hz | Estándar RC: pulso de 1–2 ms en un periodo de 20 ms |
| Motor DC con puente H | 15 – 25 kHz | Fuera del rango audible y manejable por el MOSFET |
| Calefactor / resistencia | 1 – 100 Hz | La inercia térmica filtra sola; menos pérdidas de conmutación |
| Salida analógica filtrada | &gt; 50 kHz | Deja el rizado lejos de la banda útil tras el filtro RC |

> 🔧 **Para potencia en serio:** el ESP32 también trae MCPWM (2 unidades, 3 pares complementarios cada una) con tiempo muerto configurable, entradas de falla y captura — lo que necesitas para un puente completo o un BLDC. No está expuesto en MicroPython estándar: se llega a él desde ESP-IDF o con un módulo en C.

---

## 5. ADC

Dos convertidores SAR de 12 bits. Cómodos, pero no son de instrumentación: tienen no linealidad apreciable y una referencia que varía de chip a chip.

### Los dos convertidores

| Parámetro | Valor |
|---|---|
| Resolución | 12 bits → 0 … 4095 |
| ADC1 — 8 canales | GPIO 32–39 |
| ADC2 — 10 canales | GPIO 0, 2, 4, 12–15, 25, 26, 27 |
| Muestreo | hasta ~200 kSPS (DMA por I²S) |
| Impedancia de fuente | &lt; 10 kΩ recomendada |
| V<sub>ref</sub> interna | 1100 mV nominal (1000–1200 mV real) |

> ⚠️ **ADC2 y Wi-Fi no conviven.** El driver de radio se apropia del ADC2; sus lecturas fallan mientras la Wi-Fi está activa. Si tu proyecto se conecta a la red, cablea todos los sensores analógicos a **ADC1 (GPIO 32–39)**.

### Atenuación y rango útil

| Atenuación | Rango recomendado |
|---|---|
| ATTN_0DB | 100 – 950 mV |
| ATTN_2_5DB | 100 – 1250 mV |
| ATTN_6DB | 150 – 1750 mV |
| ATTN_11DB | 150 – 2450 mV (satura antes de 3.3 V) |

```python
from machine import ADC, Pin

sensor = ADC(Pin(34))
sensor.atten(ADC.ATTN_11DB)   # rango amplio
sensor.width(ADC.WIDTH_12BIT) # 0..4095

crudo = sensor.read()         # cuentas
esc   = sensor.read_u16()     # 0..65535
uv    = sensor.read_uv()      # µV ya calibrados por eFuse

# Promediado: baja el ruido en √N
def leer(n=32):
    return sum(sensor.read() for _ in range(n)) // n
```

> 🔬 **Cuando necesites exactitud:** ni el promediado arregla la no linealidad del SAR. Para una celda de carga o una Pt100, acondiciona la señal y usa un ADC externo — un HX711 (24 bits, puente completo) o un ADS1115 (16 bits, I²C, PGA) — y deja el ADC interno para lecturas indicativas: batería, potenciómetros, LDR.

---

## 6. DAC

Dos salidas analógicas verdaderas de 8 bits, fijas en GPIO25 y GPIO26.

### Características

| Parámetro | Valor |
|---|---|
| Canales | DAC1 = GPIO25 · DAC2 = GPIO26 |
| Resolución | 8 bits → 256 niveles |
| Referencia | VDD3P3_RTC ≈ 3.3 V |
| Escalón (LSB) | ≈ 12.9 mV |
| Corriente de salida | muy baja — usa un seguidor con op-amp |
| Modos extra | generador de coseno por hardware · DMA para audio |

> ℹ️ **Nota de familia:** el DAC existe solo en el ESP32 original. El ESP32-S3, C3, C6 y H2 lo eliminaron; allí se sustituye por PWM más filtro RC o por un DAC externo como el MCP4725.

### DAC desde MicroPython

```python
from machine import DAC, Pin
import math, time

salida = DAC(Pin(25))
salida.write(128)        # ≈1.65 V

# Convertir voltios a cuentas
def volt(v):
    return min(255, max(0, round(v * 255 / 3.3)))

salida.write(volt(2.5))

# Seno por tabla precalculada
tabla = [int(127 + 127*math.sin(2*math.pi*i/64))
         for i in range(64)]
while True:
    for v in tabla:
        salida.write(v)
```

Por software apenas se alcanzan unos pocos kHz de señal. Para audio o formas de onda rápidas hay que usar DAC + DMA desde el driver I²S.

---

## 7. Temporizadores

Cuatro temporizadores de 64 bits reparten el tiempo del sistema, más los watchdog que reinician el chip cuando el firmware se cuelga.

### Propósito general

| Parámetro | Valor |
|---|---|
| Cantidad | 4 (2 grupos × 2) |
| Ancho | 64 bits |
| Preescalador | 16 bits (÷2 … ÷65536) |
| Fuente | APB 80 MHz |
| Resolución | hasta 12.5 ns |
| Modos | ascendente/descendente, autorecarga, alarma, captura |

### Watchdog

- MWDT ×2, uno por grupo de temporizadores.
- RTC WDT, sobrevive incluso al reinicio del sistema.
- Task WDT e Interrupt WDT vigilan las tareas de FreeRTOS.
- Si un bucle largo dispara el reinicio, cede el control con `time.sleep_ms(0)`.

### Contadores dedicados

- **RMT** — 8 canales que emiten y capturan trenes de pulsos con precisión de ns (IR, WS2812).
- **PCNT** — 8 unidades contadoras: encoder en cuadratura, caudalímetro, tacómetro, sin cargar el CPU.
- **esp_timer** — temporizador de alta resolución de 64 bits para el software.

### Temporizadores en MicroPython

```python
from machine import Timer, Pin

led = Pin(2, Pin.OUT)

def parpadea(t):
    led.value(not led.value())

# ids 0..3 = temporizadores hardware
tim = Timer(0)
tim.init(mode=Timer.PERIODIC, period=500,
         callback=parpadea)

# Un solo disparo a los 3 s
Timer(1).init(mode=Timer.ONE_SHOT, period=3000,
              callback=lambda t: print("listo"))

tim.deinit()
```

```python
import time
from machine import time_pulse_us

# Medir sin bloquear (resistente al desbordamiento)
t0 = time.ticks_ms()
if time.ticks_diff(time.ticks_ms(), t0) > 1000:
    print("pasó un segundo")

# Eco del HC-SR04: ancho del pulso en µs
us = time_pulse_us(Pin(5, Pin.IN), 1, 30000)
distancia_cm = us / 58
```

> ⚠️ **El callback es una interrupción.** No asignes memoria dentro (nada de listas nuevas, formateo de cadenas ni `print` largos): levanta una bandera o usa `micropython.schedule()` y haz el trabajo pesado en el bucle principal.

---

## 8. Manejo de los dos núcleos

Arquitectura simétrica con memoria compartida sobre FreeRTOS.

### Reparto por defecto

| Bloque | Rol |
|---|---|
| Núcleo 0 · PRO_CPU | pila Wi-Fi, Bluetooth, TCP/IP |
| Núcleo 1 · APP_CPU | tu aplicación |
| Planificador | FreeRTOS SMP, un scheduler por núcleo |
| Memoria | compartida; hace falta mutex o cola |
| ULP | tercer procesador, activo en deep-sleep |

En ESP-IDF se fija una tarea a un núcleo con `xTaskCreatePinnedToCore(...)` y se consigue paralelismo real.

### Qué pasa realmente en MicroPython

- El intérprete corre como **una tarea de FreeRTOS fijada al núcleo 1**; la radio se queda en el núcleo 0.
- `_thread` **no reparte carga entre núcleos**: los hilos nacen en el mismo núcleo y comparten un GIL, así que dan concurrencia, no paralelismo.
- Para exprimir los dos núcleos de verdad hay que escribir un módulo en C sobre ESP-IDF.
- Para casi todo lo demás, `asyncio` es más simple, más predecible y gasta menos RAM que los hilos.

### Hilos con `_thread`

```python
import _thread, time

candado = _thread.allocate_lock()
cuenta = 0

def sensor():
    global cuenta
    while True:
        with candado:
            cuenta += 1
        time.sleep_ms(200)

_thread.stack_size(8192)
_thread.start_new_thread(sensor, ())
```

### Concurrencia con `asyncio` (recomendado)

```python
import asyncio
from machine import Pin

async def latido():
    led = Pin(2, Pin.OUT)
    while True:
        led.value(not led.value())
        await asyncio.sleep_ms(500)

async def muestrea(adc):
    while True:
        print(adc.read())
        await asyncio.sleep(1)

async def main():
    asyncio.create_task(latido())
    await muestrea(adc)

asyncio.run(main())
```

---

## 9. Gestión de energía

Cinco modos que van de 240 mA a 5 µA. La diferencia entre un nodo que dura un día y otro que dura meses casi nunca está en la batería: está en cuánto tiempo pasa el chip despierto.

| Modo | Consumo | Detalle |
|---|---|---|
| **Activo** · Wi-Fi transmitiendo | 190 – 240 mA | Todo encendido · recepción 95–100 mA · BLE TX ≈130 mA · batería 2000 mAh ≈ 8 h |
| **Modem-sleep** · radio apagada | 20 – 68 mA | CPU activa, RF dormida entre balizas DTIM · 80 MHz: 20–31 mA · 240 MHz: 30–68 mA |
| **Light-sleep** · reloj detenido | 0.8 mA | RAM y registros se conservan: al despertar el programa continúa donde iba · 2000 mAh ≈ 104 días |
| **Deep-sleep** · solo dominio RTC | 10 µA | CPU y RAM apagadas · con el ULP vigilando sensores sube a ≈150 µA · al despertar reinicia y ejecuta `boot.py` |
| **Hibernación** | 5 µA | Solo el temporizador RTC y un GPIO RTC siguen vivos; la memoria RTC lenta se apaga |
| **Apagado** · CHIP_PU a GND | ≈1 µA | Solo se reactiva por hardware externo |

*(Entre el primer modo y el último hay un factor de 240 000.)*

### Qué sobrevive a cada modo

| Modo | RAM | Al despertar |
|---|---|---|
| Modem-sleep | íntegra | sigue ejecutando |
| Light-sleep | íntegra | continúa en la línea siguiente |
| Deep-sleep | solo RTC 8 KB | reinicio completo |
| Hibernación | nada | reinicio completo |

### Fuentes de despertar

- **Timer RTC** — el más usado, cualquier intervalo.
- **ext0** — un pin RTC por nivel.
- **ext1** — varios pines RTC (todos bajos o alguno alto).
- **Táctil** — cualquiera de los 10 sensores.
- **ULP** — despierta el sistema solo si la medida cruza un umbral.
- **UART / GPIO** — disponibles además en light-sleep.

### Energía desde MicroPython

```python
import machine, esp32, network
from machine import Pin, RTC, deepsleep

# ¿Vengo de dormir?
if machine.reset_cause() == machine.DEEPSLEEP_RESET:
    print("desperté del deep-sleep")

# 2 KB que sobreviven al reinicio
rtc = RTC()
rtc.memory(b"n=42")
print(rtc.memory())

# Apagar la radio ahorra decenas de mA
wlan = network.WLAN(network.STA_IF)
wlan.active(False)

# Bajar el reloj: menos MHz, menos corriente
machine.freq(80_000_000)   # 80 / 160 / 240 MHz

# Despertar por pin además del temporizador
esp32.wake_on_ext0(pin=Pin(33),
                   level=esp32.WAKEUP_ALL_LOW)

machine.lightsleep(2000)  # vuelve aquí mismo
machine.deepsleep(600_000) # 10 min y reinicia
```

> 🔋 **Presupuesto de energía, ejemplo real.** Nodo que mide y publica cada 10 minutos: 3 s despierto a 120 mA (arranque + conexión Wi-Fi + envío) y el resto en deep-sleep a 10 µA.
>
> `Q_hora = 6 × 3 s × 120 mA / 3600 + 0.01 mA ≈ 0.61 mAh` → una LiPo de 2000 mAh aguanta ≈ **3300 h ≈ 4.5 meses**.
>
> Si ese mismo nodo se quedara despierto en modem-sleep a 30 mA duraría **66 horas**. El tiempo de conexión Wi-Fi es casi siempre el consumo dominante: guarda la IP y el canal en memoria RTC para reconectar en menos de un segundo.

---

## 10. Errores clásicos

### Al conectar

- Si no arranca, revisa que **GPIO12** no tenga pull-up externo.
- El puerto USB de un PC no siempre da los picos de 500 mA del Wi-Fi: reinicios aleatorios = fuente insuficiente.
- Pon un condensador de 100 µF cerca del módulo si transmite por radio.
- Ningún pin tolera 5 V, ni siquiera un instante.

### Al programar

- Sensores analógicos + Wi-Fi → siempre en **ADC1**.
- Un bucle sin `sleep` dispara el watchdog.
- Vigila el heap con `gc.mem_free()`: hay ~100 KB, no megas.
- Precompila con `mpy-cross` las librerías grandes.

### Al medir

- Comparte siempre la tierra con lo que midas.
- El ADC interno sirve para tendencias, no para metrología.
- La salida del DAC necesita un seguidor antes de cargarla.
- Antes de acusar al firmware, mira la señal en el osciloscopio.

---

**Referencia:** ESP32-D0WDQ6 / WROOM-32 · MicroPython v1.2x · datos de la hoja técnica de Espressif.
