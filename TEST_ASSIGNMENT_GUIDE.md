# Пошаговое руководство: Тестовое задание для Blueprint программиста

## Обзор

Это руководство описывает, как создать упрощенную фронтенд-часть для тестирования Blueprint-реализации в Unreal Engine через Pixel Streaming.

---

## Часть 1: Фронтенд (Vue.js) — отправка команд в UE

### Шаг 1.1: Базовая структура проекта

Создайте простой Vue.js проект с Pixel Streaming библиотекой:

```bash
npm create vite@latest pixel-streaming-test -- --template vue
cd pixel-streaming-test
npm install @epicgames-ps/lib-pixelstreamingfrontend-ue5.5
```

### Шаг 1.2: Компонент подключения к Pixel Streaming

Создайте компонент `PixelStreamingTest.vue`:

```vue
<template>
  <div class="container">
    <!-- Панель подключения -->
    <div v-if="!isConnected" class="connection-panel">
      <h2>Pixel Streaming Test</h2>
      <input v-model="signallingUrl" placeholder="ws://localhost:80" />
      <button @click="connect" :disabled="isConnecting">
        {{ isConnecting ? "Подключение..." : "Подключиться" }}
      </button>
      <div v-if="errorMessage" class="error">{{ errorMessage }}</div>
    </div>

    <!-- Видео стрим -->
    <div v-if="isConnected" class="video-container" ref="videoContainer"></div>

    <!-- Панель управления командами -->
    <div v-if="isConnected" class="control-panel">
      <h3>Команды</h3>
      
      <!-- SetMode команда -->
      <div class="command-group">
        <label>SetMode:</label>
        <select v-model="selectedMode">
          <option value="Night">Night</option>
          <option value="Day">Day</option>
          <option value="Evening">Evening</option>
        </select>
        <button @click="sendSetMode">Отправить SetMode</button>
      </div>

      <!-- Toggle команда -->
      <div class="command-group">
        <label>Toggle Target:</label>
        <input v-model="toggleTarget" placeholder="Light_A" />
        <button @click="sendToggle">Отправить Toggle</button>
      </div>

      <!-- Лог ответов -->
      <div class="response-log">
        <h4>Ответы от UE:</h4>
        <div v-for="(msg, idx) in receivedMessages" :key="idx" class="log-entry">
          <span class="time">{{ msg.time }}</span>
          <pre>{{ msg.data }}</pre>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onBeforeUnmount } from 'vue';
import { PixelStreaming, Config } from '@epicgames-ps/lib-pixelstreamingfrontend-ue5.5';

const videoContainer = ref(null);
const signallingUrl = ref('ws://localhost:80');
const isConnected = ref(false);
const isConnecting = ref(false);
const errorMessage = ref('');
const receivedMessages = ref([]);
const selectedMode = ref('Night');
const toggleTarget = ref('Light_A');

let pixelStreaming = null;

const connect = async () => {
  try {
    isConnecting.value = true;
    errorMessage.value = '';

    const config = new Config({
      initialSettings: {
        ss: signallingUrl.value,
        AutoPlayVideo: true,
        AutoConnect: true,
      },
    });

    pixelStreaming = new PixelStreaming(config, {
      videoElementParent: videoContainer.value,
    });

    pixelStreaming.addEventListener('webRtcConnected', () => {
      isConnected.value = true;
      isConnecting.value = false;
    });

    pixelStreaming.addEventListener('webRtcDisconnected', () => {
      isConnected.value = false;
      isConnecting.value = false;
    });

    // ВАЖНО: Получение ответов от UE
    pixelStreaming.addEventListener('dataChannelMessage', (data) => {
      const time = new Date().toLocaleTimeString();
      const messageData = typeof data === 'string' ? data : JSON.stringify(data, null, 2);
      
      receivedMessages.value.unshift({
        time,
        data: messageData,
      });

      // Ограничиваем количество сообщений
      if (receivedMessages.value.length > 20) {
        receivedMessages.value.pop();
      }
    });

    pixelStreaming.connect();
  } catch (error) {
    errorMessage.value = `Ошибка: ${error.message}`;
    isConnecting.value = false;
  }
};

// Отправка команды SetMode
const sendSetMode = () => {
  if (pixelStreaming) {
    const command = {
      cmd: 'SetMode',
      value: selectedMode.value,
    };
    
    console.log('Отправка команды:', command);
    pixelStreaming.emitUIInteraction(command);
  }
};

// Отправка команды Toggle
const sendToggle = () => {
  if (pixelStreaming && toggleTarget.value) {
    const command = {
      cmd: 'Toggle',
      target: toggleTarget.value,
    };
    
    console.log('Отправка команды:', command);
    pixelStreaming.emitUIInteraction(command);
  }
};

onBeforeUnmount(() => {
  if (pixelStreaming) {
    pixelStreaming.disconnect();
  }
});
</script>

<style scoped>
.container {
  width: 100vw;
  height: 100vh;
  position: relative;
}

.connection-panel {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: #2a2a2a;
  padding: 2rem;
  border-radius: 8px;
  z-index: 100;
}

.video-container {
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
}

.control-panel {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.8);
  padding: 1rem;
  border-radius: 8px;
  color: white;
  z-index: 10;
  min-width: 300px;
}

.command-group {
  margin-bottom: 1rem;
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.command-group label {
  min-width: 100px;
}

.command-group input,
.command-group select {
  flex: 1;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #444;
  background: #1a1a1a;
  color: white;
}

.command-group button {
  padding: 0.5rem 1rem;
  background: #646cff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.response-log {
  margin-top: 1rem;
  max-height: 300px;
  overflow-y: auto;
}

.log-entry {
  background: #1a1a1a;
  padding: 0.5rem;
  margin-bottom: 0.5rem;
  border-radius: 4px;
  font-size: 0.8rem;
}

.log-entry .time {
  color: #888;
  font-size: 0.7rem;
}

.log-entry pre {
  margin: 0.5rem 0 0 0;
  color: #0f0;
}
</style>
```

### Шаг 1.3: Формат команд

**Важно:** Команды отправляются в формате JSON через `pixelStreaming.emitUIInteraction()`:

```javascript
// Команда SetMode
{
  "cmd": "SetMode",
  "value": "Night"
}

// Команда Toggle
{
  "cmd": "Toggle",
  "target": "Light_A"
}
```

---

## Часть 2: Blueprint в Unreal Engine — получение и обработка команд

### Шаг 2.1: Создание актора BP_DisplayController

1. Создайте Blueprint Actor класс `BP_DisplayController`
2. Добавьте его на уровень

### Шаг 2.2: Получение сообщений из Pixel Streaming

В Blueprint используйте событие **Pixel Streaming → On UI Interaction**:

**Blueprint структура:**

```
Event BeginPlay
  ↓
[Настройка Pixel Streaming компонента]
  ↓
[Подписка на событие On UI Interaction]
```

**Узлы Blueprint:**

1. **Получение Pixel Streaming компонента:**
   - `Get Game Instance` → `Cast to Pixel Streaming Game Instance` → `Get Pixel Streaming Component`

2. **Подписка на событие:**
   - `Pixel Streaming Component` → `On UI Interaction` (Custom Event)
   - Это событие срабатывает при получении данных от браузера

### Шаг 2.3: Парсинг JSON

**Вариант 1: Использование встроенных узлов JSON**

```
On UI Interaction (String Message)
  ↓
[Parse JSON String] → JSON Object
  ↓
[Get String Field] → cmd (String)
  ↓
[Switch on String] → cmd
```

**Узлы:**
- `Parse JSON String` (из `Message`)
- `Get String Field` с ключом `"cmd"`
- `Get String Field` с ключом `"value"` или `"target"`

**Вариант 2: Использование C++ функции (если нужна более сложная логика)**

Создайте C++ функцию для парсинга:

```cpp
// В .h файле
UFUNCTION(BlueprintCallable, Category = "Pixel Streaming")
static bool ParseCommand(const FString& JsonString, FString& OutCmd, FString& OutValue, FString& OutTarget);

// В .cpp файле
bool UDisplayControllerHelper::ParseCommand(const FString& JsonString, FString& OutCmd, FString& OutValue, FString& OutTarget)
{
    TSharedPtr<FJsonObject> JsonObject;
    TSharedRef<TJsonReader<>> Reader = TJsonReaderFactory<>::Create(JsonString);
    
    if (!FJsonSerializer::Deserialize(Reader, JsonObject) || !JsonObject.IsValid())
    {
        return false;
    }
    
    JsonObject->TryGetStringField(TEXT("cmd"), OutCmd);
    JsonObject->TryGetStringField(TEXT("value"), OutValue);
    JsonObject->TryGetStringField(TEXT("target"), OutTarget);
    
    return true;
}
```

### Шаг 2.4: Роутинг команд

**Blueprint структура:**

```
[Switch on String] → cmd
  ├─ "SetMode" → [Обработка SetMode]
  ├─ "Toggle" → [Обработка Toggle]
  └─ Default → [Ошибка: UnknownCommand]
```

**Пример реализации:**

```
On UI Interaction (String Message)
  ↓
Parse JSON String
  ↓
Get String Field "cmd" → cmd
  ↓
Switch on String (cmd)
  ├─ Case "SetMode":
  │    ↓
  │    Get String Field "value" → modeValue
  │    ↓
  │    [Вызов функции SetMode(modeValue)]
  │
  ├─ Case "Toggle":
  │    ↓
  │    Get String Field "target" → targetName
  │    ↓
  │    [Вызов функции Toggle(targetName)]
  │
  └─ Default:
       ↓
       [Отправка ошибки: UnknownCommand]
```

### Шаг 2.5: Выполнение действий

**Для SetMode:**

```
Function: SetMode (String Mode)
  ↓
Switch on String (Mode)
  ├─ "Night" → [Установка ночного режима]
  ├─ "Day" → [Установка дневного режима]
  └─ "Evening" → [Установка вечернего режима]
```

**Для Toggle:**

```
Function: Toggle (String TargetName)
  ↓
[Поиск объекта по имени/тегу] → Actor
  ↓
[Проверка: Actor найден?]
  ├─ Да → [Вызов Toggle на объекте]
  └─ Нет → [Ошибка: TargetNotFound]
```

---

## Часть 3: Отправка ответов обратно в браузер

### Шаг 3.1: Формирование ответа

**Успешный ответ:**

```json
{
  "ok": true,
  "cmd": "SetMode",
  "mode": "Night"
}
```

**Ответ с ошибкой:**

```json
{
  "ok": false,
  "error": "UnknownCommand",
  "cmd": "Foo"
}
```

### Шаг 3.2: Отправка через Pixel Streaming

**Blueprint узлы:**

```
[Создание JSON объекта]
  ↓
[Добавление полей: ok, cmd, mode/error]
  ↓
[Сериализация в строку]
  ↓
Pixel Streaming Component → Send Response (String)
```

**Пример функции SendResponse:**

```
Function: SendResponse (Bool bSuccess, String Command, String Result, String Error)
  ↓
[Создать JSON объект]
  ↓
Set Bool Field "ok" = bSuccess
Set String Field "cmd" = Command
  ↓
Branch: bSuccess?
  ├─ True → Set String Field "mode" = Result (или "target", "value")
  └─ False → Set String Field "error" = Error
  ↓
[Сериализовать JSON в строку]
  ↓
Pixel Streaming Component → Send Response
```

### Шаг 3.3: Обработка ошибок

**Типы ошибок:**

1. **UnknownCommand** — неизвестная команда
2. **InvalidValue** — неверное значение (например, несуществующий режим)
3. **TargetNotFound** — объект с указанным target не найден
4. **MissingField** — отсутствует обязательное поле (cmd, value, target)

**Пример обработки:**

```
On UI Interaction
  ↓
[Проверка: Message пустая?]
  ├─ Да → SendResponse(false, "", "", "EmptyMessage")
  └─ Нет → [Парсинг JSON]
       ↓
       [Проверка: JSON валидный?]
       ├─ Нет → SendResponse(false, "", "", "InvalidJSON")
       └─ Да → [Получение cmd]
            ↓
            [Проверка: cmd существует?]
            ├─ Нет → SendResponse(false, "", "", "MissingField")
            └─ Да → [Роутинг команд]
```

---

## Часть 4: Blueprint Interface для Toggle

### Шаг 4.1: Создание Blueprint Interface

1. Создайте **Blueprint Interface** `BPI_Toggleable`
2. Добавьте функцию:
   - `Toggle()` — переключение состояния
   - `GetState()` → `Bool` — получение текущего состояния

### Шаг 4.2: Реализация интерфейса

**Для каждого переключаемого объекта:**

1. Добавьте `BPI_Toggleable` в список Interfaces
2. Реализуйте функции:
   - `Toggle()` — переключает видимость/состояние
   - `GetState()` — возвращает текущее состояние (true/false)

### Шаг 4.3: Регистрация объектов

**Вариант 1: По тегам (рекомендуется)**

В `BP_DisplayController` на `BeginPlay`:

```
BeginPlay
  ↓
Get All Actors with Tag "Toggleable"
  ↓
[Сохранить в массив ToggleableObjects]
```

**Вариант 2: По интерфейсу**

```
BeginPlay
  ↓
Get All Actors with Interface (BPI_Toggleable)
  ↓
[Сохранить в массив ToggleableObjects]
```

**Вариант 3: По имени (менее надежно)**

```
BeginPlay
  ↓
[Вручную добавить ссылки на объекты в массив]
```

### Шаг 4.4: Поиск объекта по target

**Функция FindToggleableObject:**

```
Function: FindToggleableObject (String TargetName) → Actor
  ↓
[Перебор массива ToggleableObjects]
  ↓
For Each Loop
  ↓
[Сравнение: Actor.GetName() == TargetName?]
  ├─ Да → Return Actor
  └─ Нет → Continue
  ↓
[Если не найден] → Return None
```

**Альтернатива: Использование Map**

```
BeginPlay
  ↓
[Создать Map<String, Actor>]
  ↓
For Each ToggleableObject
  ↓
[Map.Add(Actor.GetName(), Actor)]
```

### Шаг 4.5: Безопасный вызов интерфейса

**Функция Toggle:**

```
Function: Toggle (String TargetName) → Bool (успех)
  ↓
FindToggleableObject(TargetName) → TargetActor
  ↓
Branch: TargetActor != None?
  ├─ False → SendResponse(false, "Toggle", "", "TargetNotFound")
  │           Return false
  └─ True → [Проверка: Does Implement Interface?]
       ↓
       Branch: Does Implement Interface (BPI_Toggleable)?
       ├─ False → SendResponse(false, "Toggle", "", "NotToggleable")
       │           Return false
       └─ True → [Вызов Toggle через интерфейс]
            ↓
            Call Function on Interface (BPI_Toggleable::Toggle)
            ↓
            [Получить состояние]
            Call Function on Interface (BPI_Toggleable::GetState) → CurrentState
            ↓
            SendResponse(true, "Toggle", TargetName, "")
            [Дополнительно: отправить состояние]
            SendResponse(true, "Toggle", TargetName, CurrentState ? "On" : "Off")
            ↓
            Return true
```

---

## Часть 5: Структура Blueprint файлов

### Рекомендуемая структура:

```
BP_DisplayController (Actor)
├─ Variables:
│  ├─ ToggleableObjects (Array of Actor)
│  └─ ToggleableMap (Map<String, Actor>) [опционально]
│
├─ Functions:
│  ├─ InitializeToggleableObjects
│  ├─ ParseCommand (String Message) → Bool, String, String, String
│  ├─ RouteCommand (String Cmd, String Value, String Target)
│  ├─ SetMode (String Mode)
│  ├─ Toggle (String TargetName)
│  ├─ FindToggleableObject (String TargetName) → Actor
│  └─ SendResponse (Bool Success, String Cmd, String Result, String Error)
│
└─ Events:
   ├─ BeginPlay
   └─ On UI Interaction (String Message)
```

---

## Часть 6: Чеклист для проверки реализации

### Фронтенд:
- [ ] Подключение к Pixel Streaming работает
- [ ] Команды SetMode отправляются в формате `{"cmd":"SetMode","value":"Night"}`
- [ ] Команды Toggle отправляются в формате `{"cmd":"Toggle","target":"Light_A"}`
- [ ] Ответы от UE отображаются в логе

### Blueprint - Часть 1:
- [ ] BP_DisplayController получает сообщения через On UI Interaction
- [ ] JSON парсится корректно
- [ ] Роутинг по cmd работает (SetMode, Toggle)
- [ ] SetMode меняет режим (Night/Day/Evening)
- [ ] Toggle переключает объекты

### Blueprint - Часть 2:
- [ ] Успешные ответы отправляются: `{"ok":true,"cmd":"SetMode","mode":"Night"}`
- [ ] Ошибки отправляются: `{"ok":false,"error":"UnknownCommand","cmd":"Foo"}`
- [ ] Обрабатываются ошибки: UnknownCommand, TargetNotFound, MissingField

### Blueprint - Часть 3:
- [ ] Создан Blueprint Interface BPI_Toggleable
- [ ] Объекты реализуют интерфейс
- [ ] Объекты регистрируются (по тегу/интерфейсу/имени)
- [ ] Поиск объекта по target работает
- [ ] Проверка Does Implement Interface выполняется
- [ ] Toggle возвращает текущее состояние в ответе

---

## Примеры тестовых команд

### Успешные команды:

```json
{"cmd":"SetMode","value":"Night"}
{"cmd":"SetMode","value":"Day"}
{"cmd":"Toggle","target":"Light_A"}
{"cmd":"Toggle","target":"Light_B"}
```

### Команды с ошибками:

```json
{"cmd":"Foo"}                    // UnknownCommand
{"cmd":"SetMode"}                 // MissingField (value)
{"cmd":"Toggle"}                  // MissingField (target)
{"cmd":"Toggle","target":"NonExistent"}  // TargetNotFound
{"cmd":"SetMode","value":"Invalid"}      // InvalidValue
```

---

## Дополнительные рекомендации

1. **Логирование:** Добавьте Print String узлы для отладки в Blueprint
2. **Валидация:** Проверяйте все входные данные перед обработкой
3. **Расширяемость:** Используйте Switch on String для легкого добавления новых команд
4. **Производительность:** Используйте Map для быстрого поиска объектов вместо перебора массива
5. **Безопасность:** Всегда проверяйте Does Implement Interface перед вызовом

---

## Заключение

Это руководство описывает минимальную реализацию для тестового задания. Кандидат должен показать:

1. Понимание работы Pixel Streaming datachannel
2. Умение парсить JSON в Blueprint
3. Организацию кода через функции и роутинг
4. Использование Blueprint Interface для полиморфизма
5. Обработку ошибок и отправку ответов

Упрощенная фронтенд-часть позволяет быстро проверить работу Blueprint реализации без необходимости в сложном UI.
