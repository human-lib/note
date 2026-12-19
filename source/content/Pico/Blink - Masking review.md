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

What is gpio_xor_mask(1u << PICO_DEFAULT_LED_PIN);?

-**The `u` first.** `1u` is just the number 1 written as an **unsigned** integer (the `u` is a suffix meaning unsigned). Plain `1` is a signed `int`.
-**shift.** `<<` is left bit-shift. 1u << n .. where n is the number
-PICO_DEFAULT_LED_PIN = 25 because the LED pin is pit 25
-**`gpio_xor_mask(...)` uses it.** XOR has the property that `x ^ 1` flips a bit and `x ^ 0` leaves it alone. So `gpio_xor_mask` takes your mask and XORs it against the register holding all the pin states. Every bit position that's `1` in your mask (just position 25) gets flipped; every position that's `0` (all the others) is untouched. Result: pin 25 toggles, no other pin moves. That's why one call handles both the on→off and off→on cases — XOR doesn't care which state it's in, it just inverts.

