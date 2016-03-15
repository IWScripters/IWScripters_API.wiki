# API - Пользователи #

## Содержание ##
- [[Обзор|users#обзор]]
    - [[Структура таблицы 'users'|users#структура]] 
- [[Методы|users#methods]]:
    - [[GET /users|users#get-users]]
    - [[GET /users/:login|users#get-userslogin]]
    - [[POST /users|users#post-users]]
    - [[PATCH /users/:login|users#patch-userslogin]]
    - [[DELETE /users/:login|users#delete-userslogin]]

##Обзор##
Эта часть интерфейса взаимодействует с таблицей пользователей, в которой хранится информация про пользователей и аккаунты администрации

###Структура:###
* user_login     -  varchar, макс. длина - 64
* user_password  -  char, макс. длина - 32, поле только для аккаунтов администрации и тестов
* user_email     -  varchar, макс. длина - 255
* user_wmid      -  bigint (8-ми байтный integer)
* user_last_ip   -  varchar, макс. длина - 15.  Для IPv4 адресов или `localhost`/`::1`/`127.0.0.1` если локальный доступ
* user_hash      -  char, длина - 32, для аутентификации
* user_date_registered  -  в формате MySQL datetime (`Y-m-d H:i:s`) 
* user_date_last_login  -  в формате MySQL datetime (`Y-m-d H:i:s`)

---

##Методы##
###GET /users###
**Input**  
Нет  
**Output**  
JSON масив записей в виде объектов [{...},{...}...{...}]
###GET /users/:login###
**Input**  
Логин пользователя (неявно, в адресе)  
**Output**  
Нет
###POST /users###
**Input**  
JSON объект вида `{"login: string, "email": string, "password": string, "wmid": wmid as integer}`  
**Output**  
Переадресация на [[GET /users/newlogin|users#get-userslogin]]
###PATCH /users/:login###
**Input**  
Логин пользователя (неявно, в адресе), JSON объект вида `{"email": string, "password": string, "hash": string, "last_ip": string, "last_login": mysql datetime as string, "wmid": wmid as integer}`. Каждое значение не обязательно, но хотя бы  одно должно быть.  
**Output**  
Переадресация на [[GET /users/newlogin|users#get-userslogin]]
###DELETE /users/:login###
**Input**  
Логин пользователя (неявно, в адресе)   
**Output**  
Нет  