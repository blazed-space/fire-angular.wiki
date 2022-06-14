Since Google makes Firebase and Angular, they have made it simple to use Firestore database elements with Angular, with the [AngularFire](https://www.npmjs.com/package/@angular/fire) libary.

1. First, install AngularFire:
```sh
ng add @angular/fire
```
2. Next, follow the prompts to automatically bootstrap your Angular application with the necessary config options.
3. You can use it as follows, in any component:
```ts
import { Firestore, collectionData, collection } from '@angular/fire/firestore';
import { Observable } from 'rxjs';

interface Item {
 name: string,
 ...
};

@Component({
 selector: 'app-root',
 template: `
  <ul>
   <li *ngFor="let item of item$ | async">
    {{ item.name }}
   </li>
  </ul>
`
})
export class AppComponent {
 item$: Observable<Item[]>;
 constructor(firestore: Firestore) {
  const collection = collection(firestore, 'items');
  this.item$ = collectionData(collection);
 }
}	
```
4. You may also need to update the rules for your Firestore DB:
```
 rules_version = '2';
 service cloud.firestore {
  match /databases/{database}/documents {
   match /{document=**} {
    allow read;
    allow write: if request.auth.uid != null;
   }
  }
 }
```
