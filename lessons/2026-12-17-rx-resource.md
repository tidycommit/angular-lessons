# rxResource(): load Observable data that follows a signal

Good morning! Today's tip is **`rxResource()`**, from `@angular/core/rxjs-interop`. It works like `resource()`, which we covered on October 30, but its loader returns an RxJS Observable instead of a Promise. That makes it a natural fit for `HttpClient`, whose methods return Observables. You give it `params`, a function that reads your signals, and `stream`, a function that returns the Observable to load from. Whenever a signal inside `params` changes, Angular unsubscribes from the old request and starts a new one. The result comes back as signals: `value()`, `isLoading()`, and `error()`.

`rxResource()` is stable since Angular 22. One thing to watch: the Observable must emit a value or an error. If it completes without emitting, Angular throws `NG0991` (`RESOURCE_COMPLETED_BEFORE_PRODUCING_VALUE`). The older way was to subscribe to `HttpClient` yourself and copy the result into a signal or a field.

Here Ada picks a product. The page starts on Coffee Mug. Tapping Notebook changes `id`, so `stream` calls `HttpClient.get` again and the card shows the new product.

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { rxResource } from '@angular/core/rxjs-interop';

interface Product {
  name: string;
  price: number;
}

@Component({
  selector: 'app-product',
  template: `
    <h2>Ada's product</h2>
    <button (click)="id.set(1)">Coffee Mug</button>
    <button (click)="id.set(2)">Notebook</button>

    @if (product.isLoading()) {
      <p>Loading…</p>
    } @else if (product.error()) {
      <p>Couldn't load this product.</p>
    } @else if (product.value(); as p) {
      <p>{{ p.name }}</p>
      <p>{{ '$' + p.price }}</p>
    }
  `,
})
export class ProductPage {
  private http = inject(HttpClient);
  id = signal(1);

  product = rxResource({
    params: () => ({ id: this.id() }),
    stream: ({ params }) =>
      this.http.get<Product>(`/api/products/${params.id}`),
  });
}
```

## On screen
The template shows the heading "Ada's product", two buttons labeled "Coffee Mug" and "Notebook", and the loaded product's name and price, "Coffee Mug" and "$12". While a request is in flight it shows "Loading…", and if the request fails it shows "Couldn't load this product." Tapping Notebook changes the id, and the card updates to that product. The mockup places this in a My Shop phone, with Coffee Mug shown as the selected button and the product in a card. The selected-button styling and the card are mockup-only details.

![rxResource mockup](../images/2026-12-17-rx-resource.jpg)
