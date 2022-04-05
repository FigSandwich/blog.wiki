## Dockerfile 작성

FROM maven:3.8.4-openjdk-8  
  
# COPY /home/park/svn/blog2/blog_blog/target/blog-0.0.1-SNAPSHOT.jar server.jar  
COPY start-server.sh run-server.sh  
  
ENTRYPOINT ["/bin/bash"]  


## 쉘 스크립트 파일 작성

vi springboot-server-start.sh
***
  
#!/bin/bash

svn update /home/park/svn/blog2/  
mvn -f /home/park/svn/blog2/blog_blog/ clean install  
sudo docker build -t pjh603/maven:3.8.4-openjdk8 .  
sudo docker run -p 8081:8081 -it -v /home/park/svn/blog2/blog_blog/target/:/root pjh603/maven:3.8.4-openjdk8 

***

vi start-server.sh  

***

#!/bin/bash  
java -jar /root/blog-0.0.1-SNAPSHOT.jar  

## 도커파일 빌드
`sudo docker build -t pjh603/maven:3.8.4-openjdk8 .`


## 실행 
`sudo sh springboot-server-start.sh `