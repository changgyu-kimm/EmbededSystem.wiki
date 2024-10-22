# 목차
* DTH11
* Node - RED
    * Node - RED LED
- - -

### DTH11 실습
1. 운영체제를 최신 상태로 업그레이드.    
    ```
    sudo apt-get update    
    sudo apt-get upgrade    
    ```
2. 라이브러리 설치  
2-1) Adafruit DHT 라이브러리 설치
    ```
    git clone https://github.com/adafruit/Adafruit_Python_DHT.git     
    cd Adafruit_Python_DHT     
    sudo python setup.py install
    ```

    2-2) libgpiod 설치    
    `sudo apt-get install -y libgpiod-dev`





### Node - RED 실습