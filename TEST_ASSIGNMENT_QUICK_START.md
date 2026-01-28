# Быстрый старт: Тестовое задание для Blueprint программиста

## Что нужно сделать

Создать упрощенную фронтенд-часть для проверки Blueprint реализации в Unreal Engine.

---

## Шаг 1: Создание проекта

```bash
# Создать новый Vue проект
npm create vite@latest pixel-streaming-test -- --template vue
cd pixel-streaming-test

# Установить Pixel Streaming библиотеку
npm install @epicgames-ps/lib-pixelstreamingfrontend-ue5.5
```

---

## Шаг 2: Использование готового компонента

1. Скопируйте файл `TEST_ASSIGNMENT_FRONTEND_EXAMPLE.vue` в папку `src/components/`
2. Используйте его в `App.vue`:

```vue
<script setup>
import PixelStreamingTest from './components/TEST_ASSIGNMENT_FRONTEND_EXAMPLE.vue';
</script>

<template>
  <PixelStreamingTest />
</template>
```

---

## Шаг 3: Запуск

```bash
npm run dev
```

---

## Шаг 4: Что проверить

### Отправка команд:

1. **SetMode:**
   - Выберите режим (Night/Day/Evening)
   - Нажмите "Отправить"
   - Должна отправиться команда: `{"cmd":"SetMode","value":"Night"}`

2. **Toggle:**
   - Введите имя объекта (например, "Light_A")
   - Нажмите "Отправить"
   - Должна отправиться команда: `{"cmd":"Toggle","target":"Light_A"}`

### Получение ответов:

- В панели "Ответы от UE" должны появляться сообщения от Unreal Engine
- Успешные ответы: `{"ok":true,"cmd":"SetMode","mode":"Night"}`
- Ошибки: `{"ok":false,"error":"UnknownCommand","cmd":"Foo"}`

---

## Формат команд для Blueprint

### Команды, которые должен обработать Blueprint:

```json
// Установка режима
{"cmd":"SetMode","value":"Night"}

// Переключение объекта
{"cmd":"Toggle","target":"Light_A"}
```

### Ответы, которые должен отправить Blueprint:

```json
// Успех
{"ok":true,"cmd":"SetMode","mode":"Night"}

// Ошибка
{"ok":false,"error":"UnknownCommand","cmd":"Foo"}
```

---

## Полное руководство

Смотрите `TEST_ASSIGNMENT_GUIDE.md` для детального описания:
- Как реализовать Blueprint часть
- Как парсить JSON
- Как использовать Blueprint Interface
- Как обрабатывать ошибки

---

## Что должен показать кандидат

1. ✅ Получение команд через Pixel Streaming datachannel
2. ✅ Парсинг JSON в Blueprint
3. ✅ Роутинг команд (SetMode, Toggle)
4. ✅ Отправка ответов обратно в браузер
5. ✅ Обработка ошибок
6. ✅ Использование Blueprint Interface для Toggle
7. ✅ Регистрация объектов (по тегу/интерфейсу)

---

## Полезные ссылки

- [Epic Games Pixel Streaming Docs](https://docs.unrealengine.com/5.0/en-US/pixel-streaming-in-unreal-engine/)
- [Blueprint JSON Parsing](https://docs.unrealengine.com/5.0/en-US/json-in-unreal-engine/)
