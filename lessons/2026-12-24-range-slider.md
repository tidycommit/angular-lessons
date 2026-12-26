# Range slider: pick a number by dragging

Good morning! Today's tip is the **range slider**. This week we've bound a dropdown, radio buttons, checkboxes, and a textarea to signals. A range input lets the shopper pick a number by dragging a thumb, like a quantity from 1 to 10. Keep that number in a signal, and show it with `[value]="qty()"` on `<input type="range">`. The `min`, `max`, and `step` attributes set the lowest value, the highest value, and how far the thumb moves with each step.

Listen for `(input)` rather than `(change)`: `input` fires while the thumb moves, while `change` waits until the shopper lets go. A range input always gives you a string, even though it looks like a number, so convert it with `Number(...)` before you call `qty.set(...)`. Then a `computed()` can multiply `qty()` by the price, and the total follows the slider. If the slider belongs to a form, you can bind it with `[(ngModel)]` or `[formControl]` instead. For one slider on a page, the signal plus `[value]` and `(input)` is enough.

Here Ada is choosing how many Coffee Mugs to buy. The thumb sits at 3, and the lines under the slider say "Quantity: 3" and "Total: $36". Drag the thumb to 8, and those lines change to "Quantity: 8" and "Total: $96" as she drags.

```ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-quantity-slider',
  template: `
    <h2>Coffee Mug</h2>
    <label for="qty">Quantity</label>
    <input
      id="qty"
      type="range"
      min="1"
      max="10"
      step="1"
      [value]="qty()"
      (input)="onInput($event)"
    />
    <p>Quantity: {{ qty() }}</p>
    <p>Total: {{ '$' + total() }}</p>
  `,
})
export class QuantitySlider {
  price = 12;
  qty = signal(3);
  total = computed(() => this.qty() * this.price);

  onInput(event: Event) {
    this.qty.set(Number((event.target as HTMLInputElement).value));
  }
}
```

## On screen

The screen shows the heading "Coffee Mug", then a small "Quantity" label. Under it is a horizontal slider, with the thumb a little way in from the left and the track filled dark up to the thumb. Below the slider are the lines "Quantity: 3" and "Total: $36". Drag the thumb to the right, and both lines rise; drag it left, and they fall. The slider won't go below 1 or above 10. The mockup places this in a My Shop phone; the phone frame, status bar, header, and the "1" and "10" labels under the ends of the slider are mockup-only details.

![Range slider mockup](../images/2026-12-24-range-slider.jpg)
