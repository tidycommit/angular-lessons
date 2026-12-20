# Template-driven forms: build the form in the template with ngForm

Good morning! Today's tip is **template-driven forms**. On October 1 we used `[(ngModel)]` to keep one input in sync with one property. A template-driven form takes that further. Import `FormsModule` (not `ReactiveFormsModule`), wrap your inputs in a `<form>`, and give the form a template reference like `#feedback="ngForm"`. Angular then gathers every `ngModel` inside the form into one form object you can check and submit.

Each input inside the form needs a `name` attribute, because that name is how Angular registers the control. You write validators as plain attributes on the element, like `required`. Then `feedback.invalid` tells you whether the whole form is ready, and `(ngSubmit)="send()"` runs when the form is submitted. This is the older, template-first style. Reactive forms, which we've used since October, keep the form model in the class instead, and Signal Forms keep it in a signal. Template-driven forms are still a good fit for small forms.

Here Ada sends feedback to My Shop. Both fields start filled in, so Send is enabled. If she clears the Name or Message field, Send turns off. Tapping Send shows a thank-you line.

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-feedback',
  imports: [FormsModule],
  template: `
    <h2>Ada's feedback</h2>

    <form #feedback="ngForm" (ngSubmit)="send()">
      <label>
        Name
        <input name="name" [(ngModel)]="name" required />
      </label>

      <label>
        Message
        <textarea name="message" [(ngModel)]="message" required></textarea>
      </label>

      <button type="submit" [disabled]="feedback.invalid">Send</button>
    </form>

    @if (sent) {
      <p>Thanks, {{ name }}! Your message: {{ message }}</p>
    }
  `,
})
export class FeedbackPage {
  name = 'Ada';
  message = 'Love the Coffee Mug!';
  sent = false;

  send() {
    this.sent = true;
  }
}
```

## On screen
The template shows the heading "Ada's feedback", a Name field containing "Ada", a Message box containing "Love the Coffee Mug!", and a Send button. Because both required fields are filled, Send is enabled. Clearing either field disables it. Tapping Send shows "Thanks, Ada! Your message: Love the Coffee Mug!" The mockup places this in a My Shop phone, with the labels above the fields, a dark navy Send button, and the thank-you line in a light gray card after sending. The card and label placement are mockup-only styling.

![Template-driven forms mockup](../images/2026-12-18-template-driven-forms.jpg)
