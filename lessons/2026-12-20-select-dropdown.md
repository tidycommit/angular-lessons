# Dropdowns: binding a `<select>` to a signal

Good morning! Today's tip is **dropdowns with `<select>`**. When someone picks one option from a short list, like a mug size, a dropdown keeps the screen tidy. Keep the choices in an array and draw one `<option>` for each with `@for`. Then keep the chosen value in a signal. To show the current choice, mark the matching option with `[selected]="option === size()"`. To hear when the user picks something else, listen for `(change)` on the `<select>`. The event's `target` is the `<select>` element, so read its `value` and store it with `size.set(...)`.

One small trap: putting `[value]` on the `<select>` itself looks natural, but Angular can set it before the `@for` options exist, so the dropdown falls back to showing the first option. Marking the option with `[selected]` avoids that.

If the choice is part of a form, you can bind the same dropdown with `[(ngModel)]` in a template-driven form, or `[formControl]` in a reactive form. For a single choice on a page, the signal plus `[selected]` and `(change)` is enough.

Here Ada is choosing a size for a Coffee Mug. The dropdown starts on Medium, and the line under it says "Selected size: Medium". Pick Large, and that line changes to "Selected size: Large".

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-size-picker',
  template: `
    <h2>Coffee Mug</h2>
    <label for="size">Size</label>
    <select id="size" (change)="pick($event)">
      @for (option of sizes; track option) {
        <option [value]="option" [selected]="option === size()">{{ option }}</option>
      }
    </select>
    <p>Selected size: {{ size() }}</p>
  `,
})
export class SizePicker {
  sizes = ['Small', 'Medium', 'Large'];
  size = signal('Medium');

  pick(event: Event) {
    this.size.set((event.target as HTMLSelectElement).value);
  }
}
```

## On screen

The screen shows the heading "Coffee Mug", then a small "Size" label above a dropdown that displays "Medium" with a chevron on the right. Under the dropdown is the line "Selected size: Medium". Open the dropdown and choose Small or Large, and both the dropdown and the line below update to the new size. The mockup places this in a My Shop phone; the phone frame, status bar, and header are mockup-only details.

![Dropdown select mockup](../images/2026-12-20-select-dropdown.jpg)
