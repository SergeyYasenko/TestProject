<template>
  <div class="test-container">
    <!-- Панель подключения -->
    <div v-if="!isConnected" class="connection-panel">
      <h2>Pixel Streaming Test Interface</h2>
      <div class="input-group">
        <label>Signalling Server URL:</label>
        <input
          v-model="signallingUrl"
          type="text"
          placeholder="ws://localhost:80"
          :disabled="isConnecting"
        />
      </div>
      <button @click="connect" :disabled="isConnecting" class="connect-btn">
        {{ isConnecting ? "Подключение..." : "Подключиться" }}
      </button>
      <div v-if="errorMessage" class="error-message">
        {{ errorMessage }}
      </div>
    </div>

    <!-- Видео контейнер -->
    <div v-show="isConnected || isConnecting" class="video-wrapper">
      <div ref="videoContainer" class="video-container"></div>

      <!-- Панель управления -->
      <div class="control-panel">
        <h3>Тестовые команды</h3>

        <!-- SetMode команда -->
        <div class="command-section">
          <h4>SetMode</h4>
          <div class="command-controls">
            <select v-model="selectedMode" class="command-input">
              <option value="Night">Night</option>
              <option value="Day">Day</option>
              <option value="Evening">Evening</option>
            </select>
            <button @click="sendSetMode" class="command-btn">
              Отправить
            </button>
          </div>
        </div>

        <!-- Toggle команда -->
        <div class="command-section">
          <h4>Toggle</h4>
          <div class="command-controls">
            <input
              v-model="toggleTarget"
              type="text"
              placeholder="Light_A"
              class="command-input"
            />
            <button @click="sendToggle" class="command-btn">
              Отправить
            </button>
          </div>
        </div>

        <!-- Лог ответов -->
        <div class="response-log">
          <div class="log-header">
            <h4>Ответы от UE</h4>
            <button @click="clearLog" class="clear-btn">Очистить</button>
          </div>
          <div class="log-content">
            <div
              v-for="(msg, idx) in receivedMessages"
              :key="idx"
              class="log-entry"
              :class="{ error: msg.isError }"
            >
              <span class="log-time">{{ msg.time }}</span>
              <pre class="log-data">{{ msg.data }}</pre>
            </div>
            <div v-if="receivedMessages.length === 0" class="log-empty">
              Нет сообщений
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onBeforeUnmount, nextTick } from 'vue';
import {
  PixelStreaming,
  Config,
} from '@epicgames-ps/lib-pixelstreamingfrontend-ue5.5';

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
  if (!signallingUrl.value) {
    errorMessage.value = 'Пожалуйста, введите URL сервера';
    return;
  }

  try {
    isConnecting.value = true;
    errorMessage.value = '';

    // Ждем, пока Vue отрендерит DOM элемент
    await nextTick();

    // Проверяем, что контейнер существует
    if (!videoContainer.value) {
      errorMessage.value = 'Ошибка: контейнер видео не найден';
      isConnecting.value = false;
      return;
    }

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
      console.log('✅ Подключено к Pixel Streaming');
    });

    pixelStreaming.addEventListener('webRtcDisconnected', () => {
      isConnected.value = false;
      isConnecting.value = false;
      console.log('❌ Отключено от Pixel Streaming');
    });

    pixelStreaming.addEventListener('playStreamError', () => {
      errorMessage.value = 'Ошибка воспроизведения стрима';
      isConnecting.value = false;
    });

    // Получение ответов от UE
    pixelStreaming.addEventListener('dataChannelMessage', (data) => {
      const time = new Date().toLocaleTimeString();
      let messageData;

      if (typeof data === 'string') {
        messageData = data;
      } else {
        messageData = JSON.stringify(data, null, 2);
      }

      // Парсим JSON для определения типа сообщения
      let isError = false;
      try {
        const parsed = typeof data === 'string' ? JSON.parse(data) : data;
        if (parsed.ok === false) {
          isError = true;
        }
      } catch (e) {
        // Не JSON или ошибка парсинга - не критично
      }

      receivedMessages.value.unshift({
        time,
        data: messageData,
        isError,
      });

      // Ограничиваем количество сообщений
      if (receivedMessages.value.length > 50) {
        receivedMessages.value.pop();
      }
    });

    pixelStreaming.connect();
  } catch (error) {
    errorMessage.value = `Ошибка: ${error.message}`;
    isConnecting.value = false;
    console.error('Ошибка подключения:', error);
  }
};

// Отправка команды SetMode
const sendSetMode = () => {
  if (!pixelStreaming) {
    console.error('Pixel Streaming не подключен');
    return;
  }

  const command = {
    cmd: 'SetMode',
    value: selectedMode.value,
  };

  console.log('📤 Отправка команды SetMode:', command);
  pixelStreaming.emitUIInteraction(command);
};

// Отправка команды Toggle
const sendToggle = () => {
  if (!pixelStreaming) {
    console.error('Pixel Streaming не подключен');
    return;
  }

  if (!toggleTarget.value || toggleTarget.value.trim() === '') {
    alert('Пожалуйста, введите target для команды Toggle');
    return;
  }

  const command = {
    cmd: 'Toggle',
    target: toggleTarget.value.trim(),
  };

  console.log('📤 Отправка команды Toggle:', command);
  pixelStreaming.emitUIInteraction(command);
};

// Очистка лога
const clearLog = () => {
  receivedMessages.value = [];
};

onBeforeUnmount(() => {
  if (pixelStreaming) {
    pixelStreaming.disconnect();
  }
});
</script>

<style scoped>
.test-container {
  width: 100vw;
  height: 100vh;
  position: relative;
  background: #1a1a1a;
  overflow: hidden;
}

/* Панель подключения */
.connection-panel {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: #2a2a2a;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
  min-width: 400px;
  z-index: 100;
}

.connection-panel h2 {
  margin: 0 0 1.5rem 0;
  color: #fff;
  text-align: center;
}

.input-group {
  margin-bottom: 1.5rem;
}

.input-group label {
  display: block;
  color: #ccc;
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
}

.input-group input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #444;
  border-radius: 4px;
  background: #1a1a1a;
  color: #fff;
  font-size: 1rem;
  box-sizing: border-box;
}

.input-group input:focus {
  outline: none;
  border-color: #646cff;
}

.connect-btn {
  width: 100%;
  padding: 0.75rem;
  background: #646cff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.3s;
}

.connect-btn:hover:not(:disabled) {
  background: #535bf2;
}

.connect-btn:disabled {
  background: #444;
  cursor: not-allowed;
}

.error-message {
  margin-top: 1rem;
  padding: 0.75rem;
  background: #ff4444;
  color: white;
  border-radius: 4px;
  text-align: center;
}

/* Видео контейнер */
.video-wrapper {
  width: 100%;
  height: 100%;
  position: relative;
}

.video-container {
  width: 100%;
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
  z-index: 0;
}

.video-container :deep(video) {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
  background: #000;
}

.video-container :deep(canvas) {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
  background: #000;
}

/* Панель управления */
.control-panel {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.9);
  padding: 1.5rem;
  border-radius: 8px;
  color: white;
  z-index: 10;
  min-width: 350px;
  max-width: 500px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.5);
}

.control-panel h3 {
  margin: 0 0 1rem 0;
  color: #fff;
  font-size: 1.2rem;
}

.command-section {
  margin-bottom: 1.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.command-section:last-of-type {
  border-bottom: none;
}

.command-section h4 {
  margin: 0 0 0.75rem 0;
  color: #ccc;
  font-size: 0.9rem;
  font-weight: normal;
}

.command-controls {
  display: flex;
  gap: 0.5rem;
}

.command-input {
  flex: 1;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #444;
  background: #1a1a1a;
  color: #fff;
  font-size: 0.9rem;
}

.command-input:focus {
  outline: none;
  border-color: #646cff;
}

.command-btn {
  padding: 0.5rem 1rem;
  background: #646cff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.3s;
  white-space: nowrap;
}

.command-btn:hover {
  background: #535bf2;
}

/* Лог ответов */
.response-log {
  margin-top: 1.5rem;
}

.log-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.log-header h4 {
  margin: 0;
  color: #ccc;
  font-size: 0.9rem;
  font-weight: normal;
}

.clear-btn {
  padding: 0.25rem 0.5rem;
  background: #444;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.75rem;
  transition: background 0.3s;
}

.clear-btn:hover {
  background: #555;
}

.log-content {
  max-height: 300px;
  overflow-y: auto;
  background: #1a1a1a;
  border-radius: 4px;
  padding: 0.5rem;
}

.log-entry {
  background: #0a0a0a;
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  border-radius: 4px;
  border-left: 3px solid #0f0;
  font-size: 0.8rem;
}

.log-entry.error {
  border-left-color: #f00;
}

.log-entry:last-child {
  margin-bottom: 0;
}

.log-time {
  color: #888;
  font-size: 0.7rem;
  display: block;
  margin-bottom: 0.25rem;
}

.log-data {
  margin: 0;
  color: #0f0;
  font-family: 'Courier New', monospace;
  font-size: 0.75rem;
  white-space: pre-wrap;
  word-break: break-all;
}

.log-entry.error .log-data {
  color: #f00;
}

.log-empty {
  text-align: center;
  color: #666;
  padding: 2rem;
  font-size: 0.9rem;
}

/* Скроллбар для лога */
.log-content::-webkit-scrollbar {
  width: 8px;
}

.log-content::-webkit-scrollbar-track {
  background: #1a1a1a;
  border-radius: 4px;
}

.log-content::-webkit-scrollbar-thumb {
  background: #444;
  border-radius: 4px;
}

.log-content::-webkit-scrollbar-thumb:hover {
  background: #555;
}
</style>
