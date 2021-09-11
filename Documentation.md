# Вступление

На данный момент фреймворк поддерживает небольшое количество "обёрнутого" функционала Win32API, а именно готовые структуры и классы для удобного пользования. Общими силами нашего комьюнити мы надеемся сделать OpenWAPI мощным и простым инструментом для разработки нативных приложений на Win32API.

Планы разработки:
> Добавить поддержку OpenGL

Быстрый доступ:
- [Структуры](#Структуры)
- [Классы](#Классы)
- [Функции](#Функции)

# Структуры

- [CallbackArgs](#Структура-CallbackArgs)
- [MainArgs](#Структура-MainArgs)
- [Transform](#Структура-Transform)

## Структура CallbackArgs
Содержит основные аргументы структуры обработки сообщения `tagMSG`. Передаётся сторонним пользовательским функциям.
Содержание структуры:
```c++
struct CallbackArgs
{
  HWND hWnd;
  UINT uMsg;
  WPARAM wParam;
  LPARAM lParam;
};
```

## Структура MainArgs
Содержит в себе все аргументы функции `WinMain`. Передается сторонним пользовательским функциям.

Содержание структуры:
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
## Структура Transform
Данная структура объединяет переменные _Позиции X_ и _Позиции Y_ или _Ширины окна по оси X_ и _Ширины окна по оси Y_ (вместо стандартных `x, y, nWidth, nHeight`). Используется другими классами.

Содержание структуры:
```c++
struct Transform
{
  int x, y;
};
```

# Классы

- [Class](#Класс-Class)
- [Msg](#Класс-Msg)
- [Window](#Класс-Window)

## Класс Class

Упрощает работу с `WNDCLASSEX`, оборачивая инициализацию и регистрацию структуры несколькими функциями.

### Конструкторы
Конструктор по умолчанию, принимающий название класса.
```c++
Class(wstring className) // (Название класса)
```
Конструктор, принимающий базовые аргументы и производящий регистрацию стандартного класса.
```c++
Class(wstring className, WNDPROC callback, HINSTANCE hInstance) // (Название класса, функция обработки сообщений и инстанс приложения)
```

### CreateDefaultClass
Функция регистрации стандартного класса (**Замечание:** Необходимо вызывать самому, только если не использовался конструктор с автоматической регистрацией класса).
```c++
void CreateDefaultClass(WNDPROC callback, HINSTANCE hInstance) // (Функция обработки сообщений, инстанс приложения)
```

### GetPointer
Функция получения указателя на структуру `WNDCLASSEX`.
```c++
WNDCLASSEX* GetPointer()
```

## Класс Msg
Упрощает работу с `MSG` в Win32API. Класс не имеет методов для настройки и конструкторов. В основном нужен только в работе фреймворка, и не всегда пригодится при разработке приложения.

### Метод Get
Получает сообщение через системный `GetMessage`.

```c++
BOOL Get()
```

### Метод Dispatch
Преобразует сообщение через `TranslateMessage` и отправляет его через `DispatchMessage`.

```c++
void Dispatch()
```

### Метод wParam
Возвращает параметр `wParam` сообщения.

```c++
WPARAM wParam()
```

## Класс Window
Упрощает работу с окнами, а именно с их созданием, отображением и настройкой.

### Конструкторы
Конструктор по умолчанию, принимающий заголовок окна и параметр `nCmdShow` (получить который можно из [`MainArgs`](#mainargs)).
```c++
Window(wstring windowCaption, int cmdShow) //Заголовок окна, параметр консоли
```

### Show
Используется для отображения окна на экране. Функции создания окна `CreateDefaultWindow` и `CreateCustomWindow` уже содержат в себе вызов этой функции, поэтому отдельный её вызов не требуется.

```c++
void Show()
```

### Update
Данная функция используется для обновления окна. В стандартных случаях ее ручной вызов не требуется

```c++
void Update()
```

### Get
Данная функция возвращает экземпляр дескриптора данного окна

```c++
HWND Get()
```

### GetPoiner
Данная функция возвращает ссылку на дескриптор данного окна

```c++
HWND* GetPointer()
```

### CreateDefaultWindow
Данная функция позволяет создать стандартное окно стандартных размеров, в основном нужна только для проверки, так как не позволяет настроить окно под себя. В качестве аргумента принимает ссылку на зарегистрированный класс. Функция возвращает true если окно было успешно зарегистрировано, иначе false

```c++
bool CreateDefaultWindow(Class* clas) //ссылка на зарег. класс
```

Пример:

```c++
Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance); //Регистрация вызывается этим конструктором
Window* wnd = new Window(szTitle, args.nCmdShow);

wnd->CreateDefaultWindow(wc);
```
### CreateCustomWindow
Данная функция позволяет создать полностью настраиваемое окно. Функция возвращает true если окно было успешно зарегистрировано, иначе false

```c++
bool CreateCustomWindow(Class* szClass, DWORD extentedStyle, DWORD style, Transform pos, Transform size, Window* parent, HMENU menu, LPVOID lParam)
//Ссылка на зарег. класс, расширенный стиль, стиль, позиция начала окна, размеры окна, окно-родитель, меню, l параметры (NULL)
```

Пример:

```c++
Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance); //Регистрация вызывается этим конструктором
Window* wnd = new Window(szTitle, args.nCmdShow);
wnd->CreateCustomWindow(wc, NULL, WS_OVERLAPPEDWINDOW, { 0, 0 }, { 300, 300 }, NULL, NULL, NULL)
```

Здесь можно почитать про расширенные стили: http://www.vsokovikov.narod.ru/New_MSDN_API/Window/fn_createwindowex.htm

И тут: https://docs.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles

Здесь можно почитать про обычные стили: https://frolov-lib.ru/books/bsp/v11/ch3_2.htm
# Functions
Этот раздел пуст