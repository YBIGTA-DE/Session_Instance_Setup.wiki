# Python 개발 환경 구축하기

> 다음 실습 내용은
> Amazon Linux 2 환경에서 실습하는 것을 가정하고 있다.
> 다른 linux 환경이라면 일부 명령어가 다를 수 있다.

## 1. EC2 인스턴스에 접속

- ssh를 통한 접속
    - 교육세션때 배운 대로 하면 된다. 

- AWS 콘솔을 통한 접속
	- 인스턴스 세부 정보 페이지 우측 상단에 보면 **연결** 이라는 버튼이 있다. 
	- 그것을 이용하면 `*.pem` 없이 인스턴스에 접속할 수 있다.
![스크린샷 2022-08-30 오전 2 09 21](https://user-images.githubusercontent.com/75557859/187970083-0ca8c85b-4d94-4ada-a2df-db4a5314bad0.png)

## 2.  사전 셋업
```bash
$ cd ~
$ mkdir downloads
$ sudo yum update # Amazon linux에서 사용하는 패키지 매니저를 최신으로 업데이트
```

## 3. 아나콘다 설치 
- 설치 가능한 아나콘다 배포판은 다음 [링크](https://www.anaconda.com/products/distribution#Downloads)에서 확인해 볼 수 있다.
	- 우리가 사용하는 버전은 x86 용 리눅스 배포판이다.

```bash
$ cd ~/downloads

# wget : 웹에서 파일을 다운로드 받을 때 사용하는 명령어.
# wget [옵션] url의 형식으로 사용하며, url에 있는 파일을 다운로드 받을 수 있다.
$ wget https://repo.anaconda.com/archive/Anaconda3-2022.05-Linux-x86_64.sh # 2022-08-30 기준 최신 아나콘다 배포판 설치 스크립트

# 확장자가 .sh 이라는 말은 쉘 스크립트 파일이라는 말이다.
# 해당 파일을 실행시켜보자.
$ bash Anaconda3-2022.05-Linux-x86_64.sh

# 라이선스 동의를 묻는 화면이 나올텐데, Enter를 눌러주자
# 스킵하고 싶다면 q를 누르자. 그러면 다음과 같은 내용이 나온다.
Do you accept the license terms? [yes|no]
[no] >>> yes

# 여기서 yes를 입력해주면 동의가 되고, 아나콘다를 어디에 설치해줄건지 물어본다.
# 무지성 Enter를 해주자.

# 일련의 설치 과정이 끝난 이후 다음과 같은 메시지가 나온다.
# 우리는 직접 환경변수를 설정 해줄 것이기 때문에 no를 입력한다.
done
installation finished.
Do you wish the installer to initialize Anaconda3
by running conda init? [yes|no]
[no] >>> no

```

- `~/.bashrc` 편집
	- `vim` 또는 `nano` 에디터를 이용하여 `~/.bashrc` 를 편집해 보자

```bash
export CONDA_HOME="/home/ec2-user/anaconda3"
export PATH=${CONDA_HOME}/bin:$PATH
```

위 내용은 anaconda의 명령어를 쉘에서 기본 명령어처럼 사용할 수 있도록 환경변수에 해당 명령어들의 위치를 등록해주는 내용이다.

`~/.bashrc` 파일 내용을 수정했다면 반드시 `source ~/.bashrc` 를 해줘야 바뀐 설정이 현재 쉘에 적용된다.

## 4. Jupyter 관련 설정하기
- 우리의 인스턴스를 **Jupyter Notebook Server**로 만들어야 로컬 환경에서 클라우드 환경의 인스턴스 상에 접속하여 작업할 수 있기 때문에, 주피터 노트북 서버 설정을 해 보겠다. - [링크](https://jupyter-notebook.readthedocs.io/en/stable/public_server.html)

### 4-1. Notebook Configuration
- 다음 명령어는 Jupyter 폴더를 생성하고, 해당 폴더 내에 환경설정 파일(`~/.jupyter/jupyter_notebook_config.py`) 를 만들어 주는 명령어이다.
```bash
$ jupyter notebook --generate-config 
```

### 4-2. Notebook 비밀번호 설정하기
아래의 명령어를 이용하여 Jupyter Notebook의 password를 설정할 수 있다.  
비밀번호를 잃어버렸거나 노출되었을 때 서버에 들어와서 아래와 같이 입력해 비밀번호를 재설정해 줄 수도 있다.  
비밀번호를 재설정하고 서버를 재시작해주면 이전 패스워드는 무효화된다.

비밀번호를 입력해도 우리에게 보이지 않으므로, 간단한 비밀번호로 실수 없이 입력하자!
```bash
$ jupyter notebook password
Enter password: ****
Verify password: ****
```

다음 [링크](https://jupyter-notebook.readthedocs.io/en/stable/public_server.html#preparing-a-hashed-password)를 참고하면 비밀번호를 수동 설정하고 설정 파일에 추가해줄 수도 있다.

### 4-3 SSL을 이용한 접속 설정
- 비밀번호를 등록했지만, 노트북 서버와 통신할 때 HTTP를 이용하면 비밀번호가 암호화되지 않은 상태로 서버에 보내진다.
- 따라서 SSL 설정을 함으로써 HTTPS 통신을 할 수 있도록 하자.

HTTPS 통신 설정을 하는 방법은 여러가지가 있다.

#### 1) OpenSSL 이용

우선 `openssl` 을 이용해  **Self-Signed Certificate** 를 생성한다.
```bash
$ mkdir ~/certs
$ cd ~/certs

# 365일 동안 유효한 인증서를 발급해주는 명령어이다.
# 이후 나오는 옵션에는 무지성 Enter를 날려주자.
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout mykey.key -out mycert.pem
```

다음으로 관련 설정을 `jupyter_notebook_config.py` 설정 파일에 추가해준다. 

```bash
# 홈 디렉토리로 이동
$ cd ~
# 주피터 설정이 들어있는 폴더로 이동
$ cd .jupyter
# vim 또는 nano 편집기로 편집하기
$ vim jupyter_notebook_config.py
```

붙여넣을 설정은 아래와 같다.
```python
c = get_config()

# Notebook config this is where you saved your pem cert
c.NotebookApp.certfile = u'/home/ec2-user/certs/mycert.pem'
c.NotebookApp.keyfile = u'/home/ec2-user/certs/mykey.key'

# Set ip to '*' to bind on all interfaces (ips) for the public server
c.NotebookApp.ip = '*'
# Don't open browser by default
c.NotebookApp.open_browser = False
# Fix port to 10001
c.NotebookApp.port = 10001
```

- 설정을 마친 뒤엔 jupyter를 실행시켜준다.
```bash
$ jupyter notebook
```

- 각자의 ec2 주소로 jupyter에 접속한다. http가 아닌 **https**임에 유의하자. 
```bash
https://${ec2-ip-address}:10001
```

참고: `macOS` 에서는 크롬 말고 사파리로 접속하자.

접속 시 "연결이 비공개가 아닙니다" 하는 메시지가 뜰건데, 이는 우리가 발급받은 SSL 인증서가 fully-compliant 하지 않기 때문이다.

**에러 1** 
- 만약 접속이 되지 않고, permission 관련 에러가 뜬다면, jupyter를 종료하고 아래와 같이 해보자
```bash
$ cd certs
$ ls -alh

# 만약 mycert.pem과 mykey.key의 권한이 ubuntu가 아니라 root라고 되어 있으면, 이 두 파일을 삭제한다.
# 지울거냐고 물어보면 yes라고 대답해 준다.
$ rm -r ./*
>>> rm: remove write-protected regular file 'mycert.pem'? yes
>>> rm: remove write-protected regular file 'mykey.key'? yes

# 제대로 지워졌나 확인해 본다.
$ ls -alh

# 아래의 코드로 다시 생성해 준다.
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout mykey.key -out mycert.pem

# 다시 jupyter 실행
$ cd $HOME
$jupyter notebook
```

**에러 2**
접속도 되지 않고, permission 관련 에러도 없다면 보안 그룹 설정을 확인하자.
보안 그룹에 10001 번 포트에 대한 접속이 허용되어 있어야 한다.
![스크린샷 2022-08-30 오전 2 12 27](https://user-images.githubusercontent.com/75557859/187970326-6c222ee6-0bc0-48dc-bf4d-1ac7ce1179d4.png)



