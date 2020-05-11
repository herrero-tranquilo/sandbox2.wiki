`vmware
centOS 7.*
java8.*
hadoop2.*
eclipse`

##### 네트워크설정

ipv4 192.168.204.128
기본라우팅 192.168.204.2

##### jdk hadoop eclipse 설치

tar xvf /home/hadoop/다운로드/eclipse-java-2020-03-R-linux-gtk-x86_64.tar.gz

chown -R hadoop:hadoop ecliplse/
chown -R hadoop:hadoop jdk1.8.0_251/

##### 기존 openjdk 제거
openjdk version "1.8.0_242"

rpm -qa|grep jdk

java-1.7.0-openjdk-1.7.0.251-2.6.21.1.el7.x86_64
yum remove java-1.8.0-openjdk-headless-1.8.0.242.b08-1.el7.x86_64
java-1.8.0-openjdk-1.8.0.242.b08-1.el7.x86_64
yum remove java-1.7.0-openjdk-headless-1.7.0.251-2.6.21.1.el7.x86_64

java -verison

/home/hadoop

vi .bash_profile
javapath hadooppath

source .bash_profile

/etc/hosts
192.168.204.128 master
192.168.204.128 backup
192.168.204.129 slave1
192.168.204.130 slave2

##### 포트[master]
firewall-cmd --permanent --zone=public --add-port=9000/tcp
success
firewall-cmd --reload

##### 방화벽 내리기[master,slave1,2]
firewall-cmd --permanent --add-source=192.168.204.128
success
firewall-cmd --reload

##### ssh rsa키
ssh-keygen -t rsa

cat /home/hadoop/.ssh/id_rsa