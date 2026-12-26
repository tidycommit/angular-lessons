# Checkboxes: pick any number of options

Good morning! Today's tip is **checkboxes**. Yesterday's radio buttons let the shopper pick exactly one size. Checkboxes are for the opposite job: choosing any number of options, including none. Each box is independent, so checking Engraving doesn't clear Extra lid. Draw one checkbox per option with `@for`, and keep the chosen options in a signal that holds an array. Mark a box as ticked with `[checked]="picked().includes(option)"`. When the shopper taps a box, `(change)="toggle(option)"` runs `toggle()`, which uses `picked.update(...)` to remove the option if it's already in the array and add it if it isn't. Because `update()` returns a new array, the signal notices the change and the screen updates.

A `<label>` around each checkbox lets the shopper tap the word as well as the square. The line under the list uses a `computed()` that lists the chosen add-ons in their original order, or says "none" when every box is clear. If the choices belong to a form, you can bind a single checkbox with `[(ngModel)]` in a template-driven form, or `[formControl]` in a reactive form. For a few add-ons on a page, the array signal plus `[checked]` and `(change)` is enough.

Here Ada is choosing add-ons for a Coffee Mug. Extra lid and Engraving are ticked, and the line under the list says "Selected add-ons: Extra lid, Engraving". Tick Gift wrap, and that line changes to "Selected add-ons: Gift wrap, Extra lid, Engraving". Clear every box, and it says "Selected add-ons: none".

```ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-mug-addons',
  template: `
    <h2>Coffee Mug</h2>
    <p>Add-ons</p>
    @for (option of addons; track option) {
      <label>
        <input
          type="checkbox"
          [checked]="picked().includes(option)"
          (change)="toggle(option)"
        />
        {{ option }}
      </label>
    }
    <p>Selected add-ons: {{ summary() }}</p>
  `,
})
export class MugAddons {
  addons = ['Gift wrap', 'Extra lid', 'Engraving'];
  picked = signal<string[]>(['Extra lid', 'Engraving']);

  summary = computed(() => {
    const chosen = this.addons.filter((option) => this.picked().includes(option));
    return chosen.length ? chosen.join(', ') : 'none';
  });

  toggle(option: string) {
    this.picked.update((current) =>
      current.includes(option)
        ? current.filter((item) => item !== option)
        : [...current, option],
    );
  }
}
```

## On screen

The screen shows the heading "Coffee Mug", then a small "Add-ons" label. Under it are three checkboxes stacked vertically: Gift wrap, Extra lid, and Engraving. Extra lid and Engraving are ticked, shown as dark squares with a white checkmark, while Gift wrap is an empty square. Below the list is the line "Selected add-ons: Extra lid, Engraving". Tick Gift wrap, and its box fills in and the line adds Gift wrap; untick a box, and it clears and the line drops that add-on. The mockup places this in a My Shop phone; the phone frame, status bar, and header are mockup-only details.

![Checkboxes mockup](../images/2026-12-22-checkboxes.jpg)
