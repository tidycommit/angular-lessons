# Wildcard routes: a "Page not found" for unknown URLs

Today's tip is **wildcard routes**. Sometimes someone opens a URL your app doesn't know, like `/gift-cards`. Add one route whose path is `**`, and put it **last** in the routes array. The router checks routes from top to bottom, so if nothing earlier matches, `**` catches whatever is left and shows your Not Found page. You could put `redirectTo: ''` on that route and quietly send people home, but a small "Page not found" screen tells them what happened. Older apps used the same `**` path; they just registered the routes with `RouterModule.forRoot()`.

```ts
import { Routes } from '@angular/router';
import { Home } from './home';
import { Products } from './products';
import { NotFound } from './not-found';

export const routes: Routes = [
  { path: '', component: Home },
  { path: 'products', component: Products },
  { path: '**', component: NotFound }, // keep this last
];
```

```ts
import { Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-not-found',
  imports: [RouterLink],
  template: `
    <p class="code">404</p>
    <h2>Page not found</h2>
    <p>That page isn't in My Shop.</p>
    <a routerLink="/" class="button">Back to shop</a>
  `,
})
export class NotFound {}
```

## On screen
Opening `/gift-cards` matches no earlier route, so the wildcard shows the Not Found page: "404", the heading "Page not found", the line "That page isn't in My Shop.", and a "Back to shop" link that goes to `/`. The mockup places this in a My Shop phone, with "404" in large red text, a red Back to shop button, the address bar reading myshop.com/gift-cards, the hamburger menu, and the cart badge showing 2.

![Wildcard routes mockup](../images/2026-12-09-wildcard-routes.jpg)
