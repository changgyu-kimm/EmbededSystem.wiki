# 목차
* Pull up / Pull down 이란?
* RaspberryPi Practice
    * LED
    * Pull up 
    * Pull down
- - -

## Pull-up vs Pull-down

| **항목**            | **풀업(Pull-up)**                       | **풀다운(Pull-down)**                   |
|---------------------|----------------------------------------|-----------------------------------------|
| **기본 상태**       | HIGH (1)                                | LOW (0)                                 |
| **회로 구성**       | 3.3V ----[저항]---- GPIO ---- 스위치 ---- GND | GND ----[저항]---- GPIO ---- 스위치 ---- 3.3V |
| **평상시(스위치 해제)** | GPIO 핀 값: HIGH (1)                     | GPIO 핀 값: LOW (0)                     |
| **스위치 누름 시**  | GPIO 핀 값: LOW (0)                      | GPIO 핀 값: HIGH (1)                    |
| **활성화 신호**     | 스위치가 눌리면 LOW 상태로 변함          | 스위치가 눌리면 HIGH 상태로 변함        |
| **저항 연결 위치**  | GPIO와 3.3V 사이에 저항 연결             | GPIO와 GND 사이에 저항 연결             |
| **주로 사용되는 상황** | GND와 연결된 스위치, 안정적인 기본 HIGH 상태 유지 | 3.3V와 연결된 스위치, 기본 LOW 상태 유지 |

* **플로팅(floating)현상이란 영어 그래도 떠있는 상태로 신호가 0(LOW)과 1(HIGH) 사이에 애매한 위치에 떠 있기 때문에 발생하는 경우**

- - - 

## RaspberryPi Practice

### LED
1. 실습 코드    

![led1](https://github.com/user-attachments/assets/8d21d185-9263-4c8a-bb52-1231581c54b8)

2. 회로도    

<img width="1110" alt="스크린샷 2024-10-01 오후 7 19 34" src="https://github.com/user-attachments/assets/7c292ce9-ee91-46ae-95d7-46441ee67421">

3. 결과     

https://github.com/user-attachments/assets/5a4cc102-e3ac-43d8-8733-efdff63a78dd


![led2](https://github.com/user-attachments/assets/c0a8b185-4fa0-4cf2-b614-d6e9b0315cac)

* 코드 입력에 따라 led on/off 를 확인할 수 있음.

### Pull-up

1. 회로도.    

![3_up 회로도](https://github.com/user-attachments/assets/209c8e65-bef5-4826-8a4c-c5b208bdc8fc)     

2. 코드   

![3_up코드](https://github.com/user-attachments/assets/337191ca-7338-49bd-9988-72167cd1014a)

3. 결과

https://github.com/user-attachments/assets/6907cd36-61ac-4de8-b9f0-b1254e52087d

 
### Pull-down

1. 회로도    

![4_down 회로도](https://github.com/user-attachments/assets/b28291a2-9993-4445-b4d6-bf68b5860e98)

2. 코드    

![4_down 코드](https://github.com/user-attachments/assets/7629f8ec-16f2-4c72-add4-46cf28adef58)

3. 결과    

https://github.com/user-attachments/assets/6eb47c8e-1be8-47b8-93f5-295507bfe87a
