Install keyboard plugin

```shell
$ ionic plugin add --save ionic-plugin-keyboard
$ npm install --save @ionic-native/keyboard
```

Set config app.module.ts

```typescript
imports: [
    IonicModule.forRoot(MyApp,{
      scrollAssist: false,
      autoFocusAssist: false
    })
]
```

Set disable in class

```typescript
import {Keyboard} from '@ionic-native/keyboard';

constructor(private keyboard: Keyboard) {
    keyboard.disableScroll(true);
}
```