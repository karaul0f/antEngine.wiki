**Требования:**
1. Все публичные методы, поля, перечисления, а также классы должны иметь комментарий, допускается оставлять один комментарий для Set/Get методов. Также допускается опускать комментарии для override методов. Пример:
```cpp
#pragma once
#include "IWindow.h"

// Класс, предоставляющий функционал работы с окном
class Window: public IWindow
{
    bool m_isActive;
    int  m_width;
    int  m_height;

public:
    void OnFrame() override;

    // Активно ли окно?
    bool IsActive();

    // Установить/получить размеры окна
    void SetSize(int width, int height);
    size GetSize();
}
```
2. Название private и protected переменных класса должно начинаться с приставки "m_" и далее название переменной в camelCase стиле. Например, `m_myTestVariable`.
3. Название public полей, методов, перечислений класса именовать в PascalCase стиле. Например, `MyTestVariable`. 
4. Название переменных в методах писать в camelCase стиле. Например, `myTestVariable`.
5. Методы в классе отделять комментарием на отдельной строке:  
`//-----------------------------------------------------------------`

6. Названия интерфейсов начинать с приставки "I", использовать PascalCase стиль. Например, `IComponent`.
7. Отступы для названий переменных должны быть одинаковыми для всех переменных этого блока, иначе надо перенести переменную в отдельный блок.
```cpp
class Window: public IWindow
{
    // Правильно. Отступ выравнен на одном расстоянии.
    bool m_isActive;
    int  m_width;
    int  m_height;

    // Неправильно. Отступы на разном расстоянии.
    std::string m_name
    int m_number;
    int m_width;
    int m_height;

    // Правильно. Вынесли m_name в отдельный блок.
    std::string m_name

    int m_number;
    int m_width;
    int m_height;
}
```
8. Использовать константы вместо магических чисел. Константы пишутся заглавными буквами в SNAKE_CASE стиле. Обычно, константы выносят в безымянный namespace. Пример:
```cpp
#pragma once
#include "IWindow.h"

namespace
{
    const int DEFAULT_WINDOW_WIDTH = 640;
    const int DEFAULT_WINDOW_HEIGHT = 480;
}

// Класс, предоставляющий функционал работы с окном
class Window: public IWindow
{
    int  m_width;
    int  m_height;

public:
    Window()
    {
        m_width = DEFAULT_WINDOW_WIDTH;
        m_height = DEFAULT_WINDOW_HEIGHT;
    }
}
```

**Рекомендации:**
1. Не более одной пустой строчки между кодом.