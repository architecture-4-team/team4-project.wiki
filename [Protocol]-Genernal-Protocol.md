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
![Search Diagram](https://www.plantuml.com/plantuml/svg/vPRFRzem5CVl_YkUSkcbwqQcNQg228W34sBJIYjLul9Y36HAxCXsAc3mly-EjH7SBQqG2ws6b1-Al-_fVTuFcwxIA7MHfOHWeGKlifX9afjl2Krov1g2EyKaH7aEhIc_MArMtVLwVRNPR2u2G0K5jWxbjqm-EeCqeQWJmKkTmhzu3OrNHEp6SNn5AVtbDIJ4k8Pt7MC9rt0JTuRZ--5a05CEKmBczsF_EjK15Lc6V1PSG-24mQMtpZNZMXd1WQ5PAegaj5EIGlb-wGaqoWNJLb89DDZjLJk2gOR28g55WaI1cC_JXBDoNQ45CJoEf1-D-uFH2qYSq2EHJEM2AsO5uoyJYEwZuIZgZOuW_Xrnou5NYUoT2yr0s7Aws2ccAJ0-8onLpEED2xKkZVPz1E6_fU_TtJwS5rfmMsCm0GC-Of9YdBBw98GDDNCbpZ_sDCjCk5POcUXWvuaikdEdj4pu0XpIavGTT7yBbcYaHGvwoLpsZCZzl97kFLHIuANXQIgCkefHculdgkuvyd1lviOfK94AsPPirWa-13VlxRVEWP63zrly5NFvPNo69ZmVJNWg6c-UBorMPQYjoZvTYswtMs8_sgVjQQIKvUPHogt2MbSREEht1rydBnXZ9pp161yneLw3DXjtw-YutNuhsNT6goMeRgqVlPgS-7pvDlWywB-6eZK0rbHLwuzOUv5s6n3ofU3CBIGSSYaM1a11kqs8TzgWrYpBjG8joadMoqIvRgavSUeJQ5JdI8vNzJSNSNXanCrFLksPuF_Hg-amRp_wvEz7pQVZpHJmVnkI-fQp5-cQUv6bFm40)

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