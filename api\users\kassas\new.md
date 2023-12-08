Создание новой кассы в кабинете пользователя

`POST` `api/users/kassas/new`

Для этого запроса необходим токен пользователя

Пример запроса
```
curl --location --request POST 'domain/api/users/kassas/new' \
--header 'user-token: g38bXqLj8vGxV0c0TghTKfYeWuzwW2gcA2LGe58M'
```

В ответ будет возвращен обновленный список касс

