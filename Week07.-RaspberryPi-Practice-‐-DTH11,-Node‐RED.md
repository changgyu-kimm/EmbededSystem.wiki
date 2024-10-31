# 목차
* DTH11
    * 회로도
    * 소스코드
    * 실습
    * 에러발생
* Node-Red
    * GPIO LED
* Node-Red Dashboard
- - -

## DTH11 실습

#### 회로도     

![dth11 회로도](https://github.com/user-attachments/assets/4fd96da9-3566-4812-bfe4-6280abf72085)

* 온습도 센서 VCC : 1번 핀(3.3v)    
* 온습도 센서 GND : 6번 핀(Ground)    
* 온습도 센서 DAT : GPIO 4 (7번 핀)    

#### 소스코드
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

---
#### 오류발생 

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

7. 해결성공 [참조2](https://github.com/adafruit/Adafruit_Python_DHT)
```
sudo apt-get update
sudo apt-get install python3-pip
sudo python3 -m pip install --upgrade pip setuptools wheel
```
---
#### 실행 / 결과     
`python3 simpletest.py`     
![10](https://github.com/user-attachments/assets/ee503f04-c36d-4514-a1e8-0e9ea4940909)

- - -
## Node - RED 실습

1) Node-RED 설치    
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```
![1](https://github.com/user-attachments/assets/7e1e4694-f3dd-4fb2-9446-77386f22e251)

2) node-red-gpio 설치
```
cd ~/.node-red
npm install node-red-node-pi-gpio
```    

![11](https://github.com/user-attachments/assets/54441dd1-18df-40bb-9e3a-8c17ceb6b0fe)

3) node_red 실행    
`node-red`    

![2](https://github.com/user-attachments/assets/24eaaad3-cb2e-4b56-b7b6-48f3a29413ad)    

## GPIO LED
1) node-red를 실행 후 나오는 주소(http://127.0.0.1:1880/) 접속    

![3](https://github.com/user-attachments/assets/37970457-2d12-4efa-b33e-2914329e628d)     

2) iiot2k/node-red-gpiox 설치     

![4](https://github.com/user-attachments/assets/55d1a0d0-9bfb-4725-a258-e69a1e47f3a5)

3) 플로우 구성    

![9](https://github.com/user-attachments/assets/0eb34f38-f5be-4567-bf6b-cf6729385605)

3-1) inject 설정      

![5](https://github.com/user-attachments/assets/b11fa744-7b62-479f-ac4f-df66039430cb)    

![6](https://github.com/user-attachments/assets/77730b27-82ea-4371-9f82-6ebbd1c73848)

* 타입 : boolean
* 0,1 입력으로 on/off

3-2) rpi-gpio out node 설정    

![7](https://github.com/user-attachments/assets/37e40778-be72-4d8e-b5af-6fb0be1cf36d)     

* pin 32 설정    

3-3) gpio digital output 설정    

![8](https://github.com/user-attachments/assets/fd8989e3-5cac-411c-bc89-7174af010c59)    

#### 실행 결과

https://github.com/user-attachments/assets/b94476bd-20b7-4e29-bd14-ea4b3621e511

## Node-Red DashBoard
1) 라이브러리 설치     

* Dashboard 노드 설치     
`node-red-dashboard`

* DHT 센서 라이브러리 설치     
```
sudo npm install --unsafe-perm -g node-dht-sensor
sudo npm install --unsafe-perm -g node-red-contrib-dht-sensor
```

2) DHT 노드 구성    

![001](https://github.com/user-attachments/assets/0de2f9ba-037c-4b65-912e-d4c85a1325b2)    

3) 디버그 노드 구현    

![003](https://github.com/user-attachments/assets/f4f4e588-c5a2-45d7-9d93-2a00a62e4373)     

4) 게이지 노드 구현    

![004](https://github.com/user-attachments/assets/88bb256e-88a3-4a06-b4d4-b9d9fab1c355)

4-1) function 설정     
```
msg.payload = msg.humidity;
return msg;
```
5) 구현     

![002](https://github.com/user-attachments/assets/f726d335-c651-4464-ba91-78b7137b4e5d)

