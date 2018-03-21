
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
``` javascript
import { Text, View } from 'react-native';
``` 

## header.js
``` javascript
 return (
    <View style={viewStyle}>
      <Text style={textStyle}> Anasayfa </Text>
    </View>
  );
};