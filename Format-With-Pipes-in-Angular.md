## Date Pipe
Formatting date objects in Angular is relatively simple, using the [DayJS](https://day.js.org/en/) library.

1. Install dayjs
```sh
npm install dayjs
```
2. Create format-date pipe (format-date.pipe.ts)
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

## Snip String if Greater than a Certain Length Pipe
1. Create stringlength pipe (stringlength.pipe.ts)
```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'stringLength' })
export class StringLengthPipe implements PipeTransform {
 constructor() {}

 transform(value: any, maxLength?: number): string {
  if (!maxLength) { maxLength = 20; }
  if(value.length > maxLength){
    return value.slice(0, maxLength) + "...";
  }
  return value; 
 }
}
```
2. Insert the pipe into the declarations (in app.module.ts)
```ts
@NgModule({
 declarations: [
  ...
  StringLengthPipe,
  ...
 ]
})
```
3. Use in component.html like so:
- Default (20 characters or less)
```html
 ...
 <span>
  {{ user.name | stringLength }}
 </span>
 ...
```
- Custom character length (12 characters or less)
```html
 ...
 <span>
  {{ user.name | stringLength: 12 }} 
 </span>
 ...
```

### Sources
- [Pipe Arguments](https://stackoverflow.com/questions/36816788/how-do-i-call-an-angular-2-pipe-with-multiple-arguments)
- [Slice String](https://www.tutorialspoint.com/typescript/typescript_string_slice.htm)
- [String Length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length)

## Bytes to KB/MB/GB/TB Pipe
1. Create getmb pipe (getmb.pipe.ts)
```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'getMb' })
export class GetMbPipe implements PipeTransform {
 constructor() {}

 transform(value: any): string {
  var result: string = "";
  //convert to number
  var bytes: number = +value;
  //raise to the negative 6th power
  var kb: number = bytes / 1000;
  var mb: number = 0;
  var gb: number = 0;
  var tb: number = 0;
  result = `${kb} KB`;
  //check whether or not to also get MB/GB/TB value
  if(kb >= 1000){
    mb = kb / 1000;
    result = `${mb} MB`;
    if(mb >= 1000){
        gb = mb / 1000;
        result = `${gb} GB`;
        if(gb >= 1000){
            tb = gb / 1000;
            result = `${tb} TB`;
        }
      }
  }

  return result; 
 }
}
```
2. Insert the pipe into the declarations (in app.module.ts)
```ts
@NgModule({
 declarations: [
  ...
  GetMbPipe,
  ...
 ]
})
```
3. Use in component.html like so:
```html
 ...
 <span>
  {{ fileSize | getMb }}
 </span>
 ...
```

### Sources
- [String to number in TS](https://stackoverflow.com/questions/14667713/how-to-convert-a-string-to-number-in-typescript)
- [Google Unit Converter](https://support.google.com/websearch/answer/3284611?hl=en#unitconverter)