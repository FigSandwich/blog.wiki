# MariaDB 설정

## 설치

`
sudo docker pull pjh603/mariadb
`
  
`
sudo docker run --name pjh603/mariadb -e MYSQL_ROOT_PASSWORD=1234 -d -p 3306:3306 -dit --restart unless-stopped mariadb
`
  
## DB 생성
  
`
create database blog
`
## 유져생성 및 권한부여
`
create user 'blog'@'%' identified by 'asd123';
`
  
`
grant all privileges on blog.* to 'asd123'@'%';
`
  
`
flush privileges
`
  
## 테이블

CREATE TABLE 'TB_MESSAGE' (
  'MSGNO' int(10) NOT NULL AUTO_INCREMENT,
  'NAME' varchar(100) DEFAULT NULL,
  'PW' varchar(100) DEFAULT NULL,
  'PHONE' varchar(100) DEFAULT NULL,
  'MESSAGE' varchar(1000) DEFAULT NULL,
  'DATE' varchar(100) DEFAULT NULL,
  PRIMARY KEY ('MSGNO')
) ENGINE=InnoDB AUTO_INCREMENT=13 DEFAULT CHARSET=utf8mb4;



