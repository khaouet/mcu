# STM32F103C8T6 ADC workshop classification

These workshops cover ADC1 regular and injected conversions on the STM32F103C8T6. The examples assume a 72 MHz HCLK and an ADC prescaler of 6, giving an ADCCLK of 12 MHz. Verify the CubeMX clock tree and the board analog source before using timing or sampling figures.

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
