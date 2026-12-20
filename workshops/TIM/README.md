# STM32F103C8T6 TIM workshop classification

Timer examples target the STM32F103C8T6 medium-density device. It provides advanced-control TIM1 and general-purpose TIM2, TIM3, and TIM4; all have 16-bit counters and auto-reload registers. It does not have the TIM6/TIM7 basic timers found on some other STM32 families.

## Student test schematic

The consolidated wiring reference covers the optional TIM4 indicator, TIM2 compare/capture test, TIM3 encoder, and the logic-only TIM1 extension. Select only the panel for the active experiment.

![KiCad-style TIM workshop test schematic](tim_test_schematic.svg)

## How to use these workshops

Each workshop follows a **CubeMX → generate code → add user code → build → flash → debug** sequence. Work through them in order:

1. [TIM 001 — Basic Time Base](workshop_tim_001.ipynb) creates a fresh CubeMX project, reproduces the repository TIM4 time base, then fixes the `delay_ms()` math bug.
2. [TIM 002 — Output Compare and Input Capture](workshop_tim_002.ipynb) adds output compare toggle and input capture on TIM2.
3. [TIM 003 — Advanced Timer Features](workshop_tim_003.ipynb) adds encoder mode, master/slave synchronization, one-pulse mode, and TIM1 advanced-control features.

If you already have a working repository project, use the [existing project anchors and gaps](#existing-project-anchors-and-gaps) as code-review material.

## Common CubeMX / STM32CubeIDE setup

### Hardware and debug connection

- STM32F103C8T6 Blue Pill or equivalent board.
- Compatible ST-Link/debug probe.
- SWD wiring: `SWDIO → PA13`, `SWCLK → PA14`, `GND → GND`. Connect `3.3 V` only if the board is not already powered and the probe is intended to supply it.
- Keep `BOOT0 = 0` for normal flash boot; check the board's `BOOT1`/PB2 strap if changing boot configuration.
- Optional for TIM 002/003: oscilloscope or logic analyzer, signal generator, or incremental encoder. Do not connect high-current power stages directly to timer pins or TIM1 complementary outputs.

### Create the project

1. Open **STM32CubeIDE**.
2. Select `File → New → STM32 Project`.
3. In the MCU selector, search for `STM32F103C8Tx` and select it.
4. Name the project, for example `TIM_001_TIM4_Base`.
5. Click **Finish**. CubeMX opens in the **Pinout & Configuration** perspective.

### System Core settings

In `Pinout & Configuration → System Core`:

- **SYS**
  - `Debug`: `Serial Wire` to keep SWD available. If disabled, you may need to connect under reset to recover the board.
  - `Timebase Source`: `SysTick`.
- **RCC**
  - `High Speed Clock (HSE)`: `Crystal/Ceramic Resonator` if the board has an external crystal.
  - `Low Speed Clock (LSE)`: disable unless the board has a 32.768 kHz crystal.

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

CubeMX calculates flash latency automatically. Verify that `SYSCLK` and `HCLK` show **72 MHz** before generating code. Clone boards may use a different crystal; check its marking and schematic first.

### Timer clock derivation

Derive the timer clock explicitly; it is a common source of timing errors:

| Timer | Bus | APB prescaler | PCLK | Timer clock |
|---|---|---:|---:|---:|
| TIM1 | APB2 | `/1` | 72 MHz | 72 MHz |
| TIM2 | APB1 | `/2` | 36 MHz | 72 MHz (`×2`) |
| TIM3 | APB1 | `/2` | 36 MHz | 72 MHz (`×2`) |
| TIM4 | APB1 | `/2` | 36 MHz | 72 MHz (`×2`) |

On STM32F1, when the APB prescaler is not 1, the timer clock is twice the APB clock. TIM1 is on APB2; in this example APB2 is undivided, so TIM1 gets 72 MHz directly.

### CubeMX timer parameter rules

- Prescaler and Counter Period (ARR) fields in CubeMX are register values, not division factors. To divide by `N`, enter `N - 1`.
- For edge-aligned up-counting, `f_update = f_TIM / ((PSC + 1) × (ARR + 1))`.
- Enable auto-reload preload when changing ARR at runtime to apply the new value at an update event instead of mid-period.
- For update interrupts, enable the timer's global interrupt in `System Core → NVIC`. CubeMX generates the IRQ handler and HAL dispatch.
- For channel interrupts (compare or capture), enable the relevant timer interrupt/vector in NVIC, accounting for shared timer vectors where applicable.
- Confirm each channel pin is assigned to the timer peripheral, not `GPIO_Output`.
- After generating code, add application code only inside `USER CODE BEGIN` / `USER CODE END` sections. CubeMX preserves these regions when regenerating.

### Project Manager and code generation

In **Project Manager**:

- Under **Code Generator**, optionally enable `Generate peripheral initialization as a pair of .c/.h files per peripheral` for separate files such as `gpio.c` and `tim.c`.
- Enable `Keep User Code when re-generating`.
- Click **Generate Code**. In STM32CubeIDE, confirm the project builds before adding application code.

### Build, flash, and debug

- Build with `Project → Build All` or `Ctrl+B`.
- Flash/run with `Run → Run` or `Ctrl+F11`, and select the ST-Link probe when prompted.
- Debug with `Run → Debug` or `F11`.
- Use breakpoints, **Live Expressions**, or the **SFRs** view to inspect `TIMx->CNT`, `TIMx->ARR`, `TIMx->CCRx`, and `TIMx->SR`.

If the board is not detected:

1. Verify SWDIO, SWCLK, and ground wiring.
2. Verify `SYS → Debug = Serial Wire`.
3. Verify `BOOT0 = 0`.
4. Try **Connect under reset** in the debug configuration.
5. Use STM32CubeProgrammer to confirm that the ST-Link can see the target.

## Timer feature classification

| Timer class | CubeMX starting point | Main features | Representative use |
|---|---|---|---|
| Time base | `Timers → TIMx → Clock Source = Internal Clock` | Up-counting, prescaler, auto-reload, update event | Periodic timekeeping |
| Update event | NVIC → TIMx global interrupt or DMA request | Polling, interrupt, DMA | Periodic work, callbacks, register updates |
| Output compare | `TIMx → Channelx = Output Compare` | Frozen, active/inactive, toggle, timing reference | Precise output edge / event |
| Input capture | `TIMx → Channelx = Input Capture` | Rising/falling/both edge, prescaler, filter | Pulse width / frequency measurement |
| Encoder interface | `TIMx → Combined Channels = Encoder Mode` | TI1/TI2 quadrature inputs, polarity/filter | Incremental position/speed |
| Slave/master | Timer trigger mode and TRGO settings | External clock, reset/gated/trigger modes, trigger output | Synchronize timers or trigger peripherals |
| One-pulse | Timer channel and one-pulse settings | Single timed output pulse | Trigger / pulse generation |
| Advanced control (TIM1) | `TIM1 → Break and Dead Time` | Complementary outputs, dead time, break input, repetition counter | Half-bridge / motor-control experiments |

## Progressive workshop sequence

1. [**TIM 001 — Basic Time Base**](workshop_tim_001.ipynb) — periodic time base, update event, interrupt, and timing math.
2. [**TIM 002 — Output Compare and Input Capture**](workshop_tim_002.ipynb) — compare events and captured timestamps.
3. [**TIM 003 — Advanced Timer Features**](workshop_tim_003.ipynb) — encoder, synchronization, one-pulse, and TIM1 advanced features.

## Existing project anchors and gaps

- [`STM32F103C8T_Basic_Timer`](../../stm32f103x8/STM32F103C8T_Basic_Timer/) is the introductory TIM4 counter. Its `delay_ms()` waits one timer tick per requested millisecond, but the timer tick is 0.1 ms; the current delay is therefore about ten times shorter than its name implies. Treat correcting the clock/count math as a first exercise.
- [`STM32F103C8T6_Interrupt_push_buuton`](../../stm32f103x8/STM32F103C8T6_Interrupt_push_buuton/) starts TIM4 update interrupts immediately. Its EXTI and timer callbacks both toggle the LEDs directly, so use it to identify ISR/debounce issues, then refactor around an event flag.
- [`STM32F103C8T6_Basic_Timer_IT`](../../stm32f103x8/STM32F103C8T6_Basic_Timer_IT/) is actually TIM1 CH4 PWM with update-triggered DMA. It belongs in the later PWM/DMA stage, not as the first base-timer interrupt project.
- No current C8T6 project demonstrates input capture or encoder mode end-to-end. Those remain CubeMX extension exercises rather than repository-proven projects.

## Common timing checklist

- Derive `f_TIM` from the APB prescaler and timer-clock doubling rule.
- Use `(PSC + 1)` and `(ARR + 1)` in calculations, not raw register values.
- A 16-bit ARR tops out at 65535; use a larger PSC or cascade/synchronize timers for longer periods.
- Interrupt latency and callback duration limit usable update rates; measure wall-clock timing rather than assuming.
- When changing ARR or CCR at runtime, enable the relevant preload bit to avoid mid-period glitches.
- For capture, handle 16-bit counter wrap explicitly; a single modulo subtraction assumes at most one wrap between edges.

## Workshop completion checklist

- Project builds with zero errors.
- Timer clock and update rate match the calculation.
- The timer interrupt or capture/compare event occurs on the configured source/channel.
- Measured output frequency and pulse timing match expectations.
- Counter wrap and pin routing have been considered.
- User code remains in CubeMX `USER CODE` sections.
