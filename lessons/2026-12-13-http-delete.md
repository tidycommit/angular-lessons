# HttpClient.delete(): remove an item on the server

Good morning! Today's tip is **HttpClient.delete()**. When a user removes something, like an item from a cart, you tell the server with `http.delete(url)`. It sends an HTTP DELETE request and, like every HttpClient call, it is lazy: nothing happens until you `subscribe()`. Once the server says OK, update your local signal so the screen matches.

Here Ada taps Remove on the Notebook. The app sends `DELETE /api/cart/2`, and on success the item disappears from the list. The older habit was constructor injection of `HttpClient`; today we use `inject()`.

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';

interface Item {
  id: number;
  name: string;
  price: number;
}

@Component({
  selector: 'app-cart',
  template: `
    <h2>Ada's cart</h2>
    @for (item of items(); track item.id) {
      <p>
        {{ item.name }} {{ '$' + item.price }}
        <button (click)="remove(item.id)">Remove</button>
      </p>
    }
  `,
})
export class Cart {
  private http = inject(HttpClient);
  items = signal<Item[]>([
    { id: 1, name: 'Coffee Mug', price: 12 },
    { id: 2, name: 'Notebook', price: 8 },
  ]);

  remove(id: number) {
    // DELETE /api/cart/2
    this.http.delete(`/api/cart/${id}`).subscribe(() => {
      this.items.update((list) => list.filter((i) => i.id !== id));
    });
  }
}
```

## On screen
The screen shows an "Ada's cart" heading with Coffee Mug $12 and Notebook $8, each with a Remove button. After Ada taps Remove on the Notebook, the request `DELETE /api/cart/2` succeeds and only Coffee Mug $12 remains. The mockup shows this on a My Shop phone; the header chrome and the "Notebook removed" toast are mockup-only details, and the mockup shows the moment of removal.

![HttpClient.delete mockup](../images/2026-12-13-http-delete.jpg)
