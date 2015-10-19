## Hadoop 설치하기

### CentOS 6 및 Java8 준비

- CentOS 6 기준으로 설명드리겠습니다.
- CentOS 설치에 대해서는 다음 Posting을 참조하시기 바랍니다.
  - [CentOS 다운로드 받기](https://github.com/icysword/Study/wiki/Linux.CentOS.Download)
  - [VirtualBox에 CentOS 설치하기](https://github.com/icysword/Study/wiki/Linux.CentOS.VirtualBoxInstall)
  - [CentOS에 Java 8 설치하기](https://github.com/icysword/Study/wiki/Linux.CentOS.Java8)
- 위 과정까지 먼저 진행을 해 줍니다.
- 그런 다음 VM Image를 4개 복사합니다.
  - 복사 방법은 [VirtualBox image 복사하기](https://github.com/icysword/Study/wiki/Linux.CentOS.VMCopy)를 참조하세요.
    - 모두 내부망을 사용해야 하니 NAT말고 추가로 Network 카드를 추가해야 합니다.
  - 각각의 이름을 `hadoop.master` , `hadoop.slave.1` , `hadoop.slave.2` , `hadoop.slave.3` 으로 합니다.


### Network 설정

- 이 부분은 아래 설명한 것과 완벽하게 같게 되지는 않습니다.
  - 각자 Network 환경에 따라 수정하셔야 합니다.

```
# cd /etc/sysconfig/network-scripts
# cp ifcfg-eth0 ifcfg-eth1
# vi ifcfg-eth1
```

- hadoop.master.ifcfg-eth0

```
DEVICE=eth0
HWADDR=08:00:27:06:20:B7
TYPE=Ethernet
UUID=ab63ac3f-ab4c-46a7-baaa-9b36295aa7dd
ONBOOT=no
NM_CONTROLLED=yes
BOOTPROTO=dhcp
```

- hadoop.master.ifcfg-eth1

```
DEVICE=eth1
HWADDR=08:00:27:1D:34:59
TYPE=Ethernet
IPADDR=192.168.56.101
NETWORK=192.168.56.105
GATEWAY=192.168.56.1
NETMASK=255.255.255.0
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=no
```

- Network Restart

```
# /etc/init.d/network restart
```

- 위 과정과 같은 방법으로 다른 server 들도 설정합니다.
  - hadoop.slave.1 : `192.168.56.105`
  - hadoop.slave.2 : `192.168.56.102`
  - hadoop.slave.3 : `192.168.56.103`

- host 설정
  - 4대의 pc에 동일하게 다 설정

```
# vi /etc/hosts
```

```
192.168.56.101 hadoop.master
192.168.56.105 hadoop.slave.1
192.168.56.102 hadoop.slave.2
192.168.56.103 hadoop.slave.3
```

- IP를 위와 똑같이 하려하지 마시고, `ifconfig`로 확인한 값에 따라 설정하세요.
- 장치 이름이 `eth1`이 아닐 수도 있습니다. 해당 장비이름에 맞추어서 설정하세요.  

- ssh 연결 확인
  - 처음 연결시 인증을 받아야 합니다. (yes 입력)
  - 다음부터 연결 할때마다 password를 입력해야 합니다.
  - 그래서 인증 key를 생성해서 배포하는게 편리합니다.

```
ssh hadoop.slave.1     # yes 입력
ssh hadoop.slave.1     # root@hadoop.slave.1의 password 입력
ssh-keygen -t rsa      # enter 3번
```

- 실제 화면은 다음과 같습니다.

```
[root@hadoop network-scripts]# ssh hadoop.slave.1
The authenticity of host 'hadoop.slave.1 (192.168.56.105)' can't be established.
RSA key fingerprint is c4:29:35:8f:56:14:24:d6:0a:1e:ed:29:39:0e:98:be.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'hadoop.slave.1,192.168.56.105' (RSA) to the list of known hosts.
Connection closed by 192.168.56.105
[root@hadoop network-scripts]# ssh hadoop.slave.1
root@hadoop.slave.1's password: 
[root@hadoop ~]# ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
cd:8e:7e:e1:71:87:09:fd:e6:bb:a1:61:80:33:63:e3 root@hadoop.slave.1
The key's randomart image is:
+--[ RSA 2048]----+
|                 |
|                 |
|           .     |
|         +. .    |
|        S +. +   |
|       o Bo.+ +  |
|        E..+o+.  |
|       .  o. o.. |
|        ..  . oo |
+-----------------+
```

---------------

#### Hadoop 설치

1. Hadoop download 및 압축풀기, PATH 지정
  - Hadoop Download : <http://hadoop.apache.org> (2.6.1)
  - 홈 Directory로 이동 : `mv hadoop-2.6.1.tar.gz ~`
  - 압축 풀기 : `tar zxvf  hadoop-2.6.1.tar.gz`
  - Link 생성 : `ln -s hadoop-2.6.1 hadoop`
  - `.bash_profile`에 HADOOP_HOME 과 PATH 설정 : `vi .bash_profile`
  ```
export JAVA_HOME=~/java
export HADOOP_HOME=~/hadoop

PATH=$PATH:$HOME/bin:$JAVA_HOME/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin

export PATH
```

1. Hadoop 환경변수 설정
  - 환경설정 파일이 있는 경로 : `$HADOOP_HOME/etc/hadoop/`
    - hadoop-env.sh : Hadoop을 실행하는 shell-script로서, JDK path, classpath 등을 설정
    - slaves : data node들의 server를 지정
    - core-site.xml : HDFS와 MapReduce에서 공통적으로 사용할 정보 설정 , hdfs-site와 mapred-site의 공통 설정 부분
    - hdfs-site.xml : HDFS(Hadoop File System) 관련 환경 정보 설정
    - mapred-site.xml : MapReduce의 application 정보 설정
    - yarn-site.xml : Resource Manager, Node Manager 정보 설정
    - yarn-env.sh : Yarn을 실행하는 shee-script
    - 자세한 사항은 <http://hadoop.apache.org/docs/r2.5.0/hadoop-project-dist/hadoop-common/ClusterSetup.html> 를 참조하세요.
  - hadoop-env.sh 최상단에 추가
  ```
export JAVA_HOME=~/java
export HADOOP_HOME=~/hadoop
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_CONF_DIR = $HADOOP_HOME/etc/hadoop
export YARN_CONF_DIR=$HADOOP_HOME/etc/hadoop
```
  - yarn-env.sh 최상단에 추가
  ```
export JAVA_HOME=~/java
export HADOOP_HOME=~/hadoop
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export YARN_CONF_DIR=$HADOOP_HOME/etc/hadoop
```
  - slaves 에 노드들 저장
  ```
hadoop.slave.1
hadoop.slave.2
hadoop.slave.3
```
  - core-site.xml 의 아래 tag 부분에 추가
  ```XML
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://hadoop.master:9000</value>
  </property>
</configuration>
```
  - ~/hadoop/hadoop/tmp 라는 디렉토리 생성
    - 자세한 사항은 Link 참조 : <http://hadoop.apache.org/docs/r2.6.1/hadoop-project-dist/hadoop-common/core-default.xml>
  - hdfs-site.xml 의 아래 tag 부분에 추가
  ```XML
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>3</value>
  </property>
  <property>
    <name>dfs.permissions.enabled</name>
    <value>false</value>
  </property>
  <property>
    <name>dfs.namenode.secondary.http-address</name>
    <value>hadoop.slave.1:50090</value>
  </property>
  <property>
    <name>dfs.namenode.secondary.https-address</name>
    <value>hadoop.slave.1:50091</value>
  </property>
</configuration>
```
    - 참조 : <http://hadoop.apache.org/docs/r2.6.1/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml>
  - mapred-site.xml 의 아래 tag 부분에 추가
  ```XML
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```
    - 참조 : <http://hadoop.apache.org/docs/r2.6.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/mapred-default.xml>
  - yarn-site.xml 에 Resource Manager, Node Manager 정보 설정
  ```XML
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>
  <property>
    <name>yarn.resourcemanager.resource-tracker.address</name>
    <value>hadoop.master:8025</value>
  </property>
  <property>
    <name>yarn.resourcemanager.scheduler.address</name>
    <value>hadoop.master:8030</value>
  </property>
  <property>
    <name>yarn.resourcemanager.address</name>
    <value>hadoop.master:8040</value>
   </property>
</configuration>
```
    - 참고 : <http://hadoop.apache.org/docs/r2.6.1/hadoop-yarn/hadoop-yarn-common/yarn-default.xml>

---------------

- 인증키가 생성되었습니다.
- ssh 인증키를 배포해야 합니다.

```
cd ~/hadoop
mkdir ~/hadoop
```

```
cd ~/.ssh/
scp id_rsa.pub ~/hadoop/.ssh/authorized_keys
scp id_rsa.pub root@hadoop.slave.1:~/hadoop/.ssh/authorized_keys
scp id_rsa.pub root@hadoop.slave.2:~/hadoop/.ssh/authorized_keys
scp id_rsa.pub root@hadoop.slave.3:~/hadoop/.ssh/authorized_keys
```

- 참고로 test를 할려면 hadoop이 아닌 ~/.ssh/authorized_keys에 추가한 뒤에 접속시 암호를 안묻는지 확인하면 됩니다.
```
scp id_rsa.pub root@hadoop.slave.1:~/.ssh/authorized_keys
ssh hadoop.slave.1
```

- 이후 `ssh hadoop.slave.1` 등으로 접속할 때 password를 묻지 않습니다.

--------------------

#### hadoop 배포

- 참고로 master의 내용을 slave로 복사가 필요한 경우 아래와 같이 가능합니다.
  ```
scp .bash_profile root@hadoop.slave.1:~
scp .bash_profile root@hadoop.slave.2:~
scp .bash_profile root@hadoop.slave.3:~

scp -r hadoop-2.6.1 root@hadoop.slave.1:~

ssh root@hadoop.slave.1 "ln -s hadoop-2.5.1 hadoop"
```
#### hadoop 실행

```
hadoop namenode -format
start-all.sh
```

- 참고로 다 내리는 것은
```
stop-all.sh
```

- 참고로 slave 에서 datanode를 실행시키는 명령어는
```
hadoop datanode
```

- jsp 명령어로 확인
  - hadoop.master
  ```
[root@hadoop ~]# jps
6070 Jps
3420 ResourceManager
```
  - hadoop.slave.1
  ```
[root@hadoop ~]# jps
6070 Jps
3420 ResourceManager
```
  - hadoop.slave.2
  ```
[root@hadoop ~]# jps
3650 Jps
3419 DataNode
3501 NodeManager
```
  - hadoop.slave.3
  ```
[root@hadoop ~]# jps
5505 Jps
3058 ResourceManager
5274 DataNode
5371 NodeManager
```

- 이상하다 namenode가 없다.
  - http://hadoop.master:50070 : 안붙음
  - http://hadoop.master:8088 : 붙음

- core-site.xml에서 temp 폴더 설정을 지웠다.
```
  <property>
    <name>hadoop.tmp.dir</name>
    <value>~/hadoop/hadoop/tmp/</value>
  </property>
```
- 그런 다음 all stop 한다.
```
stop-all.sh
```
- 다시 시작
```
hadoop namenode -format
start-all.sh
```
- jps 로 확인하니 떴다.
```
[root@hadoop ~]# jps
9025 ResourceManager
8788 NameNode
9093 Jps
```
- core-site.xml을 다시 원래대로 추가 후 저장
```
  <property>
    <name>hadoop.tmp.dir</name>
    <value>~/hadoop/hadoop/tmp/</value>
  </property>
```
  - 위 구분이 master에 있으면 namenode는 안뜨는데 datanode는 뜸
  - 그래서 master에는 지우고, slave에만 넣었더니 `hadoop datanode`로 실행이 가능
