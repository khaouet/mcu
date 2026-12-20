# STM32F103C8T6 PWM workshops

PWM is a timer output-compare mode. The STM32F103C8T6 has PWM-capable channels on TIM1–TIM4. TIM1 provides advanced-control features; TIM2–TIM4 provide general-purpose PWM. PWM resolution and frequency are bounded by the 16-bit timer counter and timer clock.

## Student test schematic

Use the panel for the active project: single-channel PWM, the common-anode RGB test, or the logic-only TIM1/DMA exercise. Share ground with every probe and preserve the individual RGB current-limiting resistors.

![KiCad-style PWM workshop test schematic](pwm_test_schematic.svg)

## How to use these workshops

Each workshop follows a CubeMX → generate code → add user code → build → flash → debug sequence. Complete them in order:

1. [PWM 001 — Single-channel PWM](workshop_pwm_001.ipynb): edge-aligned PWM, frequency/duty calculation, and polarity.
2. [PWM 002 — Multi-channel PWM](workshop_pwm_002.ipynb): shared periods, runtime duty updates, and preload.
3. [PWM 003 — Advanced PWM and DMA](workshop_pwm_003.ipynb): repository TIM1 update-DMA example, center alignment, and complementary-output safety.

If you already have a working repository project, use the existing-project anchors below as code-review material. The step-by-step sections create clean CubeMX projects so you can inspect generated configuration.

## Common CubeMX / STM32CubeIDE setup

### Hardware and debug connection

- STM32F103C8T6 Blue Pill or equivalent board.
- ST-Link/V2 or onboard ST-Link.
- SWD wiring: SWDIO → PA13, SWCLK → PA14, GND → GND. Connect 3.3 V only if the board is not already powered.
- BOOT0 = 0 and BOOT1 = 0 for normal flash boot.
- Recommended measurement: an oscilloscope or logic analyzer on the PWM pin. LED brightness is qualitative; measure frequency and duty when the values matter.
- Complementary-output work requires a low-voltage, current-limited gate-driver setup. Never connect TIM1 outputs directly to a motor or high-current bridge.

### Create the project and system settings

1. In STM32CubeIDE, select **File → New → STM32 Project**.
2. Search for and select `STM32F103C8Tx`; name the project and click **Finish**.
3. Set `SYS → Debug` to `Serial Wire` and `SYS → Timebase Source` to `SysTick`.
4. Set `RCC → HSE` to `Crystal/Ceramic Resonator` if the board uses an external crystal. Disable LSE unless the board has a 32.768 kHz crystal.
5. For a typical 8 MHz HSE board, configure PLL ×9, SYSCLK 72 MHz, HCLK 72 MHz, APB1 /2 (36 MHz), and APB2 /1 (72 MHz). Verify the clock tree before generating code.

### Timer clock derivation

| Timer | Bus | APB prescaler | PCLK | Timer clock |
|---|---|---:|---:|---:|
| TIM1 | APB2 | /1 | 72 MHz | 72 MHz |
| TIM2–TIM4 | APB1 | /2 | 36 MHz | 72 MHz (×2 rule) |

On STM32F1, when the APB prescaler is not 1, the timer clock is twice the APB clock. PWM calculations use the timer clock, not HCLK or PCLK by assumption.

### CubeMX PWM parameter rules

- PSC and ARR are register values. The division factors are `(PSC + 1)` and `(ARR + 1)`.
- Edge-aligned up-counting frequency: `f_PWM = f_TIM / ((PSC + 1) × (ARR + 1))`.
- For PWM mode 1, active-high, duty is approximately `CCR / (ARR + 1)`. To reach 100% duty with `ARR = 999`, `CCR = 1000` is representable; at the 16-bit maximum ARR, not every compare endpoint is representable.
- Enable auto-reload preload (ARPE) so ARR changes take effect at an update event. Enable output-compare preload (OCxPE) so CCR writes take effect at an update event; verify the generated configuration.
- Assign the pin to `TIMx_CHy`, not `GPIO_Output`. Resolve pin conflicts before code generation.
- For TIM1 main channels, `HAL_TIM_PWM_Start()` enables a main output. Complementary outputs also require `HAL_TIMEx_PWMN_Start()`. Verify advanced-timer MOE, idle, break, and polarity configuration.

### Generate, build, flash, and debug

1. In **Project Manager → Code Generator**, enable peripheral initialization as separate `.c/.h` files if desired and enable **Keep User Code when re-generating**.
2. Generate code and build before adding application logic.
3. Flash with the ST-Link; use breakpoints, Live Expressions, or SFR views for `TIMx->CNT`, `ARR`, `CCRx`, `CCMRx`, and `CCER`.
4. Measure the PWM pin with an oscilloscope while the MCU runs freely. A breakpoint stops the counter and disturbs the waveform.
5. If the board is not detected, check SWDIO/SWCLK/GND, Serial Wire debug, BOOT0, and try **Connect under reset**.

## PWM feature classification

| Axis | Variants | Use / trade-off |
|---|---|---|
| Alignment | Edge-aligned up-counting; center-aligned up/down | Simpler timing vs. symmetric switching and doubled count traversal |
| Output compare | PWM mode 1 / PWM mode 2 | Select active portion of the counter cycle |
| Polarity | Active-high / active-low | Match LED, driver, servo, or load polarity |
| Channel arrangement | One or multiple channels on one timer | Shared period/frequency; independent compare duty per channel |
| Timer class | TIM2–TIM4; advanced TIM1 | TIM1 supports complementary outputs, dead time, and break |
| Update method | Fixed CCR, CPU update, preload/shadow update, DMA | Static duty or smoothly sequenced waveform |
| Application | LED dimming, servo command, tone, motor control | Select frequency, pulse range, driver, and safety requirements |

## Existing project anchors

- [`STM32F103C8T6_TIM_PWM_Output`](../../stm32f103x8/STM32F103C8T6_TIM_PWM_Output/) uses TIM2 CH1–CH3 on PA0–PA2 with PSC=139 and ARR=255, giving about 2.009 kHz for a 72 MHz timer clock. The three channels share that frequency and receive separate compare values.
- [`STM32F103C8T6_leds_rgb_ex1`](../../stm32f103x8/STM32F103C8T6_leds_rgb_ex1/) is a contrast: it toggles three GPIO outputs and does not produce variable-duty PWM.
- [`STM32F103C8T6_Basic_Timer_IT`](../../stm32f103x8/STM32F103C8T6_Basic_Timer_IT/) uses TIM1_CH4 on PA11 with a 10 kHz edge-aligned carrier and an update-triggered DMA CCR sequence. It uses active-low polarity. CH4 has no complementary CH4N output; break is disabled and dead time is zero. It is not a safe power-stage example.

The later center-aligned and complementary-output material is an extension beyond these existing projects. Verify timer mode and pin routing in CubeMX before wiring.

## Pin mapping reminders (default mapping)

| Timer channel | Default pin |
|---|---|
| TIM1_CH1..CH4 | PA8..PA11 |
| TIM1_CH1N..CH3N | PB13..PB15 |
| TIM2_CH1..CH4 | PA0..PA3 |
| TIM3_CH1..CH4 | PA6, PA7, PB0, PB1 |
| TIM4_CH1..CH4 | PB6..PB9 |

AFIO remapping can change mappings and may consume pins used by SWD/JTAG or other peripherals. Check the exact CubeMX route and board schematic.

## Verification checklist

- Frequency matches the formula using the derived timer clock.
- Duty and polarity match the external circuit.
- No pin is claimed by two functions.
- Preload bits are set when ARR or CCR changes at runtime.
- Complementary outputs do not overlap; measure dead time with a scope.
- Break input drives outputs to a verified safe state before any power stage is connected.
- User code remains inside `USER CODE` sections.
