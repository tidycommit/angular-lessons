# HttpParams: build query strings safely

Good morning! Today's tip is **HttpParams**. When you call an API with filters like a search word or a sort order, don't glue them into the URL by hand. Pass them in the `params` option of `HttpClient.get()` and Angular builds the query string for you, encoding special characters like spaces and `&`. A plain object works for simple cases, and `HttpParams` is the immutable class behind it: every `set()` returns a new instance, so chain the calls or reassign.

Here Ada searches My Shop for "mug". Tapping the button requests `/api/products?q=mug&sort=price`. The older habit was string concatenation like `'/api/products?q=' + q`, which breaks as soon as the text contains an `&`.

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';

interface Product {
  name: string;
  price: number;
}

@Component({
  selector: 'app-search',
  template: `
    <h2>Search</h2>
    <button (click)="search('mug')">Search "mug"</button>

    @for (p of results(); track p.name) {
      <p>{{ p.name }} {{ '$' + p.price }}</p>
    }
  `,
})
export class Search {
  private http = inject(HttpClient);
  results = signal<Product[]>([]);

  search(text: string) {
    const params = new HttpParams().set('q', text).set('sort', 'price');
    // GET /api/products?q=mug&sort=price
    this.http
      .get<Product[]>('/api/products', { params })
      .subscribe((list) => this.results.set(list));
  }
}
```

## On screen
The screen shows a "Search" heading and a button. When Ada taps it, the app requests `/api/products?q=mug&sort=price` and lists the results, Coffee Mug $12 and Mug Warmer $19, cheapest first. The mockup shows this on a My Shop phone with the address bar myshop.com/search, a search box holding "mug", a Sort: Price chip, and a caption with the request URL. The search box, chip, caption, and header chrome are mockup-only details; the snippet only has a heading, a button, and the list.

![HttpParams mockup](../images/2026-12-12-http-params.jpg)
