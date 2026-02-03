<template>
  <div class="chat-container">
    <!-- 左侧导航菜单 -->
    <div class="sidebar">
      <div class="sidebar-header">
        <div class="logo">
          <span class="logo-icon">🐢</span>
          <span class="logo-text">AI 海龟汤</span>
        </div>
      </div>

      <div class="sidebar-content">
        <div class="game-status">
          <div class="status-item">
            <span class="status-label">房间号</span>
            <span class="status-value">{{ roomId }}</span>
          </div>
          <div class="status-item">
            <span class="status-label">游戏状态</span>
            <span class="status-value" :class="gameStatusClass">
              {{ gameStatusText }}
            </span>
          </div>
        </div>

        <div class="nav-section">
          <h4 class="nav-title">游戏控制</h4>
          <div class="nav-buttons">
            <a-button
              type="primary"
              :disabled="isGameStarted"
              @click="handleStart"
              class="nav-button start-btn"
            >
              <span class="btn-icon">🎮</span>
              开始游戏
            </a-button>
            <a-button
              danger
              :disabled="isGameEnded"
              @click="handleEnd"
              class="nav-button end-btn"
            >
              <span class="btn-icon">⏹️</span>
              结束游戏
            </a-button>
            <a-button
              @click="goHome"
              class="nav-button home-btn"
            >
              <span class="btn-icon">🏠</span>
              返回首页
            </a-button>
          </div>
        </div>

        <div class="question-history" v-if="userQuestions.length > 0">
          <h4 class="nav-title">提问记录</h4>
          <div class="question-list">
            <div v-for="(question, index) in userQuestions" :key="index" class="question-item">
              <span class="question-number">{{ index + 1 }}</span>
              <span class="question-text">{{ question }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 主内容区域 -->
    <div class="main-content">
      <!-- 顶部标题栏 -->
      <div class="header">
        <div class="header-content">
          <h1 class="page-title">
            <span class="title-icon">🧩</span>
            AI 海龟汤推理游戏
          </h1>
          <div class="header-actions">
            <a-button type="text" class="minimize-btn tablet-hidden" @click="toggleSidebar">
              <span v-if="sidebarCollapsed">📋</span>
              <span v-else>📝</span>
            </a-button>
          </div>
        </div>
      </div>

      <!-- 聊天区域 -->
      <div class="chat-area">
        <!-- 汤面展示区域 -->
        <div v-if="soupText" class="soup-display">
          <div class="soup-card">
            <div class="soup-header">
              <span class="soup-icon">🍲</span>
              <h3 class="soup-title">汤面</h3>
            </div>
            <div class="soup-content">{{ soupText }}</div>
          </div>
        </div>

        <!-- 消息列表 -->
        <div class="message-container" ref="messageListRef">
          <div v-if="messages.length === 0" class="empty-state">
            <div class="empty-icon">💭</div>
            <p class="empty-text">点击"开始游戏"来获取汤面，然后开始你的推理之旅吧！</p>
          </div>

          <div v-for="(msg, index) in messages" :key="index" class="message-wrapper">
            <!-- AI 消息 -->
            <div v-if="msg.isAI" class="message-item ai-message">
              <div class="message-avatar">
                <div class="avatar ai-avatar">🤖</div>
              </div>
              <div class="message-content">
                <div class="message-bubble ai-bubble">
                  <div class="message-text">{{ msg.content }}</div>
                  <div class="message-time">{{ formatTime(new Date()) }}</div>
                </div>
              </div>
            </div>

            <!-- 用户消息 -->
            <div v-else class="message-item user-message">
              <div class="message-content">
                <div class="message-bubble user-bubble">
                  <div class="message-text">{{ msg.content }}</div>
                  <div class="message-time">{{ formatTime(new Date()) }}</div>
                </div>
              </div>
              <div class="message-avatar">
                <div class="avatar user-avatar">👤</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 输入区域 -->
      <div class="input-area">
        <div class="input-container">
          <div class="input-wrapper">
            <a-input
              v-model:value="inputMessage"
              placeholder="输入你的问题或猜想..."
              @pressEnter="sendMessage"
              :disabled="!isGameStarted || isGameEnded"
              class="message-input"
              size="large"
            />
            <a-button
              type="primary"
              @click="sendMessage"
              :disabled="!inputMessage.trim() || !isGameStarted || isGameEnded"
              class="send-button"
              size="large"
            >
              <span class="send-icon">🚀</span>
            </a-button>
          </div>

          <div class="input-tips" v-if="!isGameStarted">
            <span class="tip-icon">💡</span>
            <span class="tip-text">请先开始游戏获取汤面</span>
          </div>
          <div class="input-tips" v-else-if="isGameEnded">
            <span class="tip-icon">🎉</span>
            <span class="tip-text">游戏已结束，可以开始新游戏</span>
          </div>
          <div class="input-tips" v-else>
            <span class="tip-icon">🤔</span>
            <span class="tip-text">提示：问一些能用"是"或"否"回答的问题</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, nextTick, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import axios from 'axios'

interface Message {
  content: string;
  isAI: boolean;
  timestamp?: Date;
}

const route = useRoute()
const router = useRouter()
const roomId = ref<string>(route.params.roomId as string)
const messages = ref<Message[]>([])
const inputMessage = ref<string>('')
const messageListRef = ref<HTMLElement | null>(null)
const isGameStarted = ref<boolean>(false)
const isGameEnded = ref<boolean>(false)
const soupText = ref<string>('')
const sidebarCollapsed = ref<boolean>(false)

// 计算属性
const gameStatusText = computed(() => {
  if (!isGameStarted.value) return '未开始'
  if (isGameEnded.value) return '已结束'
  return '进行中'
})

const gameStatusClass = computed(() => {
  if (!isGameStarted.value) return 'status-waiting'
  if (isGameEnded.value) return 'status-ended'
  return 'status-playing'
})

const userQuestions = computed(() => {
  return messages.value.filter(msg => !msg.isAI).map(msg => msg.content)
})

// 格式化时间
const formatTime = (date: Date) => {
  return date.toLocaleTimeString('zh-CN', {
    hour: '2-digit',
    minute: '2-digit'
  })
}

// 自动滚动到底部
const scrollToBottom = () => {
  nextTick(() => {
    if (messageListRef.value) {
      messageListRef.value.scrollTop = messageListRef.value.scrollHeight
    }
  })
}

// 切换侧边栏
const toggleSidebar = () => {
  sidebarCollapsed.value = !sidebarCollapsed.value
}

// 返回首页
const goHome = () => {
  router.push({ name: 'home' })
}

// 发送消息
const sendMessage = async () => {
  if (!inputMessage.value.trim() || !isGameStarted.value || isGameEnded.value) return

  const userMessage = inputMessage.value
  inputMessage.value = ''

  try {
    // 用户消息
    messages.value.push({
      content: userMessage,
      isAI: false,
      timestamp: new Date()
    })

    scrollToBottom()

    // AI 回复
    const response = await axios.post(
      `http://localhost:8080/api/chat/${roomId.value}/send`,
      null,
      { params: { message: userMessage } }
    )

    messages.value.push({
      content: response.data,
      isAI: true,
      timestamp: new Date()
    })

    // 检查游戏结束
    if (response.data.includes('游戏已结束') || response.data.includes('恭喜')) {
      isGameEnded.value = true
    }

    scrollToBottom()
  } catch (error) {
    console.error('发送消息失败:', error)
    // 错误处理 - 将消息重新放回输入框
    inputMessage.value = userMessage
    messages.value.pop() // 移除用户消息

    // 显示错误消息
    messages.value.push({
      content: '抱歉，发送消息失败，请检查网络连接后重试。',
      isAI: true,
      timestamp: new Date()
    })
    scrollToBottom()
  }
}

// 处理开始游戏
const handleStart = async () => {
  // 重置游戏状态
  isGameStarted.value = true
  isGameEnded.value = false
  soupText.value = ''
  messages.value = []

  try {
    // 通过发送"开始"消息来启动游戏
    const response = await axios.post(
      `http://localhost:8080/api/chat/${roomId.value}/send`,
      null,
      { params: { message: '开始' } }
    )

    // AI 的回复就是汤面内容
    soupText.value = response.data

    // 添加欢迎消息
    messages.value.push({
      content: '欢迎来到AI海龟汤游戏！汤面已经准备好了，请仔细阅读上方的汤面内容，然后通过提问来推理出完整的故事。记住，你只能问能用"是"或"否"回答的问题哦！',
      isAI: true,
      timestamp: new Date()
    })

    scrollToBottom()
  } catch (error) {
    console.error('开始游戏失败:', error)
    isGameStarted.value = false

    // 显示错误消息
    messages.value.push({
      content: '抱歉，游戏启动失败，请检查网络连接后重试。',
      isAI: true,
      timestamp: new Date()
    })
    scrollToBottom()
  }
}

// 处理结束游戏
const handleEnd = () => {
  isGameEnded.value = true
  messages.value.push({
    content: '游戏已手动结束。感谢你的参与！你可以开始新游戏继续挑战。',
    isAI: true,
    timestamp: new Date()
  })
  scrollToBottom()
}
</script>

<style scoped>
/* 全局样式重置 */
.chat-container {
  height: 100vh;
  display: flex;
  width: 100%;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  overflow: hidden;
  background: var(--color-background);
}

/* 左侧边栏 */
.sidebar {
  width: 280px;
  background: var(--color-surface);
  height: 100vh;
  border-right: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
}

.sidebar.collapsed {
  width: 60px;
}

.sidebar-header {
  padding: var(--spacing-lg);
  border-bottom: 1px solid var(--color-border);
  background: var(--primary-gradient);
}

.logo {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  color: white;
}

.logo-icon {
  font-size: 1.5rem;
}

.logo-text {
  font-size: 1.125rem;
  font-weight: 600;
}

.sidebar-content {
  flex: 1;
  padding: var(--spacing-lg);
  overflow-y: auto;
}

/* 游戏状态 */
.game-status {
  background: var(--color-surface-variant);
  border-radius: var(--radius-lg);
  padding: var(--spacing-md);
  margin-bottom: var(--spacing-lg);
  border: 1px solid var(--color-border);
}

.status-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--spacing-sm);
}

.status-item:last-child {
  margin-bottom: 0;
}

.status-label {
  font-size: 0.875rem;
  color: var(--color-text-secondary);
}

.status-value {
  font-weight: 600;
  font-size: 0.875rem;
}

.status-waiting {
  color: var(--gray-500);
}

.status-playing {
  color: var(--success-color);
}

.status-ended {
  color: var(--error-color);
}

/* 导航区域 */
.nav-section {
  margin-bottom: var(--spacing-xl);
}

.nav-title {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  margin-bottom: var(--spacing-md);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.nav-buttons {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.nav-button {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  justify-content: flex-start;
  width: 100%;
  height: 40px;
  border-radius: var(--radius-md);
  font-weight: 500;
}

.btn-icon {
  font-size: 1rem;
}

.start-btn {
  background: var(--primary-gradient);
  border: none;
}

.end-btn {
  background: linear-gradient(135deg, var(--error-color), #ff4757);
  border: none;
}

.home-btn {
  background: var(--color-surface-variant);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border);
}

/* 提问记录 */
.question-history {
  max-height: 300px;
  overflow-y: auto;
}

.question-list {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.question-item {
  display: flex;
  align-items: flex-start;
  gap: var(--spacing-sm);
  padding: var(--spacing-sm);
  background: var(--color-surface-variant);
  border-radius: var(--radius-sm);
  border: 1px solid var(--color-border);
}

.question-number {
  background: var(--primary-color);
  color: white;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75rem;
  font-weight: 600;
  flex-shrink: 0;
}

.question-text {
  font-size: 0.875rem;
  line-height: 1.4;
  color: var(--color-text-secondary);
}

/* 主内容区域 */
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow: hidden;
}

/* 顶部标题栏 */
.header {
  height: 60px;
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  padding: 0 var(--spacing-lg);
  flex-shrink: 0;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
}

.page-title {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  margin: 0;
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--color-text-primary);
}

.title-icon {
  font-size: 1.5rem;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
}

.minimize-btn {
  width: 40px;
  height: 40px;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
}

/* 聊天区域 */
.chat-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding: var(--spacing-lg);
  background: var(--color-background-soft);
}

/* 汤面展示 */
.soup-display {
  margin-bottom: var(--spacing-lg);
}

.soup-card {
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  padding: var(--spacing-lg);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-md);
}

.soup-header {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  margin-bottom: var(--spacing-md);
}

.soup-icon {
  font-size: 1.5rem;
}

.soup-title {
  margin: 0;
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--primary-color);
}

.soup-content {
  font-size: 1rem;
  line-height: 1.6;
  color: var(--color-text-primary);
  background: var(--color-background-soft);
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  border-left: 4px solid var(--primary-color);
}

/* 消息容器 */
.message-container {
  flex: 1;
  overflow-y: auto;
  padding: var(--spacing-sm);
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
}

/* 空状态 */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  text-align: center;
  color: var(--color-text-muted);
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: var(--spacing-md);
  opacity: 0.5;
}

.empty-text {
  font-size: 1rem;
  margin: 0;
  max-width: 300px;
}

/* 消息项 */
.message-wrapper {
  margin-bottom: var(--spacing-md);
}

.message-item {
  display: flex;
  align-items: flex-start;
  gap: var(--spacing-sm);
}

.ai-message {
  justify-content: flex-start;
}

.user-message {
  justify-content: flex-end;
}

.message-avatar {
  flex-shrink: 0;
}

.avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  font-weight: 600;
  box-shadow: var(--shadow-sm);
}

.ai-avatar {
  background: var(--primary-gradient);
  color: white;
}

.user-avatar {
  background: var(--success-color);
  color: white;
}

.message-content {
  max-width: 70%;
}

.message-bubble {
  padding: var(--spacing-md);
  border-radius: var(--radius-lg);
  word-break: break-word;
  line-height: 1.5;
  position: relative;
}

.ai-bubble {
  background: var(--color-surface-variant);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg) var(--radius-lg) var(--radius-lg) var(--radius-sm);
}

.user-bubble {
  background: var(--primary-gradient);
  color: white;
  border-radius: var(--radius-lg) var(--radius-lg) var(--radius-sm) var(--radius-lg);
}

.message-text {
  font-size: 0.95rem;
  margin-bottom: var(--spacing-xs);
}

.message-time {
  font-size: 0.75rem;
  opacity: 0.7;
  text-align: right;
}

/* 输入区域 */
.input-area {
  padding: var(--spacing-lg);
  background: var(--color-surface);
  border-top: 1px solid var(--color-border);
  flex-shrink: 0;
}

.input-container {
  max-width: 800px;
  margin: 0 auto;
}

.input-wrapper {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  margin-bottom: var(--spacing-sm);
}

.message-input {
  flex: 1;
  border-radius: var(--radius-2xl);
  border: 2px solid var(--color-border);
  transition: all 0.3s ease;
}

.message-input:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(0, 180, 216, 0.1);
}

.send-button {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--primary-gradient);
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.send-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.send-button:disabled {
  background: var(--gray-300);
  cursor: not-allowed;
}

.send-icon {
  font-size: 1.125rem;
}

/* 输入提示 */
.input-tips {
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
  justify-content: center;
  font-size: 0.875rem;
  color: var(--color-text-muted);
}

.tip-icon {
  font-size: 1rem;
}

/* 响应式设计 */
@media (max-width: 1024px) {
  .sidebar {
    width: 240px;
  }
}

@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    left: -280px;
    z-index: 1000;
    transition: left 0.3s ease;
  }

  .sidebar.show {
    left: 0;
  }

  .main-content {
    width: 100%;
  }

  .page-title {
    font-size: 1.125rem;
  }

  .chat-area {
    padding: var(--spacing-md);
  }

  .message-content {
    max-width: 85%;
  }
}

@media (max-width: 480px) {
  .header {
    height: 50px;
    padding: 0 var(--spacing-md);
  }

  .page-title {
    font-size: 1rem;
  }

  .title-icon {
    font-size: 1.25rem;
  }

  .chat-area {
    padding: var(--spacing-sm);
  }

  .input-area {
    padding: var(--spacing-md);
  }

  .soup-card {
    padding: var(--spacing-md);
  }

  .avatar {
    width: 32px;
    height: 32px;
    font-size: 0.875rem;
  }
}
</style>
