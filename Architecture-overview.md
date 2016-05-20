## **Сlient-Server interaction.**

#### Small description
* To work with the server, each client must get a session token.
The token contains information confirming the user's rights to perform actions associated with the account. Without authentication you have opportunity to registration and authorization.

### Commands
* Authorization
* Registration
* Logout
* Add contact
* Delete contact
* Send a message

#### JSON requests and replies (in case of success*) 
 * _**Authorization and registration**_  
`{ "request":"property*" , "login":"_login_" , "password":"_password_" }`  

**_property:_**  
>1. Authorization:  
>In case of correct data, the response contains the session token  
>2. Registration:  
>Does not return any data
  
**reply:**  
session = `{ "uid":"_uid_" , "session_key":"_key_" }` 

***

* _**Logout**_  
`{ "request":"logout" , "session":{ "uid":"_uid_" , "session_key":"_key_" } }`

***

* _**The master data request**_  

>To start , the client should ask the server for some data  
_*currently, the client data:friends list_  

`{ "request":"get_data" , "session":{"uid":"_uid_" , "session_key":"_cookie_" } }`

**reply:**  
`{ "contacts":{"friend_login":"_login_", "friend_uid":"_uid_", "status":"[1, 2, 3]"} , "settings":[] }` 

***

* _**Add contact**_  
`{ "request":"add_contact_request" , "login":”_login_” , “session”:{} }` 

**reply:**  
`{ "uid":"_uid_" , "status":”[1, 2, 3]” , “session”:{} } `

**_statuses:_**  
>UNREPLIED = (int) 0  
>ACCEPTED = (int) 1  
>DENIED = (int) 2  

***

* _**Confirm add a contact**_  
_will be implemented_...

***


* _**Delete contact**_  
`{ "request":"del_contact" , "login":"_login_" }` 

***


* _**Send a message**_  

> You can send a message only to your friend  

`{ "request":"send_msg" , "to_uid":"_uid_" , "msg":"_text_" , “session”:{...} }` 

***

\* - success:
> reply status code = 200  
> [HTTP status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)




