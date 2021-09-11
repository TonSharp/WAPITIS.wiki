# Quick start

- Установите фреймворк согласно инструкции в README.MD на [главной странице репозитория](https://github.com/TonSharp/OpenWAPI);
- Откройте файл `main.hpp`.

Минимальный набор функций для запуска программы:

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

Подключаем библиотеку для использования всех возможностей фреймворка: 
```c++
#include "libs.h"
```

Создаём две глобальные переменные: одну для хранения названия класса, вторую для хранения заголовка окна. Будем использовать переменные типа wstring для корректного отображения русских символов:
```c++
wstring szMainClass = L"MainClass 2"; //Модификатор L перед строкой показывает, что её тип - wstring
wstring szTitle = L"Laba 2";
```

Инициализируем и создаём класс, используя конструктор, который сразу регистрирует класс при создании:
```c++
Class* wc = new Class(szMainClass, args.WindowProc, args.hInstance);
```

Создаём и инициализируем экземпляр окна:
```c++
Window* wnd = new Window(szTitle, args.nCmdShow);
```

Создаём и сразу отображаем окно по умолчанию:
```c++
wnd->CreateDefaultWindow(wc);
```

***

Получаем следующий код:

```c++
#pragma once
#include "libs.h"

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