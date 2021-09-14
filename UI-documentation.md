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
В качестве аргументов принимает текст, дескриптор родительского окна, уникальный идентификатор id, `hInstance` приложения и параметр `LPVOID` (**Примечание:** Уникальным идентификатором должно быть число, не меньшее 1000, и быть уникальным для каждого созданного вами объекта)
```c++
UI(wstring text, HWND parent, int id, HINSTANCE hInstance, LPVOID lParam)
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

## GetSelectedString
Метод возвращает текущую выбранную строку списка.
```c++
wstring GetSelectedString()
```

## SelectElement
Метод устанавливает текущий выбранный элемент на элемент с индексом, указанным в аргументе функции.
```c++
void SelectElement(int index)
```

# ListBox
Список, содержащий строки.

## Constructor
Аналогичен [`UI`](#UI)

## Create
Аналогичен [`UI`](#UI)

## AddElement
Метод добавляет указанную строку в конце списка.
```c++
void AddElement(wstring str)
```

## RemoveElementByIndex
Метод удаляет элемент из списка с индексом, указанным в аргументе функции
```с++
void RemoveElementByIndex(int index)
```

## RemoveSelectedElement
Метод удаляет текущий выбранный элемент списка.
```c++
void RemoveSelectedElement()
```

## GetSeleectedIndex
Метод возвращает индекс текущего выбранного элемента списка.
```c++
int GetSelectedIndex()
```

## IsLeftDoubleClick
Метод осуществляет проверку на двойной щелчок мыши по элементу списка, и, если такой был произведен, возвращает `true`, иначе `false`. Метод вызывается из функции обработки сообщений.
```c++
bool IsLeftDoubleClick(CallbackArgs args)
```

# Input
Поле для ввода текста. Аналогично [`UI`](#UI).

# UI Styles
_Этот раздел пока пуст(_