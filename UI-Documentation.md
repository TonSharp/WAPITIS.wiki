# Introduction
Компоненты UI призваны упростить создание и работу с элементами пользовательского интерфейса. **Примечание:** Просьбы по добавлению новый элементов или функционала для уже имеющихся оформлять в разделе [`Issues`](https://github.com/TonSharp/WAPITIS/issues) на GitHub.

Быстрый доступ:

- [UI](#UI)
- [ButtonBase](#ButtonBase)
- [Button](#Button)
- [CheckBox](#CheckBox)
- [CheckBox3](#CheckBox3)
- [RadioButton](#RadioButton)
- [Text](#Text)
- [ComboBox](#ComboBox)
- [ListBox](#ListBox)
- [Input](#Input)

Дополнительно:

- [Стили для элементов](#UI-Styles)

<hr>

# UI
Находится в файле `UI.hpp`. Это базовый класс для всех создаваемых элементов. Все зависимости указываются в файле `UILibs.hpp`.

## Constructor
В качестве аргументов принимает текст, дескриптор родительского окна и `hInstance` приложения.
```c++
UI(wstring text, HWND parent, HINSTANCE hInstance)
```

## Create
Виртуальный метод, который не содержит логики по умолчанию. Все классы-наследники обязаны его переопределить. В качестве аргументов принимает стиль, позицию и размер.
```c++
virtual void Create(DWORD style, Transform pos, Transform size)
```

## IsContextMenu
Проверяет клик ПКМ по элементу для вызова контекстного меню. В качестве аргументов принимает структуру CallbackArgs. Если щелчок был сделан, возвращает `true`, иначе - `false`. Для правильной работы вызывается только из функции обработки сообщений.
```c++
bool IsContextMenu(CallbackArgs args)
```

## AddVScroll
Добавляет возможность вертикальной прокрутки контента. В случае вертикального переполнения элемента появляется вертикальная полоса прокрутки (**Примечание:** Работает не со всеми элементами).
```c++
virtual void AddVScroll()
```

## AddHScroll
Аналог [`AddVScroll`](#AddVScroll) с горизонтальной прокруткой.
```c++
virtual void AddHScroll()
```

## SetText
Устанавливает отображаемый текст элемента.
```c++
virtual void SetText(wstring text)
```

## Get
Возвращает дескриптор элемента.
```c++
HWND Get();
```

## GetPointer
Возвращает указатель на дескриптор элемента.
```c++
HWND* GetPointer()
```

<hr>

# ButtonBase
Является наследником класса UI и служит родителем для всех основных типов кнопок (обычная кнопка, радиокнопка, чекбокс и т.д.).

## Constructor
Аналогично с [`UI`](#UI).

## Create
Аналогично с [`UI`](#UI).

## SetState
Метод изменения состояния кнопки (нажата или отжата). В качестве аргумента принимает `bool`. Принимает `true` для установки кнопки в состояние нажатия, иначе - `false`.
```c++
virtual void SetState(bool state)
```

## SetCheck
Метод для изменения состояния переключателя для чекбокса. В качестве аргумента принимает `bool`. Аналогично [`SetState`](#SetState).
```c++
virtual void SetCheck(bool check)
```

## IsChecked
Метод проверяет, выбран ли чекбокс или прочий схожий элемент. Возвращает `true`, иначе - `false`.
```c++
virtual bool IsChecked()
```

## IsClicked
Метод проверяет, была ли нажата кнопка. Возвращает `true`, если было осуществлено нажатие, иначе - `false`. В качестве аргумента принимает структуру `CallbackArgs`.
```c++
virtual bool IsClicked(CallbackArgs args)
```

<hr>

# Button
Стандартная кнопка. Методы идентичны [`ButtonBase`](#ButtonBase).

<hr>

# CheckBox
Поле с флажком. Методы идентичны [`ButtonBase`](#ButtonBase).

<hr>

# CheckBox3
Поле с флажком с тремя состояниями. Методы идентичны [`ButtonBase`](#ButtonBase).

<hr>

# RadioButton
Поле, в котором может быть выбран только один элемент из данных в группе. Методы идентичны [`ButtonBase`](#ButtonBase).

<hr>

# Text
Статичный элемент отображения текста. Методы идентичны [`UI`](#UI).

<hr>

# ComboBox
Выпадающий список.

## Constructor
Аналогично с [`UI`](#UI).

## Create
Аналогично с [`UI`](#UI).

## DisableNOScroll
Если на элементе присутствуют полосы прокрутки, то они не будут скрыты даже в случае, если контент не переполняет элемент.
```c++
void DisableNOScroll()
```

## AddItem
Метод добавляет указанную строку в конец списка.
```c++
void AddItem(wstring str)
```

## AddRange
Метод добавляет несколько строк в конец списка.
```c++
void AddRange(vector<wstring> data)
```

## RemoveItemByIndex
Метод удаляет элемент из списка по его индексу.
```c++
void RemoveItemByIndex(int index)
```

## RemoveSelectedItem
Метод удаляет выделенный элемент.
```c++
void RemoveSelectedItem()
```

## Clear
Метод полностью очищает список.
```c++
void Clear()
```

## GetCount
Метод возвращает количество элементов в списке.
```c++
int GetCount()
```

## GetSelectedIndex
Метод возвращает индекс выделенного элемента списка.
```c++
int GetSelectedIndex()
```

## GetStringByIndex
Метод возвращает строку по ее индексу в списке.
```c++
wstring GetStringByIndex(int index)
```

## GetSelectedText
Метод возвращает выбранную строку списка.
```c++
wstring GetSelectedText()
```

## SelectItem
Метод выделяет элемент по его индексу.
```c++
void SelectItem(int index)
```

## IsSelectChanged
Метод проверяет, был ли изменен выбор элемента. Возвращает `true`, если был выбран другой элемент, иначе - `false`.
```c++
bool IsSelectChanged(CallbackArgs args)
```

## IsDoubleClick
Метод проверяет, был ли сделан двойной щелчок мыши по элементу. Возвращает `true`, если элемент был нажат два раза, иначе - `false`.
```c++
bool IsDoubleClick(CallbackArgs args)
```

<hr>

# ListBox
Список, содержащий строки. Функционал повторяет [`ComboBox`](#ComboBox), за исключением следующих методов:

## RemoveSelectedItems
Метод удаляет все выделенные элементы списка.
```c++
void RemoveSelectedItems()
```

## SelectItems
Метод выбирает несколько элементов из списка (от начального индекса до конечного).
```c++
void SelectItems(int startIndex, int endIndex)
```

## GetSelectedCount
Метод возвращает количество выбранных элементов списка.
```c++
int GetSelectedCount()
```

<hr>

# Input
Поле для ввода текста. Конструктор аналогичен с [`UI`](#UI).

## LimitText
Метод устанавливает ограничение по длине текста.
```c++
void LimitText(int maxCount)
```

## MultiLine
Метод делает поле многострочным.
```c++
void MultiLine()
```

## (Left/Center/Right)Align
Метод устанавливает выравнивание текста по левому краю / центру / правому краю.
```c++
void LeftAlign()

void CenterAlign()

void RightAligin()
```

## Lowercase
Метод устанавливает стиль, при котором все буквы при вводе конвертируются в нижний регистр.
```c++
void Lowercase()
```

## Uppercase
Метод устанавливает стиль, при котором все буквы при вводе конвертируются в верхний регистр.
```c++
void Uppercase()
```

## Number
Метод устанавливает стиль, который позволяет вводить только цифры.
```c++
void Number()
```

## Password
Данный метод устанавливает стиль, который скрывает все символы и отображает вместо них значок звёздочки (`*`).
```c++
void Password()
```

## ReadOnly
Данный метод устанавливает стиль, при котором поле неактивно и ввод в него запрещен.
```c++
void ReadOnly()
```

## GetLine
Данный метод возвращает строку по ее индексу (**Примечание:** В однострочном поле индекс всегда равен 0).
```c++
wstring GetLine(int line)
```

## GetLinesCount
Данный метод возвращает число всех строк поля для ввода (при использовании многострочного поля).
```c++
int GetLinesCount()
```

## IsChanged
Данный метод определяет, были ли внесены изменения в поле ввода. Возвращает `true`, если пользователь написал или стёр символ, иначе - `false`.
```c++
bool IsChaged(CallbackArgs args)
```

<hr>

# UI Styles
_Этот раздел пока пуст._