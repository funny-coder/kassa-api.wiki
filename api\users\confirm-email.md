`POST` `api/users/confirm-email`


Пример запроса
```json
{
    "email" : "example@email.ru",
    "code" : "VF5N0G"
}
```

Ответ

```json
{
    "status" : "error",
    "message" : "Информация об ошибке"
}
```