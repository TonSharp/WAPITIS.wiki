# Introducing

На данный момент фреймворк поддерживает не большое количество "обёрнутого" функционала WinAPI. Но общими силами нашего комьюнити мы надеемся сделать его мощным инструментом и в то же время простым для всех желающих. В планах разработки добавить поддержку OpenGL для облегчения написания курсовой работы

- [Структуры](#structures)
- [Классы](#clases)
- [Функции](#functions)

# Structures

- [CallbackArgs](#callbackargs)
- [MainArgs](#mainargs)
- [Transform]()

## CallbackArgs
Данная структура предназначена для замены всех аргументов функции обработки сообщений одной, передаваемой сторонней пользовательской функции.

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

## MainArgs
Данная структура предназначена для замены всех аргументов функции WinMain одной, передаваемой сторонней пользовательской функции.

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
## Transform
Данная структура необходима для объединения переменных позиции/размера x и y в одну. Используется другими классами

Содержание структуры:
```c++
struct Transform
{
	int x, y;
};
```

# Clases

- [Class](#class)
- [Msg](#msg)
- [Window](#window)

## Class

Class призван упростить работу с WNDCLASSEX, оборачивая инициализацию и регистрацию структуру несколькими функциями

### Constructors
Стандартный конструктор принимающий название класса
```c++
Class(wstring className) //Название класса
```
Конструктор, принимающий базовые аргументы и производящий регистрацию стандартной версии класса
```c++
Class(wstring className, WNDPROC callback, HINSTANCE hInstance) //Название класса, функция обработки сообщений и инстанс приложения
```

### CreateDefaultClass
Функция регистрации стандартного класса (необходимо вызывать самому только если не вызван конструктор с автоматической регистрацией)
```c++
void CreateDefaultClass(WNDPROC callback, HINSTANCE hInstance) //Функция обработки сообщений, инстанс приложения
```

### GetPointer
Функция получения указателя на структуру WNDCLASSEX
```c++
WNDCLASSEX* GetPointer()
```

## Msg
Данный класс предназначен для упрощения работы с MSG WinAPI. Он не имеет методов для настройки и конструкторов. В основном нужен только в работе фреймворка, и не всегда пригодится в разработке приложения

### Get
Данный метод получает сообщения через системный GetMessage

```c++
BOOL Get()
```

### Dispatch
Данный метод преобразует сообщение через TranslateMessage и отправляет его через DispatchMessag

```c++
void Dispatch()
```

### wParam
Данный метод возвращает wParam

```c++
WPARAM wParam()
```

## Window
Данный класс необходим для упрощения работы с окнами (созданием, отображением и настройкой)

### Constructors
Стандартный конструктор, принимающий заголовок окна и параметр nCmdShow, получить который можно из MainArgs (см. Выше)

```c++
Window(wstring windowCaption, int cmdShow) //Заголовок окна, параметр консоли
```

### Show
Данная функция используется для отображения на экране. Функция создания окна `CreateDefaultWindow` и `CreateCustomWindow` уже содержат в себе вызов этой функции, так что ее вызывать не требуется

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