# Template Nucleo

Plantilla base para arrancar proyectos con la placa **NUCLEO-F446RE** (MCU **STM32F446RET6**, Cortex-M4F) usando **STM32CubeIDE** y la librería **HAL** de ST.

La idea es tener un proyecto limpio, que ya compila y que trae **la HAL completa** del STM32F4. Así podés copiarlo y escribir y organizar todo el código a mano, sin depender de herramientas de generación de código.

## Características

| Parámetro              | Valor                                            |
|------------------------|--------------------------------------------------|
| Placa                  | NUCLEO-F446RE                                    |
| Microcontrolador       | STM32F446RET6 (LQFP64, 512 KB Flash, 128 KB RAM) |
| Firmware package       | STM32Cube FW_F4 V1.28.3 (HAL + LL completas)     |
| Toolchain              | GCC (STM32CubeIDE)                               |
| FPU                    | `fpv4-sp-d16`, float ABI `hard`                  |
| Optimización           | `-Os`                                            |
| Heap / Stack           | `0x200` / `0x400`                                |

### Reloj

- Fuente: **HSI** (16 MHz interno) → **PLL**
- PLLM = 16, PLLN = 336, PLLP = 4
- **SYSCLK / HCLK = 84 MHz**
- APB1 = 42 MHz, APB2 = 84 MHz
- Flash latency: 2 wait states

La configuración está en `SystemClock_Config()` dentro de `Core/Src/main.c`.

### Pines configurados

| Pin  | Etiqueta   | Función                                   |
|------|------------|-------------------------------------------|
| PA2  | `USART_TX` | USART2 TX (Virtual COM Port del ST-LINK)  |
| PA3  | `USART_RX` | USART2 RX (Virtual COM Port del ST-LINK)  |
| PA13 | `TMS`      | SWDIO (depuración)                        |
| PA14 | `TCK`      | SWCLK (depuración)                        |
| PB3  | `SWO`      | Serial Wire Output                        |

> PA2/PA3 están configurados en función alternativa (AF7) pero el periférico USART2 **no está inicializado**.

## Estructura del proyecto

```
Template_F446RE/
├── Core/
│   ├── Inc/            # Headers (main.h, gpio.h, stm32f4xx_hal_conf.h, IRQs)
│   ├── Src/            # Código fuente (main.c, gpio.c, IRQs, syscalls...)
│   └── Startup/        # Código de arranque en ensamblador
├── Drivers/
│   ├── CMSIS/                  # CMSIS de Arm + definiciones del dispositivo
│   └── STM32F4xx_HAL_Driver/   # HAL y LL completas de ST
├── STM32F446RETX_FLASH.ld      # Linker script (ejecución desde Flash)
└── STM32F446RETX_RAM.ld        # Linker script (ejecución desde RAM)
```

## Requisitos

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) (incluye el compilador GCC y el debugger)
- Placa NUCLEO-F446RE y cable USB Mini-B

## Cómo usarlo

1. Cloná el repositorio:
   ```bash
   git clone <url-del-repo>
   ```
2. En STM32CubeIDE: **File → Import → General → Existing Projects into Workspace** y seleccioná la carpeta `Template_F446RE`.
3. Compilá con **Project → Build Project** (`Ctrl+B`).
4. Conectá la placa por USB y ejecutá con **Run → Debug** (`F11`).

### Crear un proyecto nuevo a partir de la plantilla

1. Copiá la carpeta `Template_F446RE` y renombrala.
2. Importala en STM32CubeIDE como se indica arriba.
3. Si querés, renombrá el proyecto desde el IDE (clic derecho → **Rename**).

### Habilitar módulos de la HAL

Todos los drivers de la HAL ya están en `Drivers/`, pero por defecto solo se compilan los módulos básicos (GPIO, EXTI, DMA, RCC, FLASH, PWR, CORTEX). Para usar otro periférico:

1. Abrí `Core/Inc/stm32f4xx_hal_conf.h`.
2. Descomentá el `#define` del módulo que necesites, por ejemplo:
   ```c
   #define HAL_UART_MODULE_ENABLED
   #define HAL_TIM_MODULE_ENABLED
   ```
3. Escribí la inicialización del periférico (por ejemplo en un `usart.c` / `usart.h` propio dentro de `Core/`) y las funciones `HAL_xxx_MspInit()` en `stm32f4xx_hal_msp.c`.
4. Si el periférico usa interrupciones, agregá el handler correspondiente en `stm32f4xx_it.c`.

## Licencia

El código de este repositorio se distribuye bajo la licencia **MIT** — ver [LICENSE](LICENSE).

Los drivers incluidos en `Drivers/` pertenecen a STMicroelectronics y Arm y mantienen sus propias licencias (BSD-3-Clause y Apache 2.0 respectivamente).
