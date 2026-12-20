# STM32F103C8T6 DMA workshop

These workshops cover DMA1 on the STM32F103C8T6 medium-density device. This part has seven DMA1 channels and no DMA2. Peripheral request-to-channel mapping is fixed in the F1 hardware; it is not routed through a DMAMUX.

## Student test schematic

The consolidated diagram distinguishes the internal memory-copy exercise from the USART1 adapter wiring and ADC circular-buffer test. Only the USART and ADC exercises need external signal wiring.

![KiCad-style DMA workshop test schematic](dma_test_schematic.svg)

## Workshop sequence

| Workshop | Focus | Prerequisites |
|---|---|---|
| [DMA 001 — Memory-to-Memory](workshop_dma_001.ipynb) | Manually initialize a DMA handle, copy SRAM buffers, inspect registers, and compare polling with interrupts. | Common CubeMX/CubeIDE setup |
| [DMA 002 — USART1 TX/RX](workshop_dma_002.ipynb) | Fixed USART1 request mapping, UART DMA wrappers, and variable-length receive using the IDLE line. | DMA 001 or common setup |
| [DMA 003 — Circular ADC Buffer](workshop_dma_003.ipynb) | ADC scan with circular DMA, half/full callbacks, and safe ping-pong buffer ownership. | DMA 001 and ADC 002 |

DMA 003 follows ADC 002 in the overall course because it builds on ADC scan configuration.

## Common CubeMX / STM32CubeIDE setup

### Hardware and project setup

- Use an STM32F103C8T6 Blue Pill or equivalent and an ST-Link.
- SWD wiring: `SWDIO → PA13`, `SWCLK → PA14`, `GND → GND`. Connect `3.3 V` only if the board is not already powered and the probe is intended to supply it.
- Keep `BOOT0 = 0` and `BOOT1 = 0` for normal flash boot.
- For DMA 002, connect a 3.3 V USB-UART adapter: adapter RX to PA9, adapter TX to PA10, and grounds together. Configure the terminal for 115200 baud, 8 data bits, no parity, 1 stop bit.
- For DMA 003, use safe analog sources on PA0, PA1, and PA4. Keep every input between ground and VDDA (typically 3.3 V); never apply 5 V.

### System, clock, and code generation

1. Create a CubeIDE project for `STM32F103C8Tx`.
2. Set `SYS → Debug` to `Serial Wire` and `SYS → Timebase Source` to `SysTick`.
3. Configure HSE for the board's actual crystal. The common Blue Pill setup is 8 MHz HSE, PLL ×9, SYSCLK/HCLK 72 MHz, APB1 `/2` (36 MHz), and APB2 `/1` (72 MHz).
4. For ADC lessons, set the ADC prescaler to `/6`, yielding 12 MHz ADCCLK.
5. In Project Manager, enable **Keep User Code when re-generating**. Generate code and build before adding application logic.

### DMA-specific CubeMX rules

DMA is added from the peripheral's **DMA Settings** tab; there is no standalone DMA peripheral page in CubeMX. CubeMX enables the DMA1 clock when a peripheral request is configured. For the manual memory-to-memory exercise, enable the clock explicitly with `__HAL_RCC_DMA1_CLK_ENABLE()`.

| Setting | Meaning | Check |
|---|---|---|
| Direction | Memory-to-memory, memory-to-peripheral, or peripheral-to-memory | Match the transfer endpoints |
| Data width | Byte, half-word, or word | Match the source and destination element sizes |
| Increment | Peripheral and/or memory address increment | Keep peripheral registers fixed; increment the memory buffer |
| Mode | Normal or circular | One-shot transfer or continuous reuse |
| Priority | Low, medium, high, or very high | Bus arbitration priority, not CPU interrupt priority |
| Completion | Polling, half/full/error DMA interrupt, or peripheral callback | Enable the relevant NVIC IRQs when using callbacks |
| Channel mapping | Fixed DMA1 Channel 1–7 | Use the request mapping for this exact MCU |

Keep DMA buffers in static/global storage when a transfer outlives the current function. A DMA controller can continue reading or writing after the initiating function returns.

## STM32F103C8T6 DMA1 request map

The common request mapping is defined by the STM32F1 reference manual (RM0008, DMA request mapping table). CubeMX constrains the channel choices to the routes supported by the selected peripheral.

| DMA1 channel | Common requests |
|---|---|
| Channel 1 | ADC1, TIM2_CH3, TIM4_CH1 |
| Channel 2 | SPI1_RX, USART3_TX, TIM1_CH1, TIM2_UP, TIM3_CH3 |
| Channel 3 | SPI1_TX, USART3_RX, TIM1_CH2, TIM3_CH4, TIM3_UP |
| Channel 4 | SPI2_RX, USART1_TX, I2C2_TX, TIM1_CH4/TRIG/COM, TIM4_CH2 |
| Channel 5 | SPI2_TX, USART1_RX, I2C2_RX, TIM1_UP, TIM2_CH1, TIM4_CH3 |
| Channel 6 | USART2_RX, I2C1_TX, TIM1_CH3, TIM3_CH1/TRIG |
| Channel 7 | USART2_TX, I2C1_RX, TIM2_CH2/CH4, TIM4_UP |

This C8T6 has DMA1 only. Do not copy `DMA2_ChannelX` examples from high-density STM32F1 devices.

## DMA1 programming model

Each channel has its own configuration and address/count registers; status and clear flags are shared:

| Register | Purpose |
|---|---|
| `DMA_CCRx` | Direction, memory-to-memory, widths, increments, mode, priority, interrupt enables, and channel enable |
| `DMA_CNDTRx` | Remaining element count; 16-bit, maximum 65535 per transfer |
| `DMA_CPARx` | Peripheral address; used as the source address in F1 memory-to-memory mode |
| `DMA_CMARx` | Memory address; used as the destination address in F1 memory-to-memory mode |
| `DMA_ISR` | Per-channel global, transfer-complete, half-transfer, and transfer-error flags |
| `DMA_IFCR` | Write-one-to-clear flags corresponding to `DMA_ISR` |

On STM32F1 there is no FIFO or programmable request multiplexer. The peripheral request is physically wired to a DMA channel. Priority arbitrates bus access; it does not preempt a transfer already in progress.

## Common pitfalls and verification

- Match both DMA widths to the source/destination data types.
- For peripheral transfers, keep the peripheral address fixed and increment only the memory address.
- Use Normal mode for one-shot transfers; Circular mode reloads the count and overwrites the buffer repeatedly.
- `HAL_DMA_Start()` is polling-only. Use `HAL_DMA_Start_IT()` when completion/error callbacks are required.
- Enable the DMA channel's NVIC interrupt and route its IRQ handler to `HAL_DMA_IRQHandler()` before expecting callbacks.
- For UART DMA, the USART interrupt is also needed for IDLE detection and the UART transmission-complete callback.
- In circular mode, only read the half that has completed; the other half belongs to DMA.
- Clear flags when using register-level polling. HAL IRQ handlers clear handled flags.
- Manually enable the DMA1 clock if no peripheral request causes CubeMX to enable it.
- `CNDTR` is 16-bit. Split transfers longer than 65535 elements into chunks.

### Existing project anchors

- The ADC workshops use DMA1 Channel 1 for ADC1 scan, timer-triggered acquisition, and dual-ADC packed transfers.
- [PWM 003](../PWM/workshop_pwm_003.ipynb) demonstrates TIM1 update-triggered DMA on DMA1 Channel 5.
- The repository has no dedicated C8T6 memory-to-memory or USART DMA project; DMA 001 and 002 are standalone CubeMX exercises.

### Completion checklist

- Channel mapping matches the peripheral request and the C8T6 device.
- Data width, direction, increment, mode, and transfer length are correct.
- Buffers remain valid for the entire transfer.
- The DMA1 clock and required DMA/USART NVIC interrupts are enabled.
- Circular-buffer processing never reads the half currently being written.
- Analog pins stay within their voltage limits.
