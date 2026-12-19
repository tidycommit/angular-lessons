# canDeactivate: ask before leaving unsaved changes

Good morning! Today's tip is **`canDeactivate`**. A route guard can stop someone from leaving a page, not just from entering it. Attach a `CanDeactivateFn` to the route, and the router calls it with the component that is about to be left. Return `true` to let the navigation happen, or `false` to stay. The older form is a class that `implements CanDeactivate<Profile>`.

Here Ada is editing her profile. If she has typed something and hasn't saved, leaving asks "You have unsaved changes. Leave this page?" Saving clears the dirty flag, so the next navigation goes through without a question.

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-profile',
  template: `
    <h2>Ada's profile</h2>
    <input value="Ada L." (input)="dirty.set(true)" />
    <button (click)="save()">Save</button>
  `,
})
export class Profile {
  dirty = signal(false);

  save() {
    this.dirty.set(false);
  }
}
```

```ts
import { CanDeactivateFn } from '@angular/router';
import { Profile } from './profile';

export const unsavedChangesGuard: CanDeactivateFn<Profile> = (component) =>
  component.dirty()
    ? confirm('You have unsaved changes. Leave this page?')
    : true;
```

```ts
import { Routes } from '@angular/router';
import { Profile } from './profile';
import { unsavedChangesGuard } from './unsaved-changes.guard';

export const routes: Routes = [
  { path: 'profile', component: Profile, canDeactivate: [unsavedChangesGuard] },
];
```

## On screen
The template shows the heading "Ada's profile", a text field containing "Ada L.", and a Save button. If the field was edited and Ada tries to leave before saving, the browser asks "You have unsaved changes. Leave this page?" The mockup places this in a My Shop phone and draws that question as a card with Stay and Leave buttons, plus a Display name label and an "Unsaved changes" line. It does not show the Save button from the snippet. The card, labels, and header are mockup-only details; the snippet uses the browser's `confirm()` dialog.

![canDeactivate mockup](../images/2026-12-15-can-deactivate.jpg)
