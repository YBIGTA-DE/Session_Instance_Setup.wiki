# AWS 인스턴스 시작하기
### 0. AWS 리전 확인하기 
- 아마존에서 공식적으로 지원하는 *ap-northeast-2* 서울 리전을 선택한다.

### 1. EC2 서비스 접속
![스크린샷 2022-08-29 오전 1 30 56](https://user-images.githubusercontent.com/75557859/187968102-9d3d45c4-7aa7-4276-b516-d54c904e419c.png)

### 2. EC2 보안 그룹 생성
- EC2 인스턴스를 생성하기 전에, 편의를 위해 우리가 인스턴스에 사용할 보안 그룹을 설정해 주자.
![스크린샷 2022-09-02 오전 1 17 47](https://user-images.githubusercontent.com/75557859/187968514-436aac6d-c897-4882-bad2-b61f1d0837b9.png)
![스크린샷 2022-09-02 오전 1 18 47](https://user-images.githubusercontent.com/75557859/187968523-862151a2-7231-4d01-8b4c-dd3fc3262aeb.png)
- 보안 그룹은 해당 인스턴스에 대한 방화벽 설정이라고 보면 되는데, 어떤 위치에서 어떤 방법 (TCP, HTTP, HTTPS...) 으로의 접속을 허용할 것인지에 대한 설정이다.
- 용어 설명
	- 인바운드 규칙 : 외부 → 인스턴스 로의 접근에 대한 규칙
	- 아웃바운드 규칙 : 인스턴스 → 외부 로의 접근에 대한 규칙
- 인바운드 규칙에 대해서 소스(접속 위치) 는 우선 실습을 위한 설정이므로 Anywhere-IPv4 를 선택해 준다.
	- 보안을 위해서는 특정 IP에서만 접속 가능하게 해 주는것이 좋다.
- 우리가 설정할 인바운드 규칙은 다음과 같다.
| 유형 | 포트 범위 | 설명 |
| -- | -- | -- |
| SSH | 22 | SSH를 이용한 인스턴스 접속 |
| TCP | 4040 | Spark Web UI | 
| TCP | 8088 | YARN Resource Manager | 
| TCP | 9870 | HDFS Namenode UI | 
| TCP | 10001 | Jupyter Notebook | 

![스크린샷 2022-09-02 오전 1 26 31](https://user-images.githubusercontent.com/75557859/187968691-5747c384-4070-4910-b916-c53f236c53dc.png)

- 설정을 마쳤다면 보안그룹을 생성해 주자.
- 보안 그룹은 생성 이후에도 자유롭게 변경할 수 있다. - [보안 그룹 설정 변경](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/working-with-security-groups.html)

### 3. EC2 인스턴스 시작
![스크린샷 2022-08-29 오전 1 29 34](https://user-images.githubusercontent.com/75557859/187968873-d7a8b76f-19fb-45d1-bed6-6e3de5b86eee.png)

#### 3-1. 이름 및 태그 
- 인스턴스를 나타낼 이름을 입력해 준다.
- 인스턴스 관리의 용이성을 위해 다음과 같이 태그를 지정할 수 있다.
![스크린샷 2022-08-29 오전 2 07 36](https://user-images.githubusercontent.com/75557859/187968930-639ce0fa-6ca7-4379-888a-955760144c07.png)


#### 3-2. OS 선택
-  OS는 리눅스 기반 OS를 선택하면 되는데, Amazon Linux는 AWS에서 first-class support를 해 주기 때문에 Amazon Linux를 사용한다.
	
![스크린샷 2022-08-29 오전 1 33 47](https://user-images.githubusercontent.com/75557859/187968967-6ee84981-ea55-46e8-901a-f2fbe7e54421.png)

#### 3-3. 인스턴스 유형 선택
- AWS에서 빌리고자 하는 컴퓨터의 사양을 선택한다.
- DE팀 세션에서는 `t3.xlarge` 인스턴스를 선택했다.
	- 인스턴스 선택 이유
		- [스파크 Hardware Provisioning Guide](https://spark.apache.org/docs/0.9.0/hardware-provisioning.html)
		- AWS에서는 다양한 인스턴스를 제공하는데, 동일한 스펙이어도 인스턴스 별 사양이 다르다 - [Amazon EC2 인스턴스 유형](https://aws.amazon.com/ko/ec2/instance-types/)
		- DE팀에서의 사용 목적은 원격 개발환경 구축(`PySpark`, `Jupyter Notebook`, ...)이기 때문에 여러가지 인스턴스 중 범용 인스턴스를 선택했다.
			- 실제로 스파크 클러스터 사용 목적으로는 메모리 최적화 인스턴스를 선택하는 것이 좋다.
		- 범용 인스턴스 중 원하는 스펙에서 시간당 가격이 가장 낮은 인스턴스를 선택하였다.
![스크린샷 2022-08-29 오전 1 50 59](https://user-images.githubusercontent.com/75557859/187969009-8cd25a37-a5a0-4c47-a15a-5ac25197d88a.png)

#### 3-4. 키 페어 선택
키 페어는 앞으로 인스턴스에 연결할 때 사용할 키이다. 키에 사용할 이름을 선택하고, 발급받아 안전한 곳에 저장하도록 한다.
해당 키는 분실 시 절대 재발급 받을 수 없다. (새로 생성해야 함)
- `RSA` , `.pem` 으로 발급받는다.

![스크린샷 2022-08-29 오전 1 57 48](https://user-images.githubusercontent.com/75557859/187969046-d61f629e-0c9b-4ec6-b7d8-64422eb4d2e7.png)


#### 3-5. 네트워크 설정
- VPC, 서브넷, 퍼블릭 IP 자동 할당 등은 기본 설정을 따른다.
- 보안 그룹은 인스턴스에 접속할 수 있는 조건을 설정한다.
	- 우리는 SSH를 이용하여 접속할 것이기 때문에 SSH 연결을 허용해 준다.
	- ssh 접속 가능한 위치는 다양하게 설정할 수 있는데, 우선 위치 무관을 선택한다. 
![스크린샷 2022-08-29 오전 2 04 40](https://user-images.githubusercontent.com/75557859/187969080-9663feda-f69e-4235-b70c-9eb52442da4e.png)

#### 3-6 보안 그룹 설정
- 앞에서 생성했던 보안 그룹을 선택해 주자.

![스크린샷 2022-09-02 오전 1 27 50](https://user-images.githubusercontent.com/75557859/187968822-f61091b0-2ac7-4486-a6cf-afc9eec185e3.png)

#### 3-7. 스토리지 구성
- 인스턴스에서 사용할 스토리지 용량을 선택하는 곳으로, 40GB를 선택해 준다.

#### 3-8. 인스턴스 시작
- 우측의 **요약** 에서 우리가 설정한 인스턴스에 대한 정보를 확인할 수 있다.
- **인스턴스 시작** 을 누르면 다음과 같은 페이지가 나오고 인스턴스가 시작된다.
![스크린샷 2022-08-29 오전 2 09 14](https://user-images.githubusercontent.com/75557859/187969112-3c9650f5-f738-4930-9eb3-80becfb57c6d.png)


- 다음과 같이 **실행 중** 이 보이면 성공적으로 세팅된 것이다.
![스크린샷 2022-08-29 오전 2 10 07](https://user-images.githubusercontent.com/75557859/187969163-4d207aa3-535d-44bd-8e30-55f4e4bc682e.png)


### 4. 인스턴스 중지 및 우발적 종료 방지
- 실행중인 인스턴스를 끄고 싶을 때는 **종료** 가 아니라 **중지** 를 누른다.
	- 인스턴스 **종료** 를 누르면 인스턴스가 삭제된다.
- 작업 > 인스턴스 설정 > 종료 방지 기능 변경 탭에서 우발적인 종료 방지 기능을 활성화시킬 수 있다.

![스크린샷 2022-08-29 오전 2 10 42](https://user-images.githubusercontent.com/75557859/187969199-e82630aa-5c5d-4526-a302-0c0ddc5c469d.png)


### 5. 꺼진 EC2도 다시보기
- DE팀에서 사용하는 인스턴스의 대여 비용이 상당하기 때문에 꼭 인스턴스의 중지 여부를 잘 확인하길 바란다.