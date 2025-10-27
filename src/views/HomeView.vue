<template>
  <div class="home">
    <header class="hero-section">
      <h1>HealthGuardian</h1>
      <p class="tagline">6分钟每日健康管理，AI驱动个性化陪伴</p>
    </header>

    <main class="features-grid">
      <router-link to="/health-profile" class="feature-card primary">
        <div class="card-icon">📊</div>
        <h3>极简健康档案</h3>
        <p>一键式快速建档，开始健康管理之旅</p>
        <span class="card-badge">核心功能</span>
      </router-link>

      <div class="feature-card">
        <div class="card-icon">🤖</div>
        <h3>AI健康评估</h3>
        <p>3分钟快速评估，生成个性化健康评分</p>
        <span class="card-badge coming-soon">即将推出</span>
      </div>

      <div class="feature-card">
        <div class="card-icon">🍎</div>
        <h3>智能饮食助手</h3>
        <p>场景化快速推荐，简易营养搭配建议</p>
        <span class="card-badge coming-soon">即将推出</span>
      </div>

      <div class="feature-card">
        <div class="card-icon">😊</div>
        <h3>心理轻陪伴</h3>
        <p>碎片化情绪管理，AI建立对话清单</p>
        <span class="card-badge coming-soon">即将推出</span>
      </div>

      <div class="feature-card">
        <div class="card-icon">💪</div>
        <h3>运动微计划</h3>
        <p>碎片时间运动，10分钟高效锻炼</p>
        <span class="card-badge coming-soon">即将推出</span>
      </div>
    </main>

    <footer class="app-footer">
      <p>专为忙碌的年轻人设计的智能健康助手</p>
    </footer>
  </div>
</template>

<script setup>
// 首页逻辑可以在这里添加
</script>

<style scoped>
.home {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.hero-section {
  text-align: center;
  color: white;
  margin-bottom: 40px;
  padding-top: 40px;
}

.hero-section h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
  font-weight: 700;
}

.tagline {
  font-size: 1.1rem;
  opacity: 0.9;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.feature-card {
  background: white;
  border-radius: 16px;
  padding: 25px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  position: relative;
  text-decoration: none;
  color: inherit;
}

.feature-card.primary {
  border: 2px solid #4caf50;
  background: linear-gradient(135deg, #e8f5e8, #ffffff);
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 35px rgba(0, 0, 0, 0.15);
}

.feature-card.primary:hover {
  border-color: #45a049;
}

.card-icon {
  font-size: 3rem;
  margin-bottom: 15px;
}

.feature-card h3 {
  font-size: 1.3rem;
  color: #333;
  margin-bottom: 10px;
}

.feature-card p {
  color: #666;
  line-height: 1.5;
  margin-bottom: 15px;
}

.card-badge {
  display: inline-block;
  background: #4caf50;
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
}

.card-badge.coming-soon {
  background: #ff9800;
}

.app-footer {
  text-align: center;
  color: white;
  margin-top: 50px;
  padding: 20px;
  opacity: 0.8;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .features-grid {
    grid-template-columns: 1fr;
  }

  .hero-section h1 {
    font-size: 2rem;
  }
}
</style>
