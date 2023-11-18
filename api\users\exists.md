`GET` `/api/users/exists/?email=example@email.ru`

Проверяет, существует ли **подтвержденный** пользователь с таким email.

Если существует, то возвращает 


```json 
{
    "status": "true",
    "message": "Пользователь найден"
}
```
Иначе

```json 
{
    "status": "false",
    "message": "Пользователь не найден"
}
```