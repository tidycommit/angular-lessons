# HttpClient.patch(): update only one field

Good morning! Today's tip is **HttpClient.patch()**. When only one field changes, like a display name, you don't need to resend the whole object. `http.patch(url, body)` sends an HTTP PATCH request with just the changed fields, while `put()` replaces the entire resource. Like every HttpClient call it is lazy, so nothing is sent until you `subscribe()`.

Here Ada edits her display name and taps Save. The app sends `PATCH /api/users/1` with `{ name: 'Ada L.' }`, and when the server answers we show a "Saved" message with a signal. We use `inject()` for `HttpClient`; the older habit was constructor injection.

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-profile',
  template: `
    <h2>Ada's profile</h2>
    <input #name value="Ada L." />
    <button (click)="save(name.value)">Save</button>
    @if (saved()) {
      <p>Saved</p>
    }
  `,
})
export class Profile {
  private http = inject(HttpClient);
  saved = signal(false);

  save(name: string) {
    // PATCH /api/users/1 with only the changed field
    this.http.patch('/api/users/1', { name }).subscribe(() => {
      this.saved.set(true);
    });
  }
}
```

## On screen
The template shows an "Ada's profile" heading, a text field containing "Ada L.", and a Save button. After Ada taps Save, the request `PATCH /api/users/1` succeeds and a "Saved" message appears. The mockup places this in a My Shop phone and adds a Display name label, the request line "PATCH /api/users/1", a blue Save button, and a green Saved toast. Those labels, the request line, and the toast styling are mockup-only details.

![HttpClient.patch mockup](../images/2026-12-14-http-patch.jpg)
