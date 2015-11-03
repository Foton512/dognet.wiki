## Авторизация приложения
Url: /auth/<соцсеть>/  
Соцсеть может быть двух видов: `vk-oauth2` и `facebook-oauth2` (пока не работает)  
Параметры:
* access_token - токен соцсети

Пример запроса:  
`127.0.0.1:8000/auth/vk-oauth2/?access_token=ffa21dac3e444ac0fcacb8507c041a4617a7449d28e48294c752801af1602b9c6b5920958ef26e3164a78`

Пример ответа:
```
{
  "username": "dmitry_cherkasov",
  "access_token": "a4703bdaea7d47478c629bf7996bd012",
  "first_name": "Дмитрий",
  "last_name": "Черкасов"
}
```
После получения токена сервера нужно в каждый запрос апи передавать этот токен в HTTP-заголовке Authorization. Если запросы делаются аджаксом с сайта и на сайте ты залогинен, то токен передавать не надо, авторизация будет производиться с помщью куки sessionid

## Собаки
### Добавление
Url: /api/dog/add/  
Параметры:
* nick - кличка собаки
* birthDate - дата рождения, необязательный
* weight - вес, необязательный
* avatar - url аватарки
* collar_id - id ошейника

Пример запроса:  
`127.0.0.1:8000/api/dog/add/?birth_date=20150101&weight=8&nick=Хоши`

Пример ответа:
```
{
  "birth_date": "20150101",
  "nick": "Хоши",
  "id": 3,
  "weight": "8",
  "avatar": null,
  "collar_id_hash": null,
  "user_url": "vk.com/id4478141",
  "user_first_name": "Дмитрий",
  "user_second_name": "Черкасов",
  "on_walk": false
}
```
### Изменение
Url: /api/dog/edit/  
Параметры:
* id - id собаки
* nick - кличка собаки
* birthDate - дата рождения
* weight - вес
* avatar - url аватарки
* collar_id - id ошейника

Все параметры, кроме id не обязательны. Изменяются только те поля собаки, которые переданы в параметрах. Для зануления поля значение параметра нужно указать пустым

Пример запроса:  
`127.0.0.1:8000/api/dog/edit/?id=1&birth_date=20120101&weight=&avatar=/media/photos/7e4a7aa4-8896-4c85-b0b4-0c12e574bb01.jpg&collar_id=1`

Пример ответа:
```
{
  "birth_date": "20120101",
  "nick": "Хоши",
  "id": 1,
  "weight": null,
  "avatar": "/media/photos/7e4a7aa4-8896-4c85-b0b4-0c12e574bb01.jpg",
  "collar_id_hash": "c4ca4238a0b923820dcc509a6f75849b",
  "user_url": "vk.com/id4478141",
  "user_first_name": "Дмитрий",
  "user_second_name": "Черкасов",
  "on_walk": false
}
```
### Получение
Url: /api/dog/get/  
Параметры:
* id - id собаки

Пример запроса:  
`127.0.0.1:8000/api/dog/get/?id=1`

Пример ответа:
```
{
  "birth_date": "20120101",
  "nick": "Хоши",
  "id": 1,
  "weight": null,
  "avatar": "/media/photos/7e4a7aa4-8896-4c85-b0b4-0c12e574bb01.jpg",
  "collar_id_hash": "c4ca4238a0b923820dcc509a6f75849b",
  "user_url": "vk.com/id4478141",
  "user_first_name": "Дмитрий",
  "user_second_name": "Черкасов",
  "on_walk": false
}
```
### Получение всех своих собак
Url: /api/dog/get_list/  

Пример запроса:  
`127.0.0.1:8000/api/dog/get_list/`

Пример ответа:
```
[
  {
    "weight": 8,
    "nick": "Хоши",
    "avatar": null,
    "collar_id_hash": "c4ca4238a0b923820dcc509a6f75849b",
    "birth_date": "20150320",
    "id": 1,
    "user_url": "vk.com/id4478141",
    "user_first_name": "Дмитрий",
    "user_second_name": "Черкасов",
    "on_walk": false
  }
]
```
### Задание отношения между собаками
Url: /api/dog/set_relation/  
Параметры:
* id - id своей собаки
* related_id - id чужой собаки
* status - тип отношения. 0 - нейтральное, 1 - друг, -1 - враг

Пример запроса:  
`127.0.0.1:8000/api/dog/set_relation/?id=1&related_id=2&status=1`

Пример ответа:
```
{
  "id": 1,
  "status": 1,
  "related_id": 2
}
```
### Подписаться на собаку
Url: /api/dog/subscribe/  
Параметры:
* id - id собаки

Пример запроса:  
`127.0.0.1:8000/api/dog/subscribe/?id=1`

Пример ответа:
```
{
  "dog_id": 1,
  "user_id": 1
}
```
### Отписаться от собаки
Url: /api/dog/subscribe/  
Параметры:
* id - id собаки

Пример запроса:  
`127.0.0.1:8000/api/dog/unsubscribe/?id=1`

Пример ответа:
```
{
  "dog_id": 1,
  "user_id": 1
}
```

## Ошейник
### Отправить текущие координаты
Url: /api/collar/add_point/

Параметры:
* collar_id_hash - хэш идентификатора ошейника
* timestamp - время на ошейнике
* lat - широта (latitude)
* lon - долгота (longitude)

Пример запроса:  
`127.0.0.1:8000/api/collar/add_point/?collar_id_hash=c4ca4238a0b923820dcc509a6f75849b&timestamp=1481328000&lat=57.629237&lon=39.867685`

Пример ответа:
```
{
  "unknown": 0,
  "friends": 0,
  "enemies": 0
}
```
В ответе отдается количество друзей, врагов и неизвестных собак поблизости. Количество собак, помеченных, как нейтральные, не возвращается. Даже в режиме дебага в ответ не возвращается отладочная html-страница, чтобы не отъедать траффик. В случае ошибки ответ выглядит так:
```
{"error": "<текст ошибки>"}
```

## Настройки пользователя
### Добавить дом
Url: /api/user/add_home/

Параметры:
* lat - широта (latitude)
* lon - долгота (longitude)

Пример запроса:  
`127.0.0.1:8000/api/user/add_home/?lat=57.629237&lon=39.867685`

Пример ответа:
```
{
  "lat": "57.629237",
  "lon": "39.867685",
  "user_id": 1
}
```

## Комментарии
### Добавить текстовый комментарий
Url: /api/comment/add_text/

Параметры:
* id - id собаки
* text - текст комментария

Пример запроса:  
`127.0.0.1:8000/api/comment/add_text/?id=1&text=собака улыбака`

Пример ответа:
```
{
  "dog_id": 1,
  "text": "собака улыбака",
  "type": "text",
  "id": 2
}
```
### Добавить комментарий с фото
Url: /api/comment/add_photo/

Параметры:
* id - id собаки
* text - текст комментария
* photo - url фотографии

Пример запроса:  
`127.0.0.1:8000/api/comment/add_photo/?id=1&text=собака на прогулке&photo=/media/photos/7e4a7aa4-8896-4c85-b0b4-0c12e574bb01.jpg`

Пример ответа:
```
{
  "dog_id": 1,
  "text": "собака на прогулке",
  "type": "photo",
  "id": 6,
  "photo": "/media/photos/7e4a7aa4-8896-4c85-b0b4-0c12e574bb01.jpg"
}
```
### Удалить комментарий
Url: /api/comment/del/

Параметры:
* comment_id - id комментария

Пример запроса:  
`127.0.0.1:8000/api/comment/del/?comment_id=7`

Пример ответа:
```
{
  "dog_id": 1,
  "text": "собака на прогулке",
  "type": "photo",
  "id": 7,
  "photo": "/media/photos/7e4a7aa4-8896-4c85-b0b4-0c12e574bb01.jpg"
}
```
### Поставить лайк
Url: /api/comment/like/

Параметры:
* comment_id - id комментария

Пример запроса:  
`127.0.0.1:8000/api/comment/like/?comment_id=6`

Пример ответа:
```
{
  "comment_id": "6",
  "user_id": 1
}
```
### Снять лайк
Url: /api/comment/unlike/

Параметры:
* comment_id - id комментария

Пример запроса:  
`127.0.0.1:8000/api/comment/unlike/?comment_id=5`

Пример ответа:
```
{
  "comment_id": 5,
  "user_id": 1
}
```
## События
### Запросить новые события для собаки
Url: /api/dog/get_events

Параметры:
* id - id собаки
* fields - необходимые поля ответа. Возможные значения: lat (широта), lon (долгота), walk (прогулка), close_dogs_events (события о близких собаках), comments (комменты), likes (лайки), achievements (ачивки)
* event_counter - счетчик событий. Будут отданы все события со значением счетчика больше, чем заданное. Необязательный параметр. Если не передан, будут отданы все события

Пример запроса:  
`127.0.0.1:8000/api/dog/get_events?id=1&fields=lat,lon,walk&event_counter=1`

Примеры ответа:  
Собака не на прогулке:
```
{
  "dog_id": 1,
  "lat": null,
  "walk": null,
  "close_dogs_events": [],
  "event_counter": 1,
  "lon": null,
  "comments": [],
  "likes": [],
  "achievements": []
}
```
Собака на прогулке:
```
{
  "dog_id": 1,
  "lat": 57.629237,
  "walk": {
    "path": [
      {
        "lat": "57.629237",
        "lon": "39.867685"
      },
      {
        "lat": "57.629237",
        "lon": "39.865000"
      }
    ],
    "id": 2
  },
  "close_dogs_events": [
    {
      "dog_id": 2,
      "became_close": true,
      "status": 2
    }
  ],
  "event_counter": 4,
  "lon": 39.865,
  "comments": [],
  "likes": [],
  "achievements": []
}
```

Подбробнее о полях ответа:
* dog_id, lat, lon, event_counter - возвращаются всегда
* walk - если event_counter не задан, возвращается вся текущая прогулка. Если event_counter задан, возвращаются события текущей прогулки с event_counter больше заданного. События прошлых прогулок не возвращаются никогда, об изменении прогулки можно узнать по смене ее id
* close_dogs_events - если event_counter не задан, возвращаются события о всех близких на настоящий момент собаках (так как если бы они все одновременно попали в зону близости). Если event_counter задан, возвращаются все события о собаках поблизости с event_counter больше заданного. События бывают двух типов: собака появилась поблизости (became_close=true) и собака отдалилась дальше порога близости (became_close=false). status совпадает с полем status в /api/dog/set_relation/, но есть одно новое значение - 2. status=2, если собака новая и не была помечена как друг/враг/нейтральная.
* comments, likes - возвращаются все новые комментарии и лайки. У комментария всегда есть поля id, dog_id, text, type. type принимает следующие значения: 0 (текстовый комментарий), 1 (прогулка), 2 (фото), 3 (новый друг или враг), 4 (ачивка). В зависимости от типа комментария в нем могут быть следующие поля: walk_id, photo, relation, achievement. У лайка есть два поля: comment_id и user_id. У ачивки есть два поля: dog_id и type (см. раздел "Ачивки")

## Ачивки
У каждой ачивки есть поле type - тип ачивки. Ниже приведено описание ачивки каждого типа:

1. Первый друг  