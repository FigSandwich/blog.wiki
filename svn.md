sudo docker pull centos

docker run -it --net=host --name=docker-centos centos:latest /bin/bash

sudo docker exec -it c6ef13b3ec25 /bin/bash

yum install subversion

mkdir ~/svn

cd ~/svn

svnadmin create --fs-type fsfs 저장소명

***

~/svn/저장소명/conf/authz

[aliases]
[groups]
usergroup = 사용자,사용자

[/]
*=rw
[repository:/저장소명]
@usergroup=rw

***


~/svn/저장소명/conf/passwd


[users]
사용자 = 비밀번호

***

~/svn/저장소명/conf/svnserve.conf

[general]
anon-access = none
auth-access = write
password-db = passwd



