# Project01

### 하드웨어 

![IMG_4226](https://github.com/user-attachments/assets/7056005b-3f3b-4cbf-aa89-1e2c2a1d8778)

* Raspberry Pi 4
* bmp 280
* DHT11

### 라이브러리 설치

* DHT11 라이브러리
`pip install Adafruit_DHT`

* BMP 280 라이브러리
`pip install adafruit-circuitpython-bmp280`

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