# Child routes and nested `<router-outlet />`

Today's tip is **child routes**. When part of a page stays put (a header, a tab bar) and only the inside changes, give the parent route a `children` array. The parent component holds a second `<router-outlet />`, and the matching child renders there. The URL reads naturally: `/account/orders`. The older habit was a module with `RouterModule.forChild()`. Today you can nest plain route arrays, and each piece can be lazy-loaded.

```ts
import { Routes } from '@angular/router';
import { Account } from './account';
import { Profile } from './profile';
import { Orders } from './orders';
import { Settings } from './settings';

export const routes: Routes = [
  {
    path: 'account',
    component: Account,
    children: [
      { path: '', redirectTo: 'orders', pathMatch: 'full' },
      { path: 'profile', component: Profile },
      { path: 'orders', component: Orders },
      { path: 'settings', component: Settings },
    ],
  },
];
```

```ts
import { Component } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-account',
  imports: [RouterLink, RouterLinkActive, RouterOutlet],
  template: `
    <h2>Ada's account</h2>
    <nav>
      <a routerLink="profile" routerLinkActive="active">Profile</a>
      <a routerLink="orders" routerLinkActive="active">Orders</a>
      <a routerLink="settings" routerLinkActive="active">Settings</a>
    </nav>
    <router-outlet />
  `,
})
export class Account {}
```

## On screen
The parent shows the heading "Ada's account" and a Profile / Orders / Settings nav, with the matching child rendered in the nested outlet (Orders is the default). The mockup places this in a My Shop phone, leaves off the "Ada's account" heading, and shows the Orders child as two cards: Order #41 Coffee Mug $12 Delivered (May 18, 2024) and Order #42 Notebook $8 Shipped (May 16, 2024), plus a cart badge, a myshop.com address bar, and a red theme. Tapping a tab swaps only the area under the nav.

![Child routes mockup](../images/2026-12-07-child-routes.jpg)
