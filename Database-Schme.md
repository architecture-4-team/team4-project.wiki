# Schema
![QuickDBD-export](https://github.com/architecture-4-team/team4-project/assets/50858802/6b344fef-e43c-42de-8d94-c4d4f78a72ae)
## By external tools
coded by [QuickDBD](https://app.quickdatabasediagrams.com/#/)
```
user_table
-
uuid PK varchar
contact_id varchar INDEX
email varchar
password varchar
firstname varchar
lastname varchar
ip varchar
status integer default=1
created_at timestamp default=current_timestamp
updated_at timestamp default=current_timestamp

room_table
-
room_id PK varchar
uuid varchar FK >- user_table.uuid
aport integer default=10001
vport integer default=10002
created_at timestamp default=current_timestamp
updated_at timestamp default=current_timestamp
```
# MySQL
## Create Table
"ON UPDATE CURRENT_TIMESTAMP" and "ON DELETE CASCADE" are updated manually.
```sql
CREATE TABLE `user_table` (
  `uuid` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `contact_id` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `email` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `pwd` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `firstname` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  `lastname` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  `ip` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  `online` tinyint DEFAULT '1',
  `enable` tinyint DEFAULT '1',
  `summary` varchar(512) COLLATE utf8mb4_unicode_ci NOT NULL,
  `question1` varchar(16) COLLATE utf8mb4_unicode_ci NOT NULL,
  `question2` varchar(16) COLLATE utf8mb4_unicode_ci NOT NULL,
  `question3` varchar(16) COLLATE utf8mb4_unicode_ci NOT NULL,
  `created_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`uuid`),
  UNIQUE KEY `idx_user_table_email_pwd` (`email`,`pwd`),
  KEY `idx_users_contact_id` (`contact_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `contact_table` (
  `cid` int NOT NULL AUTO_INCREMENT,
  `owner_uid` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `favorite_uid` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `nickname` varchar(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`cid`),
  KEY `idx_contact_table_owner_uuid_favorite_uuid` (`owner_uid`,`favorite_uid`),
  KEY `contact_table_ibfk_2` (`favorite_uid`),
  CONSTRAINT `contact_table_ibfk_1` FOREIGN KEY (`owner_uid`) REFERENCES `user_table` (`uuid`) ON DELETE CASCADE,
  CONSTRAINT `contact_table_ibfk_2` FOREIGN KEY (`favorite_uid`) REFERENCES `user_table` (`uuid`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci

CREATE TABLE IF NOT EXISTS `room_table` (
    `room_id` varchar(64)  NOT NULL,
    `uuid` varchar(64)  NOT NULL,
    `aport` integer  DEFAULT 10001,
    `vport` integer  DEFAULT 10002,
    `created_at` timestamp  DEFAULT current_timestamp,
    `updated_at` timestamp  DEFAULT current_timestamp ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`room_id`),
    FOREIGN KEY (`uuid`) REFERENCES `user_table` (`uuid`) ON DELETE CASCADE
);

CREATE INDEX `idx_users_contact_id` ON `user_table` (`contact_id`);
```

## Docker compose yml
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    ports:
      - ${HOST_PORT}:${CONTAINER_PORT}
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      TZ: Asia/Seoul
    volumes:
      - ./mysql/db:/var/lib/mysql
      - ./mysql/conf.d/:/etc/mysql/conf.d/
      - /etc/timezone:/etc/timezone:ro      # ubuntu os
      - /etc/localtime:/etc/localtime:ro    # cent, mac os
      - ./mysql/initdb.d/:/docker-entrypoint-initdb.d/
```

# SQLite
## Create Table
```sql
CREATE TABLE `user_table` (
  `uuid` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `contact_id` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `email` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `pwd` varchar(64) COLLATE utf8mb4_unicode_ci NOT NULL,
  `firstname` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  `lastname` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  `ip` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  `online` tinyint DEFAULT '1',
  `enable` tinyint DEFAULT '1',
  `summary` varchar(512) COLLATE utf8mb4_unicode_ci NOT NULL,
  `question1` varchar(16) COLLATE utf8mb4_unicode_ci NOT NULL,
  `question2` varchar(16) COLLATE utf8mb4_unicode_ci NOT NULL,
  `question3` varchar(16) COLLATE utf8mb4_unicode_ci NOT NULL,
  `created_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`uuid`),
  UNIQUE KEY `idx_user_table_email_pwd` (`email`,`pwd`),
  KEY `idx_users_contact_id` (`contact_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `contact_table` (
  `cid` int NOT NULL AUTO_INCREMENT,
  `owner_uid` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `favorite_uid` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `nickname` varchar(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`cid`),
  KEY `idx_contact_table_owner_uuid_favorite_uuid` (`owner_uid`,`favorite_uid`),
  KEY `contact_table_ibfk_2` (`favorite_uid`),
  CONSTRAINT `contact_table_ibfk_1` FOREIGN KEY (`owner_uid`) REFERENCES `user_table` (`uuid`) ON DELETE CASCADE,
  CONSTRAINT `contact_table_ibfk_2` FOREIGN KEY (`favorite_uid`) REFERENCES `user_table` (`uuid`) ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS `room_table` (
    `room_id` varchar(64)  NOT NULL,
    `uuid` varchar(64)  NOT NULL,
    `aport` integer  DEFAULT 10001,
    `vport` integer  DEFAULT 10002,
    `created_at` timestamp  DEFAULT current_timestamp,
    `updated_at` timestamp  DEFAULT current_timestamp ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`room_id`),
    FOREIGN KEY (`uuid`) REFERENCES `user_table` (`uuid`) ON DELETE CASCADE
);

CREATE INDEX `idx_users_contact_id` ON `user_table` (`contact_id`);
```

# Query for testing
## Insert
```sql

CREATE DATABASE studio_project CHARACTER SET = utf8mb4 COLLATE = utf8mb4_unicode_ci;

-- password hidden
CREATE USER 'team4'@'%' IDENTIFIED BY '******' PASSWORD EXPIRE NEVER;
GRANT ALL PRIVILEGES ON studio_project.* TO 'team4'@'%';

INSERT INTO user_table(uuid, contact_id, email, pwd, firstname, lastname, ip, online, enable, summary, question1, question2, question3)
VALUES('user_01', 'test1@lge.com', 'test1@lge.com', 'qwerty', 'Bumsoo', 'Kim', '192.168.2.4', 1, 1, 'test1@lge.com BumSoo Kim', 'a1', 'a2', 'a3');
INSERT INTO user_table(uuid, contact_id, email, pwd, firstname, lastname, ip, online, enable, summary, question1, question2, question3)
VALUES('user_02', 'test2@lge.com', 'test2@lge.com', 'qwerty', 'Ul', 'Na', '192.168.2.5', 1, 1, 'test2@lge.com Ul Na', 'a1', 'a2', 'a3');
INSERT INTO user_table(uuid, contact_id, email, pwd, firstname, lastname, ip, online, enable, summary, question1, question2, question3)
VALUES('user_03', 'test3@lge.com', 'test3@lge.com', 'qwerty', 'Hyosin', 'Park', '192.168.2.6', 1, 1, 'test3@lge.com Hyosin Park', 'a1', 'a2', 'a3');
INSERT INTO user_table(uuid, contact_id, email, pwd, firstname, lastname, ip, online, enable, summary, question1, question2, question3)
VALUES('user_04', 'test4@lge.com', 'test4@lge.com', 'qwerty', 'Soo', 'Lee', '192.168.2.7', 1, 1, 'test4@lge.com Soo Lee', 'a1', 'a2', 'a3');
```