# API - Купоны

## Содержание ##
- [[Обзор|coupons#обзор]]
    - [[Структура таблицы 'coupons'|coupons#структура]] 
- [[Методы|coupons#methods]]:
    - [[GET /coupons|coupons#get-coupons]]
    - [[GET /coupons/:id|coupons#get-couponsid]]
    - [[POST /coupons|coupons#post-coupons]]
    - [[PATCH /coupons/:id|coupons#patch-couponsid]]
    - [[PATCH /coupons/:id/paid|coupons#patch-couponsidpaid]]
    - [[DELETE /coupons/:id|coupons#delete-couponsid]]

##Обзор##
Эта часть интерфейса взаимодействует с таблицей купонов, в которой хранится информация про все активные и недавно удаленные купоны

###Структура:###
* coupon_id     -  char, длина - 40. Автоматически генерируется при создании.
* coupon_owned  -  varchar, макс. длина - 64, если есть владелец содержит его логин. Иначе null
* coupon_paid   -  0 или 1, показывает был ли оплачен купон
* coupon_price  -  дробное число формата 12345.67. За сколько был куплен купон в гривнах
* coupon_item   -  целое число. ID предмета, с которым связан купон
* coupon_children   -  строка в формате JSON. Массив ID дочерних купонов.
* coupon_date_created  -  в формате MySQL datetime (`Y-m-d H:i:s`) 
* coupon_date_paid  -  в формате MySQL datetime (`Y-m-d H:i:s`)
  
---
  
##Методы##
###GET /coupons###
**Input**  
Нет  
**Output**  
JSON масив записей в виде объектов [{...},{...},..,{...}]
###GET /coupons/:id###
**Input**  
ID купона (неявно, в адресе)  
**Output**  
JSON объект вида `{"id": string, "item": int, "owned": null или string, "paid": bool, "price": float, "children": null или JSON массив, "date_created": mysqlDatetime, "date_paid": mysqlDatetime}`  
###POST /coupons###
**Input**  
JSON объект вида `{"owned": null или string, "paid": bool, "price": float}` ("paid" не обязателен)  
**Output**  
Переадресация на [[GET /coupons/newid|coupons#get-couponsid]]  
###PATCH /coupons/:id###
**Input**  
ID купона (неявно, в адресе), JSON объект вида `{"owner": null или string, "price": float, "item": int}`. Каждое значение не обязательно, но хотя бы  одно должно быть.  
**Output**  
Переадресация на [[GET /coupons/newid|coupons#get-couponsid]]  
###PATCH /coupons/:id/paid###
**Input**  
ID купона (неявно, в адресе)
**Output**  
Переадресация на [[GET /coupons/newid|coupons#get-couponsid]]  
###DELETE /coupons/:id###
**Input**  
ID купона (неявно, в адресе)   
**Output**  
Нет  