## 업데이트 내역

220409
서버 내부IP 변경으로 인한 접속 오류 -> 고정 IP 할당

220405
같은 도메인을 사용하는 https 서버와의 충돌로 인한 요청 오류(서버 중지) 
-> 60초 간격으로 응답코드 200 수신여부 체크 후 실패시 컨테이너 재시작 스크립트 작성

`#!/bin/bash`
`while : `
`do`
        `NUM1=$(curl -s -o /dev/null -I -w "%{http_code}" http://figsandwich.asuscomm.com)`
        `NUM2=200`
        `if [ $NUM1 -eq $NUM2 ]; then`
                `echo "200"`
        `else`
                `echo "error"`
                `sudo docker ps -q > docker_ps.txt`
                `sed -i '/c6ef13b3ec25/d' docker_ps.txt`
                `sed -i '/054d8efd0a38/d' docker_ps.txt`
                `VAR2=$(cat docker_ps.txt)`
                `sudo docker stop ${VAR2}`
                `sudo sh springboot-server-start.sh &`

        `fi`
        `sleep 60`
`done`


## url

http://figsandwich.asuscomm.com/


## 자세한 정보는 아래를 확인해주세요
[DB](https://github.com/FigSandwich/blog/wiki/DB)  
[Docker](https://github.com/FigSandwich/blog/wiki/docker)  
[SpringBoot Server](https://github.com/FigSandwich/blog/wiki/springboot)  
[svn](https://github.com/FigSandwich/blog/wiki/svn)  

## 작동환경

hp prodesk 400 g4 mini  
_(_
_I5-6500T_
_8GB_
_256GB_
_1TB_
_centos 8 stream_
_)_
