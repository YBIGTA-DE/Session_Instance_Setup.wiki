# AWS 인스턴스 시작하기

## 보안 수칙

AWS 계정 보안에 신경쓰지 않으면 해킹으로 큰 비용 손실이 발생할 수도 있습니다.  
실제로 종종 수백~수천만원 대 피해를 겪은 경우가 있습니다!

- 불필요한 리소스는 사용이 끝나고 바로 중지 또는 종료합시다.
- EC2 보안그룹 인바운드 규칙 개방은 꼭 필요한 만큼만 하고, 필요 이상으로 개방하셨다면 사용이 끝나고 바로 원상복구합시다.
- 루트 계정 및 IAM 사용자에 2FA(2차 인증)을 반드시 적용합시다.
- 사용하지 않는 루트 계정은 탈퇴합시다. 마찬가지로 사용하지 않는 IAM 사용자도 제거합시다.
  - 학습 기록을 보관하는 용도로 계정을 남겨두지 맙시다.
  - 단, 루트계정 삭제 시 같은 이메일로는 재가입이 불가능하니 유의해주세요.
  - 나중에 필요하다면 새 지메일을 파서 가입하면 되니, 과감하게 포기하세요. 
- 만약 해킹 피해를 입으셨다면 AWS 고객지원에 문의하세요.

## AWS 인스턴스 시작하기

이 튜토리얼에서 사용하는 인스턴스 정보  

- OS : Ubuntu Server 22.04 LTS
- 아키텍쳐: 64bit x86
- 인스턴스 : m4.xlarge
- 스토리지 볼륨 : 40GB

### 0. AWS 리전 확인하기

아마존에서 공식적으로 지원하는 *ap-northeast-2* 서울 리전을 선택합니다.

### 1. EC2 서비스 접속

<img width="1624" alt="image" src="https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/5f3bd69d-5abd-48ce-8572-555d2478a5de">

### 2. EC2 보안 그룹 생성

보안 그룹은 해당 인스턴스에 대한 방화벽 설정이며, 어떤 위치에서 어떤 방법 (TCP, HTTP, HTTPS...) 으로의 접속을 허용할 것인지에 대한 설정입니다.

- 인바운드 규칙 : 외부 → 인스턴스로의 접근에 대한 규칙
- 아웃바운드 규칙 : 인스턴스 → 외부로의 접근에 대한 규칙

EC2 인스턴스를 생성하기 전에, 편의를 위해 저희가 인스턴스에 사용할 보안 그룹을 설정합니다.

![image](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/99f7f5e7-450c-4fc2-9097-d9732c5dcbd0)

<img width="1624" alt="image" src="https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/113f5521-7b1a-42e9-8925-5ca17792c74e">

- 저희가 설정할 인바운드 규칙은 아래 표와 같습니다.
  - **위 사진보다 아래 표를 우선시해주세요.**
  - 설명은 기입하지 않고 생략하셔도 됩니다.
  - 인바운드 규칙에 대해서 소스(접속 위치)는 우선 실습을 위한 설정이므로 Anywhere-IPv4 를 선택해줍니다.
  - 보안을 위해서는 특정 소스에서만 접속 가능하게(예컨대 내부 서버인 경우 내부 서버끼리만 통신 가능하게) 하는 것이 좋습니다.
- 인터넷으로 나가는 통신이 필요하므로, 아웃바운드 규칙은 모두 개방해둡니다.
- 보안 그룹은 생성 이후에도 자유롭게 변경할 수 있습니다.
   - [보안 그룹 설정 변경](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/working-with-security-groups.html)
   - 나중에 실습이 진행되며 인바운드 룰을 추가로 개방해야 할 수도 있습니다.

| 유형 | 포트 범위 | 설명 |
| -- | -- | -- |
| SSH | 22 | SSH를 이용한 인스턴스 접속 |
| 사용자 지정 TCP | 2181 | Kafka Zookeeper |
| 사용자 지정 TCP | 4040 | Spark Web UI |
| 사용자 지정 TCP | 8088 | YARN Resource Manager |
| 사용자 지정 TCP | 9092 | Kafka producer |
| 사용자 지정 TCP | 9870 | HDFS Namenode UI |
| 사용자 지정 TCP | 10001 | Jupyter Notebook |

### 3. EC2 인스턴스 시작

#### 3-0. EC2 콘솔에서 인스턴스 시작

![스크린샷 2022-08-29 오전 1 29 34](https://user-images.githubusercontent.com/75557859/187968873-d7a8b76f-19fb-45d1-bed6-6e3de5b86eee.png)

#### 3-1. 이름 및 태그 

- 인스턴스를 나타낼 이름을 입력합니다.
- 인스턴스 관리의 용이성을 위해 다음과 같이 태그를 지정할 수 있습니다. 생략하셔도 됩니다.

![스크린샷 2022-08-29 오전 2 07 36](https://user-images.githubusercontent.com/75557859/187968930-639ce0fa-6ca7-4379-888a-955760144c07.png)

#### 3-2. OS 및 아키텍처 선택

- OS는 Ubuntu Server 22.04 LTS를 사용합니다.
- 유의사항: Amazon Linux는 Redhat 계열 Linux이며, 여러분들께서 익숙하실 Ubuntu(Debian 계열)과 호환이 안 됩니다. 때때로 같은 Redhat인 CentOS와도 호환이 안 됩니다.
  - 대표적으로 `apt`가 아닌 `yum`을 사용해야 합니다.
  - 따라서 구글링 시 Amazon Linux 사용중임을 명시해야 원하는 자료를 얻을 수 있습니다.
  - 이러한 불편을 막기 위해 Ubuntu로 고정합니다.
- 아키텍처는 64비트 x86(기본값)으로 둡니다.

<img width="766" alt="image" src="https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/cec4e3d1-0c78-415e-a3e3-e6268bc7b35d">

#### 3-3. 인스턴스 유형 선택

- AWS에서 빌리고자 하는 컴퓨터의 사양을 선택합니다.
- DE팀 세션에서는 `m4.xlarge` 인스턴스를 선택합니다.

인스턴스 선택 이유

> - [스파크 Hardware Provisioning Guide](https://spark.apache.org/docs/0.9.0/hardware-provisioning.html)
> - AWS에서는 다양한 인스턴스를 제공하는데, 동일한 스펙이어도 인스턴스 별 사양 및 사용 목적이 다르다
>   - [Amazon EC2 인스턴스 유형](https://aws.amazon.com/ko/ec2/instance-types/)
> - DE팀에서의 사용 목적은 원격 개발환경 구축(`PySpark`, `Jupyter Notebook`, ...)이기 때문에 여러가지 인스턴스 중 범용 인스턴스를 선택했다.
>   - 실제로 스파크 클러스터 사용 목적으로는 메모리 최적화 인스턴스를 선택하는 것이 좋다.
> - 비용이 부과되니 조심합시다.

#### 3-4. 키 페어 선택

키 페어는 앞으로 인스턴스에 연결할 때 사용할 키입니다.

 - 이미 만들어져 있다면 해당 키 페어를 선택합니다.
 - 새로 발급 받는 경우 키에 사용할 이름을 선택하고, `RSA` , `.pem` 으로 발급받고, PEM 파일을 다운받아 안전한 곳에 저장하도록 합니다.
 - 해당 키는 분실 시 절대 다시 다운받을 받을 수 없으며, 혹시라도 분실했다면 새로 생성해야 합니다.
 - 물론 분실했다고 AWS를 다시 못 쓰는 것이 아니며, 재생성이 어렵지는 않으니 너무 걱정하지 않으셔도 됩니다.
 - 한 번 만든 키 페어는 향후 다른 인스턴스 생성 시 똑같이 사용할 수 있습니다.

![스크린샷 2022-08-29 오전 1 57 48](https://user-images.githubusercontent.com/75557859/187969046-d61f629e-0c9b-4ec6-b7d8-64422eb4d2e7.png)

#### 3-5 네트워크 - 보안 그룹 설정

"기존 보안 그룹 선택"을 눌러서, 앞서 생성했던 보안 그룹을 선택합니다.

![스크린샷 2022-09-02 오전 1 27 50](https://user-images.githubusercontent.com/75557859/187968822-f61091b0-2ac7-4486-a6cf-afc9eec185e3.png)

#### 3-6. 스토리지 구성

인스턴스에서 사용할 스토리지 용량을 선택하는 곳으로, 40GB를 선택해줍니다.

#### 3-7. 인스턴스 시작

- 우측의 **요약** 에서 우리가 설정한 인스턴스에 대한 정보를 확인할 수 있습니다.
- **인스턴스 시작** 을 누르면 다음과 같은 페이지가 나오고 인스턴스가 시작됩니다.

![스크린샷 2022-08-29 오전 2 09 14](https://user-images.githubusercontent.com/75557859/187969112-3c9650f5-f738-4930-9eb3-80becfb57c6d.png)

- 다음과 같이 **실행 중** 이 보이면 성공적으로 세팅된 것입니다.

![스크린샷 2022-08-29 오전 2 10 07](https://user-images.githubusercontent.com/75557859/187969163-4d207aa3-535d-44bd-8e30-55f4e4bc682e.png)

### 4. 인스턴스 중지 및 우발적 종료 방지

- 실행중인 인스턴스를 끄고 싶을 때는 **종료**가 아니라 **중지**를 눌러야 합니다.
  - 인스턴스 **종료**를 누르면 인스턴스가 삭제됩니다.
  - 작업 > 인스턴스 설정 > 종료 방지 기능 변경 탭에서 우발적인 종료 방지 기능을 활성화시킬 수 있습니다. 실수로 인스턴스를 종료하는 일을 방지합니다.

![스크린샷 2022-08-29 오전 2 10 42](https://user-images.githubusercontent.com/75557859/187969199-e82630aa-5c5d-4526-a302-0c0ddc5c469d.png)

## 인스턴스 연결 및 자바 설치하기

### 인스턴스 ssh 연결

![image](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/3758dd4e-32be-45e7-9d24-e61a994a6bd1)

![image](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/999945ee-b3a6-41d8-baff-b562f561d429)

1. 인스턴스를 선택하고 "연결" 버튼을 누릅니다.
2. "SSH 클라이언트" 탭을 선택합니다.
3. 여러분의 로컬 환경에서 콘솔을 열고, 표시된 가이드대로 명령어들을 수행합니다. `chmod`는 최초 한 번만 하면 되고, 연결 시 콘솔에 제공되는 `ssh` 예시를 그대로 복붙해 연결하시면 됩니다.
4. 아래 사진과 같이 연결되면 정상입니다.

```sh
# pem 파일이 있는 곳으로 이동, 혹은 pem 파일을 홈 위치로 옮기기
chmod 400 "${my_pem}.pem" # 파일 권한 부여. 최초 1회만
ssh -i "${my_pem}.pem" ec2-user@ec2-${public_ip}.ap-northeast-2.compute.amazonaws.com
```

![ssh 연결 완료](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/8c197b37-41c9-4bd1-9bf4-0aa0d69ca79e)

### Java (OpenJDK 21) 설치

여러분들의 EC2에는 Java가 없을 것입니다.

![image](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/02f3d488-fd7c-4c67-b3db-c79a8dfd2a81)

다음 명령어로 설치합니다: `sudo apt install openjdk-21-jdk`

- `apt`가 없다면, OS를 Ubuntu 22.04로 했는지 확인해보세요. Amazon Linux 2에는 `apt`가 없습니다.
- 중간에 뭔가 물어보는데, Y를 타이핑하고 엔터를 누릅니다.
- 설치가 잘 되었다면 아래와 같이 버전을 확인할 수 있게 됩니다.

![image](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/7657f4fb-c437-453d-89b1-8668b34dd725)

## EC2 인스턴스 시작 템플릿 만들기

환경설정이 꼬이는 등의 이유로 EC2를 종료하고 다시 만드는 경우가 빈번합니다.  
가장 좋은 방식은 매 세션마다 새 EC2 인스턴스를 만드는 것이겠지만, 다소 번거로울 수 있습니다.  
다만 필요할 때 새로 만드는 것을 망설이시면 안 됩니다.

다행히 AWS에서 이 옵션들을 시작 템플릿으로 만드는 기능을 제공합니다!  
새 인스턴스를 아주 편하게 만들 수 있습니다.

이 기능을 이용해서 섹션 3 "EC2 인스턴스 시작"에서 설정한 것들을 전부 템플릿으로 만들어봅시다.  
EC2 인스턴스를 새로 만들 때, 이 템플릿을 불러와서 바로 만들면 됩니다.  
섹션 3를 요약해보면, 다음이 설정되어야 합니다.

- OS 및 아키텍처: Quick Start 탭에서 Ubuntu Server 22.04, x86
- 인스턴스 유형: m4.xlarge
- 키 페어
- 보안 그룹
- 스토리지: gp3 (템플릿에서는 기본이 gp2일겁니다. gp3가 권장입니다.), 40GB

![image](https://github.com/YBIGTA-DE/Session_Instance_Setup/assets/53282609/a0f350f3-63b8-4e7f-8f75-5f0d56fb3a15)

우상단의 "작업" > "템플릿으로 인스턴스 시작"을 눌러서 인스턴스를 생성하실 수 있습니다.

## 꺼진 EC2도 다시보기

- DE팀에서 사용하는 인스턴스의 대여 비용이 상당하기 때문에, 실습이 끝난 후 꼭 인스턴스의 중지 여부를 잘 확인하세요.
