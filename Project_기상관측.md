# Project01

### 하드웨어 

![IMG_4226](https://github.com/user-attachments/assets/7056005b-3f3b-4cbf-aa89-1e2c2a1d8778)

* Raspberry Pi 4
* bmp 280
* DHT11

### 회로도.   

![IMG_4228](https://github.com/user-attachments/assets/5e52c526-07f6-49db-9f95-13f2949e38d9)

### I2C 활성화 
1) rasp-config 실행.    
`sudo raspi-config`
2) Interface Options 선택     
    * "P5 I2C" 항목을 선택하고 **"Yes"**를 선택하여 I2C 인터페이스를 활성화.
3) 설정 저장 후 재부팅.   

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

* I2C 라이브러리
```
sudo apt update
sudo apt install -y i2c-tools python3-smbus python3-pip
pip3 install adafruit-circuitpython-bmp280
```

### Python3 예제 코드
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
* I2C 
```
from adafruit_bmp280 import Adafruit_BMP280_I2C
import board
import busio

# I2C 버스 초기화
i2c = busio.I2C(board.SCL, board.SDA)

# BME280 센서 초기화
bmp280 = Adafruit_BMP280_I2C(i2c)

# 데이터 출력
print(f"Temperature: {bmp280.temperature} °C")
print(f"Pressure: {bmp280.pressure} hPa")

```
### Python 코드
```
import time
import csv
from datetime import datetime
import board
import adafruit_dht
from adafruit_bmp280 import Adafruit_BMP280_I2C
import busio

# 센서 초기화
dht_device = adafruit_dht.DHT22(board.D4)  # DHT22 연결
i2c = busio.I2C(board.SCL, board.SDA)  # BMP280 연결
bmp280 = Adafruit_BMP280_I2C(i2c)

# CSV 파일 초기화
csv_file = "weather_data.csv"
header = ["timestamp", "temperature", "humidity", "pressure", "wind_speed"]

with open(csv_file, mode="w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(header)

print("데이터 수집 시작...")

while True:
    try:
        # 데이터 수집
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        temperature = dht_device.temperature
        humidity = dht_device.humidity
        pressure = bmp280.pressure
        wind_speed = 0.0  # TODO: 풍속계 구현 후 데이터 추가

        # 데이터 출력
        print(f"{timestamp} - Temp: {temperature}°C, Hum: {humidity}%, Pressure: {pressure}hPa, Wind: {wind_speed}m/s")

        # 데이터 CSV 파일에 저장
        with open(csv_file, mode="a", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([timestamp, temperature, humidity, pressure, wind_speed])

        # 주기 설정 (예: 5초마다)
        time.sleep(5)

    except RuntimeError as e:
        print(f"센서 오류: {e}, 재시도 중...")
        time.sleep(2)
    except KeyboardInterrupt:
        print("데이터 수집 종료")
        break

```

### 결과화면
* VNC를 통해 라즈베리 파이에 연결 실패 현상에 의해 프로젝트를 진행하지 못했다.    
  sd 카드를 초기화하고 처음부터 다시 해보려고 시도하였지만 결과는 동일하였다.

https://github.com/user-attachments/assets/db3faea7-dd76-4b5c-bd45-4a2d3177bdd0

