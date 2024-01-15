## Кабинет пользователя
Пользователи
* [Проверка существования логина](api\users\exists)
* [Регистрация](api\users\registrations)
* [Подтверждение эл. почты](api\users\confirm-email)
* [Авторизация (вход в систему)](api\users\login)
* [Выход из системы](api\users\logout)

Кассы
* [Список касс](api\users\kassas)
* [Создать кассу](api\users\kassas\new)
* [Отвязка кассы от пользователя](api\users\kassas\unlink)
* [Изменение данных о кассе](api\users\kassas\patch)
* [Удаление кассы пользователя](api\users\kassas\delete)

* [Просмотр сотрудников кассы](api\users\kassas\personal\get)
* [Изменение списка сотрудников кассы](api\users\kassas\personal\patch)


Струдники
* [Список сотрудников](api\users\personal\select)
* [Создание сотрудника](api\users\personal\create)
* [Редактирование сотрудника](api\users\personal\edit)
* [Удаление сотрудника](api\users\personal\delete)

## Операции на кассе
* [Привязка кассы к пользователю](api\kassas\link)
* [Проверка привязки](api\kassas\check)

Сотрудники
* [Список сотрудников](api\kassas\personal\select)

## Общие функции
* [Проверка работы сервера](api\ping\get)