## **Сlient-Server interaction.**
#### JSON requests and replies (in case of success) 
* _**Authorization and registration**_
`{ "request":"_property*_" , "login":"_login_" , "password":"_password_" }`

**_property:_**
>1. Authorization
>2. Registration

**reply:**
`{ "uid":"_Nil_" , "session_key":"_key_" }`
    
* _**The master data request**_
`{ "request":"get_data" , "session":{"uid":"Nil" , "session_key":"Nil" } }`

**reply:**
`{ "contacts":[...] , "settings":[] }`





