# User Application
## contact list inquiry
![test](https://www.plantuml.com/plantuml/svg/ZPA_JiCm4CPtFyMfp1rOEw0IPq4Y2r5OgsjoQYo24-nBuV7vN4ia7IgQwQJx-VjpoZug1vq_1yEjZe6QAE7H7CSVsgIHdgTfS2sh6_s67bxTgTTYcCLCUELQDx5NQbuE5Ni-0UT8JNMrjADNIAy9Mndn7S4a6zKIpdTQPVImGfDW_MuwLZvo5C9N5d_wvjA7ja-8HJkoUFL1ROv4WukQQhipgwJSO43QHBx9ronHRx1eO1CBvnKRXKFRBnHYOG-gB7PKNvOObptcig3j8gDpyDUEdQpff9O3_al36rYYcpjecxk3plT2t7xyledZL6QF4-Et-GK0)

```plantuml
@startuml
actor User1
box "User Application" #LightBlue
participant UI_Manager as UM
participant Contact_Manager as CM
end box
box "Server Application" #LightBlue
participant Server_Application as SV
database    DB
end box

User1 -> UM : Click contact list
activate UM
UM -> CM : Request contact list
activate CM
CM -> SV : Request search
activate SV
SV -> DB: Search DB
activate DB
DB --> SV : Return contact list
deactivate DB
SV --> CM : Return contact list
deactivate SV
CM --> UM : Return contact list
deactivate CM
UM --> User1 : Show contact list
deactivate UM

@enduml
```