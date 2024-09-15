### 목차
*
*
*
* Raspberry pi install
- - -






## Raspberry Pi install    
# os 설치

* Raspberry pi 이미지 화면    

![os1](https://github.com/user-attachments/assets/c72699ca-960c-4a1c-93e2-69b17f3b4b98)

* 1번 - 디바이스 설정.  

![os2](https://github.com/user-attachments/assets/3cdd646c-e403-4c98-92be-4a40d2d6c69f)

* 2번 - 운영제체 설정.  

![os3](https://github.com/user-attachments/assets/380e3e72-518a-40f5-86aa-fddf9986412e)

* 3번 - 저장소 설정.   

![os4](https://github.com/user-attachments/assets/514cbeed-9af1-42c9-9a63-7bcf6a1c1e61)

* 세부 설정 - "설정 편집하기" 선택.    

![os5](https://github.com/user-attachments/assets/737a7614-fa55-440f-8dbe-fa1bdf28d42c)

* 세부 설정1 - 일반.   

![os6](https://github.com/user-attachments/assets/cec7fca0-352b-4915-962a-957547835837)

* 세부 설정2 - 서비스.   

![os7](https://github.com/user-attachments/assets/93a5576d-32b1-4281-9dec-1fb3a4a8752d) 

* 설치 완료.   

![os8](https://github.com/user-attachments/assets/223ede19-6fee-479e-9793-707350de283f)

![os9](https://github.com/user-attachments/assets/7ec66e46-0aa3-49d8-8b95-0305c9cecbf9)

* 설치 후 터미널 실행 후 아래 명령어 실행.     

1. `ssh pi@raspberrypi.local` 

2. 실행 중 "Are you sure you want to continue connectig(yes/no/[fingerprint])?" 문구 시 yes 입력.   

3. " pi@raspberrypi.local password: " 문구 시 비밀번호 입력

![t1](https://github.com/user-attachments/assets/96d4336d-9c85-4652-b0f1-b3f591746bc0)

* 실행 후 라즈베리 파이에 연결 된 ip 주소를 명령어를 통해 확인.   
* 명령어 `ifconfig`   

![t2](https://github.com/user-attachments/assets/9a9bc32b-23fe-4c68-bb2b-88d6550031c2)

* 원격 데스크톱 사용을 위한 설정.   

* 명령어 'sudo apt-get install xrdp' 실행.   
* 실행 중 `Do you want to continue? [Y/n]` 문구 시 y 입력.   

![t3](https://github.com/user-attachments/assets/ac567d36-d791-470a-962b-8247250721ba)

* App store에서 " Microsoft Remote Desktop " 설치.   

![t4](https://github.com/user-attachments/assets/96c3ecd7-ac39-4246-af66-66acfd8874d2) 

* 설치 후 "Add PC" 선택.   

![t5](https://github.com/user-attachments/assets/05a89f43-2c9f-4f74-8630-ff6354d19416)

* Pc name / Friendly name 설정 후 연결    

![t6](https://github.com/user-attachments/assets/1c066f6f-9aac-4a15-8d32-65dff151770a)

![t7](https://github.com/user-attachments/assets/6d06d89b-9abd-40aa-8bbd-c86445b41a02)

![t8](https://github.com/user-attachments/assets/ceac88a0-7f69-4c78-94c7-72cf329e3d98)

* 계정 입력.   
* 처음 설정한 아이디와 비밀번호.    

![t9](https://github.com/user-attachments/assets/a5dda077-8f41-4a74-a06d-103993cb8bae)

* 연결 성공 후 한번 더 아이디와 비밀번호 재 입력.   
* _아이디 입력 시 @raspberrypi.local 을 빼고 이름 입력_    

![t10](https://github.com/user-attachments/assets/53ebf1e3-de31-4ecc-a828-441b40a5a965)

* 연결 후 모습.   

<img width="1710" alt="t11" src="https://github.com/user-attachments/assets/2807a7c7-7ec7-47d3-8b9b-1ba29111a17a">
