# Registration
* picture
  ![registration image](https://github.com/architecture-4-team/team4-project/blob/main/images-for-wiki/registration.jpg?raw=true)
* sequence diagram
  ![registration sequence](http://www.plantuml.com/plantuml/png/ROv12i9034NtEKNelXSGaPv1yG2X3HBGcJ7vxVdjqAoakxpyzqccW3ZMpvjaHdL-XZerSTXiJGfuw9k19KwYX_gMuJ4ITOd7M_A5x_goW0kibXs-gmRwATi4cjPHkew9t5lHQWcbHVzTchGi-xy_)
* payload
```json
{
  "command": "REG",
  "contents": {
     "email" : "",
     "password" : "",
     "lastname" : "",
     "firstname" : "",
     "contactid" : "",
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
