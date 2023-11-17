`GET` `api/users/personal/`

Для запроса требуется `user-token`

Пример запроса
```
curl --location 'domain/api/users/personal/' \
--header 'user-token: bDT4E3dmlpVXTa4zjvZcAgLU2qunocyHzebFhZnA'
```

Пример ответа 
`200`

```json
[
    {
        "id": 1,
        "first_name": "Новый сотрудник",
        "last_name": null,
        "middle_name": null,
        "person_role": null,
        "dcreate": null,
        "dmodify": null
    },
    {
        "id": 3,
        "first_name": "Иванов",
        "last_name": "Иван",
        "middle_name": "Иванович",
        "person_role": null,
        "dcreate": "2023-11-14 04:29:02",
        "dmodify": "2023-11-14 04:29:02"
    }
]
```