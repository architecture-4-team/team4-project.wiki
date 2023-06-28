# Registration

 * picture
    <details>

    <summary>접기/펼치기</summary>

    ![registration image](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/registration.jpg?raw=true)

    </details>

 * sequence diagram

    ![registration sequence](https://www.plantuml.com/plantuml/svg/ROv12i9034NtEKNelXSGaPv1yG2X3HBGcJ7vxVdjqAoakxpyzqccW3ZMpvjaHdL-XZerSTXiJGfuw9k19KwYX_gMuJ4ITOd7M_A5x_goW0kibXs-gmRwATi4cjPHkew9t5lHQWcbHVzTchGi-xy_)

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
