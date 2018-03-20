## Header Bileşeni oluşturma

1. src folderı oluştur.
2. src/components folderı oluştur.
3. src/components/Header.js header.js'i oluştur.

### header.js
#### Import satırları
``` javascript
import React from 'react';
import { Text, View } from 'react-native';
```
#### copmonent satırı
``` javascript
const Header = () => {
  return (
      <Text> Anasayfa </Text>
  );
};
```
## Headerı export edip başka bir js'e yollamak

1. header.js en alt satıra **Render değil Export** kodunu yaz.
``` javascript
export default Header;
```
2. App.js e import etmek
  1. App.js importu aşağıdaki gibidir.

### App.js
``` javascript
// import bölümü
import React, { Component } from 'react';
import {
  Text,
  AppRegistry
} from 'react-native';
``` 
bu satırlara ` import Header from './src/components/Header'; ` import satırını ekleyin.
### App.js
``` javascript
// import bölümü
import React, { Component } from 'react';
import {
  Text,
  AppRegistry
} from 'react-native';
import Header from './src/components/Header';
``` 
3. App.js de `<Header />` ekleyin.
### App.js
``` javascript
// Komponent satırları
const App = () => (
    <Header  />
);
``` 

***


