# Project01

### 하드웨어 

![IMG_4226](https://github.com/user-attachments/assets/7056005b-3f3b-4cbf-aa89-1e2c2a1d8778)

* Raspberry Pi 4
* bmp 280
* DHT11

### 라이브러리 설치

* DHT11 라이브러리     
`git clone https://github.com/adafruit/Adafruit_Python_DHT.git`     
`cd Adafruit_Python_DHT`    
`sudo python setup.py install`    

* BMP 280 라이브러리     
`git clone https://github.com/adafruit/Adafruit_CircuitPython_BMP280.git`    
`cd Adafruit_CircuitPython_BMP280`    
`pip install -r requirements.txt`    
`sudo python3 setup.py install`    


### Python3 코드
* DHT11
```
import Adafruit_DHT
sensor = Adafruit_DHT.DHT22
pin = 4  # 데이터 핀 연결된 GPIO 번호
humidity, temperature = Adafruit_DHT.read_retry(sensor, pin)
print(f"Temperature: {temperature:.1f}°C, Humidity: {humidity:.1f}%")
```
* BMP 280
```
import board
import adafruit_bmp280
i2c = board.I2C()
bmp280 = adafruit_bmp280.Adafruit_BMP280_I2C(i2c)
print(f"Pressure: {bmp280.pressure:.1f} hPa")

```