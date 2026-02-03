<template>
  <div class="home-container">
    <!-- 背景装饰 -->
    <div class="background-decoration">
      <div class="floating-bubble bubble-1"></div>
      <div class="floating-bubble bubble-2"></div>
      <div class="floating-bubble bubble-3"></div>
      <div class="floating-bubble bubble-4"></div>
    </div>

    <!-- 主要内容 -->
    <div class="main-content">
      <div class="hero-section">
        <!-- Logo 区域 -->
        <div class="logo-section">
          <div class="logo-icon">🐢</div>
          <h1 class="main-title">AI 海龟汤</h1>
          <p class="subtitle">与AI一起探索推理的乐趣</p>
        </div>

        <!-- 功能介绍 -->
        <div class="features">
          <div class="feature-card">
            <div class="feature-icon">🧠</div>
            <h3>智能推理</h3>
            <p>AI出题，你来猜测背后的故事</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">💬</div>
            <h3>互动对话</h3>
            <p>通过问答逐步接近真相</p>
          </div>
          <div class="feature-card">
            <div class="feature-icon">🎯</div>
            <h3>逻辑训练</h3>
            <p>锻炼你的逻辑思维能力</p>
          </div>
        </div>

        <!-- 开始游戏按钮 -->
        <div class="action-section">
          <a-button
            type="primary"
            size="large"
            class="start-button"
            @click="startNewGame"
          >
            <span class="button-text">开始新游戏</span>
            <span class="button-icon">🚀</span>
          </a-button>

          <div class="game-info">
            <p>💡 提示：通过提问来获取线索，推理出完整的故事</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'

const router = useRouter()

const startNewGame = () => {
  const roomId = Date.now().toString() // 生成唯一房间号
  router.push({ name: 'chat', params: { roomId } })
}
</script>

<style scoped>
.home-container {
  min-height: 100vh;
  background: linear-gradient(135deg, var(--primary-light) 0%, var(--primary-color) 50%, var(--primary-dark) 100%);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* 背景装饰 */
.background-decoration {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.floating-bubble {
  position: absolute;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  animation: float 6s ease-in-out infinite;
}

.bubble-1 {
  width: 80px;
  height: 80px;
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.bubble-2 {
  width: 120px;
  height: 120px;
  top: 60%;
  right: 15%;
  animation-delay: 2s;
}

.bubble-3 {
  width: 60px;
  height: 60px;
  top: 80%;
  left: 20%;
  animation-delay: 4s;
}

.bubble-4 {
  width: 100px;
  height: 100px;
  top: 30%;
  right: 30%;
  animation-delay: 1s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px) rotate(0deg);
    opacity: 0.7;
  }
  50% {
    transform: translateY(-20px) rotate(180deg);
    opacity: 1;
  }
}

/* 主要内容 */
.main-content {
  max-width: 1200px;
  width: 100%;
  padding: var(--spacing-xl);
  z-index: 1;
}

.hero-section {
  text-align: center;
  color: white;
}

/* Logo 区域 */
.logo-section {
  margin-bottom: var(--spacing-2xl);
}

.logo-icon {
  font-size: 4rem;
  margin-bottom: var(--spacing-md);
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

.main-title {
  font-size: 3.5rem;
  font-weight: 700;
  margin-bottom: var(--spacing-md);
  text-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  background: linear-gradient(45deg, #ffffff, #f0f9ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  font-size: 1.25rem;
  opacity: 0.9;
  margin-bottom: var(--spacing-2xl);
  font-weight: 300;
}

/* 功能介绍 */
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--spacing-xl);
  margin-bottom: var(--spacing-2xl);
}

.feature-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: var(--radius-xl);
  padding: var(--spacing-xl);
  transition: all 0.3s ease;
  cursor: pointer;
}

.feature-card:hover {
  transform: translateY(-8px);
  background: rgba(255, 255, 255, 0.25);
  box-shadow: var(--shadow-xl);
}

.feature-icon {
  font-size: 2.5rem;
  margin-bottom: var(--spacing-md);
}

.feature-card h3 {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: var(--spacing-sm);
  color: white;
}

.feature-card p {
  font-size: 1rem;
  opacity: 0.9;
  line-height: 1.6;
}

/* 开始游戏区域 */
.action-section {
  margin-top: var(--spacing-2xl);
}

.start-button {
  height: 60px;
  padding: 0 var(--spacing-2xl);
  font-size: 1.125rem;
  font-weight: 600;
  border: none;
  border-radius: var(--radius-2xl);
  background: linear-gradient(45deg, var(--accent-color), #ff4081);
  box-shadow: 0 8px 32px rgba(247, 37, 133, 0.3);
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  margin: 0 auto var(--spacing-xl);
}

.start-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 40px rgba(247, 37, 133, 0.4);
  background: linear-gradient(45deg, #ff4081, var(--accent-color));
}

.button-text {
  color: white;
}

.button-icon {
  font-size: 1.25rem;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
}

.game-info {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: var(--radius-lg);
  padding: var(--spacing-md) var(--spacing-lg);
  border: 1px solid rgba(255, 255, 255, 0.2);
  display: inline-block;
}

.game-info p {
  margin: 0;
  font-size: 0.95rem;
  opacity: 0.9;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .main-title {
    font-size: 2.5rem;
  }

  .subtitle {
    font-size: 1.125rem;
  }

  .features {
    grid-template-columns: 1fr;
    gap: var(--spacing-lg);
  }

  .feature-card {
    padding: var(--spacing-lg);
  }

  .start-button {
    width: 100%;
    max-width: 300px;
  }
}

@media (max-width: 480px) {
  .main-content {
    padding: var(--spacing-lg);
  }

  .main-title {
    font-size: 2rem;
  }

  .logo-icon {
    font-size: 3rem;
  }
}
</style>
