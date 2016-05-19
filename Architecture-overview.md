## **Сlient-Server interaction.**

#### Small description
* To work with the server, each client must get a session token.
The token contains information confirming the user's rights to perform actions associated with the account. Without authentication you have opportunity to registration and authorization.


#### JSON requests and replies (in case of success*) 
 * _**Authorization and registration**_  
`{ "request":"_property*_" , "login":"_login_" , "password":"_password_" }`  

**_property:_**  
>1. Authorization  
>2. Registration  
  
**reply:**  
session = `{ "uid":"_Nil_" , "session_key":"_key_" }` 

***

* _**Logout**_  
`{ "request":"logout" , "session":{ "uid":"_uid_" , "session_key":"_key_" } }`

***

* _**The master data request**_  
`{ "request":"_get_data_" , "session":{"uid":"_uid_" , "session_key":"_cookie_" } }`

**reply:**  
`{ "contacts":{"friend_login":"login", "friend_uid":"uid", "status":"[1, 2, 3]"} , "settings":[] }` 

***

* _**Add contact**_  
`{ "request":"add_contact_request" , "login":”Nil” , “session”:{} }` 

**reply:**  
`{ "uid":"uid" , "status":”[1, 2, 3]” , “session”:{} } `

**_statuses:_**  
>UNREPLIED = (int) 0  
>ACCEPTED = (int) 1  
>DENIED = (int) 2  

***


* _**Confirm add a contact**_  
_will be implemented_...

***


* _**Delete contact**_  
`{ "request":"del_contact" , "login":"login" }` 

***


* _**Send a message**_  
`{ "request":"send_msg" , "to_uid":"uid" , "msg":"text" , “session”:{...} }` 


\* - success:
> reply status code = 200  
> [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)




