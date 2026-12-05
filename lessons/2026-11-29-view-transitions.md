# View transitions: animate route changes with the browser's own engine

Today's tip is **router view transitions**. Modern browsers can animate between two page states with the View Transitions API, and Angular's router can trigger it for you. Add `withViewTransitions()` to `provideRouter` and every navigation is wrapped in `document.startViewTransition()`. By default you get a soft cross-fade, and with a little CSS you can make an element morph from one page to the next, like a product thumbnail growing into the hero image. Browsers without support just navigate normally, so it is safe to turn on. The older way was hand-written `@angular/animations` route triggers, which take much more code.

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withViewTransitions } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withViewTransitions())],
};
```

```css
/* give the same name to the thumbnail on the list and the hero on the product page */
.mug-image { view-transition-name: mug; }
```

## On screen
The TypeScript just turns the feature on, and the CSS gives the list thumbnail and the product hero the same `view-transition-name`, so the mug can morph between pages. The mockup is a My Shop phone that shows both states at once: a product list (Coffee Mug $12 and Plant Pot $18) on the left, the Coffee Mug product page ($12, Add to cart, a short description, and reviews) on the right, a mug drawn mid-flight with a dashed arrow, and the caption "Smooth view transition between pages". Without the CSS name you would see a gentle cross-fade instead.

![View transitions mockup](../images/2026-11-29-view-transitions.jpg)
