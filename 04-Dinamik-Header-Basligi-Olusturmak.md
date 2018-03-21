Amaç:
1. Her sayfaydan header.js'e text gönderilecek.
2. Bu text Header Başlığı olacak.
Böylelikle Header başlığı dinamik olacak.

1. Header companentine props ekleyin.

* **İlk Yöntem Çoklu props göndermek**

## header.js
``` javascript
const Header = ({ props}) => {

  return (
    <View style={viewStyle}>
      <Text style={textStyle}> {props.headerText} </Text>
    </View>
  );
};
```
* **İkinci Yöntem (tek props vermek yalnızca tek props gönderilir)**
## header.js
``` javascript
const Header = ({ headerText}) => {
  return (
    <View style={viewStyle}>
      <Text style={textStyle}> {headerText} </Text>
    </View>
  );
};
```
2. headerText göndereceğimiz App.js e headerText verisini ekleyin.

## App.js
``` javascript
const App = () => (
    <Header headerText={'Anasayfa'} />
  </View>
```

***
04 Dinamik Header Basligi Olusturmak dosyaları: https://github.com/canokay/ReactNative-Notlari/tree/master/04-Dynamic-Header-Title/ornek