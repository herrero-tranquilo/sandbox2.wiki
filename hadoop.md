`vmware
centOS 7.*
java8.*
hadoop2.*
eclipse`

##### 네트워크설정

ipv4 192.168.204.128
기본라우팅 192.168.204.2

##### jdk hadoop eclipse 설치

```bash
$tar xvf /home/hadoop/다운로드/eclipse-java-2020-03-R-linux-gtk-x86_64.tar.gz

$chown -R hadoop:hadoop ecliplse/
$chown -R hadoop:hadoop jdk1.8.0_251/
```

##### 기존 openjdk 제거
openjdk version "1.8.0_242"

```bash
$rpm -qa|grep jdk
```

java-1.7.0-openjdk-1.7.0.251-2.6.21.1.el7.x86_64
yum remove java-1.8.0-openjdk-headless-1.8.0.242.b08-1.el7.x86_64
java-1.8.0-openjdk-1.8.0.242.b08-1.el7.x86_64
yum remove java-1.7.0-openjdk-headless-1.7.0.251-2.6.21.1.el7.x86_64

```bash
yum remove java-1.7.0-openjdk-headless-....x86_64
$java -verison
```

/home/hadoop

```bash
vi .bash_profile

# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
	. ~/.bashrc
fi

# User specific environment and startup programs

PATH=$PATH:$HOME/.local/bin:$HOME/bin

export PATH=$PATH:$HOME/bin
export JAVA_HOME=/user/local/jdk1.8.0_251
export HADOOP_INSTALL=/user/local/hadoop-2.10.0
export PATH=$PATH:$JAVA_HOME/bin:$HADOOP_INSTALL/bin


source .bash_profile
```
/etc/hosts
```
192.168.204.128 master
192.168.204.128 backup
192.168.204.129 slave1
192.168.204.130 slave2
```
##### 포트[master]
firewall-cmd --permanent --zone=public --add-port=9000/tcp
success
firewall-cmd --reload

##### 방화벽 내리기[master,slave1,slave2]
firewall-cmd --permanent --add-source=192.168.204.128
success
firewall-cmd --reload

##### ssh rsa키[master,slave1,slave2]
```bash
$cd /home/$username

$ssh-keygen -t rsa

$cat /home/$username/.ssh/id_rsa
```


```bash
$cd /home/$username/.ssh

$ls -l
id_rsa
id_rsa.pub

$cp id_rsa.pub authorized_keys
[hadoop@master .ssh] $ssh hadoop@master$cat ~/.ssh/id_rsa.pub >> authorized_keys
[hadoop@master .ssh] $ssh hadoop@slave1$cat ~/.ssh/id_rsa.pub >> authorized_keys
[hadoop@master .ssh] $ssh hadoop@slave2$cat ~/.ssh/id_rsa.pub >> authorized_keys

```

##### 공개키 재분배

```bash
.ssh] scp authorized_keys hadoop@slave1:~/.ssh/
.ssh] scp authorized_keys hadoop@slave2:~/.ssh/
.ssh] ssh-add
```

##### 권한확인
```bash
cd /home/$username/.ssh
644:rw-r--r--
```
##### 테스트
```bash
$ssh hadoop@master date
$ssh hadoop@slave1 date
$ssh hadoop@slave2 date
```

##### 하둡 환경설정파일 수정
```bash
$cd /usr/local/hadoop-2.10.0/etc/hadoop/
```
- hadoop-env.sh
```
# remote nodes.

# The java implementation to use.
export JAVA_HOME=/usr/local/jdk1.8.0.251

```
- masters
```
backup
```
- slaves
```
slave1
slave2                        
```
- core-site.xml
```
<!-- Put site-specific property overrides in this file. -->

<configuration>
        <property>
                <name>fs.default.name</name>
                <value>hdfs://master:9000</value>
        </property>
        <property>
                <name>hadoop.tmp.dir</name>
                <value>/usr/local/hadoop-2.10.0/tmp</value>
        </property>
</configuration>

```
- hdfs-site.xml
```
<!-- Put site-specific property overrides in this file. -->
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>3</value>
        </property>
        <property>
                <name>dfs.permissions.enabled</name>
                <value>false</value>
        </property>

</configuration>
```
