import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'sortText'
})
export class SortTextPipe implements PipeTransform {

  transform(str: any, args?: Number): any {
    const regex = /\s+/gi;
    const length = str.trim().replace(regex, ' ').split(' ').length;
    console.log(length);
    const arr = str.split(' ');
    console.log(arr.length);
    let string = '';
     for (let i = 0; i < length; i++) {
       if ( i < args ) {
          string += ' ' + arr[i];
       } else {
        break;
       }
     }

    if ( args >= length) {
      string = string;
    } else {
      string = string + ' ...';
    }
    return string;
  }

}
