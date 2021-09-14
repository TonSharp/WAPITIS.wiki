Быстрое перемещение:

- [Quick Start](#Quick-start)
- [UI Tutorial](#UI-Tutorial)
- [Menu Tutorial](#Menu-Tutorial)

# Quick Start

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

## Готовый код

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

[Наверх](#quick-start)

# UI Tutorial
В данном примере мы разберем создание пользовательского интерфейса на примере третьей лабораторной работы пятого варианта.

## Инициализация окна
Для начала напишем базовый код создания окна из примера в [начале](#Quick-Start) и получим следующий каркас:

```c++
#pragma once
#include "libs.h"

wstring szMainClass = L"MainClass";
wstring szTitle = L"Laba 3";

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

## Создание UI элементов

Вынесем переменную окна в глобальные переменные, а так же добавим переменные необходимых нам элементов:

```c++
Window* wnd;

Button* AddButton;
ListBox* list;

ComboBox* FirstList;
ComboBox* SecondList;

RadioButton* FirstRadio;
RadioButton* SecondRadio;
```

Проинициализируем все элементы в `_main_` (обязательно после создания окна):

```c++
FirstList = new ComboBox(L"1", wnd->Get(), 0, args.hInstance, 0);
SecondList = new ComboBox(L"1", *wnd, 0, args.hInstance, 0);

FirstRadio = new RadioButton(L"Список 1", *wnd, 0, args.hInstance, 0);
SecondRadio = new RadioButton(L"Список 2", *wnd, 0, args.hInstance, 0);

AddButton = new Button(L"Добавить", *wnd, 1000, args.hInstance, 0);

list = new ListBox(L"", *wnd, 1500, args.hInstance, 0);
```

Создадим все элементы:

```c++
//Позиции и размеры элементов просчитаны заранее
FirstList->Create(DROPDOWN, { 10, 10 }, { 270, 100 });     //DROPDOWN обозначает что список будет "выпадать"
SecondList->Create(DROPDOWN, { 10, 40 }, { 270, 100 });

FirstRadio->Create(BORDER, {10, 70}, {100, 20});           //BORDER обозначает что элемент будет обводится рамкой
SecondRadio->Create(BORDER, {180, 70}, {100, 20});

AddButton->Create(NULL, { 10, 100 }, { 270, 30 });

list->Create(BORDER | VSCROLL, { 10, 140 }, { 270, 120 }); //VSCROLL обозначает, что элемент будет иметь вертикальную полосу прокрутки
```

Для примера добавим по одному элементу в каждый список, для этого:

```c++
FirstList->AddElement(L"FIRST");
SecondList->AddElement(L"SECOND");
```

И сразу выберем их при запуске программы (по умолчанию в выпадающем списке элементы не выбраны):

```c++
FirstList->SelectElement(0);
SecondList->SelectElement(0);
```

Сделаем первую радиокнопку активной по умолчанию:

```c++
FirstRadio->SetCheck(TRUE);
```

## Обработка сообщений

Опишем базовый случай выхода из приложения:

```c++
int MainCallback(CallbackArgs args)
{
  if(Closing(args)) //Если мы закрываем окно
    Quit();         //То выходим полностью из программы
  
  return 1;
}

Приступим к обработке нажатия кнопки в функции обработки сообщений `MainCallback`:

```c++
int MainCallback(CallbackArgs args)
{
  if (AddButton && AddButton->IsClicked(args)) //Если кнопка существует и была нажата
  {
    if (FirstRadio->IsChecked()) //Если выбрана первая радиокнопка
      list->AddElement(FirstList->GetSelectedString()); //Добавляем в нижний список текущий выбранный элемент из первого списка

    else if(SecondRadio->IsChecked()) //Иначе если вторая радиокнопка выбрана
      list->AddElement(SecondList->GetSelectedString()); //Добавляем в нижний список текущий выбранный элемент из второго списка
  }

  return 1;
}
```

Осталось добавить возможность удаления элементов из нижнего списка по двойному щелчку левой кнопки мыши:

```c++
if (list && list->IsLeftDoubleClick(args)) //Если нижний список существует и был выполнен двойной щелчок левой кнопкой мыши
  list->RemoveSelectedElement(); //То удаляем текущий выбранный элемент
```

## Готовый код

```c++
#pragma once
#include "libs.h"

wstring szMainClass = L"MainClass";
wstring szTitle = L"Laba 3";

Window* wnd;

Button* AddButton;
ListBox* list;

ComboBox* FirstList;
ComboBox* SecondList;

RadioButton* FirstRadio;
RadioButton* SecondRadio;

int MainCallback(CallbackArgs);

int _main_(MainArgs args)
{
  wnd = new Window(szTitle, &szMainClass, args);
  wnd->CreateCustomWindow(NULL, WS_OVERLAPPEDWINDOW, { 10, 10 }, { 300, 300 }, NULL, NULL, NULL, MainCallback);

  FirstList = new ComboBox(L"1", wnd->Get(), 0, args.hInstance, 0);
  SecondList = new ComboBox(L"1", *wnd, 0, args.hInstance, 0);

  FirstRadio = new RadioButton(L"Список 1", *wnd, 0, args.hInstance, 0);
  SecondRadio = new RadioButton(L"Список 2", *wnd, 0, args.hInstance, 0);

  AddButton = new Button(L"Добавить", *wnd, 1000, args.hInstance, 0);

  list = new ListBox(L"", *wnd, 1500, args.hInstance, 0);

  FirstList->Create(DROPDOWN, { 10, 10 }, { 270, 100 });
  SecondList->Create(DROPDOWN, { 10, 40 }, { 270, 100 });

  FirstRadio->Create(BORDER, {10, 70}, {100, 20});
  SecondRadio->Create(BORDER, {180, 70}, {100, 20});

  AddButton->Create(NULL, { 10, 100 }, { 270, 30 });

  list->Create(BORDER | VSCROLL, { 10, 140 }, { 270, 120 });

  FirstList->AddElement(L"FIRST");
  SecondList->AddElement(L"SECOND");

  FirstList->SelectElement(0);
  SecondList->SelectElement(0);

  FirstRadio->SetCheck(TRUE);

  return 0;
}

int MainCallback(CallbackArgs args)
{
  if(Closing(args))
    Quit(); 

  if (AddButton && AddButton->IsClicked(args))
  {
    if (FirstRadio->IsChecked())
      list->AddElement(FirstList->GetSelectedString());

    else if(SecondRadio->IsChecked())
      list->AddElement(SecondList->GetSelectedString());
  }

  if (list && list->IsLeftDoubleClick(args))
    list->RemoveSelectedElement();

  return 1;
}
```

[Наверх](#quick-start)

# Menu Tutorial
В данном уроке мы создадим верхнее и контекстное меню для пятой лабораторной работы пятого варианта.

## Инициализация элементов
Нам необходимо два экземпляра меню, одно будет верхним меню, которое располагается под окном, второе контекстное, которое отображается при щелчке правой кнопкой мыши по списку.

Объявим нужные глобальные переменные:

```c++
wstring szMainClass = L"MainClass";
wstring szTitle = L"Laba 5";

Window* wnd;

ListBox* list;

Menu* mainMenu;
Menu* listContext;

int MainCallback(CallbackArgs);
```

Проинициализируем эти переменные в `_main_`:

```c++
int _main_(MainArgs args)
{
  wnd = new Window(szTitle, &szMainClass, args);
  wnd->CreateDefaultWindow(NULL, MainCallback);
  wnd->SetBackgroundColor(RGB(100, 100, 100));

  list = new ListBox(L"", *wnd, 5000, args.hInstance, NULL);
  list->Create(BORDER, { 10, 10 }, { 500, 500 });
}
```

Создадим основное меню и заполним его:

```c++
mainMenu = new Menu(L"Main", false, 500); //Создаем меню, L"Main" является просто отличительным словом. false говорит нам о том, что меню постоянное, а 
                                          //не всплывающее
mainMenu->AddSubMenu(                     //Добавляем первый элемент меню, который будет выпадающим
  {
    {L"Открыть", MF_STRING },    //Он содержит пункты Открыть, Сохранить, разделительную полосу и Выход
    {L"Сохранить", MF_STRING },
    {L"", MF_SEPARATOR },
    {L"Выход", MF_STRING }
  },
  1000,                          //ID должен быть уникальным у каждого под-меню и меню, а также быть не менее 1000, пусть и будет 1000
  L"Файл"                        //А называться главный элемент будет Файл
);
mainMenu->AddSubMenu(                      //Добавим еще одно меню с выпадающим списком Сортировка
  {
    {L"По производителю 🠕", MF_STRING },
    {L"По производителю 🠗", MF_STRING },
    {L"По частоте 🠕", MF_STRING },
    {L"По частоте 🠗", MF_STRING }
  },
  2000,                          //Пускай ID будет 2000
  L"Сортировка"
);
```

Привяжем меню к окну:

```c++
mainMenu->Register(*wnd);
```

Повторим операцию с контекстным меню:

```c++
listContext = new Menu(L"List context menu", true, 0);  //true говорит нам о том, что это всплывающее меню, а не постоянное

listContext->AddItems(
  {
    {L"Добавить", MF_STRING},
    {L"Изменить", MF_STRING},
    {L"Удалить", MF_STRING},
  },
  3000                           //Пусть ID будет 3000
);

//Это меню привязывать не нужно, потому что оно не постоянное (контекстное)
```

## Обработка сообщений

Опишем базовый случай выхода из приложения:

```c++
int MainCallback(CallbackArgs args)
{
  if(Closing(args)) //Если мы закрываем окно
    Quit();         //То выходим полностью из программы
  
  return 1;
}
```

Проверим, было ли вызвано контекстное меню у списка (щелчок правой кнопкой мыши по области списка):

```c++
if (list->IsContextMenu(args))
{
  //Do something
}
```

Если было вызвано, то отображаем контекстное меню и сохраняем ID выбранной опции:

```c++
auto val = listContext->Track(list->Get(), args); //Показываем меню в области list и сохраняем ID выбранной опции в val
```

Далее мы можем проверить это значение в if:

```c++
if (val == listContext->GetIDByMenuIndex(0, 0)) //Проверит, выбран ли первый элемент меню (так как в нашем меню есть только одно под-меню с несколькими 
{                                               //элементами, то первый 0 указывает на первое под меню, а второй 0 указывает на первый элемент под меню
  MessageBox(wnd->Get(), L"Option A", L"Notify", MB_OK);
}
if (val == listContext->GetIDByMenuIndex(0, 1)) //Проверка на второй элемент
{
  MessageBox(wnd->Get(), L"Option B", L"Notify", MB_OK);
}
if (val == listContext->GetIDByMenuIndex(0, 2)) //Проверка на третий элемент
{
  MessageBox(wnd->Get(), L"Option С", L"Notify", MB_OK);
}
```

Теперь за проверкой на контекстное меню, проверим был ли нажат пункт Выход основного меню:

```c++
if (mainMenu->IsClicked(args, 0, 3)) //Если был нажат четвертый пункт первого под-меню (третий пункт это разделительная полоса)
  Quit();                            //То выходим
```

## Готовый код

```c++
#pragma once
#include "libs.h"

wstring szMainClass = L"MainClass";
wstring szTitle = L"Laba 5";

Window* wnd;

ListBox* list;

Menu* mainMenu;
Menu* listContext;

int MainCallback(CallbackArgs);

int _main_(MainArgs args)
{
  wnd = new Window(szTitle, &szMainClass, args);

  wnd->CreateDefaultWindow(NULL, MainCallback);
  wnd->SetBackgroundColor(RGB(100, 100, 100));

  list = new ListBox(L"", *wnd, 5000, args.hInstance, NULL);
  list->Create(BORDER, { 10, 10 }, { 500, 500 });

  mainMenu = new Menu(L"Main", false, 500);

  mainMenu->AddSubMenu(
    {
      {L"Открыть", MF_STRING },
      {L"Сохранить", MF_STRING },
      {L"", MF_SEPARATOR },
      {L"Выход", MF_STRING }
    },
    1000,
    L"Файл"
  );
  mainMenu->AddSubMenu(
    {
      {L"По производителю 🠕", MF_STRING },
      {L"По производителю 🠗", MF_STRING },
      {L"По частоте 🠕", MF_STRING },
      {L"По частоте 🠗", MF_STRING }
    },
    2000,
    L"Сортировка"
  );

  mainMenu->Register(*wnd);

  listContext = new Menu(L"List context menu", true, 0);

  listContext->AddItems(
    {
      {L"Добавить", MF_STRING},
      {L"Изменить", MF_STRING},
      {L"Удалить", MF_STRING},
    },
    3000
  );

  return 0;
}

int MainCallback(CallbackArgs args)
{
  if (Closing(args))
    Quit();

  if (list->IsContextMenu(args))
  {
    auto val = listContext->Track(list->Get(), args);

    if (val == listContext->GetIDByMenuIndex(0, 0))
      MessageBox(wnd->Get(), L"Option B", L"Notify", MB_OK);

    if (val == listContext->GetIDByMenuIndex(0, 1))
      MessageBox(wnd->Get(), L"Option B", L"Notify", MB_OK);

    if (val == listContext->GetIDByMenuIndex(0, 2))
      MessageBox(wnd->Get(), L"Option C", L"Notify", MB_OK);

    return 0;
  }

  if (mainMenu->IsClicked(args, 0, 3))
    Quit();

  return 1;
}
```

[Наверх](#quick-start)