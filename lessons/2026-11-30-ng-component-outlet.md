# NgComponentOutlet: Swap a Component From a Variable

Today's tip is **`NgComponentOutlet`**. It lets a template pick which component to show by binding a component class, so you can swap a dashboard card without a long `@switch` of selectors. Import `NgComponentOutlet` from `@angular/common`, put it on an `ng-container`, and pass the class with `[ngComponentOutlet]`. Feed that component's inputs with `[ngComponentOutletInputs]`. The older way was `ViewContainerRef.createComponent()` (or `ComponentFactoryResolver` in even older code), which works, just with more wiring.

Here Ada's dashboard switches between a `SalesCard` and a `StockCard`. Each has its own inputs, and only the chosen card is created.

```ts
import { Component, input, signal, Type } from '@angular/core';
import { NgComponentOutlet } from '@angular/common';

@Component({
  selector: 'sales-card',
  template: `<h3>Today's sales</h3><p>{{ '$' + total() }}</p>`,
})
export class SalesCard {
  total = input.required<number>();
}

@Component({
  selector: 'stock-card',
  template: `<h3>Low stock</h3><p>{{ count() }} items</p>`,
})
export class StockCard {
  count = input.required<number>();
}

@Component({
  selector: 'app-dashboard',
  imports: [NgComponentOutlet],
  template: `
    <button (click)="showSales()">Sales</button>
    <button (click)="showStock()">Stock</button>
    <ng-container
      [ngComponentOutlet]="panel()"
      [ngComponentOutletInputs]="inputs()"
    />
  `,
})
export class Dashboard {
  panel = signal<Type<SalesCard | StockCard>>(SalesCard);
  inputs = signal<Record<string, unknown>>({ total: 128 });

  showSales() {
    this.panel.set(SalesCard);
    this.inputs.set({ total: 128 });
  }

  showStock() {
    this.panel.set(StockCard);
    this.inputs.set({ count: 3 });
  }
}
```

## On screen
Two buttons, Sales and Stock, and the Sales card showing "Today's sales" and $128. Tapping Stock replaces that card with "Low stock" and 3 items. The mockup places this in a My Shop phone as "Ada's dashboard", with the Sales button selected.

![NgComponentOutlet mockup](../images/2026-11-30-ng-component-outlet.jpg)
