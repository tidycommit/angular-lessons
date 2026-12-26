# Radio buttons: one choice from a few options

Good morning! Today's tip is **radio buttons**. Yesterday's dropdown hid the choices until you opened it. When there are only a few options, like mug sizes, radio buttons show every choice at once, and the shopper can pick exactly one. Give every radio in the group the same `name`, here `name="size"`. That shared name is what makes the browser treat them as one group, so choosing Large clears Medium. Draw one radio per choice with `@for`, and keep the chosen value in a signal. Mark the matching radio with `[checked]="option === size()"`, and when the user picks a different one, `(change)="size.set(option)"` stores that option.

A `<label>` around each radio lets the shopper tap the word as well as the circle. If the choice belongs to a form, you can bind the same group with `[(ngModel)]` in a template-driven form, or `[formControl]` in a reactive form. For one choice on a page, the signal plus `[checked]` and `(change)` is enough.

Here Ada is choosing a size for a Coffee Mug. Medium is filled in, and the line under the list says "Selected size: Medium". Tap Large, and Medium clears, Large fills in, and that line changes to "Selected size: Large".

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-size-radios',
  template: `
    <h2>Coffee Mug</h2>
    <p>Size</p>
    @for (option of sizes; track option) {
      <label>
        <input
          type="radio"
          name="size"
          [value]="option"
          [checked]="option === size()"
          (change)="size.set(option)"
        />
        {{ option }}
      </label>
    }
    <p>Selected size: {{ size() }}</p>
  `,
})
export class SizeRadios {
  sizes = ['Small', 'Medium', 'Large'];
  size = signal('Medium');
}
```

## On screen

The screen shows the heading "Coffee Mug", then a small "Size" label. Under it are three radio buttons stacked vertically: Small, Medium, and Large. Medium is selected, shown as a filled circle, while Small and Large are empty circles. Below the list is the line "Selected size: Medium". Tap Small or Large, and that radio fills in, the previous one clears, and the line updates to the new size. The mockup places this in a My Shop phone; the phone frame, status bar, and header are mockup-only details.

![Radio buttons mockup](../images/2026-12-21-radio-buttons.jpg)
