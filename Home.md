globalErrorHandler.ts

``` javascript
import { Injector, Injectable, ErrorHandler } from '@angular/core';
import { Router } from '@angular/router';
import { Observable } from 'rxjs';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { environment } from '../../environments/environment';
import API from '../consts/api';
import * as util from 'util';
import { inspect } from 'util';

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {

  constructor (
    private injector: Injector,
    private http: HttpClient
  ) {
  }

  handleError (error) {
    const log = util.inspect(error);
    if (log.indexOf('ExpressionChangedAfterItHasBeenCheckedError') > 0) {
      console.log(log);
      return;
    }
    const headers = new HttpHeaders({ 'content-type': 'application/json' });
    const apiUrl = environment.endPoint + environment.baseApiUrl + API.LOG.WRITECLIENTLOG;
    const ps = { ClientLogDetail: log };
    this.http.post(apiUrl, ps, { headers }).subscribe();

    const router = this.injector.get(Router);
    if (router) {
      router.navigate(['systemerror', 'sth']);
    }
    throw error;
  }

}
```

module.ts

``` javascript
  providers: [
    {
      provide: ErrorHandler,
      useClass: GlobalErrorHandler
    }
  ]
```

dialog

``` html
<h1 mat-dialog-title cdkDrag cdkDragRootElement=".cdk-overlay-pane" cdkDragBoundary=".cdk-global-overlay-wrapper">
  <label cdkDragHandle><i class="fa fa-info-circle"></i>{{title}}</label>
  <button mat-icon-button mat-dialog-close tabindex="-1">
    <i class="fa fa-close" style="font-size: 20px"></i>
  </button>
</h1>
```

material.module.ts

```
import { DragDropModule } from '@angular/cdk/drag-drop';
```

launch.json

``` json
{
  "version": "1.0.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chrome against localhost",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceFolder}"
    },
    {
      "type": "chrome",
      "request": "attach",
      "name": "Unit tests",
      "address": "localhost",
      "port": 9222,
      "sourceMaps": true,
      "webRoot": "${workspaceRoot}",
      "pathMapping": {
        "/_karma_webpack_": "${workspaceRoot}"
      }
    }
  ]
}
```

karma.conf.js

``` javascript
module.exports = function (config) {
  config.set({
    basePath: '',
    frameworks: ['jasmine', '@angular-devkit/build-angular'],
    plugins: [
      require('karma-jasmine'),
      require('karma-chrome-launcher'),
      require('karma-jasmine-html-reporter'),
      require('karma-coverage-istanbul-reporter'),
      require('@angular-devkit/build-angular/plugins/karma')
    ],
    client: {
      clearContext: false // leave Jasmine Spec Runner output visible in browser
    },
    coverageIstanbulReporter: {
      dir: require('path').join(__dirname, './coverage/sats'),
      reports: ['html', 'lcovonly', 'text-summary'],
      fixWebpackSourcePaths: true
    },
    reporters: ['progress', 'kjhtml'],
    port: 9876,
    colors: true,
    logLevel: config.LOG_INFO,
    autoWatch: true,
    browsers: ['Chrome'],
    singleRun: false,
    restartOnFileChange: true,
    customLaunchers: {
      ChromeDebug: {
        base: 'Chrome',
        flags: [ '--remote-debugging-port=9222' ]
      },
      HeadlessChrome: {
        base: 'Chrome',
        flags: [
          '--headless',
          '--disable-gpu',
          '--remote-debugging-port=9222',
        ]
      }
    }
  });
};
```

package.json

```
"build": "ng build --prod --baseHref /smc/ --configuration=stg",
"test-debug": "ng test --browsers ChromeDebug",
"test-ci": "ng test --code-coverage --source-map=false --watch=false --no-progress --browsers=HeadlessChrome",
```

number-only.ts

``` javascript
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[numberOnly]'
})
export class NumberOnlyDirective {
  @Input() limitMax: number = null;
  @Input() limitMin: number = null;
  @Input() limitDigit: number = null;
  @Input() numberMacro: boolean = null;
  @Input() control: boolean = null;

  private specialKeys: Array<string> = ['Backspace', 'Delete', 'Tab', 'End', 'Home', 'ArrowLeft', 'ArrowRight'];

  constructor (private el: ElementRef) {
  }

  @HostListener('keydown', ['$event'])
  onKeyDown (event: KeyboardEvent) {
    if (this.specialKeys.indexOf(event.key) >= 0) {
      return;
    }
    if (this.control) {
      return;
    }

    const current: string = this.el.nativeElement.value;
    const next: string = current.slice(0, this.el.nativeElement.selectionStart) + event.key + current.slice(this.el.nativeElement.selectionEnd);

    if (next === '+' && this.limitMax != null && this.limitMax < 0) {
      event.preventDefault();
      return;
    } else if (next === '+') {
      return;
    }
    if (next === '-' && this.limitMin != null && this.limitMin >= 0) {
      event.preventDefault();
      return;
    } else if (next === '-') {
      return;
    }

    let pattern = null;
    if (this.limitDigit === 0) {
      pattern = new RegExp('^[+-]?([1-9]\\d*|0)$');
    } else if (this.limitDigit > 0) {
      pattern = new RegExp('^[+-]?([1-9]\\d*|0)(\\.\\d{0,' + this.limitDigit + '})?$');
    } else {
      pattern = new RegExp(/^[+-]?([1-9]\d*|0)(\.\d*)?$/);
    }
    if (next && pattern.test(String(next)) === false) {
      event.preventDefault();
    }
    if (
      (this.limitMax != null && this.limitMax >= 0 && Number(next) > this.limitMax)
      || (this.limitMin != null && this.limitMin <= 0 && Number(next) < this.limitMin)
    ) {
      event.preventDefault();
    }
  }
}
```

html

``` html
<input #numberInput matInput tabindex="0" numberOnly [limitMax]="max" [limitMin]="min" [limitDigit]="digit" [control]="control" (keydown.control)="control = true;" (keyup.control)="control = false;" />
```