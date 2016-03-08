# 'Users' API #

On this page you can find manual for using 'users' part of application interface

## Contents ##
- [[Overview|users#overview]]
    - [[Structure of table 'users'|users#structure-of-table-users]] 
- [[Methods|users#ethods]]:
    - [[GET /users|users#get-users]]
    - [[GET /users/:login|users#get-users-login]]
    - [[POST /users|users#post-users]]
    - [[PATCH /users/:login|users#patch-users-login]]
    - [[DELETE /users/:login|users#delete-users-login]]

##Overview##
This part of API is interacting with table 'users' in connected database. This table surprisingly stores information about connected Steam users and administrative accounts.
###Structure of table 'users':###
* user_login     -  varchar, max length is 64
* user_password  -  char, fixed length 32, for MD5 hash. Field only for administrative accounts and miscellaneous tests
* user_email     -  varchar, max length is 255
* user_wmid      -  bigint (8-byte integer)
* user_last_ip   -  varchar, max length is 15. For IPv4 adresses or `localhost`/`::1`/`127.0.0.1` if localhost
* user_hash      -  char, fixed length 32, for authentication purposes
* user_date_registered  -  MySQL datetime format (`Y-m-d H:i:s`) 
* user_date_last_login  -  MySQL datetime format (`Y-m-d H:i:s`)

---

##Methods##
###GET /users###
**Input**  
None  
**Output**  
JSON array of records as objects
###GET /users/:login###
**Input**  
User's login (implicitly, in URL)  
**Output**  
None
###POST /users###
**Input**  
JSON object in this pattern: `{"login: string, "email": string, "password": string, "wmid": wmid as integer}`  
**Output**  
Redirection to [[GET /users/newlogin|users#get-users-login]]
###PATCH /users/:login###
**Input**  
User's login (implicitly, in URL), JSON object in this pattern: `{"email": string, "password": string, "hash": string, "last_ip": string, "last_login": mysql datetime as string, "wmid": wmid as integer}`. Each value is optional.  
**Output**  
Redirection to [[GET /users/newlogin|users#get-users-login]]
###DELETE /users/:login###
**Input**  
User's login (implicitly, in URL)  
**Output**  
None