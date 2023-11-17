`POST` `api/users/login`

```json
{
    "email" : "example@email.ru",
    "password" : "some password"

}
```

Ответ

При успешном входе в систему будет возвращен токен, для дальнейшей работы с системой

Пример ответа на успешный вход в систему
```json
{
    "status": "success",
    "user-token": "bDT4E3dmlpVXTa4zjvZcAgLU2qunocyHzebFhZnA"
}
```