# STM32F103C8T6 GPIO workshop classification

These workshops use the **STM32F103C8T6** (medium-density, LQFP48) and **STM32 HAL** conventions. Follow the [progressive course map](../README.md): begin with PA4–PA6 output, then PB9 input/polling, then EXTI, and only then peripheral pin routing. Verify the board schematic before wiring: Blue Pill clones can differ.

## How to use these workshops

Each workshop follows a **CubeMX → generate code → add user code → build → flash → debug** sequence. Work through them in order:

1. [GPIO 001](workshop_gpio_001.ipynb) creates a fresh CubeMX project, configures PA4 as a push-pull output, and PB9 as a pulled-up input.
2. [GPIO 002](workshop_gpio_002.ipynb) keeps the same hardware setup and adds EXTI9.
3. [GPIO 003](workshop_gpio_003.ipynb) hands PA0 to TIM2_CH1 and explains AFIO remapping and pin conflicts.

If you already have a working repository project, use the [existing project anchors](#existing-project-anchors) as code-review material. The step-by-step sections create a clean CubeMX project so you can see what CubeMX generates.

## Common CubeMX / STM32CubeIDE setup

### Hardware and debug connection

- STM32F103C8T6 Blue Pill or equivalent board, plus a compatible ST-Link/debug probe.
- SWD wiring: `SWDIO → PA13`, `SWCLK → PA14`, `GND → GND`. Connect `3.3 V` only if the board is not already powered and the probe is intended to supply it.
- Keep `BOOT0 = 0` for normal flash boot; check the board's `BOOT1`/PB2 strap if changing boot configuration.
- For the first workshop, use an external LED in series with a 330 Ω resistor and one normally-open pushbutton.

> On many Blue Pill boards the onboard LED is on **PC13** and is **active-low**. Do not assume that PA4 has the same polarity. Use an external LED on PA4 for the first exercise unless your board schematic confirms otherwise.

### Student test schematic

![Proteus ISIS-style GPIO workshop test wiring](gpio_test_wiring.svg)

The schematic separates the GPIO 001/002 button-and-LED setup from the GPIO 003 PWM test. Grounds are common; configure PB9's internal pull-up in CubeMX. Check the Blue Pill header labels and board power arrangement before wiring.

### Create the project

1. Open **STM32CubeIDE**.
2. Select `File → New → STM32 Project`.
3. In the MCU selector, search for `STM32F103C8Tx` and select it.
4. Name the project, for example `GPIO_001_PA4_PB9`.
5. Click `Finish`. CubeMX opens in the **Pinout & Configuration** perspective.

### System Core settings

In `Pinout & Configuration → System Core`:

- **SYS**
  - `Debug`: `Serial Wire` to keep SWD available. If disabled, you may need to connect under reset to recover the board.
  - `Timebase Source`: `SysTick`.
- **RCC**
  - `High Speed Clock (HSE)`: `Crystal/Ceramic Resonator` when the board has an external crystal.
  - `Low Speed Clock (LSE)`: disable unless the board has a 32.768 kHz crystal.

These settings assume the common Blue Pill 8 MHz HSE crystal. Check the actual board before relying on that frequency.

### Clock configuration

Open the **Clock Configuration** tab. For a typical board with an 8 MHz crystal:

| Setting | Value |
|---|---:|
| HSE | 8 MHz |
| PLL source | HSE |
| PLL multiplier | ×9 |
| SYSCLK | 72 MHz |
| HCLK | 72 MHz |
| APB1 prescaler | `/2` → 36 MHz |
| APB2 prescaler | `/1` → 72 MHz |

CubeMX calculates flash latency automatically. Verify that `SYSCLK` and `HCLK` show **72 MHz** before generating code. Clone boards may use a different crystal; check its marking and the schematic.

### Pin configuration rules

- Use **User Labels** such as `LED_PA4` and `BUTTON_PB9`. CubeMX then generates macros such as `LED_PA4_GPIO_Port` and `LED_PA4_Pin`.
- Configure the **GPIO output level** before generation. For an active-high LED, set the initial level to `Low` so it starts off; use the opposite level for an active-low circuit.
- On STM32F1, a pin cannot simultaneously serve as an ordinary GPIO and a peripheral alternate function. Resolve CubeMX pin conflicts before generating code.
- Add application code only inside `USER CODE BEGIN` / `USER CODE END` sections. CubeMX preserves these regions when regenerating code.

### Project Manager and code generation

In **Project Manager**:

- Choose `Project → Settings → Toolchain/IDE → STM32CubeIDE` when using standalone CubeMX.
- Under **Code Generator**, optionally enable `Generate peripheral initialization as a pair of .c/.h files per peripheral` for separate files such as `gpio.c` and `tim.c`.
- Enable `Keep User Code when re-generating`.
- Click **Generate Code**. In STM32CubeIDE, confirm the project builds before adding application code.

### Build, flash, and debug

- Build with `Project → Build All` or `Ctrl+B`.
- Flash/run with `Run → Run` or `Ctrl+F11`, and select the ST-Link probe when prompted.
- Debug with `Run → Debug` or `F11`.
- Use breakpoints, **Live Expressions**, or the **SFRs** view to inspect `GPIOA->ODR`, `GPIOB->IDR`, and peripheral registers.

If the board is not detected:

1. Verify SWDIO, SWCLK, and ground wiring.
2. Verify `SYS → Debug = Serial Wire`.
3. Verify `BOOT0 = 0`.
4. Try **Connect under reset** in the debug configuration.
5. Use STM32CubeProgrammer to confirm that the ST-Link can see the target.

## GPIO feature classification

| Class | CubeMX starting point | Variants | Main choice / use |
|---|---|---|---|
| Digital input | `GPIO_Input` | Floating, pull-up, pull-down | Idle state and whether an external resistor is present |
| Digital output | `GPIO_Output` | Push-pull, open-drain | Drive both logic levels or sink current/release the line |
| Output speed | GPIO output speed | Low, medium, high | Slew rate / EMI; not the CPU clock or a software toggle rate |
| Input reaction | `GPIO_Input` polling or `GPIO_EXTIx` | Polling, EXTI interrupt | Simple/slow state check or asynchronous edge notification |
| Edge selection | `GPIO_EXTIx` mode | Rising, falling, both | Select which transition triggers EXTI |
| Alternate function | Peripheral pin such as `TIM2_CH1` | Timer, UART, SPI, I2C, etc. | Peripheral owns the pin; default mapping or AFIO remap |
| Analog mode | `ADCx_INy` | Analog input | Disable digital input path for ADC use |

On STM32F1, GPIO mode encoding differs from newer STM32 families. HAL `GPIO_MODE_AF_PP` / `GPIO_MODE_AF_OD` configures alternate-function outputs; the peripheral pin mapping is selected by F1 AFIO mapping/remap options. A pin cannot simultaneously serve unrelated GPIO and peripheral functions.

## Workshop sequence

1. [**GPIO 001 — Digital Output and Input**](workshop_gpio_001.ipynb) — PA4 output, PB9 input bias, and push-pull/open-drain.
2. [**GPIO 002 — Polling and EXTI**](workshop_gpio_002.ipynb) — PB9 polling, EXTI9 edge selection, and debounce.
3. [**GPIO 003 — Alternate Functions**](workshop_gpio_003.ipynb) — TIM2 alternate function, AFIO remap, and pin conflicts.

## Existing project anchors

- [`STM32F103C8T6_leds_rgb_ex1`](../../stm32f103x8/STM32F103C8T6_leds_rgb_ex1/) is the first output exercise (PA4–PA6 and PC13). It toggles GPIO; it is not a PWM example.
- [`STM32F103C8T6_PUSH_BUTTON`](../../stm32f103x8/STM32F103C8T6_PUSH_BUTTON/) is the polling input exercise. PB9 has no internal pull configured; use a verified external bias or enable a pull-up and wire the button to ground.
- [`STM32F103C8T6_Interrupt_push_buuton`](../../stm32f103x8/STM32F103C8T6_Interrupt_push_buuton/) is a code-review bridge to EXTI9. Its callback toggles LEDs directly, has no debounce, and should not be copied as the recommended ISR pattern.

## Board and electrical notes

- GPIO is 3.3 V logic. Do not apply 5 V unless the exact pin's datasheet characteristics permit it.
- Floating input pins have no defined logic level. Use a pull resistor or an external driver.
- Open-drain requires a pull-up to the intended logic voltage; never configure a push-pull output onto a shared wired-AND bus.
- Configure the output latch before changing a pin to output to avoid an unintended startup pulse.
- PC13 is the onboard LED pin on many Blue Pill boards, but its LED is commonly active-low and the board circuitry limits its drive. Confirm the exact board; use an external transistor for loads.
- On the F103, a given EXTI line number selects one GPIO port at a time. For example, only one of PA0/PB0/PC0 can map to EXTI0.

## Workshop completion checklist

- Project builds with zero errors.
- PA4 output toggles at the expected rate.
- PB9 input reads a stable level in both states.
- EXTI callback fires on the selected edge and does minimal work.
- PWM frequency and duty cycle are verified at PA0.
- No pin is configured for two functions at once.
- User code is only inside `USER CODE` sections.
