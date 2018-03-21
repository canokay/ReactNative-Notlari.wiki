
# Style oluşturma

syles const açın.
### header.js
``` javascript
const styles = {
  textStyle: {
    fontSize: 20
  }
};
``` 
1. Yöntem `<Text>` bloğuna style ekleyin.
``` javascript
const Header = () => {

  return (
      <Text style={styles.textStyle}> Örnek </Text>
  );
};
``` 
2. Yöntem tek styles kodu yazmak

``` javascript
const Header = () => {
  const { textStyle } = styles;
  return (
      <Text style={textStyle}> Anasayfa </Text>
      );
};
``` 

***

# View oluşturma
View'u Import edin.
## header.js
``` javascript
import { Text, View } from 'react-native';
``` 
Textboxu view içine alın.
## header.js
``` javascript
 return (
    <View>
      <Text style={textStyle}> Anasayfa </Text>
    </View>
  );
};
```

View'u style özellikleri verin.

``` javascript
const styles = {
  viewStyle: {
    backgroundColor: '#f8f8f8',
    height: 60,
    justifyContent: 'center',
    alignItems: 'center',
    paddingTop: 15,
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.2,
  }
};
``` 

View'a style verin
``` javascript
<View style={viewStyle}>
      <Text style={textStyle}> Anasayfa </Text>
    </View>
``` 

***
03 Bilesene Style Olusturma Dosyaları: https://github.com/canokay/ReactNative-Notlari/tree/master/03-Creating-Styles-for-Components/ornek