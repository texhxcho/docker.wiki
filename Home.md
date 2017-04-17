Docker 기반에 ELK 설치 - 실패

# Docker 설치
https://github.com/boot2docker/osx-installer/releases
- Mac 에서 Docker 실행
boot2docker

# Ubuntu 를 설치/실행한다.
~~~
docker images
docker search elk
// docker pull senorllama/elk
docker pull ubuntu
docker run -it ubuntu  
~~~

# ~~Ubuntu 실행상태에서 docker 를 다시 설치한다.~~
~~~
apt-get update
apt-get install docker.io
service docker start
~~~

# ELK 검색/다운로드/실행
~~~
docker pull senorllama/elk
~~~

# 다음 에러 발생하며 되지 않음 ㅜㅜ
~~~
bash-3.2$ docker run -it senorllama/elk
Starting Elasticsearch
 * Starting Elasticsearch Server                                                                                                  sysctl: setting key "vm.max_map_count": Read-only file system
                                                                                                                           [ OK ]
Starting syslog
 * Starting enhanced syslogd rsyslogd                                                                                      [ OK ] 
Starting Logstash
logstash started.
Starting Kibana
Kibana started with pid 109
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.17.0.8. Set the 'ServerName' directive globally to suppress this message
~~~

# 그래서 ubuntu 설치한데다 다음 https://okky.kr/article/328309 참조하여 설치 ㅋ
~~~
apt-get update
apt-get install curl -y
apt-get install tar -y
mkdir download
cd download
curl -O https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-2.3.3.tar.gz
~~~
