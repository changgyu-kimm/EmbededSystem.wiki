# 스마트 알림 시계

### 라이브러리 설치
```
sudo apt update
sudo apt install python3-pip
sudo pip3 install flask pygame requests RPi.GPIO
```
#### 디스플레이

```
import pygame
from datetime import datetime

# pygame 초기화
pygame.init()

# 화면 크기 설정 (HDMI 모니터의 해상도에 맞게 조정)
screen = pygame.display.set_mode((800, 480))  # 예시: 800x480 해상도
pygame.display.set_caption("스마트 시계")

# 글꼴 설정
font = pygame.font.Font(None, 74)

# 배경색 설정
screen.fill((0, 0, 0))

# 무한 루프에서 시간 표시
running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # 현재 시간 얻기
    current_time = datetime.now().strftime('%Y-%m-%d %H:%M:%S')

    # 텍스트 렌더링
    time_text = font.render(current_time, True, (255, 255, 255))  # 흰색 텍스트

    # 화면 업데이트
    screen.fill((0, 0, 0))  # 화면을 검정색으로 채운 후, 새 텍스트로 덮어쓰기
    screen.blit(time_text, (50, 200))  # 텍스트 위치 (50, 200)
    pygame.display.update()

    # 1초마다 갱신
    pygame.time.delay(1000)

# pygame 종료
pygame.quit()

```
#### 실행 결과

![IMG_4244](https://github.com/user-attachments/assets/169d09f8-d6ae-46f0-be3e-3b977ce859d4)


#### 알림

```
import pygame
import time

# pygame 초기화
pygame.mixer.init()

def play_alarm_sound():
    """블루투스 스피커에서 알람 소리 재생"""
    pygame.mixer.music.load("alarm_sound.mp3")  # 알람 소리 파일 경로
    pygame.mixer.music.play()  # 알람 소리 재생

    # 소리가 끝날 때까지 대기
    while pygame.mixer.music.get_busy():
        time.sleep(1)

# 알람 소리 재생
play_alarm_sound()

```
#### 실행 결과

https://github.com/user-attachments/assets/6d315ad7-ed9a-40e2-883a-1ba384788fd4

#### 날씨

```
import requests

def get_weather():
    # API 키는 직접 코드에 작성하지 않고, 환경변수나 별도의 방법으로 안전하게 관리하는 것이 좋습니다.
    # 예시에서는 직접 API 키를 입력하는 방식으로 진행합니다.
    api_key = "API_코드"  # 여기에 발급받은 API 키를 입력하세요.
    
    # 조회할 도시 이름
    city = "Seoul"  # 예시로 서울의 날씨를 조회합니다.
    
    # API 요청 URL 생성
    url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric&lang=kr"
    
    # API 요청 보내기
    response = requests.get(url)
    
    # 응답 상태 코드 확인
    if response.status_code == 200:
        print("응답 상태 코드: 200")
        
        # JSON 형식으로 응답 데이터 파싱
        weather_data = response.json()
        
        # 날씨 데이터 추출
        city_name = weather_data["name"]
        temperature = weather_data["main"]["temp"]
        description = weather_data["weather"][0]["description"]
        humidity = weather_data["main"]["humidity"]
        wind_speed = weather_data["wind"]["speed"]
        
        # 출력
        print(f"도시: {city_name}")
        print(f"온도: {temperature}°C")
        print(f"날씨: {description}")
        print(f"습도: {humidity}%")
        print(f"바람 속도: {wind_speed} m/s")
    else:
        print(f"API 호출 실패, 상태 코드: {response.status_code}")

# 날씨 정보 가져오기
get_weather()

```
* API 발급
1) [openWeathermap](https://openweathermap.org) 회원가입

2) API 선택 후 발급

3) 나의 페이지 -> API Keys 선택

![스크린샷 2024-12-23 01 05 44](https://github.com/user-attachments/assets/c9bb3ad4-f1d0-4f32-886a-639293d54beb)

#### 날씨와 시간 통합
```
import pygame
import time
import os
import requests

# pygame 초기화
pygame.mixer.init()

# 알람 소리 재생 함수
def play_alarm_sound():
    try:
        # 파일 존재 여부 확인
        if os.path.exists("alarm_sound.mp3"):
            # print("알람 소리 파일이 존재합니다.")
            pygame.mixer.music.load("alarm_sound.mp3")  # 알람 소리 파일 경로
            pygame.mixer.music.play()  # 알람 소리 재생

            # 소리가 끝날 때까지 대기
            while pygame.mixer.music.get_busy():
                time.sleep(0.1)  # CPU 사용량을 줄이기 위해 잠시 대기
        else:
            print("알람 소리 파일을 찾을 수 없습니다. 경로를 확인하세요.")
    except pygame.error as e:
        print(f"알람 소리 파일을 로드할 수 없습니다: {e}")

# 알람 시간 설정 함수
def set_alarm_time(hour, minute):
    print(f"알람이 설정되었습니다: {hour:02}:{minute:02}")

    # 알람 시간까지 대기
    while True:
        current_time = time.localtime()  # 현재 시간 가져오기
        current_hour = current_time.tm_hour
        current_minute = current_time.tm_min

        # 현재 시간 출력 (디버깅용)
        print(f"현재 시간: {current_hour:02}:{current_minute:02}")

        # 알람 시간이 되면 소리 재생
        if current_hour == hour and current_minute == minute:
            print("알람 시간입니다!")
            get_weather()  # 날씨 정보 출력
            play_alarm_sound()  # 알람 소리 재생
            break  # 알람을 울리고 종료

        # 1분마다 확인
        time.sleep(60)

# 날씨 정보 가져오는 함수
def get_weather():
    api_key = "API_번호"  # 여기에 발급받은 API 키를 입력하세요.
    city = "Seoul"  # 예시로 서울의 날씨를 조회합니다.
    
    # API 요청 URL 생성
    url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric&lang=kr"
    
    # API 요청 보내기
    response = requests.get(url)
    
    # 응답 상태 코드 확인
    if response.status_code == 200:
        # print("응답 상태 코드: 200")
        
        # JSON 형식으로 응답 데이터 파싱
        weather_data = response.json()
        
        # 날씨 데이터 추출
        city_name = weather_data["name"]
        temperature = weather_data["main"]["temp"]
        description = weather_data["weather"][0]["description"]
        humidity = weather_data["main"]["humidity"]
        wind_speed = weather_data["wind"]["speed"]
        
        # 날씨 정보 출력
        print(f"도시: {city_name}")
        print(f"온도: {temperature}°C")
        print(f"날씨: {description}")
        print(f"습도: {humidity}%")
        print(f"바람 속도: {wind_speed} m/s")
    else:
        print(f"API 호출 실패, 상태 코드: {response.status_code}")
        print(f"응답 내용: {response.text}")

# 알람 시간 설정 (예시: 23:48)
set_alarm_time(00,42)
```

### 최종 결과
* 내가 원하는 시간을 설정 후 알람이 울리는 동시에 현재 날씨를 알려주는 결과를 볼 수 있다.

https://github.com/user-attachments/assets/58c0f023-982d-435e-94ab-406fa34ac3f8

