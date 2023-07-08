# Spark 개발환경 구축
## 1. Java 설치

다음과 같은 명령어로 자바를 설치할 수 있다.
```bash

$ sudo yum install java-1.8.0-openjdk
$ sudo yum install java-1.8.0-openjdk-devel.x86_64
```

자바가 잘 설치되었는지 확인해 보자
```bash
$ java -version
openjdk version "1.8.0_362"
OpenJDK Runtime Environment (build 1.8.0_362-b08)
OpenJDK 64-Bit Server VM (build 25.362-b08, mixed mode)
```

다음으로 `~/.bashrc` 에 `JAVA_HOME` 설정을 해주자

현재 `JAVA_HOME`은 다음 명령어로 확인할 수 있다.
```bash
$ java -XshowSettings:properties -version 2>&1 > /dev/null | grep 'java.home'

출력 결과 예시 : java.home = /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.362.b08-1.amzn2.0.1.x86_64/jre
```
    


- `vim ~/.bashrc`
```bash
export CONDA_HOME="/home/ec2-user/anaconda3"
export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.362.b08-1.amzn2.0.1.x86_64/jre"

export PATH=$CONDA_HOME/bin:$JAVA_HOME/bin:$PATH
```

`~/.bashrc` 설정을 바꾼 이후에는 `source ~/.bashrc` 로 설정을 적용시켜주자.

## 2. Scala 설치
스칼라 [공식 문서](https://www.scala-lang.org/download/)로 가면 설치 방법을 확인할 수 있다.

![image](https://user-images.githubusercontent.com/75557859/188269180-46ba572f-090d-4b86-abaf-896650b16400.png)

여기에서 Linux 설치 코드를 똑같이 복사해서 설치하자.

만약 위 방법으로 설치가 안된다면 아래 방법으로 설치해보자.
```bash
$ cd ~
$ wget http://downloads.lightbend.com/scala/2.11.8/scala-2.11.8.rpm
$ sudo yum install scala-2.11.8.rpm
$ source ~/.bash_profile
$ scala -version

# 설치파일 삭제
$ rm -rf scala-2.11.8.rpm
```
Scala 버전이 잘 뜬다면 설치가 완료된 것이다.



## 3. Hadoop 설치

### 3-1. 설치

```bash
$ cd ~
# 하둡 설치 패키지 다운로드
$ wget https://dlcdn.apache.org/hadoop/common/hadoop-3.3.4/hadoop-3.3.4.tar.gz
$ tar -xvf hadoop-3.3.4.tar.gz

# 설치파일 삭제
$ rm -rf hadoop-3.3.4.tar.gz

# 편의를 위해 Symlink를 설정해주자.
$ ln -s hadoop-3.3.4 hadoop
```

하둡을 설치했으니, 다시 관련 `~/.bashrc` 설정을 해주자.
```bash
export HADOOP_HOME="$HOME/hadoop"
export HADOOP_CONF_DIR="$HOME/hadoop/etc/hadoop"
export HADOOP_MAPRED_HOME="$HOME/hadoop"
export HADOOP_COMMON_HOME="$HOME/hadoop"
export HADOOP_HDFS_HOME="$HOME/hadoop"
export YARN_HOME="$HOME/hadoop"

export HADOOP_OPTS="$HADOOP_OPTS -Djava.library.path=$HADOOP_HOME/lib/native"
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native

export PATH=$CONDA_HOME/bin:$JAVA_HOME/bin:$HADOOP_HOME/bin:$PATH
```
`~/.bashrc` 설정을 바꾼 이후에는 `source ~/.bashrc` 로 설정을 적용시켜주자.

하둡이 잘 설치되었는지 확인해보자
```bash
$ hadoop version
Hadoop 3.3.4
Source code repository https://github.com/apache/hadoop.git -r a585a73c3e02ac62350c136643a5e7f6095a3dbb
Compiled by stevel on 2022-07-29T12:32Z
Compiled with protoc 3.7.1
From source with checksum fb9dd8918a7b8a5b430d61af858f6ec
This command was run using /home/ec2-user/hadoop/share/hadoop/common/hadoop-common-3.3.4.jar
```

### 3-2. 하둡 설정
하둡 설정파일들이 있는 폴더로 이동하자
```bash
$ cd ~/hadoop/etc/hadoop
```
해당 폴더에는 하둡 관련 여러 설정 파일들이 있는데, 아래의 설정 코드들을 붙여넣어주면 된다.

`core-site.xml`
- 하둡 daemon 관련 설정 파일
- `fs.default.name` : 네임노드의 위치 설정
```xml
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <value>hdfs://localhost:9000</value>
        </property>
</configuration>
```

`hdfs-site.xml`
```xml
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>1</value>
        </property>
        <property>
                <name>dfs.permission</name>
                <value>false</value>
        </property>
</configuration>
```

`mapred-site.xml`
```xml
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
        <property>
                <name>yarn.app.mapreduce.am.env</name>
                <value>HADOOP_MAPRED_HOME=/home/ec2-user/hadoop</value>
        </property>
        <property>
                <name>mapreduce.map.env</name>
                <value>HADOOP_MAPRED_HOME=/home/ec2-user/hadoop</value>
        </property>
        <property>
                <name>mapreduce.reduce.env</name>
                <value>HADOOP_MAPRED_HOME=/home/ec2-user/hadoop</value>
        </property>
        <property>
                <name>mapreduce.application.classpath</name>
                <value>/home/ec2-user/hadoop/etc/hadoop:/home/ec2-user/hadoop/share/hadoop/common/lib/*:/home/ec2-user/hadoop/share/hadoop/common/*:/home/ec2-user/hadoop/share/hadoop/hdfs:/home/ec2-user/hadoop/share/hadoop/hdfs/lib/*:/home/ec2-user/hadoop/share/hadoop/hdfs/*:/home/ec2-user/hadoop/share/hadoop/mapreduce/*:/home/ec2-user/hadoop/share/hadoop/yarn:/home/ec2-user/hadoop/share/hadoop/yarn/lib/*:/home/ec2-user/hadoop/share/hadoop/yarn/*</value>
        </property>
</configuration>

```

`yarn-site.xml`
```xml
<configuration>
        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
        <property>
                <name>yarn.nodemanager.auxservices.mapreduce.shuffle.class</name>
                <value>org.apache.hadoop.mapred.ShuffleHandler</value>
        </property>
</configuration>
```

`hadoop-env.sh`
```bash
export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.362.b08-1.amzn2.0.1.x86_64/jre"
```
JAVA_HOME은 `java -XshowSettings:properties -version 2>&1 > /dev/null | grep 'java.home'` 명령어의 실행 결과로 나온 값으로 설정한다.

설정한 내용을 적용하자.
```bash
$ hdfs namenode -format
```

### passphraseless SSH 설정
하둡은 ssh를 이용해서 자식 노드들과 통신하는데, 비밀번호 없이 통신이 가능하도록 passphraselsess ssh를 설정해 주어야 한다.

관련 설정이 되어 있는지 확인하는 명령어는 다음과 같다.
```bash
$ ssh localhost
Permission denied (publickey,gssapi-keyex,gssapi-with-mic).
```

위와 같이 나온다면 ssh에 비밀번호 없이 접속하기 설정이 되어있지 않은 것이다.
다음 명령어를 통해 설정을 해 주자.
```bash
$ cd ~ 
$ ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod 0600 ~/.ssh/authorized_keys
```

이후 다시 확인해보면 정상적으로 비밀번호 없이 ssh 접속이 가능할 것이다.
```bash
$ ssh localhost
Last login: Wed Aug 31 15:46:02 2022 from 
       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
```

하둡을 실행해 보자
```bash
$ cd ~/hadoop

# Namenode, Datanode Daemon 실행
$ sbin/start-dfs.sh

# Yarn Nodemanager, ResourceManager 실행
$ sbin/start-yarn.sh

# 실행중인 자바 프로세스를 확인해보자.
# Namenode, Datanode, ResourceManager, SecondaryNamenode가 잘 실행중이라면 성공적으로 설치된 것이다.
$ jps
27633 NameNode
27779 DataNode
1412 Jps
30183 ResourceManager
28026 SecondaryNameNode

# 중지
$ sbin/stop-yarn.sh
$ sbin/stop-dfs.sh
```

## 4.  Spark 설치

### 4-1. `pip` 설치
```bash
$ cd ~

# pip 설치
$ conda install pip

# pip 설치 확인
$ which pip
$ pip --version

```

### 4-2. `pyspark` 설치
```bash
$ pip install pyspark
```

### 4-3. spark 설치

1. 스파크 다운로드 및 설치

[Spark 다운로드 페이지](https://spark.apache.org/downloads.html)에서 현재 우리의 하둡 버전에 맞는 스파크를 다운받자.

```bash
$ cd ~

# Spark 다운로드 (3.3.2)
$ wget https://dlcdn.apache.org/spark/spark-3.3.2/spark-3.3.2-bin-hadoop3.tgz

# Spark 설치
$ tar -xvzf spark-3.3.2-bin-hadoop3.tgz

# Symlink 설정하기
$ ln -s spark-3.3.2-bin-hadoop3 spark

# 설치파일 삭제
$ rm -rf spark-3.3.2-bin-hadoop3.tgz
```

2. `~/.bashrc` 설정
`vim ~/.bashrc`
```bash
# spark가 설치된 폴더
export SPARK_HOME="$HOME/spark"

# spark의 실행 파일이 들어있는 폴더를 PATH에 등록해준다.
export PATH=$CONDA_HOME/bin:$JAVA_HOME/bin:$HADOOP_HOME/bin:$SPARK_HOME/bin:$PATH
```

변경된 설정을 적용하기 위해 `source ~/.bashrc` 를 입력해 준다.

3. 동작 확인

`pyspark` 명령어를 통해 확인해 보자.

```bash
$ pyspark
Python 3.9.12 (main, Apr  5 2022, 06:56:58)
[GCC 7.5.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
22/09/01 15:49:41 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /__ / .__/\_,_/_/ /_/\_\   version 3.3.0
      /_/

Using Python version 3.9.12 (main, Apr  5 2022 06:56:58)
Spark context Web UI available at http://ip-172-31-52-162.ap-northeast-2.compute.internal:4040
Spark context available as 'sc' (master = local[*], app id = local-1662047382849).
SparkSession available as 'spark'.
>>> sc
<SparkContext master=local[*] appName=PySparkShell>
>>> spark
<pyspark.sql.session.SparkSession object at 0x7f170f7a16a0>
>>>
```

위와 같이 실행되면 잘 설치된 것이다.


## 참고
https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html
https://spark.apache.org/docs/latest/