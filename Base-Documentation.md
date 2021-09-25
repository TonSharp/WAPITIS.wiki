# Introduction

На данный момент фреймворк поддерживает небольшое количество "обёрнутого" функционала WinAPI, а именно готовые структуры и классы для удобного пользования. Общими силами нашего комьюнити мы надеемся сделать WAPITIS мощным и простым инструментом для разработки нативных приложений на WinAPI.

Планы разработки:

 - [x] Добавить поддержку UI элементов
 - [x] Добавить поддержку контекстного меню
 - [x] Добавить поддержку OpenGL

Быстрый доступ:
- [Глобальные структуры](#Structures)
- [Классы](#Classes)

<hr>

# Structures

- [CallbackArgs](#CallbackArgs)
- [MainArgs](#MainArgs)
- [Transform](#Transform)

## CallbackArgs
Находится в файле `Args.hpp`. Содержит основные аргументы структуры обработки сообщения `tagMSG` из WinAPI. Передаётся сторонним пользовательским функциям.
```c++
struct CallbackArgs
{
  HWND hWnd;
  UINT Msg;
  WPARAM wParam;
  LPARAM lParam;
};
```

<hr>

## MainArgs
Находится в файле `Args.hpp`. Содержит в себе все аргументы функции `WinMain` из WinAPI. Передается сторонним пользовательским функциям.
```c++
struct MainArgs
{
  HINSTANCE hInstance;
  HINSTANCE hPrevInstance; 
  LPSTR lpCmdLine; 
  int nCmdShow;
};
```

<hr>

## Transform
Находится в файле `Transform.hpp`. Данная структура объединяет переменные _Позиции X_ и _Позиции Y_ или _Ширины окна по оси X_ и _Ширины окна по оси Y_ (вместо стандартных `x, y, nWidth, nHeight` из WinAPI). Используется другими классами.
```c++
struct Transform
{
  int x, y;
};
```

<hr>

# Classes
- [Msg](#Msg)
- [WindowClass](#WindowClass)
- [Window](#Window)

## Msg
Находится в файле `Msg.hpp`. Упрощает работу с `MSG` в WinAPI. Класс не имеет методов для настройки и конструкторов. В основном нужен только для работы фреймворка и не всегда пригодится при разработке приложения.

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
<hr>

## WindowClass
**Не используется в пользовательском коде (смотреть [Window](#Window)).**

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
Метод регистрации стандартного класса (вызывается только один раз). Возвращает `true` если регистрация прошла успешно, иначе - `false`.
```c++
bool Register()
```

### SetClassStyle
Метод устанавливает стиль класса. В качестве аргумента передается комбинация стилей (Вызывается только до регистрации класса. Метод уже учитывает `CS_HREDRAW | CS_VREDRAW`)
```c++
void SetClassStyle(DWORD classStyle)
```

### SetBackgroundColor
Метод устанавливает цвет заднего фона класса. В качестве аргумента передается структура цвета (Аналогично с `SetClassStyle`)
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

<hr>

## Window
Упрощает работу с окнами, а именно с их созданием, отображением и настройкой.

### Constructors
Конструктор по умолчанию, принимающий заголовок окна, ссылку на имя класса и структуру `MainArgs`. Для окна не нужно вручную создавать отдельный класс.
```c++
Window(wstring windowCaption, wstring* className, MainArgs args) // (заголовок окна, ссылка на имя класса, аргументы `_main_`)
```

### RegisterClass
Метод ручной регистрации класса окна. Если регистрация прошла успешно, метод вернет `true`, иначе - `false` (**Примечание:** Не обязательно вручную регистрировать класс окна этим методом. При создании окна регистрация будет выполнена автоматически).
```c++
bool RegisterClass()
``` 

### CreateDefaultWindow
Метод создания стандартного окна. В качестве аргументов принимает родителя и ссылку на пользовательскую функцию обработки сообщений. В случае успешного создания окна, функция возвращает `true`, иначе - `false` (**Примечание:** Пользовательская функция должна иметь возвращаемый тип данных `int` а также содержать единственный аргумент `CallbackArgs`)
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

### Enable
Метод делает окно активным для пользователя (разрешает взаимодействовать с ним).
```c++
void Enable()
```

### Disable
Противоположность методу `Enable`.
```c++
void Disable()
```

### SetEnableState
Метод включает или отключает окно (вызывает `Enable` или `Disable`).
```c++
void SetEnableState(bool state)
```

### SetCaption
Метод установливает заголовок окна.
```c++
void SetCaption(wstring newCaption)
```

### SetBackgroundColor
Метод устанавливает цвет заливки окна (указанный в параметре). В отличии от установки цвета заливки в настройке [WindowClass](#WindowClass), это цвет может устанавливаться и после создания окна.

```c++
void SetBackgroundColor(COLORREF color)
```

### Show
Метод отображения окна на экране. Функции создания окна `CreateDefaultWindow` и `CreateCustomWindow` уже содержат в себе вызов этого метода, поэтому отдельный его вызов не требуется.
```c++
void Show()
```

### Update
Метод обновления окна. Без надобности его ручной вызов не требуется.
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
Метод возвращает ссылку на класс окна.
```c++
WindowClass* GetClassPointer()
```