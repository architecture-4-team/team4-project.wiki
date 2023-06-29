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

  ![LOGIN/LOGOUT sequence](https://www.plantuml.com/plantuml/svg/pPHFQnin4CNl-oc6FVHF8V7TXzQ5cX1QOaWSwC5GPdSdhQXMscf6gQ7sT-z8NJjTBuHjoI5pM4RIqozv3uqNB1WajhPu-Ksau_birbbqQUUyzksCwKSaLzDPO_1hmBOeC8ftiQqeQ5-B3n0vzProJ6qwT0BbhMx1-wwpfaOntfM03167eXiAzsCPC2hO2dnQNLnU5Q0L4-tihG9W3dV6MZ0Eg4LZ0Pic43EWQw13vfy-DB1ny09gXNw7CbDAgAA8Tvc6jPXx55BS7pecDYUsEcuJQNwyfwXDLlrwQ3TIzi9o9EnFdP0JrkF1DJtA_tMwjjrk5uXuNbLLUQBfVMJwcq4DbFk7nJv_6pgrTbnplxO27EkQg2cWBrRxXsm3SUSTKmfWzV6lltQIm2Cf31K7O3a2FfRKCOaOJQP_xci4s0ytziTkjzlbdYmJt6dc4nnVhTPVdjpr43hPUI1axte0N2ylBc_Mo-lbXwa935u3upWNrnI7TSv8hQnkr-Dn2-a7W0N4Wr1eZLFWlusHOYVEaIed3zBuQKmVj6SvFch-USyFl89tMl1wwY3zprFKlbZeDxRsDm00)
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