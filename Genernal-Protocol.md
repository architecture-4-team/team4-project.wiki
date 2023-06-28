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

# Log in/out
* picture
  ![login/out picture](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/log_in_out.jpg?raw=true)
* sequence diagram

  ![LOGIN/LOGOUT sequence](https://www.plantuml.com/plantuml/svg/pP2zJaCn38Nt-nJM7M0gtJkWCY4aH0Venk8cBaJa9yHEMVhmE85UYHOXmKI6o8vpFlcS9GiMgS4FvyyYcHVpUVOOsyk5IM7Ez5ef6ffPXqy5mp1WbHHhs53HsaWgKBdLMJdEkAnY6DVw15SvUsTGN8eZ84F5hv_kgUo--SQeO2zmkxg-kHj0JssqsQK2O05Rvpsu21JGUK1h2p43HWiPcTzIiV0OuGoCGbzWx9GHDbLqxKv38sw7Gehxe6DZSsENvfRbeEfZIyU2gUVFtWjmDOR8zhuTLkXXuq9IIvn6-_s-r-IPOAicVfH1dnqjmdXAYvtI-qvM2wlrmqb-aqT985I2YmhyJIuA_HV1_2KNhOUbtZNuTm00)
* payload
```json
{
   "command" : "LOGIN",
   "contents" : {
   }
}
```

# Search
* picture
  ![search image](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/search.jpg?raw=true)
* sequence diagram
* payload
```json
{
   "command" : "LOGIN",
   "contents" : {
   }
}
```
