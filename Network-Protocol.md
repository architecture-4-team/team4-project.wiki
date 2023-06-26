## Conference call data flow
### Server - Client
- Login from client to server (3-way handshaking omitted) 
- Share conference call information from server to each client
  * each client IP
  * client port (video)
  * client port (audio)

### Client - Client
- Start connection directly between client through UDP? or same as Demo program

[![](https://mermaid.ink/img/pako:eNqdVE1PAjEQ_SvNnDBZdfvBCj2QGPBg4oEE9WD2UrcFG9kWS9eIhP9uEZYAWVyXHjbd1_fezHSaWUJmpQIOc_VRKJOpgRYTJ_LUIDQTzutMz4TxaKTcp3LHaH-qlfG4GibVMK2G2Rp2KvPITV5bpN2O0OYTs4v10TbUZa-3SYWjBzvRBrUe-8M9Aqkj0DoCO03YwOF8mwwPiJFl5KiMUG4Yujdje1JODuS4qZxWy8k_5axGTo_kgXvYoZid7NCuviEZomctlb2-LaQObk-D42btrrKGi_cLr-HSs3xZLZc18CVn5dvkzprkSxrk0MT3r9rCi4EIcuVyoWWYMMs1mIJ_U7lKgYetFO49hdSsAk8U3o4WJgPuXaEiKGZS-HIaHYJ3UnvrgI_FdB7AMERerM33_4Ev4Qs4xVdxWKzbjckN7RLSiWABHMfJVUySpJ1QjGNC4s4qgu9fC7z6AR3ll_M?type=png)](https://mermaid.live/edit#pako:eNqdVE1PAjEQ_SvNnDBZdfvBCj2QGPBg4oEE9WD2UrcFG9kWS9eIhP9uEZYAWVyXHjbd1_fezHSaWUJmpQIOc_VRKJOpgRYTJ_LUIDQTzutMz4TxaKTcp3LHaH-qlfG4GibVMK2G2Rp2KvPITV5bpN2O0OYTs4v10TbUZa-3SYWjBzvRBrUe-8M9Aqkj0DoCO03YwOF8mwwPiJFl5KiMUG4Yujdje1JODuS4qZxWy8k_5axGTo_kgXvYoZid7NCuviEZomctlb2-LaQObk-D42btrrKGi_cLr-HSs3xZLZc18CVn5dvkzprkSxrk0MT3r9rCi4EIcuVyoWWYMMs1mIJ_U7lKgYetFO49hdSsAk8U3o4WJgPuXaEiKGZS-HIaHYJ3UnvrgI_FdB7AMERerM33_4Ev4Qs4xVdxWKzbjckN7RLSiWABHMfJVUySpJ1QjGNC4s4qgu9fC7z6AR3ll_M)


'''plantuml
@startuml
participant Client
participant Server

note over Client, Server: Login Request

activate Client
Client -> Server: Login Request Message

activate Server
Server -> Server: Verify Login Information

alt Login Success
    Server -> Client: Login Success Response
else Login Failure
    Server -> Client: Login Failure Response
end

deactivate Server
Client -> Client: Process Response

deactivate Client
@enduml
'''