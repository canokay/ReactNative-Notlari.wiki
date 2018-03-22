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
      <View style={{ marginTop: 5 }}>
        {this.renderData()}
      </View>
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
## Post Görünümünü oluşturmak

Postta 3 adet bölüm var.

1. Post Başlığı
2. Post
3. Button

15. Bu yüzden 3 adet sub view oluşturuyoruz. 
### Detay.js
``` javascript
const Detay = ({ data }) => {
  return (
    <View style={containerStyle}>

      <View style={subContainerStyle}>
       <Text> Title </Text>
      </View>

      <View style={subContainerStyle}>
       <Text> Post </Text>
      </View>

      <View style={subContainerStyle}>
        <Text> Button</Text>
      </View>

      </View>

    );
};
``` 
16. Birden fazla style için const açıyoruz. Style const açıyoruz ve containerStyle, subContainerStyle yazıyoruz.
``` javascript

const Detay = ({ data }) => {
  const { containerStyle, subContainerStyle } = styles;
  return (
    <View style={containerStyle}>

      <View style={subContainerStyle}>
      <Text}>{data.title} </Text>
      </View>

      <View style={subContainerStyle}>
        
      </View>

      <View style={subContainerStyle}>
        
      </View>

      </View>

    );
};

const styles = {
    containerStyle: {
    borderWidth: 1,
    borderRadius: 2,
    borderColor: '#ddd',
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 2,
    elevation: 1,
    marginLeft: 5,
    marginRight: 5,
    marginTop: 10,

  },
  subContainerStyle: {
  borderBottomWidth: 1,
  padding: 5,
  backgroundColor: '#fff',
  justifyContent: 'flex-start',
  flexDirection: 'row',
  borderColor: '#ddd',
  position: 'relative'
}
}
``` 

***

## Image Kısmı
17. Image import edin.

``` javascript
import { Text, View, Image} from 'react-native';
``` 

18. Image styelı subview'a ekleyin.
``` javascript
 const { containerStyle, subContainerStyle, ImageStyle } = styles;
  return (
    <View style={containerStyle}>

      <View style={subContainerStyle}>
      <Text style={titleStyle}>{data.title} </Text>
      </View>

      <View style={subContainerStyle}>
        <Image style={ImageStyle} source={{ uri: data.image }} />
      </View>

      <View style={subContainerStyle}>
        
      </View>

      </View>

    );
};
``` 

#### 18-2. Projeyi Run ettiğimizde ekran kaymama sorunu:

Yukarıdaki Detay.js Kodlarını Liste.js'e import etmiştik.

Liste.js deki render() metoduna gelin 

``` javascript
render() {
    console.log('gelen data ' + this.state);
    console.log('render');
    return (
      <View style={{ marginTop: 5 }}>
        {this.renderData()}
      </View>
    );
  }
```  

Buradaki View tagini :
``` javascript
 <View style={{ marginTop: 5 }}>
        {this.renderData()}
      </View>
``` 
ScrollView'a çevirin.

``` javascript
return (
      <ScrollView style={{ marginTop: 5 }}>
        {this.renderData()}
      </ScrollView>
``` 

18-3. Son olarak App.js deki render() metodunu
``` javascript
render() {
    return (
      <View>
        <Header headerText={'Ornek Proje'}/>
        <liste />
      </View>
    );
  }
``` 
flex style ekleyin `style={{ flex:1 }}`

``` javascript
render() {
    return (
      <View style={{ flex:1 }}>
        <Header headerText={'Ornek Proje'}/>
        <liste />
      </View>
    );
  }
``` 

***

## Button Kısmı
19. Button.js oluşturun

import kısımlarını ekleyin:

``` javascript
import React from 'react';
import { Text, TouchableOpacity } from 'react-native';
``` 

20. const oluşturun.
``` javascript
const Button = () => {
  return (
    <Text> Satın Al </Text>
  );
};
export default Button;
``` 
21. Detay.js ' e import edin.
### Detay.js
``` javascript
import Button from './Button';
``` 

22. SubView içine Button companenti ekleyin.

``` javascript
<View style={subContainerStyle}>
         <Button />
      </View>
``` 

``` javascript
const Detay = ({ data }) => {
  const { containerStyle, subContainerStyle } = styles;
  return (
    <View style={containerStyle}>

      <View style={subContainerStyle}>
      <Text}>{data.title} </Text>
      </View>

      <View style={subContainerStyle}>
        <Image style={ImageStyle} source={{ uri: data.image }} />
      </View>

      <View style={subContainerStyle}>
         <Button />
      </View>
      </View>

    );
};
``` 

## Button Oluşturmak.

23. Button.js'e gidin TouchableOpacity import edin.

### Button.js

``` javascript
import { Text, TouchableOpacity } from 'react-native';
``` 
24. const a ekleyin
``` javascript
const Button = () => {
  return (
    <TouchableOpacity onPress={onPress}>
    <Text> Satın Al</Text>
    </TouchableOpacity>
  );
};
``` 
24. Style ekleyin:
``` javascript
const Button = (}) => {
  const { buttonStyle, textStyle } = styles;
  return (
    <TouchableOpacity onPress={onPress} style={buttonStyle}>
    <Text style={textStyle}> Satın Al </Text>
    </TouchableOpacity>
  );
};

const styles = {
  textStyle: {
      alignSelf: 'center',
      color: '#007aff',
      fontSize: 16,
      fontWeight: '600',
      paddingTop: 10,
      paddingBottom: 10
    },
    buttonStyle: {
      flex: 1,
      alignSelf: 'stretch',
      backgroundColor: '#fff',
      borderRadius: 5,
      borderWidth: 1,
      borderColor: '#007aff',
      marginLeft: 5,
      marginRight: 5
    }
};
``` 
24-2. Button içindeki yazıyı dynamic hale getirmek (Böylelikle tekrar button yazmayıp tek seferde kullanabilirsiniz):

Butona properyler ekleyin. 
``` javascript
const Button = ({ onPress, children }) => {
  const { buttonStyle, textStyle } = styles;
  return (
    <TouchableOpacity onPress={onPress} style={buttonStyle}>
    <Text style={textStyle}> {children} </Text>
    </TouchableOpacity>
  );
};
``` 

children nedir?: `<Text> Deneme </Text>` içerisindeki "Deneme" verisini getirir.

25. Detay.js deki button taglerine gelin
### Detay.js
Butona onPress ekleyip child ekleyin.
``` javascript
 <View style={subContainerStyle}>
        <Button onPress={() => console.log('tıklandı')}> SATIN AL! </Button>
      </View>
``` 

Bundan sonra `<Button onPress={() => console.log('tıklandı')}> Tagin İçindeki Kısım </Button>` gibi tag yazdığımızda Button.js e gidip Buttona Tagin İçindeki Kısım yazacak.


***
## Buttona tıklanınca URL'ye gitme:
26. Detay.js e Linking'i import edin.

``` javascript
import { Text, View, Image, Linking } from 'react-native';
``` 
27. Button oClick'e Linking ekleyin

(Çalışma mantığı: Linking.openURL(url) )
``` javascript
<View style={subContainerStyle}>
        <Button onPress={() => Linking.openURL(data.url)}> SATIN AL! </Button>
      </View>
``` 

***
05 Json Database Örneği dosyaları: https://github.com/canokay/ReactNative-Notlari/tree/master/05-JSON-Database/ornek

