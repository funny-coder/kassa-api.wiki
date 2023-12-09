`PATCH` `api/users/kassas/:kassaId`

Для работы с методом необходимо предоставить `user-token`

Пример запроса

Можно переименовать кассу и изменить описание

```json
{
    "name" : "Первая касса",
    "description" : "Тестовая касса 1"
}
```

Пример ответа

```json 
[
    {
        "id": 1,
        "user_id": 10,
        "name": "Первая касса",
        "device_key": null,
        "device_token": "xquIOwv0yymMZn1m7nA3tI6gVV4aGFMTD1lkI8KW",
        "transaction_keys": "",
        "auth_pincode": "",
        "status": 2,
        "description": "Тестовая касса 1"
    }
]

```