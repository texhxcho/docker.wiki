앞에서 실패한 Docker 기반의 ELK 설치를 다시 해 봅니다.  

sebp/elk에는ubuntu 14.04와 ELK 최신 버전이 적용됨


# Docker 실행 및 elk 설치
~~~
boot2docker 실행
docker pull sebp/elk
docker run -p 5601:5601 -p 9200:9200 -p 5000:5000 -e "http.host=0.0.0.0" -e "transport.host=127.0.0.1" -it --name elk sebp/elk
docker exec -it elk /bin/bash
~~~

# Docker 실행 실패시 아래 명령으로 확인 후 삭제 처리
~~~
docker stats
docker stop elk
docker rm elk
~~~

* 참조 : http://blog.naver.com/PostView.nhn?blogId=tmondev&logNo=220523961787
