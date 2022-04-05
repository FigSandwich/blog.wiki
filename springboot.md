## Dockerfile 작성

FROM maven:3.8.4-openjdk-8  
  
# COPY /home/park/svn/blog2/blog_blog/target/blog-0.0.1-SNAPSHOT.jar server.jar  
COPY start-server.sh run-server.sh  
  
ENTRYPOINT ["/bin/bash"]  


> ## 쉘 스크립트 파일 작성
  
#!/bin/bash

# clone git

svn update /home/park/svn/blog2/


# move

#cd /home/park/svn/blog2/blog_blog/


# build

mvn -f /home/park/svn/blog2/blog_blog/ clean install


# docker build

sudo docker build -t pjh603/maven:3.8.4-openjdk8 .


# docker run

sudo docker run -p 8081:8081 -it -v /home/park/svn/blog2/blog_blog/target/:/root pjh603/maven:3.8.4-openjdk8




`sudo docker build -t pjh603/maven:3.8.4-openjdk8 .`
