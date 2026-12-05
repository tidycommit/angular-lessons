# Router.navigate(): Move Between Pages from Code

Today's tip is **programmatic navigation**. A `routerLink` is great for links, but sometimes you need to move after something happens, like an order finishing. Inject the `Router` with `inject()` and call `navigate()` with a path array. Each array piece is a URL segment, so `['/orders', id]` becomes `/orders/42`. It returns a promise that resolves to true when navigation succeeds. The older style injected `Router` through the constructor, and `navigateByUrl('/orders/42')` is handy when you already have a full string.

Ada's cart screen places an order, then jumps to the order page.

```ts
import { Component, inject } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-cart',
  template: `
    <h2>Ada's cart</h2>
    <button (click)="placeOrder()">Place order</button>
  `,
})
export class Cart {
  private router = inject(Router);

  async placeOrder() {
    const id = 42; // pretend the server returned this
    await this.router.navigate(['/orders', id], { queryParams: { new: true } });
  }
}
```

## On screen
The code shows the heading "Ada's cart" and a Place order button. Tapping it navigates to `/orders/42?new=true`. The mockup places this in a My Shop phone, adds Coffee Mug $12 and Notebook $8 as product cards, a $20 total, a lock on the button, a "Secure checkout" note, and a green toast that says "Navigating to /orders/42…".

![Router.navigate mockup](../images/2026-12-04-router-navigate.jpg)
