## Вывод сообщений и ошибок в окне

`out_msg("from", "error_description")`

***

## Моды

Получить кортёж (`tuple`) модов в виде `((name1, dir_name1), (name2, dir_name2), ...)`,
где `name` - название мода, а `dir_name` - название директории, в которой находится мод:  
`get_mods()`

Запуск мода в директории `mod_name`:  
`start_mod("mod_name")`  
Аналогично переход в основное меню:  
`start_mod("main_menu")`  
Немедленный выход из игры (не в меню, а вообще):  
`exit_from_game()`

***

## Размеры окна

Ширина окна игры:  
`get_stage_width()`  
Высота:  
`get_stage_height()`  
Ширина и высота окна:  
`get_stage_size()`  
Установить размер окна в 1366x768:  
`set_stage_size(1366, 768)`

***

## Полноэкранный режим

Развернуть окно на весь экран:  
`set_fullscreen(True)`  
Выйти из полноэкранного режима:  
`set_fullscreen(False)`

***

## Изображения

Загрузить изображение (и обработать im-функциями, если есть) асинхронно, т. е. в отдельном потоке:  
`load_image("image_path")`  
Ширина изображения:  
`get_image_width("image_path")`  
Высота:  
`get_image_height("image_path")`  
Ширина и высота:  
`get_image_size("image_path")`  
Получить пиксель в точке (x, y) изображения "image_path" (число в формате RGBA, т. е. 0xRRGGBBAA):  
`get_image_pixel("image_path", x, y)`

***

## Мышь

Получить координаты мыши:  
`get_mouse()`  
Получить координаты мыши относительно кнопки, на которую наведена мышь:  
`get_local_mouse()`  
Узнать, нажата ли левая кнопка мыши:  
`get_mouse_down()`

***

## Параметр из params.conf

Получить параметр "param" из файла `resources/params.conf` как тип
`some_type` (один из `str`, `float`, `int` или `bool`):  
`get_from_hard_config("param", some_type)`

***

## FPS

Получить максимальное значение фпс (FPS, Frame Per Second, количество кадров в секунду):  
`get_fps()`  
Установить максимальное значение фпс в 30 (можно поставить любое число от 1 до 60 включительно):  
`set_fps(30)`

***

## ATL

Получить ATL изображения ("список действий"), зарегистрированного командой `image` (см. начало главы [Изображения](./Изображения-(ВН-спрайты))):  
`get_image("image name")`  

Например, если изображение было зарегистрировано так:  
```renpy
image bg room = "images/bg/room.jpg"
```

Или так:
```renpy
image bg room:
	"images/bg/room.jpg"
```

То `get_image("bg room")` вернёт в обоих случаях `["images/bg/room.jpg"]` (конечно, если `default_decl_at` пуст, см. главу про [ATL](./ATL-(анимации-и-трансформации)))

***

## Проверка существования спрайта

Узнать, было ли зарегистрировано изображение командой `image`:  
`image_was_registered("bg room")`

***

## Скрины

Показать скрин с именем `screen_name`:  
`show_screen("screen_name") # или renpy.show_screen`  
Скрыть:  
`hide_screen("screen_name") # или renpy.hide_screen`  
Узнать, отображается ли:  
`has_screen("screen_name")  # или renpy.has_screen`

***

## Метки

Узнать, существует ли метка (`label`) some_label:  
`renpy.has_label("some_label")`  
Прыгнуть (`jump`) на метку some_label:  
`renpy.jump("some_label")`  
Вызвать (`call`) метку some_label:  
`renpy.call("some_label")`  
Последние 2 функции действуют не сразу, а после окончания работы всего питон-кода, в котором они находятся, пример:
```renpy
python:
	print 123
	renpy.jump("some_label") # отмечает, что после этого блока будет выполнен jump на some_label
	print 234 # выхода из питон-блока после renpy.[jump/call] нет, поэтому эта строка тоже отработает
```

***

## Сохранение и загрузка

Загрузить мод из сохранения `save_table, save_num` (например: `1, 3` или `auto, 5`):  
`load("save_table", "save_num")`  
Сохранить текущую игру в сохранение `save_table, save_num` (сохранение произойдёт не прямо сейчас, а после текущего кадра):  
`sl_save("save_table", "save_num")`

***

## Автосохранение

Разрешить/запретить автосохранение:  
`set_can_autosave(False) # False - отключить автосохранение, по умолчанию - True`  
Можно использовать в главном меню, как и предыдущую функцию.  
Время по умолчанию устанавливается в `mods/engine/config.rpy`, пользователь может изменять это в настройках.

***

## Screenshot

Сделать скриншот (вызывается при нажатии на `P` (англ.) в диалог-боксе):  
`make_screenshot(width = None, height = None)`  
Если `width` - `None`, то используется ширина экрана, а у `height` - высота.  
Скриншот сохраняется в `resources/screenshots/` под именем `screenshotNNNN.png`

***

## Скрытие курсора мыши

Разрешить/запретить скрывать курсор при бездействии в текущем моде:  
`set_can_mouse_hide(False) # False - не скрывать, по умолчанию - True`  
Можно использовать в главном меню, например.  
Время устанавливается в `resources/params.conf`.

***

Быстро преобразовать `float` в `int`:  
`ftoi(3.14)`  
Работает заметно быстрее `int(3.14)`.  
Может быть использовано для быстрого отбрасывания дробной части при отрисовке нескольких тысяч изображений в [ScreenLang](./ScreenLang).

***

Получить имя папки текущего мода:  
`get_current_mod()`

***

Получить время запуска текущего мода (в секундах, как и `time.time()`):  
`get_mod_start_time()`

***

Также много интересного можно найти в `resources/mods/common/renpy_api.rpy`.
