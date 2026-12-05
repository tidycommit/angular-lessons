# HTTP Error Handling: retry and catchError

Today's tip is **HTTP error handling** with RxJS. Network calls fail: Wi‑Fi drops, servers hiccup. Instead of letting your screen break, pipe the request through `retry(2)` to quietly try again, then `catchError` to turn the final failure into something friendly, such as an error message and an empty list. The older approach is a `subscribe({ error })` callback in every component, which scatters the handling.

Here Ada's orders screen loads orders, retries twice, and falls back to an error message that her screen shows.

```ts
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, of, retry } from 'rxjs';

@Component({
  selector: 'app-orders',
  template: `
    <h2>Ada's orders</h2>
    @if (failed()) {
      <p>Couldn't load orders. Try again.</p>
    } @else {
      @for (o of orders(); track o) { <p>{{ o }}</p> }
    }
  `,
})
export class Orders {
  private http = inject(HttpClient);
  failed = signal(false);
  orders = toSignal(
    this.http.get<string[]>('/api/orders').pipe(
      retry(2),
      catchError(() => { this.failed.set(true); return of([]); }),
    ),
    { initialValue: [] },
  );
}
```

## On screen
When the request fails three times in a row, Ada's orders shows "Couldn't load orders. Try again." instead of a list. The mockup places this in a My Shop phone as a warning card that also says it tried 3 times, plus a Try again button, the retry caption, and a green note about retry(2).

![HTTP error handling mockup](../images/2026-12-02-http-error-handling.jpg)
