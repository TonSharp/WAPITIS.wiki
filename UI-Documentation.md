# Introducing
UI элементы призваны упростить создание и работу с элементами пользовательского интерфейса. Просьбы по добавлению элементов или функционала для имеющихся оформлять в разделе `issues`.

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

# UI
Это базовый класс для всех создаваемых элементов, который содержит ряд функций

## Constructor
В качестве аргументов принимает текст, дескриптор родительского окна и `hInstance` приложения.
```c++
UI(wstring text, HWND parent, HINSTANCE hInstance)
```

## Create
Виртуальный метод, который не содержит логики по умолчанию, все классы наследники обязаны переопределить его. В качестве аргументов принимает стиль, позицию и размер.
```c++
virtual void Create(DWORD style, Transform pos, Transform size)
```

## IsContextMenu
Проверяет, был ли сделан ПКМ по элементу для вызова контекстного меню. В качестве аргументов принимает структуру CallbackArgs. Если щелчок был сделан, возвращает `true`, иначе `false`. Для правильной работы вызывается только из функции обработки сообщений.
```c++
bool IsContextMenu(CallbackArgs args)
```

## AddVScroll
Добавляет возможность вертикальной прокрутки контента. В случае вертикального переполнения элемента, появляется вертикальная полоса прокрутки (работает не со всеми элементами).
```c++
virtual void AddVScroll()
```

## AddHScroll
То же, что и [`AddVScroll`](#AddVScroll), только с горизонтальной прокруткой.
```c++
virtual void AddHScroll()
```

## SetText
Устанавливает переданный аргументом текст элемента.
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

# ButtonBase
Является наследником класса UI и служит родителем для всех основных типов кнопок (радиокнопок, чекбоксов, обычных кнопок и т.д.)

## Constructor
Аналогичен [`UI`](#UI)

## Create
Аналогичен [`UI`](#UI)

## Inherited
[`UI`](#UI)

## SetState
Метод для изменения состояния кнопки (нажата или отжата). В качестве аргумента принимает `bool`, `true` для установки в нажатое состояние, иначе `false`
```c++
virtual void SetState(bool state)
```

## SetCheck
Метод для изменения состояния переключателя (для чекбокса). В качестве аргумента принимает `bool` аналогично [`SetState`](#SetState)
```c++
virtual void SetCheck(bool check)
```
## IsChecked
Метод проверяет выбран ли чекбокс или прочий схожий элемент и возвращает `true`, иначе `false`.
```c++
virtual bool IsChecked()
```

## IsClicked
Метод для обработки нажатия кнопки в функции обработки сообщений. Возвращает `true`, если было осуществлено нажатие, иначе `false`. В качестве аргумента принимает структуру `CallbackArgs`.
```c++
virtual bool IsClicked(WPARAM wParam, UINT msg)
```

# Button
Стандартная кнопка, методы идентичны [`ButtonBase`](#ButtonBase).

# CheckBox
Поле с флажком, методы идентичны [`ButtonBase`](#ButtonBase).

# CheckBox3
Поле с флажком, имеющие 3 состояния. Методы идентичны [`ButtonBase`](#ButtonBase).

# RadioButton
Поле, в котором может быть выбран только один из данных элементов в группе. Методы идентичны [`ButtonBase`](#ButtonBase).

# Text
Статичный элемент, отображающий текст. методы идентичны [`UI`](#UI).

# ComboBox
Выпадающий список

## Constructor
Аналогичен [`UI`](#UI).

## Create
Аналогичен [`UI`](#UI).

## DisableNOScroll
Если на элементе присутствуют полосы прокрутки, то они не будут скрываться, даже в случае, если контент не переполняет элемент.
```c++
void DisableNOScroll()
```

## AddElement
Метод добавляет указанную строку в конец списка.
```c++
void AddElement(wstring str)
```

## AddRange
Метод добавляет вектор строк в конец списка.
```c++
void AddRange(vector<wstring> data)
```

## RemoveElementByIndex
Метод удаляет элемент из списка по его индексу.
```c++
void RemoveElementByIndex(int index)
```

## RemoveSelectedElement
Метод удаляет текущий выделенный элемент.
```c++
void RemoveSelectedElement()
```

## Clear
Метод полностью очищает список
```c++
void Clear()
```

## GetCount
Метод возвращает общее число элементов.
```c++
int GetCount()
```

## GetSelectedIndex
Метод возвращает индекс выделенной строки списка.
```c++
int GetSelectedIndex()
```

## GetStringByIndex
Метод возвращает строку по ее индексу в списке.
```c++
wstring GetStringByIndex(int index)
```

## GetSelectedText
Метод возвращает текущую выбранную строку списка.
```c++
wstring GetSelectedText()
```

## SelectItem
Метод устанавливает текущий выбранный элемент на элемент с индексом, указанным в аргументе функции.
```c++
void SelectItem(int index)
```

## IsSelectChanged
Метод проверяет, был ли изменен выбор элемента, и, если да, возвращает `true`, иначе `false`.
```c++
bool IsSelectChanged(CallbackArgs args)
```

## IsDoubleClick
Метод проверяет, был ли сделан двойной щелчок мыши по элементу, и, если был, возвращает `true`, иначе `false`.
```c++
bool IsDoubleClick(CallbackArgs args)
```

# ListBox
Список, содержащий строки. Повторяет функционал [`ComboBox`](#ComboBox).

## SelectItems
Если список является мультивыбираемым, то данный метод выбирает диапазон элементов от начального до полследнего.
```c++
void SelectItems(int startIndex, int endIndex)
```

# Input
Поле для ввода текста. Аналогично [`UI`](#UI).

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
Метод устанавливает выравнивание текста.
```c++
void LeftAlign()
void CenterAlign()
void RightAligin()
```

## Lowercase
Метод устанавливает стиль. Все вводимые символы будут в нижнем регистре.
```c++
void Lowercase()
```

## Uppercase
Метод устанавливает стиль. Все вводимые символы будут в верхнем регистре.
```c++
void Uppercase()
```

## Number
Метод устанавливает стиль. Позволяет вводить только цифры.
```c++
void Number()
```

## Password
Данный метод устанавливает стиль. Все вводимые символы будут скрыты за `*`.
```c++
void Password()
```

## ReadOnly
Данный метод устанавливает стиль. Ввод в поле запрещен.
```c++
void ReadOnly()
```

## GetLine
Данный метод возвращает строку по ее номеру.
```c++
wstring GetLine(int line)
```

## GetLinesCount
Данный метод возвращает число всех строк поля для ввода.
```c++
int GetLinesCount()
```

## IsChanged
Данный метод определяет, были ли внесены изменения в поле, и, если да, возвращает `true`, иначе `false`.
```c++
bool IsChaged(CallbackArgs args)
```

# UI Styles
_Этот раздел пока пуст(_