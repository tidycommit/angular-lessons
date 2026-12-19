# valueChanges: react as a form control changes

Good morning! Today's tip is **`valueChanges`**. Every `FormControl` has a `valueChanges` Observable that emits the new value each time the field changes, so a live preview, a character count, or a dependent field can follow what the user types. Because it's an Observable, you can pipe RxJS operators onto it, or turn it into a signal with `toSignal()` and read it in the template.

One catch: `valueChanges` doesn't emit the value the control starts with, only later changes. So give `toSignal()` an `initialValue`, or the preview stays empty until the first keystroke. The older habit was to `subscribe()` in `ngOnInit` and remember to unsubscribe later.

Here Ada writes a gift note. The field starts as "Happy birthday, Grace!", and the preview shows the same text right away. As she edits the note, each change flows through `valueChanges` and the preview follows.

```ts
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { toSignal } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-gift-note',
  imports: [ReactiveFormsModule],
  template: `
    <h2>Gift note</h2>
    <input [formControl]="note" />
    <p>Preview: {{ preview() }}</p>
  `,
})
export class GiftNote {
  note = new FormControl('Happy birthday, Grace!', { nonNullable: true });

  // valueChanges skips the starting value, so give toSignal an initialValue
  preview = toSignal(this.note.valueChanges, {
    initialValue: this.note.value,
  });
}
```

## On screen
The template shows a "Gift note" heading, a text field containing "Happy birthday, Grace!", and the line "Preview: Happy birthday, Grace!". As Ada edits the note, the preview updates with each change. The mockup places this in a My Shop phone and adds a Note label, a Preview label inside a card, and the caption "Updates as you type". Those labels, the card, and the caption are mockup-only details.

![valueChanges mockup](../images/2026-12-16-value-changes.jpg)
