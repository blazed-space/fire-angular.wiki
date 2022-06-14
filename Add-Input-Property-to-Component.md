In Angular, you can dynamically or statically pass data to components using a "Input" property. This allows you to pass data or a variable to the component.

1. Add import to component.ts:
```ts
import { ... Input ... } from '@angular/core';
```
2. Add the input parameter, right after the class declaration:
```ts
@Input() page = '/default';
``` 
3. Finally, you can use the input within the component.html file:
```html
<app-component [page]="id"></app-component>
```