# Signal Forms: a form built on a signal

Good morning! Today's tip is **Signal Forms**. You've been keeping state in signals, and you've built forms with reactive forms (`FormControl`, `FormGroup`). Signal Forms bring the two together. Start with a plain signal that holds your form's data, the **model**. Pass it to `form()` to get a **field tree**, which has one branch per property, like `profileForm.name`. Bind each input with the `[formField]` directive, and typing in the input updates the model signal automatically. To read a field's value, call the branch and then its `value()` signal: `profileForm.name().value()`.

The older way is reactive forms: create a `FormControl` for each field and bind it with `[formControl]`. Signal Forms arrived as experimental in Angular 21 and became stable in Angular 22, and they're a natural fit when your app already uses signals.

```ts
import { Component, signal } from '@angular/core';
import { form, FormField } from '@angular/forms/signals';

interface Profile {
  name: string;
  email: string;
}

@Component({
  selector: 'app-profile',
  imports: [FormField],
  template: `
    <h2>Profile</h2>

    <label>
      Name
      <input [formField]="profileForm.name" />
    </label>

    <label>
      Email
      <input type="email" [formField]="profileForm.email" />
    </label>

    <p>
      Saved profile: {{ profileForm.name().value() }}
      ({{ profileForm.email().value() }})
    </p>
  `,
})
export class ProfilePage {
  profileModel = signal<Profile>({
    name: 'Ada',
    email: 'ada@example.com',
  });

  profileForm = form(this.profileModel);
}
```

## On screen
The template shows the heading "Profile", a Name field containing "Ada", an Email field containing "ada@example.com", and the line "Saved profile: Ada (ada@example.com)". When Ada edits either field, that line updates as she types, because it reads the same model signal. The mockup places this in a My Shop phone: a white card holding the two fields, a red "Save profile" button, the Profile / Orders / Settings tab bar with Profile underlined in red, the address bar myshop.com/profile, the hamburger menu, and the cart badge showing 2. The tab bar and the Save profile button are mockup-only details; the snippet has no tabs and no button.

![Signal Forms mockup](../images/2026-12-10-signal-forms.jpg)
