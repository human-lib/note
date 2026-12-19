```c
#include <stdio.h>
#include "pico/stdlib.h"
#include "hardware/timer.h"

volatile bool time_to_blink = false;

bool on_timer(repeating_timer_t *rt) {
    time_to_blink = true;
    return true;
}

int main()
{
    stdio_init_all();
    gpio_init(PICO_DEFAULT_LED_PIN);
    gpio_set_dir(PICO_DEFAULT_LED_PIN, GPIO_OUT);

    repeating_timer_t timer;
    add_repeating_timer_ms(-500, on_timer, NULL, &timer);

    while (true) {
        if (time_to_blink) {
            time_to_blink = false;
            gpio_xor_mask(1u << PICO_DEFAULT_LED_PIN);
            printf("tick\n");
        }
    }
}
```

```c
#include "hardware/timer.h"
```

Pulls in the SDK's hardware timer functions — `add_repeating_timer_ms`, the `repeating_timer_t` type, and so on. Same pattern as your other includes: you need the header before you can use the functions.

Shared signal:

```c
volatile bool time_to_blink = false;
```

A shared signal between the timer and your main loop. The timer will flip it to `true`; the main loop watches for that and acts. The **`volatile`** matters: the timer changes this variable "behind the back" of the main loop, so `volatile` forces the compiler to actually re-read it from memory every pass through the loop instead of assuming it never changes. (Without it, the loop could spin forever never noticing the flip. This is the keyword we talked about in the abstract — here it is doing its one job.)

```c
bool on_timer(repeating_timer_t *rt) {
    time_to_blink = true;
    return true;
}
```

This is the **callback** — the function the timer runs automatically every time it fires. Notice it does almost nothing: just sets the flag and returns. That's deliberate. Returning `true` tells the SDK "keep this repeating timer going" (return `false` and it would stop after one fire).

```c
add_repeating_timer_ms(-500, on_timer, NULL, &timer);
```
Sets the timer running: call `on_timer` every 500ms, forever. The **negative** `-500` means "500ms between the _starts_ of each call" (a steady, fixed cadence); a positive number would mean "500ms after each call _finishes_," which drifts. For a steady clock you want the negative form. `NULL` is optional user data we don't need, and `&timer` is where the SDK stores the timer's bookkeeping.

```c
gpio_xor_mask(1u << PICO_DEFAULT_LED_PIN);
```


Toggles the LED in one operation instead of separate on/off lines. `1u << PICO_DEFAULT_LED_PIN` builds a value with a single bit set at the LED's pin position, and `xor_mask` flips whatever that pin currently is. So every tick, the LED switches state — on, off, on, off.

The big shift: **there's no `sleep_ms` anywhere.** The timing now comes from hardware. Your main loop just spins, checking the flag — and crucially, it's _free_ to do other things between ticks instead of being frozen in a sleep. That's the whole point.

Behavior should look identical to before: LED blinks at 1 Hz, "tick" scrolls in the Serial Monitor. But the structure underneath is now the real interrupt-driven pattern the sensor will plug into.

Sleep is the interrupt.