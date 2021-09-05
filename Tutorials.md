# Quickstart

- Установите фреймворк согласно инструкции в README.MD на главное странице репозитория
- Откройте файл main.hpp

Минимальная рабочая версия файла:

```c++
int _main_(MainArgs args)
{
    return 0;
}

int _callback_(CallbackArgs args)
{
    return 0;
}
```

- Подключим библиотеку для использования всех возможностей фреймворка: 
```c++
#include "libs.h"
```

- Создадим две глобальные переменные, одну для хранения названия класса, вторую для хранения заголовка окна. Будем использовать переменные типа wstring для корректного отображения русских символов (на всякий случай):
```c++
wstring szMainClass = L"MainClass 2"; //Модификатор L перед строкой показывает, что строка является wstring
wstring szTitle = L"Laba 2";
```

- Создадим и проинициализируем класс, попутно используя конструктор, регистрирующий класс при создании:
```c++
Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance);
```

- Создадим и проинициализируем экземпляр окна:
```c++
Window* wnd = new Window(szTitle, args.nCmdShow);
```

- Создадим и отобразим стандартное окно:
```c++
wnd->CreateDefaultWindow(wc);
```

***

Таким образом получим следующий код:

```c++
#pragma once
#include "libs.h"

//Сюда добавляйте любые свои библиотеки:

wstring szMainClass = L"MainClass 2";
wstring szTitle = L"Laba 2";

int _main_(MainArgs args)
{
    Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance);
    Window* wnd = new Window(szTitle, args.nCmdShow);

    wnd->CreateDefaultWindow(wc);

    return 0;
}

int _callback_(CallbackArgs args)
{
    return 0;
}
```