앞에서 실패한 Docker 기반의 ELK 설치를 다시 해 봅니다.  

sebp/elk에는ubuntu 14.04와 ELK 최신 버전이 적용됨

# Docker 설치
~~~
https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac
~~~

# Docker 실행 및 elk 설치
~~~
boot2docker up
boot2docker ssh
docker pull sebp/elk
docker run -p 5601:5601 -p 9200:9200 -p 5000:5000 -e "http.host=0.0.0.0" -e "transport.host=127.0.0.1" -it --name elk sebp/elk
#docker run -p 5601:5601 -p 9200:9200 -p 5000:5000 -it --name elk sebp/elk
docker exec -it elk /bin/bash
~~~

# Docker 실행 실패시 아래 명령으로 확인 후 삭제 처리
~~~
docker stats
docker stop elk
docker rm elk
~~~

# 네트웍 인터페이스 오류 발생시 다음과 같이 실행
- https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#docker-cli-run-prod-mode
~~~
Failed to find a usable hardware address from the network interfaces
sudo sysctl -w vm.max_map_count=262144
~~~

# ELK 로 nginx 로그 분석하기
~~~
boot2docker ssh
docker run -p 80:80 -it --link elk:elk --name nginx ubuntu
apt-get update
apt-get install nginx
echo "deb http://packages.elastic.co/logstashforwarder/debian stable main" | tee -a /etc/apt/sources.list
apt-get update
apt-get install logstash-forwarder
~~~
# Docker 상태 확인
~~~
docker ps -a
~~~

# logstash forwarder 설정 파일 수정
~~~
vim /etc/logstash-forwarder.conf
"network": {
   "servers": [ "172.17.0.18:5044" ]
},
"files": [
    {
      "paths": [
        "/var/log/nginx/access.log"
      ]
    }
]
~~~

# Kibana 접속하여 확인
- 내 경우 vboxnet3 가 Host 에서 접속할 IP 였음
~~~
http://192.168.59.103:5601/
~~~


* 참조 : http://blog.naver.com/PostView.nhn?blogId=tmondev&logNo=220523961787
