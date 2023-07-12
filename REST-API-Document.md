# Register, Login and Logout
## Register
<table>
<tr>
<td>Method</td><td>POST</td>
<tr>
<tr>
<td>URI</td><td>/api/register</td>
<tr>
<tr>
<td>Header</td>
<td></td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "email": "asdf@lge.com",
    "pwd": "qwer",
    "firstname": "Gildong",
    "lastname": "Hong",
    "ip": "127.0.0.1?",
    "question1": "answer1",
    "question2": "answer2",
    "question3": "answer3",
    "contact_id": "asdf@lge.com",
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

## Login
<table>
<tr>
<td>Method</td><td>POST</td>
<tr>
<tr>
<td>URI</td><td>/api/login</td>
<tr>
<tr>
<td>Header</td>
<td></td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "username": "1234",
    "password": "5678"
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {
        "response": "user_uuid"
    }
}
```

</td>
<tr>
</table>

## Logout
<table>
<tr>
<td>Method</td><td>POST</td>
<tr>
<tr>
<td>URI</td><td>/api/logout</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

## Reset password
<table>
<tr>
<td>Method</td><td>PUT</td>
<tr>
<tr>
<td>URI</td><td>/api/reset</td>
<tr>
<tr>
<td>Header</td>
<td></td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "email": "asdf@lge.com",
    "question1": "answer1",
    "question2": "answer2",
    "question3": "answer3"
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {
        "response": "one time password"
    }
}
```

</td>
<tr>
</table>

# User
## Get user list
Get all user list
<table>
<tr>
<td>Method</td><td>GET</td>
<tr>
<tr>
<td>URI</td><td>/api/user</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {
        "response": [
            {
                "uuid": "user_uuid",
                "email": "asdf@lge.com",
                "firstname": "Gildong",
                "lastname": "Hong",
                "ip": "127.0.0.1?",
                "online": 1,
                "enable": 1,
                "question1": "answer1",
                "question2": "answer2",
                "question3": "answer3",
                "contact_id": "asdf@lge.com",
            },
        ]
    }
}
```

</td>
<tr>
</table>

## Get user
<table>
<tr>
<td>Method</td><td>GET</td>
<tr>
<tr>
<td>URI</td><td>/api/user/{user_uuid}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {
        {
            "uuid": "user_uuid",
            "email": "asdf@lge.com",
            "firstname": "Gildong",
            "lastname": "Hong",
            "ip": "127.0.0.1?",
            "online": 1,
            "enable": 1,
            "question1": "answer1",
            "question2": "answer2",
            "question3": "answer3",
            "contact_id": "asdf@lge.com",
        }
    }
}
```

</td>
<tr>
</table>

## Update user
<table>
<tr>
<td>Method</td><td>PUT</td>
<tr>
<tr>
<td>URI</td><td>/api/user/{user_uuid}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "email": "asdf@lge.com",
    "pwd": "qwer",
    "firstname": "Gildong",
    "lastname": "Hong",
    "ip": "127.0.0.1?",
    "question1": "answer1",
    "question2": "answer2",
    "question3": "answer3",
    "contact_id": "asdf@lge.com",
    "reset": "true (in case of reset password)"
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

## Delete user (Admin)
<table>
<tr>
<td>Method</td><td>DELETE</td>
<tr>
<tr>
<td>URI</td><td>/api/user/{user_uuid}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

## Enable/Disable contact (Admin)
<table>
<tr>
<td>Method</td><td>PUT</td>
<tr>
<tr>
<td>URI</td><td>/api/contact</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "user": "target_user_id",
    "status": "0 / 1"
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

## Search
<table>
<tr>
<td>Method</td><td>GET</td>
<tr>
<tr>
<td>URI</td><td>/api/search/{search_string}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {
        "response": [
            {
                "email": "asdf@lge.com",
                "pwd": "qwer",
                "firstname": "Gildong",
                "lastname": "Hong",
                "ip": "127.0.0.1?",
                "status": 1,
                "summary": "",
                "question1": "answer1",
                "question2": "answer2",
                "question3": "answer3",
                "contact_id": "asdf@lge.com",
            },
        ]
    }
}
```

</td>
<tr>
</table>

# Contact
## Add contact
<table>
<tr>
<td>Method</td><td>POST</td>
<tr>
<tr>
<td>URI</td><td>/api/contact/{uuid}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "favorite_uuid": "favorite_uuid",
    "nickname": "Hawaii"
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

## Get contacts
<table>
<tr>
<td>Method</td><td>GET</td>
<tr>
<tr>
<td>URI</td><td>/api/contact/{uuid}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok",
    "contents": [
        {
            "favorite_uid": {
                "uuid": "favorite_uid",
                "contact_id": "test1@lge.com",
                "email": "test1@lge.com",
                "firstname": "Bumsoo",
                "lastname": "Kim",
                "ip": "192.168.2.4",
                "online": 1,
                "enable": 1,
                "question1": "a1",
                "question2": "a2",
                "question3": "a3"
            },
            "nickname": "Hawaii"
        },
    ]
}
```

</td>
<tr>
</table>

## Delete contact
<table>
<tr>
<td>Method</td><td>DELETE</td>
<tr>
<tr>
<td>URI</td><td>/api/contact/{uuid}</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td>

```json
{
    "favorite_uuid": "favorite_uuid"
}
```

</td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {}
}
```

</td>
<tr>
</table>

# Schedule
## Get schedule list
Get schedule list
<table>
<tr>
<td>Method</td><td>GET</td>
<tr>
<tr>
<td>URI</td><td>/api/schedule</td>
<tr>
<tr>
<td>Header</td>
<td>

```json
{
    "Authorization": "user_uuid"
}
```

</td>
</tr>
<tr>
<td>Body</td>
<td></td>
</tr>
<tr>
<td>Response</td>
<td>

```json
{
    "result": "ok / nok",
    "contents": {
        "response": [
            {
                "rid": "room_index",
                "room_id": "room_uuid",
                "owner_id": "user_uuid",
                "vport": 5001,
                "aport": 5002,
                "created_at": "created date",
                "updated_at": "updated date"
            },
        ]
    }
}
```

</td>
<tr>
</table>