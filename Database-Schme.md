# Schema
## By external tools
coded by [QuickDBD](https://app.quickdatabasediagrams.com/#/)
```
users
-
uuid PK varchar
contact_id varchar INDEX
email varchar
password varchar
firstname varchar
lastname varchar
ip varchar
created_at timestamp default=current_timestamp
updated_at timestamp default=current_timestamp

rooms
-
room_id PK varchar
uuid varchar FK >- users.uuid
aport integer default=10001
vport integer default=10002
created_at timestamp default=current_timestamp
updated_at timestamp default=current_timestamp
```
## MySQL query
"ON UPDATE CURRENT_TIMESTAMP" and "ON DELETE CASCADE" are updated manually.
```sql
CREATE TABLE IF NOT EXISTS `users` (
    `uuid` varchar(64)  NOT NULL ,
    `contact_id` varchar(256)  NOT NULL ,
    `email` varchar(64)  NOT NULL ,
    `password` varchar(64)  NOT NULL ,
    `firstname` varchar(32)  NOT NULL ,
    `lastname` varchar(32)  NOT NULL ,
    `ip` varchar(32)  NOT NULL ,
    `created_at` timestamp  DEFAULT current_timestamp,
    `updated_at` timestamp  DEFAULT current_timestamp ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`uuid`)
);

CREATE TABLE IF NOT EXISTS `rooms` (
    `room_id` varchar(64)  NOT NULL ,
    `uuid` varchar(64)  NOT NULL ,
    `port` integer  NOT NULL DEFAULT 10001,
    `created_at` timestamp  DEFAULT current_timestamp,
    `updated_at` timestamp  DEFAULT current_timestamp ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`room_id`),
    FOREIGN KEY (`uuid`) REFERENCES `users` (`uuid`) ON DELETE CASCADE
);

CREATE INDEX `idx_users_contact_id` ON `users` (`contact_id`);
```