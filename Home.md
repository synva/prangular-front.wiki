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
      "url": "http://localhost:56009",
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