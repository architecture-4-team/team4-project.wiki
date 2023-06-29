# Registration

 * picture
    <details>

    <summary>접기/펼치기</summary>

    ![registration image](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/registration.jpg?raw=true)

    </details>

 * sequence diagram

    ![registration sequence](https://www.plantuml.com/plantuml/svg/RKyxRiCm3Drv2iAxBr0KXOSkNHlu08BCs4GSII4fdpzYh2d8flSN9xKWLkyxX6XPS5OIA8tYo2Kamy6P0OD-a2uaHnVF9u2RSFpf-0l_QMKr2SOvDV2efEPJV0IZxZf3tsE7w2ajEIb1oiqbl6u6SQDumwMMdUEh3bPA95uppt-_UCs2rRz8QK7FmKBlGp0riHtx1000)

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

# Common Request / Response format

## Request
```json
{
  "command": "COMMAND",
  "contents": {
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