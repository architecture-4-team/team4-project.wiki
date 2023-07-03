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
    `uuid` varchar  NOT NULL ,
    `contact_id` varchar  NOT NULL ,
    `email` varchar  NOT NULL ,
    `password` varchar  NOT NULL ,
    `firstname` varchar  NOT NULL ,
    `lastname` varchar  NOT NULL ,
    `ip` varchar  NOT NULL ,
    `created_at` timestamp  NOT NULL DEFAULT current_timestamp,
    `updated_at` timestamp  NOT NULL DEFAULT current_timestamp ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`uuid`)
);

CREATE TABLE IF NOT EXISTS `rooms` (
    `room_id` varchar  NOT NULL ,
    `uuid` varchar  NOT NULL ,
    `aport` integer  NOT NULL DEFAULT 10001,
    `vport` integer  NOT NULL DEFAULT 10002,
    `created_at` timestamp  NOT NULL DEFAULT current_timestamp,
    `updated_at` timestamp  NOT NULL DEFAULT current_timestamp ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`room_id`)
    FOREIGN KEY (`uuid`) REFERENCES `users` (`uuid`) ON delete CASCADE
);

CREATE INDEX `idx_users_contact_id` ON `users` (`contact_id`);
```