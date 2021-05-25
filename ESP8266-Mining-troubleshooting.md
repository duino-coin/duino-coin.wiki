#### Problem: 
Compilation error:
```
ESP8266_Code:28:17: error: 'experimental' has not been declared
 using namespace experimental::crypto;
```
#### Solution:
Update your ESP8266 Core for Arduino IDE to the latest version ([how-to](https://github.com/esp8266/Arduino#installing-with-boards-manager)).