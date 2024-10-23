# 목차
* DTH11
    * 회로도
    * 소스코드
    * 실습
    * 에러발생
* Node - RED
    * Node - RED LED
- - -

### DTH11 실습

* 회로도
![IMG_4048](https://github.com/user-attachments/assets/3e103c05-750e-44fe-9541-1bdb55a070aa)

* 소스코드
````
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print(f"Temp: {temperature_f:.1f}°F / {temperature_c:.1f}°C    Humidity: {humidity}%")
time.sleep(2.0)
````
1. 운영체제를 최신 상태로 업그레이드.    
```
sudo apt-get update    
sudo apt-get upgrade    
```
<img width="1216" alt="스크린샷 2024-10-23 오전 4 36 07" src="https://github.com/user-attachments/assets/c5cd84d1-972b-4c75-9ff1-c27349074a5b">     

2. 라이브러리 설치

2-1) Adafruit DHT 라이브러리 설치
```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
cd Adafruit_Python_DHT
sudo python setup.py install
```

![스크린샷 2024-10-23 오전 4 40 23](https://github.com/user-attachments/assets/aa732292-13e1-4c69-a0eb-158fa784e7b3)     

2-2) libgpiod 설치    
`sudo apt-get install -y libgpiod-dev`

<img width="795" alt="스크린샷 2024-10-23 오전 4 36 44" src="https://github.com/user-attachments/assets/77751403-72fd-4c5e-9575-a5ce91620e38">     


### 오류발생 

<img width="933" alt="스크린샷 2024-10-23 오전 5 07 59" src="https://github.com/user-attachments/assets/1e129d14-acab-4778-a03d-adc93cb0dcec">

#### 해결시도방법.

1. 필수 패키지 설치.     
```
sudo apt-get update
sudo apt-get install -y git build-essential autoconf automake libtool pkg-config
```
2. libgpiod 소스코드 / 설치
````
git clone https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git
cd libgpiod
./autogen.sh
./configure
make
sudo make install
````
3. 가상환경 설치
````
python3 -m venv ~/dht11_env
source ~/dht11_env/bin/activate
pip3 install adafruit-circuitpython-dht
````
4. pip 설치    
` sudo python3 -m pip install --force-reinstall adafruit-blinka`[참조1](https://github.com/adafruit/Adafruit_CircuitPython_NeoPixel/issues/43)    
설치 후 board 에러는 해결. 하지만 다른 오류 발생.

<img width="946" alt="스크린샷 2024-10-23 오전 6 03 00" src="https://github.com/user-attachments/assets/5389234b-5dbe-45c9-9b87-5c3cc34cb07e">

5. Adafruit_DHT 라이브러리 설치     
`sudo pip3 install Adafruit_DHT`

6. 강제 설치   
`pip install xyz --break-system-packages.`  

<img width="1089" alt="스크린샷 2024-10-23 오전 6 04 03" src="https://github.com/user-attachments/assets/e4db800c-83d3-4fe5-a7e8-a4cd1776a4ba">

* 경고문과 에러가 반복하면서 해결 실패.. 
* 해결법을 더 찾아보며 추후 수정...
### Node - RED 실습

1) Node-RED 설치    
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```
