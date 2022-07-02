1. First, install Auth0 for Angular
```sh
npm install @auth0/auth0-angular
```

2. Next, register and configure the authentication module (add the following to app.module.ts)
```ts
...
import { AuthModule } from '@auth0/auth0-angular';
...
imports: [
...
    // Import the module into the application, with configuration
    AuthModule.forRoot({
      domain: 'YOUR_DOMAIN',
      clientId: 'YOUR_CLIENT_ID'
    }),
...
],
```

3. Then, you can add the login action to your application (start with component.ts):
```ts
...
import { AuthService } from '@auth0/auth0-angular';
...
export class ExampleComponent {
  // Inject the authentication service into your component through the constructor
  constructor(public auth: AuthService) {}
}
```

4. Add the login action to your HTML file (component.html) as follows:
```html
...
<button (click)="auth.loginWithRedirect()">Log in</button>
...
```

5. Add the following to handle log-out:
```html
...
<ng-container *ngIf="auth.isAuthenticated$ | async; else loggedOut">
  <button (click)="auth.logout()">
	Log out
  </button>
</ng-container>

<ng-template #loggedOut>
  <button (click)="auth.loginWithRedirect()">Log in</button>
</ng-template>
...
```

6. Add the following to show user profile information:
```html
<ul *ngIf="auth.user$ | async as user">
	<li>{{ user.name }}</li>
	<li>{{ user.email }}</li>
</ul>`
```

7. Add the following to app-routing.module.ts to setup protected routes:
```ts
...
import { AuthGuard } from '@auth0/auth0-angular';
...
const routes: Routes = [
...
{ path: 'profile', component: ProfileComponent, canActivate: [AuthGuard] },
...
];
...
```

### Sources
- [Auth0 & Angular Quickstart](https://auth0.com/docs/quickstart/spa/angular/01-login)