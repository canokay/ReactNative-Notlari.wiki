1. src\components\ klasörde Liste.js component'ini oluşturun.

## Liste.js
``` javascript
import React from 'react';
import {
  Text,
  View
} from 'react-native';

const Header = () => {
  return (
    <View>
      <Text> Örnek Proje Liste Sayfası </text>

    </view>
  );

}
```

2. App.js'e List.js'i import edin.
## App.js
``` javascript
import Liste from './src/components/Liste';
```

3. const App'e `<Liste />` ekleyin. Hata almamak için `<View> </View>` tagı ekleyin ve View tagını import edin.
``` javascript
import Liste from './src/components/Liste';

const App = () => (
  <View>
    <Header headerText={'Anasayfa'} />
    <Liste />
  </View>
);
```
***
4. Liste.js e json servisine bağlanmak için Component'ı import edin.
``` javascript
import React, { Component } from 'react';
``` 
5. const u classa çevirin.
### const
``` javascript
const Header = () => {
  return (
    <View>
      <Text> Örnek Proje Liste Sayfası </text>

    </view>
  );

}
``` 
### class a çevrilmiş hali
``` javascript
class Liste extends Component {
  render() {
    return(
      <View>
        <Text> Örnek Proje Liste Sayfası </text>
      </view>
    );
  }
}
``` 

***
## Config etmek

***
6. Network Request framework kur.
* NPM Terminalini açın.
* Proje dizilimine gidin.
* Terminale `npm install --save axios` yazıp indirin.
* Liste.js içine axiosu import edin

``` javascript
import axios from 'axios';
``` 

7. Liste class'ına axios ekleyin.

``` javascript
class Liste extends Component {
  componentWillMount() {
    axios.get('https://rallycoding.herokuapp.com/api/music_albums')
    .then(response => this.setState({ data: response.data }));
  }
```
Böylelikle Json data urlimizdeki datalara ulaşmış oluruz.

8. Dataları çekmek için classa `state = { data: [] };` ekleyin

``` javascript
class Liste extends Component {
  state = { data: [] };
  componentWillMount() {
    axios.get('https://rallycoding.herokuapp.com/api/music_albums')
    .then(response => this.setState({ data: response.data }));
  }
```
9. Title datasını render etmek için renderData() metodunu açın.

``` javascript
 renderData() {
    return this.state.data.map((responseData, Id) =>
    <Text> responseData.title </Text>
  );
}
``` 

10. Ana renderımıza renderData()yı ekliyoruz `{this.renderData()}` 
``` javascript
render() {
    console.log('gelen data ' + this.state);
    console.log('render');
    return (
      <ScrollView style={{ marginTop: 5 }}>
        {this.renderData()}
      </ScrollView>
    );
  }
``` 

10.2. Text'e id verin.
``` javascript
 renderData() {
    return this.state.data.map((responseData, Id) =>
    <Detay key={Id} data={responseData} />
  );
  }
``` 

***
# Timeline'daki postları oluşturma Detay.js
11. Timeline için gerekli importları yaz:
## Detay.js
``` javascript
import React from 'react';
import { Text, View, } from 'react-native';
import Button from './Button';
``` 
12. Consrati yazın.
``` javascript
const Detay = (props) => {
  const { 
  return (
      <Text>{props.data.title} </Text>

    );
};

export default Detay;
```

13. Gönderilecek title'ı componente ekle.

``` javascript
const Detay = (props) => {
  return(
    <Text>{props.data.title}</Text>
  );
};
```
14. Liste.js'e import et.
## Liste.js
``` javascript
import Detay from './Detay';
``` 
15. return ile gönderdiğimiz title datalarını Detay.js ile göndermek için renderData() metoduna gönderin.
``` javascript
renderData() {
    return this.state.data.map((responseData, Id) =>
    <Detay key={Id} data={responseData} />
  );
``` 
