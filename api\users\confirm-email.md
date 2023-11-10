`POST` `api/users/confirm-email`


Пример запроса
```json
{
    "email" : "example@email.ru",
    "code" : "VF5N0G"
}
```

Ответ
`200`


`500`
```json
{
    "status" : "error",
    "message" : "Информация об ошибке"
}
```