# Autoclicker3 - C++ Windows Forms приложение

## Описание
Простое Windows Forms приложение на C++ с кнопкой.

## Структура проекта
- `Autoclicker3.cpp` - основной файл с кодом приложения
- `Autoclicker3.h` - заголовочный файл
- `resource.h` - определения ID ресурсов
- `Autoclicker3.rc` - файл ресурсов
- `framework.h` - системные заголовки
- `targetver.h` - версии Windows
- `Autoclicker3.vcxproj` - файл проекта Visual Studio
- `Autoclicker3.sln` - файл решения

## Как добавить кнопку

### 1. Определить ID кнопки в resource.h
```cpp
#define IDC_MYBUTTON 1001
```

### 2. Создать кнопку в InitInstance()
```cpp
hButton = CreateWindowW(
    L"BUTTON",                    // Класс кнопки
    L"Нажми меня!",              // Текст кнопки
    WS_TABSTOP | WS_VISIBLE | WS_CHILD | BS_DEFPUSHBUTTON,  // Стили
    150, 100,                    // Позиция (x, y)
    100, 30,                     // Размер (ширина, высота)
    hWnd,                        // Родительское окно
    (HMENU)IDC_MYBUTTON,         // ID элемента управления
    hInstance,                   // Handle экземпляра
    nullptr                      // Дополнительные данные
);
```

### 3. Добавить обработчик в WndProc()
```cpp
case IDC_MYBUTTON:
    // Обработка нажатия кнопки
    MessageBoxW(hWnd, L"Кнопка была нажата!", L"Сообщение", MB_OK | MB_ICONINFORMATION);
    break;
```

## Сборка
Откройте `Autoclicker3.sln` в Visual Studio и соберите проект.

## Функциональность
- Главное окно с кнопкой "Нажми меня!"
- При нажатии кнопки показывается сообщение
- Меню "Файл" и "Справка"
- Диалог "О программе"