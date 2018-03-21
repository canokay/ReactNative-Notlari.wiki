## Sayfa Yapısı

Üç kısıma ayrılır
1. Import bölümü
2. Komopnent bölümü
3. Render Bölümü

***
# 1. Import Bölümü 
## React İmportu
``` javascript
import React, { Component } from 'react';
```
## React Native Kullanılan import
``` javascript
import {
  Platform,
  AppRegistry //React Native kullanılan Componentler yazılır
} from 'react-native';
```

***
# 2. Component Bölümü
## Merhaba Dünya yazdırma örneği için kullanılacak componentler
``` javascript
type Props = {};
export default class App extends Component<Props> {
  render() {
    return (
        <Text>
          Merhaba Dünya!
        </Text>
    );
  }
}
```

***
# 3. Render Bölümü
``` javascript
AppRegistry.registerComponent('ornekproje', () => App);
```


***
01 Merhaba Dunya Ekran Olusumu Dosyaları: https://github.com/canokay/ReactNative-Notlari/tree/master/01-HelloWorld/ornek