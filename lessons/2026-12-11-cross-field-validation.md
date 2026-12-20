# Cross-field validation: check two fields together

Good morning! Today's tip is **cross-field validation**. Some rules need to look at more than one field at once, like "the password and its confirmation must match." A validator on a single control only sees that control's value, so you attach this kind of check to the **FormGroup** instead. Angular passes the whole group into your validator. You read both fields, return `null` when they match, and return an error object like `{ mismatch: true }` when they don't. In the template, `form.hasError('mismatch')` tells you when to show the message. The second argument of `new FormGroup(...)` is where the group-level validators go. This `ValidatorFn` shape is the same in older Angular, so you'll recognize it in existing code too.

Here Ada is creating a My Shop account. The `passwordsMatch` check skips empty confirmations, so the "required" error can speak first, and it only flags a mismatch once she has typed something in the confirm field.

```ts
import { Component } from '@angular/core';
import {
  AbstractControl,
  FormControl,
  FormGroup,
  ReactiveFormsModule,
  ValidationErrors,
  ValidatorFn,
  Validators,
} from '@angular/forms';

const passwordsMatch: ValidatorFn = (
  group: AbstractControl,
): ValidationErrors | null => {
  const password = group.get('password')?.value;
  const confirm = group.get('confirm')?.value;
  if (!confirm) return null; // let "required" handle an empty field
  return password === confirm ? null : { mismatch: true };
};

@Component({
  selector: 'app-signup',
  imports: [ReactiveFormsModule],
  template: `
    <h2>Create account</h2>

    <form [formGroup]="form">
      <label>
        Password
        <input type="password" formControlName="password" />
      </label>

      <label>
        Confirm password
        <input type="password" formControlName="confirm" />
      </label>

      @if (form.hasError('mismatch') && confirm.touched) {
        <p class="error">Passwords don't match.</p>
      }

      <button type="submit" [disabled]="form.invalid">Create account</button>
    </form>
  `,
  styles: `.error { color: #c62828; }`,
})
export class Signup {
  form = new FormGroup(
    {
      password: new FormControl('', {
        nonNullable: true,
        validators: Validators.required,
      }),
      confirm: new FormControl('', {
        nonNullable: true,
        validators: Validators.required,
      }),
    },
    { validators: passwordsMatch },
  );

  confirm = this.form.controls.confirm;
}
```

## On screen
The template shows the heading "Create account", a Password field, a Confirm password field, and a Create account button. When the two passwords differ and Ada has left the confirm field, a small red line appears under it saying "Passwords don't match.", and the button stays disabled because the group is invalid. Once both fields hold the same password, the message goes away and the button becomes enabled. The mockup places this in a My Shop phone: a white card holding the two fields with masked dots, the red mismatch message, a faded red Create account button, the address bar myshop.com/signup, the hamburger menu, and the cart badge showing 2. The red outline on the Confirm password field, the faded button color, and the My Shop header and browser bar are mockup-only details; the snippet only styles the error text.

![Cross-field validation mockup](../images/2026-12-11-cross-field-validation.jpg)
