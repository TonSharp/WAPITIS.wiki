# Quick start

- Установите фреймворк согласно инструкции в README.MD на [главной странице репозитория](https://github.com/TonSharp/OpenWAPI);
- Откройте файл `main.hpp`.

Минимальный набор функций для запуска программы:

```c++
int _main_(MainArgs args)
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

Создаём и инициализируем экземпляр окна:
```c++
Window* wnd = new Window(szTitle, &szMainClass, args.nCmdShow);
```

Создадим функцию обработки сообщений, которая будет обрабатывать наше главное окно (согласно документации функция должна иметь возвращаемый тип `int` а также иметь единственный аргумент `CallbackArgs`; функция также должна быть объявлена до `_main_`):
```c++
int MainCallback(CallbackArgs args)
{
  return 1; //1 обозначает завершение необработанного сообщения
}
```

Создаём и сразу отображаем окно по умолчанию, в качестве аргументов указываем родителя (у нас его нет, так что NULL) и только что созданный класс обработки сообщений:
```c++
wnd->CreateDefaultWindow(NULL, MainCallback);
```

***

Получаем следующий код:

```c++
#pragma once
#include "libs.h"

wstring szMainClass = L"MainClass 2";
wstring szTitle = L"Laba 2";

int MainCallback(CallbackArgs);

int _main_(MainArgs args)
{
  Window* wnd = new Window(szTitle, &szMainClass, args);
  wnd->CreateDefaultWindow(NULL, MainCallback);

  return 0;
}

int MainCallback(CallbackArgs args)
{
  return 1;
}
```