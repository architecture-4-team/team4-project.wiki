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

# User
## Contact
### Add contact
Add user's favorites
<table>
<tr>
<td>Method</td><td>POST</td>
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
    "uuid": "dst_user_uuid",
    "nickname": "who are you"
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

### Delete contact (Admin)
<table>
<tr>
<td>Method</td><td>DELETE</td>
<tr>
<tr>
<td>URI</td><td>/api/contact/{user_uuid}</td>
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

### Enable/Disable contact (Admin)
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

### Get contact list
Get user's favorite list
<table>
<tr>
<td>Method</td><td>GET</td>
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

### Get contact
<table>
<tr>
<td>Method</td><td>GET</td>
<tr>
<tr>
<td>URI</td><td>/api/contact/{dst_user_uuid}</td>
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
        }
    }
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