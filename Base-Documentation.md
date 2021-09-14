# Introduction

На данный момент фреймворк поддерживает небольшое количество "обёрнутого" функционала Win32API, а именно готовые структуры и классы для удобного пользования. Общими силами нашего комьюнити мы надеемся сделать OpenWAPI мощным и простым инструментом для разработки нативных приложений на Win32API.

Планы разработки:

 - [x] Добавить поддержку UI элементов
 - [x] Добавить поддержку контекстного меню
 - [ ] Добавить поддержку OpenGL

Быстрый доступ:
- [Структуры](#Structures)
- [Классы](#Classes)
- [Функции](#Functions)

# Structures

- [CallbackArgs](#CallbackArgs)
- [MainArgs](#MainArgs)
- [Transform](#Transform)

## CallbackArgs
Содержит основные аргументы структуры обработки сообщения `tagMSG`. Передаётся сторонним пользовательским функциям.
```c++
struct CallbackArgs
{
  HWND hWnd;
  UINT uMsg;
  WPARAM wParam;
  LPARAM lParam;
};
```

## MainArgs
Содержит в себе все аргументы функции `WinMain`. Передается сторонним пользовательским функциям.
```c++
struct MainArgs
{
  HINSTANCE hInstance;
  HINSTANCE hPrevInstance; 
  LPSTR lpCmdLine; 
  int nCmdShow;
};
```
## Transform
Данная структура объединяет переменные _Позиции X_ и _Позиции Y_ или _Ширины окна по оси X_ и _Ширины окна по оси Y_ (вместо стандартных `x, y, nWidth, nHeight`). Используется другими классами.
```c++
struct Transform
{
  int x, y;
};
```

# Classes
- [WindowClass](#WindowClass)
- [Msg](#Msg)
- [Window](#Window)

## WindowClass
**Больше не используется в пользовательском коде, см. [Window](#Window)**

Упрощает работу с `WNDCLASSEX`, оборачивая инициализацию и регистрацию структуры несколькими функциями. 

### Constructors
Конструктор по умолчанию, принимающий название класса.
```c++
WindowClass(wstring className) // (название класса)
```

### InitDefaultClass
Метод инициализации полей класс, принимающий `INSTANCE` приложения
```c++
void InitDefaulClass(HINSTANCE hInstance)
```

### Register
Метод регистрации стандартного класса (**Замечание:** Вызывается только один раз). Возвращает `true` если регистрация прошла успешно, в противном случае `false`.
```c++
bool Register()
```

### SetClassStyle
Метод устанавливает стиль класса. В качестве аргумента передается комбинация стилей (**Замечание:** Вызывается только до регистрации класса. Метод уже учитывает `CS_HREDRAW | CS_VREDRAW`)
```c++
void SetClassStyle(DWORD classStyle)
```

### SetBackgroundColor
Метод устанавливает цвет заднего фона класса. В качестве аргумента передается структура цвета (**Замечание:** Аналогично с `SetClassStyle`)
```c++
void SetBackgroundColor(COLORREF bgColor)
```

### GetPointer
Метод получения указателя на структуру `WNDCLASSEX`.
```c++
WNDCLASSEX* GetPointer()
```

### Get
Метод получения структуры `WNDCLASSEX`.
```c++
WNDCLASSEX Get()
```


## Msg
Упрощает работу с `MSG` в Win32API. Класс не имеет методов для настройки и конструкторов. В основном нужен только в работе фреймворка, и не всегда пригодится при разработке приложения.

### Get
Метод получает сообщение через системный `GetMessage`.
```c++
BOOL Get()
```

### Dispatch
Метод преобразует сообщение через `TranslateMessage` и отправляет его через `DispatchMessage`.
```c++
void Dispatch()
```

### wParam
Метод возвращает параметр `wParam` сообщения.
```c++
WPARAM wParam()
```

## Window
Упрощает работу с окнами, а именно с их созданием, отображением и настройкой.

### Constructors
Конструктор по умолчанию, принимающий заголовок окна, ссылку на имя класса и структуру `MainArgs`. Для окна больше не нужно вручную создавать отдельный класс.
```c++
Window(wstring windowCaption, wstring* className, MainArgs args) // (заголовок окна, ссылка на имя класса, аргументы `_main_`)
```
### RegisterClass
Метод ручной регистрации класса окна. Если регистрация прошла успешна, метод вернет `true`, иначе `false` (**Примечание:** Не обязательно вручную регистрировать класс окна этим методом, т.к. при создании окна, в случае отсутствии, регистрация будет выполнена автоматически)
```c++
bool RegisterClass()
``` 

### CreateDefaultWindow
Метод создания стандартного окна. В качестве аргументов принимает родителя и ссылку на пользовательскую функцию обработки сообщений. В случае успешного создания окна, функция возвращает `true`, иначе `false` (**Примечание:** Пользовательская функция должна иметь возвращаемый тип данных `int` а также содержать единственный аргумент `CallbackArgs`)
```c++
bool CreateDefaultWindow(HWND parent, int (*callback)(CallbackArgs args))
```

Пример:
```c++
int MainCallback(CallbackArgs args)
{
  return 0;
}

int _main_(MainArgs args)
{
  wstring mainClass = L"MainClass";
  Window* wnd = new Window(L"MainWindow", &mainClass, args);
  wnd->CreateDefaultWindow(NULL, MainCallback);
}
```

### CreateCustomWindow
Метод, схожий с `CreateDefaultWindow`, за исключение того, что позволяет точно настроить окно и его свойства.
```c++
bool CreateCustomWindow(
  DWORD extentedStyle, //Расширенный стиль (`NULL` или комбинация макросов)
  DWORD style,         //Стиль
  Transform pos,       //Позиция
  Transform size,      //Размер
  HWND parent,         //Родительское окно
  HMENU menu,          //Дескриптор меню (`NULL` или что то ещё)
  LPVOID lParam,       //Параметры (обычно `NULL`)
  int (*callback)(CallbackArgs args) //Функция обработчик сообщений
)
```

Пример:
```c++
int MainCallback(CallbackArgs args)
{
  return 0;
}

int _main_(MainArgs args)
{
  wstring mainClass = L"MainClass";
  Window* wnd = new Window(L"MainWindow", &mainClass, args);
  wnd->CreateCustomWindow(NULL, WS_OVERLAPPEDWINDOW, {0, 0}, {300, 300}, NULL, NULL, NULL, MainCalback);
}
```

Информация про обычные стили:
* https://frolov-lib.ru/books/bsp/v11/ch3_2.htm

Информация про расширенные стили:
* http://www.vsokovikov.narod.ru/New_MSDN_API/Window/fn_createwindowex.htm
* https://docs.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles

### Enable
Метод делает окно активным для пользователя (разрешает взаимодействовать с ним).
```c++
void Enable()
```

### Disable
Противоположное действие методу `Enable`.
```c++
void Disable()
```

### SetEnableState
Метод включает или отключает окно согласно единственному параметру.
```c++
void SetEnableState(bool state)
```

### SetCaption
Метод устанавливает заголовок окна, согласно параметру.
```c++
void SetCaption(wstring newCaption)
```

### SetBackgroundColor
Метод устанавливает цвет заливки окна, в цвет, указанный в параметре. В отличии от установки цвета заливки в настройке [`WindowClass`](#WindowClass), это цвет может устанавливаться и после создания окна

```c++
void SetBackgroundColor(COLORREF color)
```

### Show
Метод отображения окна на экране. Функции создания окна `CreateDefaultWindow` и `CreateCustomWindow` уже содержат в себе вызов этой функции, поэтому отдельный её вызов не требуется.
```c++
void Show()
```

### Update
Метод обновления окна. Без надобности ее ручной вызов не требуется.
```c++
void Update()
```

### Get
Метод возвращает дескриптор данного окна.
```c++
HWND Get()
```

### GetPoiner
Метод возвращает ссылку на дескриптор данного окна.
```c++
HWND* GetPointer()
```

### GetClassPointer
Метод возвращает ссылку на класс окна
```c++
WindowClass* GetClassPointer()
```

# Functions
_Этот раздел пуст._