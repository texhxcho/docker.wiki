Docker 기반에 ELK 설치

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

# ---Ubuntu 실행상태에서 docker 를 다시 설치한다.---
~~~
apt-get update
apt-get install docker.io
service docker start
~~~

# ELK 검색/다운로드/실행
~~~
docker pull senorllama/elk
~~~

