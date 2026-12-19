# Enter and leave animations with `animate.enter` and `animate.leave`

Today's tip is **enter and leave animations**. When an element is added to the page, `animate.enter="pop-in"` puts the CSS class `pop-in` on it, lets that animation run, and then removes the class. When the element is about to be removed, `animate.leave="pop-out"` adds `pop-out` and Angular waits for the animation to finish before it takes the element out of the DOM. These are compiler features, not directives, so there is nothing to import. The older way was the `@angular/animations` package, with a `trigger()` and a `transition(':enter')`. A couple of CSS keyframes are enough now.

Here Ada taps **Add to cart**, and a toast slides up: "Coffee Mug added to cart." Set `toast` back to `false` later, and the same toast plays `pop-out` on its way out.

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-shop',
  template: `
    <h2>Coffee Mug</h2>
    <button type="button" (click)="addToCart()">Add to cart</button>

    @if (toast()) {
      <p class="toast" animate.enter="pop-in" animate.leave="pop-out">
        Coffee Mug added to cart
      </p>
    }
  `,
  styles: `
    .pop-in { animation: slide-up 250ms ease-out; }
    .pop-out { animation: slide-down 200ms ease-in forwards; }

    @keyframes slide-up {
      from { opacity: 0; transform: translateY(16px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slide-down {
      from { opacity: 1; transform: translateY(0); }
      to { opacity: 0; transform: translateY(16px); }
    }
  `,
})
export class Shop {
  toast = signal(false);

  addToCart() {
    this.toast.set(true);
  }
}
```

## On screen
The template shows the heading "Coffee Mug" and an Add to cart button. Once `toast()` is true, a toast that says "Coffee Mug added to cart" slides up as it appears. The code never sets `toast` back to `false`, so the leave animation only plays if something else hides the toast later. The mockup places this in a My Shop phone: a photo of a cream ceramic mug, the title Coffee Mug with a red $12, the line "A cozy ceramic mug for slow mornings.", a red Add to cart button, and a dark toast with a green check reading "Coffee Mug added to cart", just above the myshop.com browser bar. The cart badge shows 2.

![Enter and leave animations mockup](../images/2026-12-08-enter-leave-animations.jpg)
