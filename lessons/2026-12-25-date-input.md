# Date input: pick a day and keep it in a signal

Good morning! Today's tip is the **date input**. This week we've bound a dropdown, radio buttons, checkboxes, a textarea, and a range slider to signals. A date input lets the shopper pick a day from a calendar, like a delivery date. Keep that day in a signal, and show it with `[value]="delivery()"` on `<input type="date">`.

The value is always a string in `YYYY-MM-DD` form, even when the box shows the day in the shopper's own format, such as `12/28/2026`. Listen for `(input)` so the signal updates as soon as a day is chosen. The event's `target` is the input, so read its `value` and store it with `delivery.set(...)`. The `min="2026-12-25"` attribute keeps the calendar from offering a day before December 25.

If the date belongs to a form, you can bind the same input with `[(ngModel)]` in a template-driven form, or `[formControl]` in a reactive form. For one date on a page, the signal plus `[value]` and `(input)` is enough.

Here Ada is picking a delivery date for a Coffee Mug. The box shows 12/28/2026, and the line under it says "Delivery date: 2026-12-28". Choose December 30, and that line changes to "Delivery date: 2026-12-30".

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-delivery-date',
  template: `
    <h2>Coffee Mug</h2>
    <label for="delivery">Delivery date</label>
    <input
      id="delivery"
      type="date"
      min="2026-12-25"
      [value]="delivery()"
      (input)="onInput($event)"
    />
    <p>Delivery date: {{ delivery() }}</p>
  `,
})
export class DeliveryDate {
  delivery = signal('2026-12-28');

  onInput(event: Event) {
    this.delivery.set((event.target as HTMLInputElement).value);
  }
}
```

## On screen

The screen shows the heading "Coffee Mug", then a small "Delivery date" label. Under it is a date field showing "12/28/2026", with a calendar icon on the right. Below the field is the line "Delivery date: 2026-12-28". Open the calendar and pick another day, and both the field and the line below update. The field won't offer a day before December 25, 2026. The mockup places this in a My Shop phone; the phone frame, status bar, and header are mockup-only details.

![Date input mockup](../images/2026-12-25-date-input.jpg)
