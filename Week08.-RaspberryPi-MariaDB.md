# 목차
* MariaDB 설치
* Node_Red 연결
- - - 
#### MariaDB Install
`sudo apt-get install mariadb-server`    

![1](https://github.com/user-attachments/assets/949b2739-6c5f-4f05-926a-dde449e3bb31)

#### Mysql 서비스 시작하기
```
sudo service mysql start
sudo service mysql status
```    

![2](https://github.com/user-attachments/assets/5e7351e3-3ae6-4786-95e9-0fe64c51ed8c)

#### root 로 로그인하기
`
sudo mysql -u root -p
`    

![3](https://github.com/user-attachments/assets/20f5ff89-7a34-44b4-8515-5652d7abc468)    

* password 없이 enter 로 로그인

#### Database 확인하기
`show databases;`

![4](https://github.com/user-attachments/assets/e56339b8-c15b-4d59-b937-c252df48e1f4)

#### DB생성하기
```
create database raspi_dht11 
character set utf8 collate utf_general_ci;
```
![5](https://github.com/user-attachments/assets/df2a8f34-f923-4d4d-9f2e-8d3f32078ecf)

#### DB 접속
`use [테이블명]` 
`use raspi_dht11`     
    

![6](https://github.com/user-attachments/assets/9a4dd25c-f1c4-4e9e-9e11-93a62f2f90c1)

#### 테이블생성
```
create table collect_data_red( 
sensor_id varchar(30) , 
time datetime , 
temp_c float, 
temp_f float, 
humidity float);
```     
![7](https://github.com/user-attachments/assets/2f4c268d-2caa-4051-aca5-0bf94dd2b53c)     

#### 테이블 확인하기
`show tables;`

![8](https://github.com/user-attachments/assets/7dd1ad93-a2b3-4a04-a4ae-ab462e136936)

#### 유저생성
`create user '아이디'@'%' identified by '비밀번호';`
`create user 'rasp_user' identified by '123456789';`     


* @뒤에 '%' 는 접속 가능한 ip를 성정하는 것이며,  '%'는 전체 접속을 허용한다는 뜻.

* 만약 'localhost' 이면 로컬에서만 접속 가능.


![9](https://github.com/user-attachments/assets/e4ec189a-a2ad-43d8-a474-53a156c0f20e)    

#### 권한부여
`grant all privileges on [데이터베이스명].*to '[아이디]' identified by [비밀번호];`     
`grant all privileges on raspi_dht11.*to 'rasp_user' identified by 123456789;`      

![10](https://github.com/user-attachments/assets/3837cdcc-588f-4377-9627-21eb05b18691)

####  생성한 유저로 DB접속
`sudo mysql -u rasp_user -p`

![11](https://github.com/user-attachments/assets/4dd8d521-b154-40ee-ba81-6c3039d8fc40)

#### DB 확인    
`show databases;`     

![12](https://github.com/user-attachments/assets/c3a5c5f8-85fd-452c-a282-f464930491d3)

#### DB접속
`use raspi_dht11;`

![13](https://github.com/user-attachments/assets/64447698-a268-444c-82d5-946cd099e950)

#### 테이블 확인
`show tables;`

![14](https://github.com/user-attachments/assets/f2aa6287-60b0-4597-a103-912882e0f695)

#### 조회
`select * from collect_data_red;`

![15](https://github.com/user-attachments/assets/38dad5e5-a76e-4231-9431-9d42845e0c45)

## Node_Red 연결

1) MySQL 노드 설치
    * 팔렛트 -> 설치가능한 노드 -> node-red-node-mysql 설치     

2) 데이터베이스 연결 설정     

![006](https://github.com/user-attachments/assets/51d8af26-aaa2-454f-9574-44f8d4d44ba4)

3) 구조도     

![005](https://github.com/user-attachments/assets/d8b99508-7f7b-4450-8949-7cabcea2a7d6)

4) function 설정     
```
msg.topic = "INSERT INTO collect_data_red (temp_c, temp_f, humidity) VALUES (?, ?, ?)";
msg.payload = [msg.payload.temp_c, msg.payload.humidity, msg.payload.temp_f];
return msg;
```
5) 데이터 확인     

![007](https://github.com/user-attachments/assets/a9fe3e43-153d-482b-aac2-00305c37b571)

* 연결은 확인했지만 데이터가 넘어오는 과정에서 오류가 발생하여 NULL 반환. 
* 추후 업데이트 예정.