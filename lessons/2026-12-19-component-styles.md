# Component styles: CSS that stays inside its component

Good morning! Today's tip is **component styles**. Every component can carry its own CSS, either inline in the `styles` property of `@Component` or in a separate file named with `styleUrl`. The nice part is that Angular keeps those styles **scoped** to the component by default. A rule like `.name { font-weight: 700; }` inside `ProductCard` only matches elements in `ProductCard`'s own template, even if another component on the page uses the same class name. So you can pick simple class names without worrying that they'll leak into the rest of the app.

To style the component's own tag, the `<app-product-card>` element itself, use the special `:host` selector. This default behavior is called emulated encapsulation (`ViewEncapsulation.Emulated`). Older code often lists stylesheets with the plural `styleUrls: ['./product-card.css']`, which still works. On October 27 we used style binding to change one CSS property from data; component styles are the fixed look that lives with the component.

Here Ada's picks page shows two `ProductCard` components, Coffee Mug and Notebook. Each card gets the card's light background, rounded border, and "New" badge. The page heading "Ada's picks" and the plain "Ada's picks" line below the cards also use `class="name"`, but the card's `.name` rule doesn't reach them, so they keep their normal look.

```ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-product-card',
  template: `
    <p class="name">{{ name() }}</p>
    <p class="price">{{ price() }}</p>
    <span class="badge">New</span>
  `,
  styles: `
    :host {
      display: block;
      position: relative;
      background: #f3f6fb;
      border: 1px solid #d5deea;
      border-radius: 16px;
      padding: 16px 20px;
      margin-bottom: 12px;
    }
    .name { font-weight: 700; margin: 0 0 4px; }
    .price { margin: 0; }
    .badge {
      position: absolute;
      top: 28px;
      right: 20px;
      background: #1b2433;
      color: white;
      border-radius: 10px;
      padding: 6px 14px;
    }
  `,
})
export class ProductCard {
  name = input.required<string>();
  price = input.required<string>();
}

@Component({
  selector: 'app-picks',
  imports: [ProductCard],
  template: `
    <h2 class="name">Ada's picks</h2>
    <app-product-card name="Coffee Mug" price="$12" />
    <app-product-card name="Notebook" price="$8" />
    <p class="name">Ada's picks</p>
  `,
})
export class PicksPage {}
```

## On screen
The template shows the heading "Ada's picks", then two cards. The first card shows "Coffee Mug" in bold, "$12" under it, and a dark "New" badge on the right. The second card shows "Notebook" in bold, "$8", and the same "New" badge. Below the cards is a plain line, "Ada's picks", in normal weight, because the card's `.name` style stays inside the cards. The mockup places this in a My Shop phone. The heading's large bold size comes from normal heading styling, and the phone frame and header are mockup-only details.

![Component styles mockup](../images/2026-12-19-component-styles.jpg)
