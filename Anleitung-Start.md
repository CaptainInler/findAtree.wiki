# Die App von Begin
## Firebase
1. Das json des [Baumkatasters der Stadt Zürich](https://data.stadt-zuerich.ch/dataset/baumkataster) herunterladen
2. Eine Echtzeitdatenbank (Realtimedatabase) in [Firebase](firebase.google.com) erstellen
3. Das Json in die Echtzeitdatenbank importieren
4. In Firebase Leserechte für die DB zuweisen (Nicht zwingend, aber auch nicht falsch). Unter Datenbank im Reiter "Regeln":
```
{
  "rules": {
    ".read": true,
    ".write": false
  }
}
``` 

## Code
1. Angular installieren
2. Neue App erstellen `ng new findatree`
3. Angularfire2 und Firebase4.8.0 (**4.8.1 hat einen Bug!**) installieren `npm install angularfire2 firebase@4.8.0 --save`
4. Die Dateien wie folgt ersetzen: 

`environment.ts`

Die Angaben sind in Firebase in der Projektübersicht unter "Firebase zu meiner Web-App hinzufügen" zu entnehmen.
```
export const environment = {
  production: false,
  firebase: {
    apiKey: "xxxxxxxxxxxx",
    authDomain: "xxxxxxxxxxxx",
    databaseURL: "xxxxxxxxxxxx",
    projectId: "xxxxxxxxxxxx",
    storageBucket: "xxxxxxxxxxxx",
    messagingSenderId: "xxxxxxxxxxxx"
  }
};
```

`app.component.ts`
```
import { Component } from '@angular/core';
import { AngularFireDatabase } from 'angularfire2/database';
import { Observable } from 'rxjs/Observable';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  items: Observable<any[]>;
  constructor(db: AngularFireDatabase) {
    this.items = db.list('features', ref => ref.limitToFirst(10)).valueChanges();
  }
}
```

`app.module.ts`
```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import { AngularFireModule } from 'angularfire2';
import { environment } from '../environments/environment';
import {AngularFireDatabaseModule} from 'angularfire2/database';

@NgModule({
  imports: [
    BrowserModule,
    AngularFireModule.initializeApp(environment.firebase, 'findAtree'),
    AngularFireDatabaseModule
  ],
  declarations: [ AppComponent ],
  bootstrap: [ AppComponent ]
})
export class AppModule {}
```

`app.component.html`
```
<ul>
  <li *ngFor="let item of items | async">
    {{ item.geometry.coordinates[0][0] | json }},
    {{ item.geometry.coordinates[0][1] | json }}
  </li>
</ul>

```