
**When to use them vs. polling — the MCU framing:**

Three real reasons interrupts win on a microcontroller specifically:

**Power.** This is the big MCU-specific one. The CPU can drop into a **sleep mode** drawing microamps, and an interrupt _wakes it_. Poll instead and the CPU runs full-tilt forever. For anything battery-powered, interrupts aren't a nicety — they're the difference between days and months of runtime. (Your logger, if you ever ran it on a coin cell, would absolutely sleep between timer ticks.)

**Latency.** A peripheral event gets near-immediate response regardless of what the main loop is doing. Polling caps your responsiveness at the loop period.

**Not missing fast events.** A short UART burst or a brief pulse can come and go between polls. An interrupt catches it.

And the reasons to just **poll**: it's simpler, fully deterministic, and for events you'd be checking every loop anyway (a value that changes constantly) interrupts add overhead with no benefit. Plenty of solid MCU code polls deliberately.

**The MCU concurrency hazards — concretely:**

ISRs must be **short** because an MCU has limited interrupt nesting and a running ISR delays everything else. Set-a-flag-return, which you did.

Shared variables need **`volatile`** (done) — and multi-byte shared data needs a **critical section**, which on an MCU means briefly disabling interrupts (`__disable_irq()` / restore, or the Pico SDK's spin-lock helpers) around the access, so an interrupt can't fire mid-read and tear your data.

And the flag-clearing discipline above, which is the uniquely-MCU one.