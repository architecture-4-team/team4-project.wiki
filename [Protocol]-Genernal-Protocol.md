# Registration

 * picture
    <details>

    <summary>접기/펼치기</summary>

    ![registration image](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/registration.jpg?raw=true)

    </details>

 * sequence diagram

    ![registration sequence](http://www.plantuml.com/plantuml/svg/RKyxRiCm3Drv2iAxBr0KXOSkNHlu08BCs4GSII4fdpzYh2d8flSN9xKWLkyxX6XPS5OIA8tYo2Kamy6P0OD-a2uaHnVF9u2RSFpf-0l_QMKr2SOvDV2efEPJV0IZxZf3t-FOCNfCIqvAa7Ap2Q-RGTmetd2fPUVuweEL4edtpFFVBrwpOFK_KbhGSx3G-zBKj7Ri4m00)

 * payload
```json
{
  "command": "REGISTRATION",
  "contents": {
     "email" : "id@gmail.com",
     "password" : "******",
     "lastname" : "Bond",
     "firstname" : "James",
     "contactid" : "dO7",
     "verifyquestion_1" : "my favorite number",
     "verifyanswer_1" : "1",
     "verifyquestion_2" : "my favorite color",
     "verifyanswer_2" : "violet",
     "verifyquestion_3" : "name of my middle school",
     "verifyanswer_3" : "abc middle school",
   },
}
```

```json
{
  "command": "REGISTRATION",
  "response": ["OK" | "NOT_OK"]
  "contents": {
     "uuid" : "xxxxxxxxxxxxxxxxxxxx"
     "email" : "id@gmail.com",
     "password" : "******",
     "reason" : "NOT REGISTERED"
   },
}
```

# SESSION
* sequence diagram 

  ![SESSION](https://www.plantuml.com/plantuml/svg/hP9T2zCm58RlyoiEkV3A8NWvnjZOwYYE5TODRmPosfnXC4rAJk84vtyt3PLPFnYYDsd9USxB-q1M7D27s1aXC0PdOzUG5n-q8hWw5nhtMOW-4RhLFTe0yXqrK9F_H5u2CjnuEZupULZtlT4j1kriXY9EeRp_AyOeH4IOBLCgpE6gZG5jWJhK1b0fJyo0La6Fp3Vd5Lmil80sXNm4kQzsvK524qFI42bXbe8YfY1F8NhxFPk7gqMph8kwBgl3ubMp778k0W3Wo-Ft4cJhkWwjadEG8orV_WJOG3Pm8YQRQPHR3vkJ-jFzXCMeStx-_Z3yAkxtkq0JW6FR4gbyozaWZWPGdpURejZ2FpcaMhspJ0DHlNqg-BnvFeVsP9ZWckp7zey71gz_f_DcNUx_fysXEht_6oDFoCwEct0iTcLzAex5zWzsLWcnIcVip3S0)

# Log in/out
* picture

    <details>
        <summary>접기/펼치기</summary>
           ![login/out picture](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/log_in_out.jpg?raw=true)
    </details>

* sequence diagram

  ![LOGIN/LOGOUT sequence](https://www.plantuml.com/plantuml/svg/pPHFYnD14CNlyocA4VmZxEuz1urWM1Pb0zaiU0X8pNIjDlRqZ5tLQy3iTxTcx2JsA64K3rk7eNgw-fUybtwPis2GsBZYsMUHZcSN5vr3txyvhzlcWkbh95_JcR7uAM1J51YbzR6fA6XVIniWSjztoh6rxVGmbBVw2jvqdRCrYcrz2SWGCH-weN3_Xp561Jk1zylBg-i2j69FEtkb09Z1dNKEh0Tgq3f0Om8n0te37J9_QuE1ZOUdK2lq2vG3fOGgYhH-e64jzXw55FUJZZsRUxOgRdhIx71EKPjXwlkntKYP1ilZOBxhXRomRcV7T6lurlsnxNOxHyJpgghAqKpICT1VPfLDFXmN3yFJq5ZQOSrfxGGurZMHAI0Lg_ozjsfbrtgcte3bkry-RUJ0AHUoYJsm70DFEdLm8aOxq3-aoW6v1yc7LBlTRkZ9CS6TUZv1yVLo_V5_gywXqvK7Gcvz0i1gSNbrirwi5c-dEs0e-_N7ldXJxDU3HofbURl-FMwX_mDW0Mb1A3JMA_3lOgJOYJdIoGb1EdKrJWVjKST7nJ_M_3nPaKaXWkVmMWjUJ4tJlzn7xOkvFcFZVW00)
* payload
```json
{
  "command": "LOGIN",
  "response": ["OK" | "NOT_OK"]
  "contents": {
     "uuid" : "xxxxxxxxxxxxxxxxxxxx"
     "email" : "id@gmail.com",
     "password" : "******",
     "reason" : "NO INFORMATION"
   },
}

{
  "command": "LOGOUT",
  "response": ["OK" | "NOT_OK"]
  "contents": {
     "uuid" : "xxxxxxxxxxxxxxxxxxxx"
     "email" : "id@gmail.com",
   },
}
```

# Search
* picture

  <details>

    <summary>접기/펼치기</summary>

    ![search image](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/search.jpg?raw=true)

  </details>

* sequence diagram

    ![Search Diagram](https://www.plantuml.com/plantuml/png/RP1HoeCm3CVVUuhW-tS17pxSS1UOx02XXgtGrIw9mcw_Lbtfm2T3yllz4zk98klyz0QjJWpDJOWRG85Sc9Y6phg8GRSHd6BqpgAwAHGizNx9WNWvO7DxeysQzVV_rLku12LE1B9zW2YxSCydkGMLofBzcyMIrSALNZE9WgnoiQfrkJeoztNzkIRggmOAOygNE0KXCz91ziuMhuNUIVJupjxiLIgj_4YNSjEZVm00)
* payload
```json
{
  "command" : "SEARCH",
  "contents" : {
    "keyword": "john"  
  }
}
```
![Search Diagram](https://www.plantuml.com/plantuml/svg/rPPRRzem5CVV_IcEyjANhXjvcAQg85B40nDYqqehLUBbn1Z8bDYHxLJ0uBlFJhfXt3L55UE2b8lY_pawltEnQIkDKXTPIWWMMl0YYvaakVcMq2H7hY6uLqn2bEVG6F6B-NpUNYmMLylbyY80L51WOrj-n-HJPP0c57KYUAbJ-8hNq7X5n7OSnrUKqZzUGqACQ_ZGCfPm3JTngpTuw0sxCE8m8c1-lpQl8nrGaMN8ny4r19KmkFJMkMPSAoFOCZHBHP6KTafIADylFO56EMNQIfn0W_L6jIQOQYWi4beaI1I8oIHDE2lN5LeGorEITA91fzlVWQGIUYIIgLnmnQnWy6q8qKFKwqUt_NSG_usuKO6xHFREXMOWR3chs2ccAJ0-9YnLpEED2xKeZJPz1E7_fR-zltiyBhJWjiPW0WPymYJ5E6NrIGWFrCnEdF_iQPQPSAtGcUXWxOai-lDiQ9dmALH8BrAsrVqDcA6H5Zde6QkoH-3vvutqxQEJ0YyDBrDXr2v6RIxUghhdoCEzcHYdG4KgP5EoSIlu5DnyjDzQMqOLlDVYfypbb_4Dcl1uDE6-QBnvlhHOxb0RWNr2-R9QhOZzQ9-sfv5Ibfj7ARSAQ-qsSDJfTByFTnZZIhZ_CTvrGjq6FMZSZVV7NUwtalrar2s1kxL-zcgov_FbH_ThjtCAHJi0sC6gMd_4ceiqcu2GpmHdrKB28PTYQW0KD9k4UASDQisoN2lGefnaFKjKrItr9qvD0etgUCbngtvU4OU7YNWFarL_9lX_z5xjC7y_-kBlHwUVZZCjuFaDINtBsOkqpRt8qjy0)

# Call
## Invite
<table>
<tr>
<td>To Server</td>
<td>From Server</td>
</tr>
<tr>
<td>

```json
{
    "command": "INVITE",
    "contents": {
        "uuid": "src_uuid",
        "target": "dst_contact_id"
    }
}
```

</td>
<td>

```json
{
    "command": "INVITE",
    "contents": {
        "contact_id": "src_contact_id"
    }
}
```

</td>
</tr>
</table>

## Accept
<table>
<tr>
<td>To Server</td>
<td>From Server</td>
</tr>
<tr>
<td>

```json
{
    "command": "ACCEPT",
    "contents": {
        "uuid": "own_uuid"
    }
}
```

</td>
<td>

```json
{
    "command": "ACCEPT",
    "contents": {
    }
}
```

</td>
</tr>
</table>

## Cancel
<table>
<tr>
<td>To Server</td>
<td>From Server</td>
</tr>
<tr>
<td>

```json
{
    "command": "CANCEL",
    "contents": {
        "uuid": "own_uuid"
    }
}
```

</td>
<td>

```json
{
    "command": "CANCEL",
    "contents": {
    }
}
```

</td>
</tr>
</table>

## Bye
<table>
<tr>
<td>To Server</td>
<td>From Server</td>
</tr>
<tr>
<td>

```json
{
    "command": "BYE",
    "contents": {
        "uuid": "own_uuid"
    }
}
```

</td>
<td>

```json
{
    "command": "BYE",
    "contents": {
    }
}
```

</td>
</tr>
</table>

# Common Request / Response format

## Request
```json
// uuid is mandatory except register and login.
{
  "command": "COMMAND",
  "contents": {
    "uuid": "xxxxxx",
    "key1": "value1",
    "key2": "value2",
    "...": "..."
  }
}
```

## Response
Sometimes the contents can include an array([]).
```json
{
  "command": "COMMAND",
  "response": "OK or NOK",
  "contents": {
    "reason": "if not ok",
    "key": "value",
    "...": "..."
  }
}
```