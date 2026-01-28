# Pixel Streaming Test Interface

Фронтенд-приложение для тестирования Blueprint реализации в Unreal Engine через Pixel Streaming.

## Описание

Этот проект представляет собой упрощенную веб-интерфейс для проверки тестового задания на вакансию Blueprint программиста Unreal Engine с Pixel Streaming.

Приложение позволяет:
- Подключаться к Pixel Streaming серверу Unreal Engine
- Отправлять команды `SetMode` и `Toggle` в Blueprint
- Получать и отображать ответы от Unreal Engine

## Требования

- Node.js 18+ (рекомендуется 20+)
- npm или yarn
- Запущенный Unreal Engine проект с настроенным Pixel Streaming

## Установка

1. Установите зависимости:
```bash
npm install
```

## Запуск

Запустите dev-сервер:
```bash
npm run dev
```

Приложение откроется по адресу `http://localhost:5173` (или другой порт, если 5173 занят).

## Использование

### Подключение к Pixel Streaming

1. Введите URL signalling сервера (по умолчанию: `ws://localhost:80`)
2. Нажмите "Подключиться"
3. После успешного подключения появится видео-стрим из Unreal Engine

### Отправка команд

#### SetMode
- Выберите режим из списка: `Night`, `Day`, или `Evening`
- Нажмите "Отправить"
- Команда будет отправлена в формате: `{"cmd":"SetMode","value":"Night"}`

#### Toggle
- Введите имя объекта (например, `Light_A`)
- Нажмите "Отправить"
- Команда будет отправлена в формате: `{"cmd":"Toggle","target":"Light_A"}`

### Просмотр ответов

Все ответы от Unreal Engine отображаются в панели "Ответы от UE":
- Успешные ответы отображаются зеленым цветом
- Ошибки отображаются красным цветом
- Можно очистить лог кнопкой "Очистить"

## Формат команд

### Команды, отправляемые в UE:

```json
// Установка режима
{"cmd":"SetMode","value":"Night"}

// Переключение объекта
{"cmd":"Toggle","target":"Light_A"}
```

### Ответы от UE:

```json
// Успешный ответ
{"ok":true,"cmd":"SetMode","mode":"Night"}

// Ответ с ошибкой
{"ok":false,"error":"UnknownCommand","cmd":"Foo"}
```

## Структура проекта

```
pixel-streaming-test/
├── src/
│   ├── components/
│   │   └── PixelStreamingTest.vue  # Основной компонент
│   ├── App.vue                      # Главный компонент приложения
│   ├── main.js                      # Точка входа
│   └── style.css                    # Глобальные стили
├── package.json
└── README.md
```

## Технологии

- **Vue.js 3** - фреймворк для UI
- **Vite** - сборщик и dev-сервер
- **@epicgames-ps/lib-pixelstreamingfrontend-ue5.5** - библиотека Pixel Streaming от Epic Games

## Сборка для production

```bash
npm run build
```

Собранные файлы будут в папке `dist/`.

## Дополнительная информация

Для подробного описания Blueprint реализации см. файлы:
- `TEST_ASSIGNMENT_GUIDE.md` - полное руководство по реализации
- `TEST_ASSIGNMENT_QUICK_START.md` - быстрый старт

## Поддержка

При возникновении проблем:
1. Убедитесь, что Pixel Streaming сервер запущен в Unreal Engine
2. Проверьте URL signalling сервера
3. Откройте консоль браузера (F12) для просмотра логов
