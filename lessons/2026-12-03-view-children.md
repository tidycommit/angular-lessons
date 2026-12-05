# viewChildren(): Find Many Children at Once

Today's tip is **viewChildren()**. You already met `viewChild()` for one element in your own template. When that template has several matching children, `viewChildren()` gives you a signal holding all of them. Because it's a signal, `computed()` can count or filter them and the screen updates on its own. The older form is the `@ViewChildren` decorator with a `QueryList`.

Here Ada's tabs screen has three cards, and a chip counts how many are open.

```ts
import { Component, computed, input, signal, viewChildren } from '@angular/core';

@Component({
  selector: 'app-card',
  template: `
    <h3>{{ name() }}</h3>
    <button (click)="open.set(!open())">{{ open() ? 'Close' : 'Open' }}</button>
  `,
})
export class Card {
  name = input.required<string>();
  open = signal(false);
}

@Component({
  selector: 'app-tabs',
  imports: [Card],
  template: `
    <h2>Ada's tabs</h2>
    <span>Open: {{ openCount() }} of {{ cards().length }}</span>
    @for (n of names; track n) { <app-card [name]="n" /> }
  `,
})
export class Tabs {
  names = ['Coffee Mug', 'Notebook', 'Desk Lamp'];
  cards = viewChildren(Card);
  openCount = computed(() => this.cards().filter(c => c.open()).length);
}
```

## On screen
The screen lists three cards — Coffee Mug, Notebook, and Desk Lamp — each with an Open button, and a line that reads "Open: N of 3". After you open two cards, that line shows "Open: 2 of 3", and those two buttons switch to Close. The mockup places this in a My Shop phone titled "Ada's tabs", adds product illustrations and short descriptions, a book icon on the chip, a tab bar, and a green caption that says viewChildren() found 3 cards. In the mockup all three buttons still say Open.

![viewChildren mockup](../images/2026-12-03-view-children.jpg)
