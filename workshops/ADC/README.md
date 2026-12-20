# STM32F103C8T6 ADC workshop classification

These workshops cover ADC1 regular and injected conversions on the STM32F103C8T6. The examples assume a 72 MHz HCLK and an ADC prescaler of 6, giving an ADCCLK of 12 MHz. Verify the CubeMX clock tree and the board analog source before using timing or sampling figures.

## Student test schematic

The consolidated diagram shows the single-input potentiometer, multi-channel scan/injected inputs, and timer-triggered PA5 tests. Use only the channels configured in the active lesson, share ground, and keep analog inputs within the supply range.

![KiCad-style ADC workshop test schematic](adc_test_schematic.svg)

## How to use these workshops

Each workshop follows a CubeMX → generate code → add user code → build → flash → debug sequence. Complete them in order. Existing repository projects are code-review anchors; the step-by-step sections create clean projects so CubeMX-generated initialization can be inspected.

## Common CubeMX / STM32CubeIDE setup

### Hardware and project setup

- Use an STM32F103C8T6 board, ST-Link, and SWD wiring: SWDIO → PA13, SWCLK → PA14, GND → GND. Connect 3.3 V only if the board is not already powered.
- BOOT0 = 0 and BOOT1 = 0 for normal flash boot.
- Use a potentiometer, sensor, or bench supply as an analog source. Keep input voltage within 0–3.3 V and the pin's absolute maximum ratings; do not assume 5 V tolerance.
- In STM32CubeIDE, select **File → New → STM32 Project**, choose `STM32F103C8Tx`, and create the project.
- Set `SYS → Debug` to `Serial Wire` and `SYS → Timebase Source` to `SysTick`.
- Set `RCC → HSE` to `Crystal/Ceramic Resonator` if the board has an external crystal; disable LSE unless the board has a 32.768 kHz crystal.

### Clock and ADC rules

For a typical board with an 8 MHz HSE, use PLL ×9, SYSCLK/HCLK 72 MHz, APB1 /2 (36 MHz), APB2 /1 (72 MHz), and ADC prescaler /6. This gives ADCCLK = 12 MHz; the STM32F103 ADC clock must not exceed 14 MHz.

- These exercises use 12-bit results: raw codes range from 0 to 4095.
- For a known reference voltage, `voltage = raw * VREF / 4095.0f` is the endpoint-scaled conversion.
- Sampling time is separate from the ADC's 12.5-cycle conversion time. Use longer sampling times for high-impedance sources.
- ADC pins must be in analog mode. Do not also configure an ADC pin as GPIO or another peripheral.
- The F103 has one regular-group data register (`DR`); scan results need DMA or prompt rank-by-rank reading.
- Use half-word DMA for single-ADC regular results and word DMA for dual-mode packed results.
- Call `HAL_ADCEx_Calibration_Start()` before conversions on the F103; dual-mode exercises calibrate both ADCs before configuring multimode.
- Add user code only inside `USER CODE` sections. Generate code and build before adding application logic.

### Build, flash, and debug

Build with **Project → Build All**, flash with the ST-Link, then inspect ADC registers and buffer contents using Live Expressions/SFR views. Useful registers include `ADC1->DR`, `SR`, `CR1`, `CR2`, `SQR1..3`, `JSQR`, and `JDR1..4`. For timing, use a GPIO marker or scope rather than relying on debugger breakpoints in callbacks.

## ADC feature classification

| Feature | Variants | Main use |
|---|---|---|
| Conversion rhythm | One-shot, continuous | Triggered measurements or free-running monitoring |
| Channel sequence | Single channel, scan, discontinuous | One input or a multi-input sweep |
| Result transfer | Polling, interrupt, DMA | CPU-driven reads or hardware-buffered results |
| Timing | Software trigger, timer TRGO | Jitter-free sample scheduling |
| Threshold detection | Analog watchdog | Hardware out-of-window alarms |
| Conversion priority | Regular, injected | Background scans or higher-priority measurements |
| Dual-ADC operation | Independent, slow/fast interleaved | Higher effective sample throughput |

## Progressive workshop sequence

1. [ADC 001 — Single vs. Continuous Conversion](workshop_adc_001.ipynb) — conversion rhythm, channels, polling, interrupt, and continuous mode.
2. [ADC 002 — Scan Mode with DMA](workshop_adc_002.ipynb) — sequential regular-channel scans and rank-to-buffer mapping.
3. [ADC 003 — Discontinuous Conversion](workshop_adc_003.ipynb) — split regular sequences into sub-groups by trigger.
4. [ADC 004 — External Trigger via TIM3 TRGO](workshop_adc_004.ipynb) — timer-paced one-shot or scan sampling with DMA.
5. [ADC 005 — Analog Watchdog](workshop_adc_005.ipynb) — threshold configuration and out-of-window interrupts.
6. [ADC 006 — Injected Channels](workshop_adc_006.ipynb) — high-priority conversion groups and JDR result registers.
7. [ADC 007 — Dual ADC Interleaved Mode](workshop_adc_007.ipynb) — fast interleaved dual-ADC configuration and 32-bit result unpacking.

## Existing project anchors

- [`STM32F103C8T6_ADC_Single_Conversion_Polling`](../../stm32f103x8/STM32F103C8T6_ADC_Single_Conversion_Polling/) provides a one-shot polling example on ADC1_IN4/PA4.
- [`STM32F103C8T_ADC_Single_Conversion_Interrupt`](../../stm32f103x8/STM32F103C8T_ADC_Single_Conversion_Interrupt/) provides a one-shot interrupt example on ADC1_IN4.
- [`STM32F103C8T6_ADC_Continuous_Conversion_IT`](../../stm32f103x8/STM32F103C8T6_ADC_Continuous_Conversion_IT/) provides a continuous interrupt example to compare with one-shot acquisition.
- [`STM32F103C8Txx_ADC_Conversion`](../../stm32f103x8/STM32F103C8Txx_ADC_Conversion/) provides a scan-mode review project. It may require channel/configuration review before it is used as a reference.

## Clock and acquisition rules

- For HCLK = 72 MHz, select ADC prescaler 6 to obtain ADCCLK = 12 MHz.
- ADC resolution is 12 bits for these exercises; raw values range from 0 to 4095.
- ADC voltage conversion should use `4095.0f` for the denominator when 4095 represents full scale:
  `voltage = raw * VREF / 4095.0f`.
- Sampling time is separate from ADC clock conversion time. Use longer sampling times for high-impedance sources.
- In scan mode, DMA or prompt rank reads are required to move each regular result out of the shared data register.
- Use analog mode and remove digital reconfiguration conflicts when a pin is used for ADC.
- Verify source impedance, reference voltage, external filtering, DMA width, circular/normal mode, and callback ownership for each setup.

## ADC channel pin reminders (default mapping)

| ADC1 channel | Pin | Example use |
|---|---|---|
| IN0 | PA0 | ADC 001, 005 |
| IN1 | PA1 | ADC 002, 006 |
| IN4 | PA4 | ADC 002, 006 |
| IN5 | PA5 | ADC 004, 006, 007 |
| IN6 | PA6 | ADC 006 |

ADC2 uses the same channel-number pins on this device. Confirm package pinout and board schematic before wiring.

## Verification checklist

- HCLK is 72 MHz and ADCCLK is 12 MHz.
- Analog inputs remain within the allowed voltage range and are configured as analog.
- Raw values are 0–4095 and voltage calculations use the actual reference voltage.
- Sampling time matches source impedance.
- Scan rank order agrees with buffer element order.
- DMA width and mode match the ADC configuration.
- Continuous conversion is consumed with interrupt or DMA when the conversion rate could overrun polling.
- Injected results are read from JDR registers.
- Dual-mode register configuration and packed DMA width are verified before acquisition.
- User code remains inside generated-code preservation sections.
