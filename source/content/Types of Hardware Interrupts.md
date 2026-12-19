
**Timer interrupts** — fire on overflow, or on hitting a compare value. This is what you used. The workhorse for "do something every N microseconds."

**GPIO / external pin interrupts** — fire when a pin changes (rising edge, falling edge, or both; some support level). For buttons, sensor "data ready" lines, anything signaling on a wire. On STM32 these go through the **EXTI** block; on the Pico the SDK exposes `gpio_set_irq_enabled_with_callback`.

**Communication peripheral interrupts** — UART "byte received," SPI "transfer complete," I2C "event." Lets you handle data as it arrives instead of polling the bus.

**ADC interrupts** — "conversion complete," so you don't busy-wait for an analog read.

**DMA interrupts** — "bulk transfer done." DMA moves data without the CPU; the interrupt tells you it finished. This is the advanced, powerful combo you'll appreciate later.

**The MCU-specific trigger distinction that matters for wiring sensors:**

**Edge-triggered** (rising/falling/both) — fires on the _transition_. For a button press or a pulse. The hazard on an MCU is real: a momentary glitch shorter than nothing, or — with mechanical switches — _contact bounce_ producing a burst of edges, so one press fires your ISR a dozen times. **Debouncing** is the fix, and it's a rite of passage.

**Level-triggered** — fires while the pin is _held_ at a level. Won't miss the event, but re-fires continuously until the external condition goes away, so you must address the source. Used less than edge for simple inputs, but it exists.