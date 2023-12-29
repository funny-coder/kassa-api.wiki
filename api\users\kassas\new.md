Создание новой кассы в кабинете пользователя

`POST` `api/users/kassas/new`

Для этого запроса необходим токен пользователя (`user-token`). Положи его в заголовок.

Чтобы задать имя кассы при создании просто помести его в тело запроса

**вот так**
```json
{
    "name": "Касса №1 (У окна)"
}
```



Пример запроса в curl
```
curl --location --request POST 'domain/api/users/kassas/new' \
--header 'user-token: g38bXqLj8vGxV0c0TghTKfYeWuzwW2gcA2LGe58M'
```



В ответ будет возвращен обновленный список касс

