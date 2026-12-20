# inject() and Root Services: Share One Instance Across the App

Today's tip is **`inject()` and root services**. A service is a class Angular can create and share. Mark it `@Injectable({ providedIn: 'root' })` and the whole app gets one shared instance. Then call `inject(CartService)` in a field initializer — no constructor needed. The older style is constructor injection: `constructor(private cart: CartService)`.

Here Ada's cart screen reads its items from that shared service. Any other component that injects `CartService` sees the same list.

```ts
import { Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class CartService {
  items = signal([
    { name: 'Coffee Mug', price: 12 },
    { name: 'Notebook', price: 8 },
  ]);
}
```

```ts
import { Component, inject } from '@angular/core';
import { CartService } from './cart.service';

@Component({
  selector: 'app-cart',
  template: `
    <h2>Ada's cart</h2>
    <p>{{ cart.items().length }} items</p>
    @for (item of cart.items(); track item.name) {
      <p>{{ item.name }} — {{ '$' + item.price }}</p>
    }
  `,
})
export class Cart {
  cart = inject(CartService);
}
```

## On screen
The heading "Ada's cart" and the line "2 items", then Coffee Mug — $12 and Notebook — $8. The mockup places this in a My Shop phone and shows the two products as cards with photos.

![inject root service mockup](../images/2026-12-06-inject-root-service.jpg)
