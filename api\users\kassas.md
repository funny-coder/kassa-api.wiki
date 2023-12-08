`GET` `api/users/kassas`

Для этого запроса требуется токен пользователя

Пример
```
curl --location 'domain/api/users/kassas' \
--header 'user-token: g38bXqLj8vGxV0c0TghTKfYeWuzwW2gcA2LGe58M'
```

Пример ответа

```json
[
    {
        "id": 1,
        "user_id": 10
        "name": "New kassa",
        "device_key": null,
        "device_token": "uT1Jbgf3rMKRvo2wUneI9JOIDy4mjGwFU7aO8Q5F",
        "transaction_keys": "",
        "auth_pincode": "",
        "status": 2
    },
    {
        "id": 2,
        "user_id": 10,
        "name": "New kassa",
        "device_key": "61762HE485CYDDE0",
        "device_token": null,
        "transaction_keys": "",
        "auth_pincode": "",
        "status": 1
    }
]
```