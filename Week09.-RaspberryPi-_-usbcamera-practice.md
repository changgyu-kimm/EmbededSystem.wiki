# 목차
* 구성
* 실습
* Node-RED

- - -
## 구성

![0](https://github.com/user-attachments/assets/92bcecdc-caa0-455a-b09e-23a8a551e863)

- - -

## 실습

### 1) 소프트웨어 설치
```
sudo apt-get install fswebcam
```

![1](https://github.com/user-attachments/assets/e6c550dd-5509-4178-97b7-7f3d61134989)

### 2) 카메라 연결 확인
```
v4l2-ctl --list-devices
```

![2](https://github.com/user-attachments/assets/9ac6728e-2e57-4a08-bbfd-8cc06080432b)

### 3) 카메라 테스트
```
fwsebcam -d /dev/video0 test_image.jpg
```

![3](https://github.com/user-attachments/assets/5251b4cb-f86f-47b7-8b99-8b99ec9a4811)

### 3-1) 테스트 화면 

![3](https://github.com/user-attachments/assets/7eb4cab2-366c-41c1-9708-0d2784e463b3)

![4](https://github.com/user-attachments/assets/d4be281b-2398-42e4-ab34-8d7745a35051)

* 테스트 파일이 저장되어 있는 것을 확인할 수 있음.

- - -

## Node-RED

### 1) 노드 설치

![5](https://github.com/user-attachments/assets/12bf5c50-25d7-4536-b33b-46de79680261)

* node-red-node-contrib-image-output

![6](https://github.com/user-attachments/assets/2cba0300-a0d9-4381-9d29-1b3b125e8be8)

* node-red-node-contrib-usbcamera

![7](https://github.com/user-attachments/assets/b9c97163-b35e-47bc-aac5-83005c59b500)

* node-red-node-base64

### 2) 전체 구성도

![14](https://github.com/user-attachments/assets/82985c33-0203-4a49-9eb9-72d0bc73f558)

### 3) 대시보드 설정

#### 3-1) chart의 노드 수정

![8](https://github.com/user-attachments/assets/f311cbf3-bd7e-4c48-8810-7c80d4adcf7f)

#### 3-2) chart의 노드 수정

![8](https://github.com/user-attachments/assets/6e9b11e9-b877-43ff-a200-0e8283919ff6)

#### 3-3) usbcamera의 노드 수정

![9](https://github.com/user-attachments/assets/cbf5f974-0a9e-458c-8d66-54e1b029b5ca)

#### 3-4) image의 노드 수정

![10](https://github.com/user-attachments/assets/5956641f-642a-4ebc-9a27-baa08d1d4198)

#### 3-5) image preview의 노드 수정

![10](https://github.com/user-attachments/assets/ab960a74-4288-4d9e-b9f4-691a19b783d0)

#### 3-6) base64의 노드 수정

![11](https://github.com/user-attachments/assets/28cac415-437c-4ba8-9229-2c6c076ebfe0)

#### 3-7) 주황색 template의 노드 수정

![12](https://github.com/user-attachments/assets/6be11390-17e0-46d1-8bbf-a23a6fe9fd00)

* Syntax Highlight = HTML 로 변경 후 아래 내용 삽입.     

```
<img src="data:image/jpeg;base64,{{payload}}" alt="Image" style="max-width: 100%;">
```

#### 3-8) 파랑색 template의 노드 수정

![13](https://github.com/user-attachments/assets/191ecf2a-6129-4b4c-8c16-656fca9e303c)

### 결과화면 

![15](https://github.com/user-attachments/assets/0305e822-4850-49db-b945-bdecb19ed9d4)
