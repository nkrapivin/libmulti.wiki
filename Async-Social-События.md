# ДОДЕЛАТЬ
# Async Social события libmulti

Какие-то вещи лучше рассказать через события Social.

Большинство официальных расширений от YoYo которые используют это событие, имеют ключ `event_type` в `async_load`.

Я этот ключ тоже использую, и так буду нумеровать события.

## libmulti_size
Ключи:
  - `window` - индекс окна
  - `new_width` - новая высота окна
  - `new_height` - новая ширина окна

Происходит когда размер окна поменялся.

## libmulti_close
Ключи:
  - `window` - индекс окна

Происходит когда либо вы закрыли окно, или нажали Alt-F4, или что-то попросило окно закрыть себя.

Это событие значит что следующим будет `libmulti_destroy`.

## libmulti_destroy
Ключи:
  - `window` - индекс окна

Когда вы получаете это событие, окна уже нет, и вызывать какие либо `libmulti_` функции связанные с этим окном бесполезно.

## libmulti_mouseenter
Ключи:
  - `window` - индекс окна
  - `x` - x координата мышки, относительно рабочей области окна.
  - `y` - y координата мышки, относительно рабочей области окна.

Происходит когда мышка только только попала в рабочую область окна.

Обычно после 300-а милисекунд, происходит событие `libmulti_mousehover`.

Вы ведь должны знать что когда вы наводите мышку на кнопку, подсказка обычно появляется только после секунды? Вот это уже будет событие `libmulti_mousehover`.

А это событие происходит мгновенно.

## libmulti_mousehover
Ключи:
  - `window` - индекс окна
  - `x` - x координата мышки, относительно рабочей области окна.
  - `y` - y координата мышки, относительно рабочей области окна.

Происходит когда Windows думает что ваша мышка `hover`ит над рабочей областью окна, это не то же что и `libmulti_mouseenter`.

Если мышка двигается достаточно быстро, это событие может вообще и не появиться.

## libmulti_mouseleave
Keys:
  - `window` - window index associated with this event.

Happens as soon as the mouse leaves the window's client area.

You can't access the mouse's position here, since it is already outside of the window's bounds.

Feel free to use GameMaker's functions to try to get it, I don't care.

## libmulti_pastetext
Keys:
  - `window` - window index associated with this event.
  - `contents` - the text as a string, or `0` as a number if an error has occurred.

Happens when the user tries to paste some text into a window.

If, for some reason, the clipboard cannot be accessed, `contents` will be a number `0` and not a string.

You can use the `is_string` function to check if the `contents` value is really a string.

## libmulti_leftdown/libmulti_leftup/libmulti_rightdown/libmulti_rightup/libmulti_middledown/libmulti_middleup
Keys:
  - `window` - window index associated with this event.
  - `x` - x position of the mouse, relative to your window's client area.
  - `y` - y position of the mouse, relative to your window's client area.

Analogue of the GameMaker's mouse events.

leftdown - Left Pressed

leftup - Left Released

and so on...

## libmulti_input
Keys:
  - `window` - window index associated with this event.
  - `character` - raw UTF-16 character code as a number.
  - `as_string` - `character` converted from a UTF-16 character into a UTF-8/GM:S string.
  - `repeat_count` - see MSDN and `WM_CHAR` event in particular.
  - `scan_code` - see MSDN and `WM_CHAR` event in particular.
  - `is_extended_key` - see MSDN and `WM_CHAR` event in particular.
  - `reserved` - see MSDN and `WM_CHAR` event in particular.
  - `context_code` - see MSDN and `WM_CHAR` event in particular.
  - `previous_state` - see MSDN and `WM_CHAR` event in particular.
  - `transition_state` - see MSDN and `WM_CHAR` event in particular.

Happens when the user presses a keyboard key while some libmulti window is active.

Enter key is `$0D` (carriage return). You may want to replace that with `$0A` (actual newline) when appending to a string.
Backspace is `$08`, you may want to simply delete the last character of the string instead of appending that character.
and so on, see the ASCII character table for more info about special characters.
