# ДОДЕЛАТЬ
# Добро пожаловать в вики libmulti, когда одного окна вам уже не хватает.

Это вики подразумевает что вы знаете как работают функции `window_` в GameMaker, и что такое вообще окна.

А так-же имейте ввиду, что везде где упоминаются какие либо координаты, x, y, ширина, высота, имеются ввиду координаты рабочей области окна.

(если конечно конкретно не указано что речь идёт про рамку, а не про рабочую область)

Перевод вольный, если вы знаете оба языка то эта версия может показаться более шутливой и непрофессиональной, крепитесь, у меня почти все переводы такие :p

## Функции

### libmulti_present
Аргументы:
  - Не берёт.

Что делает:

Эта функция основывается на факте что GM:S всегда вернёт `0` если функция не найдена, или расширение не загружено.

Ну, то есть, эта функция вообще ничего не делает и просто всегда возвращает `1`, она вернуть `0` не может, только если дллка не загружена.

Что возвращает:
  - Успех: `1`
  - Провал: `0`

### libmulti_init
Аргументы:
  - Не берёт.

Что делает:

Инициализирует библиотеку и регистрирует класс окна под именем `LibMultiNikIsAFool` (анг. никита дурак)

Этот класс будет использоваться для всех создаваемых окон, и пока что его нельзя никак поменять или переназначить.

Что возвращает:
  - Успех: `ATOM` значение окна класса, которое можно передать другим расширениям по работе с окнами, если таковые есть.
  - Провал: `0`

### libmulti_exists
Аргументы:
  - `window` - индекс окна

Что делает:

Проверяет что окошко `window` существует.

Что возвращает:
  - Успех: `1`
  - Провал: `0`

### libmulti_last_error_code
Аргументы:
  - Takes no arguments.

Что делает:

Возвращает последний код ошибки WinAPI который смогло поймать расширение.

Эту функцию обычно нужно вызывать только после того как какая-то другая функция вернула значение меньше нуля.

Что возвращает:
  - Успех: Код ошибки WinAPI
  - Провал: `0`, ещё может значить что никакой ошибки не было.

### libmulti_last_error_message
Аргументы:
  - Не берёт.

Что делает:

Превращает последний код ошибки WinAPI в строку сообщения об ошибке.

Эту функцию нужно вызывать только если какая-то другая функция вернула значение меньше нуля, и когда вам нужно вывести в чём проблема на экран.

Сожалею, но эта функция будет всегда использовать только Американский Английский для генерации сообщений об ошибках.

Что возвращает:
  - Успех: Сообщение об ошибке на английском.
  - Провал: Пустая строка, или строка которая начинается на `!@ ` и потом почему не удалось. (наприм. `Failed to get the error message`)

### libmulti_create_window
Аргументы:
  - `x` - координата x, или -1 если всё равно.
  - `y` - координата y, или -1 если всё равно.
  - `width` - ширина рабочей области, или -1 если всё равно.
  - `height` - высота рабочей области, или -1 если всё равно.
  - `window_style` - стиль окна, или -1 для `WS_OVERLAPPEDWINDOW`.
  - `ex_style` - расширенный стиль окна, или -1/0 если они вам не нужны.
  - `sw_show` - `SW_` константа, или -1 для `SW_SHOWDEFAULT`.
  - `min_width` - минимально возможная ширина рабочей области, или -1 если лимита нет.
  - `min_height` - минимально возможная высота рабочей области, или -1 если лимита нет.
  - `max_width` - максимально возможная ширина рабочей области, или -1 если лимита нет.
  - `max_height` - максимально возможная высота рабочей области, или -1 если лимита нет.

Что делает:

~~Догадайся~~ Создаёт новое окно.

Эта функция, грубо говоря, совмещает вызовы `CreateWindowEx`, `ShowWindow` и `UpdateWindow`.

Что возвращает:
  - Успех: индекс окна, больше чем -1.
  - Провал: цифра меньше нуля.

### libmulti_destroy
Аргументы:
  - `window` - индекс окна

Что делает:

Приказывает окну уничтожить себя. (вызывает `DestroyWindow` после чего окно освободит все занятые им ресурсы)

Напоминаю, такое работает только с окнами, уничтожать себя - не самая лучшая идея.

Что возвращает:
  - Успех: `1`
  - Провал: цифра меньше `1`.

### libmulti_set_caption
Аргументы:
  - `window` - индекс окна
  - `caption` - заголовок окна

Что делает:

Меняет заголовок окна. (вызывает `SetWindowText`)

Что возвращает:
  - Успех: `1`
  - Провал: цифра меньше `1`.

### libmulti_get_caption
Аргументы:
  - `window` - индекс окна

Что делает:

Возвращает заголовок окна.

Что возвращает:
  - Успех: заголовок окна
  - Failure: пустая строка

### libmulti_set_game_window
Аргументы:
  - `window_handle` - значение возвращённое `window_handle()` (функция в GMS)

Что делает:

Некоторые функции связанные с фокусом окон хотят знать какое окно управляется самим движком.

По этому я советую сказать расширению какое окно управляется им, дав функции результат `window_handle()`.

Что возвращает:
  - Успех: `1`
  - Провал: `0`

### libmulti_get_x
Аргументы:
  - `window` - индекс окна

Что делает:

То же что и `window_get_x()`.

Что возвращает:
  - Успех: координату x относительно рабочей области окна.
  - Провал: цифра меньше нуля.

### libmulti_get_y
Аргументы:
  - `window` - индекс окна

Что делает:

То же что и `window_get_y()`.

Что возвращает:
  - Успех: координату y относительно рабочей области окна.
  - Провал: цифра меньше нуля.

### libmulti_get_width
Аргументы:
  - `window` - индекс окна

Что делает:

То же что и `window_get_width()`.

Что возвращает:
  - Успех: ширина рабочей области окна.
  - Провал: цифра меньше нуля.

### libmulti_get_height
Аргументы:
  - `window` - индекс окна

Что делает:

То же что и `window_get_height()`.

Что возвращает:
  - Успех: высота рабочей области окна.
  - Провал: цифра меньше нуля.

### libmulti_set_x
Аргументы:
  - `window` - индекс окна
  - `x` - координата

Что делает:

Ставит x координату окна.

Что возвращает:
  - Успех: `1`
  - Провал: цифра меньше `1`.

### libmulti_set_y
Аргументы:
  - `window` - индекс окна
  - `y` - координата

Что делает:

Ставит y координату окна.

Что возвращает:
  - Успех: `1`
  - Провал: цифра меньше `1`.

### libmulti_set_width
Arguments:
  - `window` - window index
  - `width` - coordinate

Purpose:

Sets the windows's client area width.

Return value:
  - Success: `1`
  - Failure: value less than `1`.

### libmulti_set_height
Arguments:
  - `window` - window index
  - `height` - coordinate

Purpose:

Sets the windows's client area height.

Return value:
  - Success: `1`
  - Failure: value less than `1`.

### libmulti_set_position
Arguments:
  - `window` - window index
  - `x` - coordinate x
  - `y` - coordinate y

Purpose:

Works exactly like `window_set_position()`.

Return value:
  - Success: `1`
  - Failure: value less than `1`.

### libmulti_set_size
Arguments:
  - `window` - window index
  - `width` - new width
  - `height` - new height

Purpose:

Works exactly like `window_set_size()`.

Return value:
  - Success: `1`
  - Failure: value less than `1`.

### libmulti_set_rectangle
Arguments:
  - `window` - window index
  - `x` - coordinate x
  - `y` - coordinate y
  - `width` - new width
  - `height` - new height

Purpose:

Works exactly like `window_set_rectangle()`.

Return value:
  - Success: `1`
  - Failure: value less than `1`.

### libmulti_get_nonclient_left
Arguments:
  - `window` - window index

Purpose:

Returns the `left` (aka `x`) offset of the non-client area. (it's usually negative)

Return value:
  - Success: `!= 0`
  - Failure: `0`

### libmulti_get_nonclient_top
Arguments:
  - `window` - window index

Purpose:

Returns the `top` (aka `y`) offset of the non-client area. (it's usually negative)

Return value:
  - Success: `!= 0`
  - Failure: `0`

### libmulti_get_nonclient_right
Arguments:
  - `window` - window index

Purpose:

Returns the `right` (aka `width`) offset of the non-client area. (it's usually positive)

Return value:
  - Success: `!= 0`
  - Failure: `0`

### libmulti_get_nonclient_bottom
Arguments:
  - `window` - window index

Purpose:

Returns the `bottom` (aka `height`) offset of the non-client area. (it's usually positive)

Return value:
  - Success: `!= 0`
  - Failure: `0`

### libmulti_set_active_window
Arguments:
  - `window` - window index or `-1` for the game's main window.

Purpose:

Sets the passed window as an `active`, an active window is the one that gets the input.

Usually an `active` window also becomes `foreground` asap, but WinAPI is WinAPI and I have no idea I just want to sleep.

Return value:
  - Success: `1`
  - Failure: less than `1`

### libmulti_set_foreground_window
Arguments:
  - `window` - window index or `-1` for the game's main window.

Purpose:

Sets the passed window as `foreground`, a foreground window is the one that has it's border highlighted.

Again, usually a `foreground` window also becomes `active` asap, but as usual, I'd rather sleep than mess with WinAPI.

Return value:
  - Success: `1`
  - Failure: less than `1`

### libmulti_has_focus
Arguments:
  - `window` - window index or `-1` for the game's main window.

Purpose:

Checks to see if the passed window is also a `foreground` window. (if it is, it also means it's probably active.)

Return value:
  - Success: `1` for yes, and `0` for no.
  - Failure: less than `0`.

### libmulti_get_active_window
Arguments:
  - Nothing.

Purpose:

Returns the index of the current active window, or -1 if it's the game window.

Return value:
  - Success: `-1` or higher.
  - Failure: less than `-1`.

### libmulti_get_foreground_window
Arguments:
  - Nothing.

Purpose:

Returns the index of the current active window, or -1 if it's the game window.

Return value:
  - Success: `-1` or higher.
  - Failure: less than `-1`.

### libmulti_register_callbacks

Just ignore it. Don't call it. Never reference this function in your code.

If you do, you will crash stuff. It's only supposed to be called by GM automatically, never by you.

Return value:
  - Nothing, it cannot return anything.

### libmulti_make_bitmap
Arguments:
  - `window` - window index
  - `width` - width of the image
  - `height` - height of the image
  - `buffer_address` - `buffer_get_address()` of the buffer that contains the image

Purpose:

This function creates a Direct2D bitmap from raw BGRA data, where the Alpha channel is ignored.

Then it forces the window to redraw everything inside itself, thus updating the image.

If the window is being dragged or sized while you call this function, the image will get updated once the user stops dragging or sizing the window.

Very simple example of this function:
```gml
/// Somewhere in the Draw Event
var surf = surface_create(640, 480);

surface_set_target(surf);
draw_text(32, 32, "hugs are awesome, aren't they?");
surface_reset_target();

var buff = buffer_create(640 * 480 * 4, buffer_fixed, 1);
buffer_get_surface(buff, surf, 0, 0, 0);
surface_free(surf);
libmulti_make_bitmap(window, 640, 480, buffer_get_address(buff));
buffer_delete(buff);

// of course it's a very bad idea to recreate the surface and the buffer every frame.
```

If the bitmap size does not match the window's size, it will be drawn in the center of the window, surrounded by a black border.

Please be so kind and scale the surface yourself if you don't want the border.

Return value:
  - Success: `1`
  - Failure: less than `1`

### libmulti_quit
Arguments:
  - No arguments.

Purpose:

This function will forcefully destroy all windows created by libmulti, free all Direct2D targets, all bitmaps, and unregister the `LibMultiNikIsAFool` class.

It's better that you call this function yourself at Game End.

Or if you're too lazy, you can let GM handle that, simply set the `Final Function:` in the Extension Properties to `libmulti_quit`.

Return value:
  - Success: `1`
  - Failure: `0` if for some reason we failed, or `-1` if you're calling this function more than once. (better NOT to do it!)

