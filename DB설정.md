# MariaDB 설정

## 설치

## 유니코드 설정

sudo vi /etc/my.cnf.d/client.cnf


	[client]
	default-character-set=utf8



sudo vi /etc/my.cnf.d/mysql-clients.cnf


	[mysql]
	default-character-set=utf8
	[mysqldump]
	default-character-set=utf8
 

sudo vi /etc/my.cnf.d/mariadb-server.cnf


	[mysqld]
	collation-server = utf8_unicode_ci
	init-connect='SET NAMES utf8'
	character-set-server = utf8


## 유져생성

## DB 생성 및 권한부여

## 테이블 생성

