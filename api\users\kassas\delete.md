# Удаление кассы пользователя

`DELETE` `api\users\kassas\:id`

Для работы запроса необходим токен пользователя
Касса должна принадлежать пользователю

Пример запроса

```
curl --location --request DELETE 'domain/api/users/kassas/2' \
--header 'user-token: bDT4E3dmlpVXTa4zjvZcAgLU2qunocyHzebFhZnA'

```

В ответ получите обновленный список касс этого пользователя