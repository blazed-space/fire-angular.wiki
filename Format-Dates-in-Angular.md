Formatting date objects in Angular is relatively simple, using the [DayJS](https://day.js.org/en/) library.

1. Install dayjs
```sh
npm install dayjs
```
2. Create formate-date pipe (format-date.pipe.ts)
```ts
import { Pipe, PipeTransform } from '@angular/core';
import * as dayjs from 'dayjs';

@Pipe({ name: 'formatDate' })
export class FormatDatePipe implements PipeTransform {
 constructor() {}

 transform(value: any): string {
  return dayjs(value).format('DD/MM/YYYY');
 }
}
```
3. Insert the pipe into the declarations (in app.module.ts)
```ts
@NgModule({
 declarations: [
  ...
  FormatDatePipe,
  ...
 ]
})
```
4. Use in component.html like so:
```html
 ...
 <time class="text-sm text-gray-600">
  {{ post.publishedAt | formatDate }}
 </time>
 ...
```
### Sources
- [DayJS](https://day.js.org/en/)
- [Using Pipes](https://angular.io/guide/pipes)

