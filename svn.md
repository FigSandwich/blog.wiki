## centos 컨테이너 설치 및 접근
  
`
sudo docker pull centos
`
  
`
docker run -it --net=host --name=docker-centos centos:latest /bin/bash
`
   
`
sudo docker exec -it c6ef13b3ec25 /bin/bash
`

## 패키지 설치 및 설정
`
yum install subversion
`
  
`
mkdir ~/svn
`
  
`
cd ~/svn
`
  
`svnadmin create --fs-type fsfs blog`
  
***
`
vi ~/svn/blog/conf/authz
`
  
[aliases]
  
[groups]  
usergroup = park
  
[/]  
*=rw  
[repository:/blog]  
@usergroup=rw  
  
***
  
`
vi ~/svn/blog/conf/passwd
`
  
[users]  
park = asd123
  
***
  
`
vi ~/svn/blog/conf/svnserve.conf
`
   
[general]  
anon-access = none  
auth-access = write  
password-db = passwd  



## 시작

`
svnserve -d -r ~/svn/
`  

## 동작 확인
  
`
svn info svn://localhost/blog2
`
  
## 업데이트

svn update ~/svn/blog2/
