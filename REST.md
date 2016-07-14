BASE_URL = " "; //base   

*  Авторизация +
2. Регистрация 
3. Восстановление пароля
4. Получение постов стены (+ пагинация) +
5. Получение списка друзей (+ пагинация?)
6. Получение информации профиля пользователя
7. Получение списка групп пользователя
8. Поиск друзей 
9. Поиск групп  


##  Авторизация

#### base/accesstoken?login=anton&pass=12345678  
где параметры:  
login - логин пользователя   
pass - пароль пользователя

Response Example:
` {   
"token": "qwertyuiop",   
"code": 200   
}`

##  Получение постов стены пользователя    

#### /wall/posts?id=1234567&offset=14&count=20&token=Adqdadadadadad
 
offer - сдвиг, count - количество постов, id - id пользователя  
Response Example: ` [{  
      "userID":1234567,
      "fromUserID":8912311,
      "time":"Jul 14, 2016 3:10:49 PM",
      "text":"Message from post",
      "photoUrl":"http://gordonua.com/img/article/1138/10_tn.jpg",
      "audioUrl":"http://audio_url",
      "videoUrl":"http://video_url",
      "like":{
         "users":[
            12313,
            12311233,
            13466433
         ]
      }
   }
]`

##  Получение списка друзей   
#### /friends?id=1234567&offset=14&count=20&token=Adqdadadadadad