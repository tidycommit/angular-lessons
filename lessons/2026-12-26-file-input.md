# File input: choose a file and keep its name in a signal

Good morning! Today's tip is the **file input**. This week we've bound a dropdown, radio buttons, checkboxes, a textarea, a range slider, and a date input to signals. A file input lets the shopper choose a file from their device, like a photo for a custom mug. Unlike those other inputs, you cannot show the choice by binding `[value]`. Browsers do not let a page set a file input's value, so leave that binding off and listen for `(change)` instead.

When the shopper picks a file, `(change)` fires. The event's `target` is the input, and its `files` list holds what was chosen. Read `files?.[0]?.name` and store that name with `photo.set(...)`. If the list is empty, store an empty string, and the line under the input says "Selected: No file chosen". The `accept="image/*"` attribute asks the picker to offer images.

If the file belongs to a form, you still read it from the `(change)` event. `[(ngModel)]` and `[formControl]` do not put a file into the input, because the browser owns that value. For one file on a page, the signal plus `(change)` is enough.

Here Ada is adding a photo to a Coffee Mug. She chose `mug-photo.png`, so the picker shows that name, and the line under it says "Selected: mug-photo.png".

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-photo-upload',
  template: `
    <h2>Coffee Mug</h2>
    <label for="photo">Photo</label>
    <input
      id="photo"
      type="file"
      accept="image/*"
      (change)="onChange($event)"
    />
    <p>Selected: {{ photo() || 'No file chosen' }}</p>
  `,
})
export class PhotoUpload {
  photo = signal('');

  onChange(event: Event) {
    const input = event.target as HTMLInputElement;
    const file = input.files?.[0];
    this.photo.set(file ? file.name : '');
  }
}
```

## On screen

The screen shows the heading "Coffee Mug", then a small "Photo" label. Under it is a file picker: a "Choose File" button, with "mug-photo.png" beside it. Below the picker is the line "Selected: mug-photo.png". Before a file is chosen, that line says "Selected: No file chosen". Choose a different image, and both the name beside the button and the line below update. The mockup places this in a My Shop phone; the phone frame, status bar, and header are mockup-only details.

![File input mockup](../images/2026-12-26-file-input.jpg)
