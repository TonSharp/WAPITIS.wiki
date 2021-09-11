# Introduction

На данный момент фреймворк поддерживает небольшое количество "обёрнутого" функционала Win32API, а именно готовые структуры и классы для удобного пользования. Общими силами нашего комьюнити мы надеемся сделать OpenWAPI мощным и простым инструментом для разработки нативных приложений на Win32API.

Планы разработки:

 - [x] Добавить поддержку UI элементов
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
  //Аргументы WinMain
  HINSTANCE hInstance;
  HINSTANCE hPrevInstance; 
  LPSTR lpCmdLine; 
  int nCmdShow;
  //Функция обработки сообщений
  WNDPROC WindowProc;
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
- [Class](#Class)
- [Msg](#Msg)
- [Window](#Window)

## Class
Упрощает работу с `WNDCLASSEX`, оборачивая инициализацию и регистрацию структуры несколькими функциями.

### Constructors
Конструктор по умолчанию, принимающий название класса.
```c++
Class(wstring className) // (название класса)
```

Конструктор, принимающий базовые аргументы и производящий регистрацию стандартного класса.
```c++
Class(wstring className, WNDPROC callback, HINSTANCE hInstance) // (название класса, функция обработки сообщений и инстанс приложения)
```

### CreateDefaultClass
Метод регистрации стандартного класса (**Замечание:** Необходимо вызывать самому, только если не использовался конструктор с автоматической регистрацией класса).
```c++
void CreateDefaultClass(WNDPROC callback, HINSTANCE hInstance) // (функция обработки сообщений, инстанс приложения)
```

### GetPointer
Метод получения указателя на структуру `WNDCLASSEX`.
```c++
WNDCLASSEX* GetPointer()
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
Конструктор по умолчанию, принимающий заголовок окна и параметр `nCmdShow` (получить который можно из [`MainArgs`](#mainargs)).
```c++
Window(wstring windowCaption, int cmdShow) // (заголовок окна, параметр консоли)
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

### CreateDefaultWindow
Метод создает стандартное окно. В основном используется для проверки, так как не позволяет настроить окно. В качестве аргумента принимает ссылку на зарегистрированный класс. Возвращает true, если окно было успешно зарегистрировано, иначе - false.
```c++
bool CreateDefaultWindow(Class* clas) // (ссылка на зарегистрированный класс)
```

Пример:
```c++
Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance); // Регистрация окна вызывается этим конструктором
Window* wnd = new Window(szTitle, args.nCmdShow);

wnd->CreateDefaultWindow(wc);
```

### CreateCustomWindow
Метод создает полностью настраиваемое окно. Возвращает true, если окно было успешно зарегистрировано, иначе - false.
```c++
bool CreateCustomWindow(Class* szClass, DWORD extentedStyle, DWORD style, Transform pos, Transform size, Window* parent, HMENU menu, LPVOID lParam)
// (ссылка на зарегистрированный класс, расширенный стиль, стиль, позиция начала окна, размеры окна, окно-родитель, меню, l параметры)
```

Пример:
```c++
Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance); // Регистрация вызывается этим конструктором
Window* wnd = new Window(szTitle, args.nCmdShow);
wnd->CreateCustomWindow(wc, NULL, WS_OVERLAPPEDWINDOW, { 0, 0 }, { 300, 300 }, NULL, NULL, NULL)
```

Информация про обычные стили:
* https://frolov-lib.ru/books/bsp/v11/ch3_2.htm

Информация про расширенные стили:
* http://www.vsokovikov.narod.ru/New_MSDN_API/Window/fn_createwindowex.htm
* https://docs.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles

# Functions
_Этот раздел пуст._