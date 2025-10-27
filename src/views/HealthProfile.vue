<template>
  <div class="health-profile-page">
    <!-- 页面头部 -->
    <header class="page-header">
      <h1>创建健康档案</h1>
      <p>只需1分钟，开启个性化健康管理</p>
    </header>

    <!-- 进度指示器 -->
    <div class="progress-indicator">
      <div class="step active">1</div>
      <div class="step">2</div>
      <div class="step">3</div>
    </div>

    <!-- 表单内容 -->
    <form class="health-form" @submit.prevent="submitProfile">
      <!-- 基础信息部分 -->
      <section class="form-section">
        <h3>👤 基础信息</h3>

        <div class="input-group">
          <label for="age">年龄</label>
          <input
            id="age"
            v-model.number="profile.age"
            type="number"
            min="18"
            max="60"
            placeholder="请输入年龄"
            required
          />
        </div>

        <div class="input-row">
          <div class="input-group">
            <label for="height">身高 (cm)</label>
            <input
              id="height"
              v-model.number="profile.height"
              type="number"
              min="140"
              max="220"
              placeholder="身高"
              required
            />
          </div>

          <div class="input-group">
            <label for="weight">体重 (kg)</label>
            <input
              id="weight"
              v-model.number="profile.weight"
              type="number"
              min="30"
              max="150"
              placeholder="体重"
              required
            />
          </div>
        </div>
      </section>

      <!-- 健康目标选择 -->
      <section class="form-section">
        <h3>🎯 健康目标</h3>
        <p class="section-description">选择您最关心的健康目标</p>

        <div class="goal-cards">
          <div
            v-for="goal in healthGoals"
            :key="goal.id"
            class="goal-card"
            :class="{ active: profile.healthGoal === goal.id }"
            @click="selectGoal(goal.id)"
          >
            <div class="goal-icon">{{ goal.icon }}</div>
            <div class="goal-name">{{ goal.name }}</div>
            <div class="goal-desc">{{ goal.description }}</div>
          </div>
        </div>
      </section>

      <!-- 生活习惯 -->
      <section class="form-section">
        <h3>📊 生活习惯</h3>

        <div class="input-group">
          <label>日常活动量</label>
          <select v-model="profile.activityLevel" required>
            <option value="">请选择活动水平</option>
            <option value="low">久坐（办公室工作）</option>
            <option value="medium">轻度活动（每周1-3次运动）</option>
            <option value="high">中度活动（每周3-5次运动）</option>
            <option value="very-high">高度活动（每天运动）</option>
          </select>
        </div>

        <div class="input-group">
          <label>平均睡眠时间</label>
          <select v-model="profile.sleepHours" required>
            <option value="">请选择睡眠时间</option>
            <option value="less-6">少于6小时</option>
            <option value="6-7">6-7小时</option>
            <option value="7-8">7-8小时</option>
            <option value="8-plus">8小时以上</option>
          </select>
        </div>
      </section>

      <!-- 提交按钮 -->
      <div class="form-actions">
        <button type="submit" class="submit-btn" :disabled="!isFormValid">
          {{ isSubmitting ? '创建中...' : '创建健康档案' }}
        </button>
      </div>
    </form>
  </div>
</template>

<script>
import { ref, reactive, computed } from 'vue'

export default {
  name: 'HealthProfile',
  setup() {
    // 响应式数据
    const profile = reactive({
      age: '',
      height: '',
      weight: '',
      healthGoal: '',
      activityLevel: '',
      sleepHours: '',
    })

    const isSubmitting = ref(false)

    // 健康目标选项
    const healthGoals = [
      {
        id: 'weight_loss',
        name: '减脂塑形',
        description: '健康减重，塑造体型',
        icon: '⚖️',
      },
      {
        id: 'weight_gain',
        name: '增肌增重',
        description: '增加肌肉，健康增重',
        icon: '💪',
      },
      {
        id: 'maintain',
        name: '保持健康',
        description: '维持现状，保持健康',
        icon: '🌟',
      },
      {
        id: 'sleep',
        name: '改善睡眠',
        description: '提高睡眠质量',
        icon: '😴',
      },
      {
        id: 'stress',
        name: '缓解压力',
        description: '减轻压力，放松心情',
        icon: '🧘',
      },
      {
        id: 'energy',
        name: '提升精力',
        description: '增加日常精力',
        icon: '⚡',
      },
    ]

    // 计算属性：检查表单是否有效
    const isFormValid = computed(() => {
      return (
        profile.age &&
        profile.height &&
        profile.weight &&
        profile.healthGoal &&
        profile.activityLevel &&
        profile.sleepHours
      )
    })

    // 选择健康目标
    const selectGoal = (goalId) => {
      profile.healthGoal = goalId
    }

    // 提交表单
    const submitProfile = async () => {
      if (!isFormValid.value) return

      isSubmitting.value = true

      try {
        // 这里将来会调用成员B提供的API
        console.log('提交健康档案数据:', profile)

        // 模拟API调用
        await new Promise((resolve) => setTimeout(resolve, 1500))

        // 提交成功后的处理
        alert('健康档案创建成功！')
        // 这里可以跳转到下一个页面
      } catch (error) {
        console.error('提交失败:', error)
        alert('创建失败，请重试')
      } finally {
        isSubmitting.value = false
      }
    }

    return {
      profile,
      isSubmitting,
      healthGoals,
      isFormValid,
      selectGoal,
      submitProfile,
    }
  },
}
</script>

<style scoped>
.health-profile-page {
  max-width: 400px;
  margin: 0 auto;
  padding: 20px;
  background: white;
  min-height: 100vh;
}

.page-header {
  text-align: center;
  margin-bottom: 30px;
}

.page-header h1 {
  font-size: 24px;
  color: #333;
  margin-bottom: 8px;
}

.page-header p {
  color: #666;
  font-size: 14px;
}

/* 进度指示器 */
.progress-indicator {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-bottom: 30px;
}

.step {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: #999;
}

.step.active {
  background: #4caf50;
  color: white;
}

/* 表单部分 */
.form-section {
  margin-bottom: 30px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 12px;
}

.form-section h3 {
  margin-bottom: 15px;
  color: #333;
  font-size: 16px;
}

.section-description {
  color: #666;
  font-size: 14px;
  margin-bottom: 15px;
}

/* 输入组样式 */
.input-group {
  margin-bottom: 16px;
}

.input-group label {
  display: block;
  margin-bottom: 6px;
  color: #333;
  font-size: 14px;
  font-weight: 500;
}

.input-group input,
.input-group select {
  width: 100%;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.input-group input:focus,
.input-group select:focus {
  outline: none;
  border-color: #4caf50;
}

.input-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

/* 目标选择卡片 */
.goal-cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.goal-card {
  padding: 16px;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background: white;
}

.goal-card:hover {
  border-color: #4caf50;
  transform: translateY(-2px);
}

.goal-card.active {
  border-color: #4caf50;
  background: #e8f5e8;
  box-shadow: 0 4px 12px rgba(76, 175, 80, 0.2);
}

.goal-icon {
  font-size: 24px;
  margin-bottom: 8px;
}

.goal-name {
  font-weight: 600;
  color: #333;
  margin-bottom: 4px;
  font-size: 14px;
}

.goal-desc {
  font-size: 12px;
  color: #666;
  line-height: 1.3;
}

/* 提交按钮 */
.form-actions {
  margin-top: 30px;
}

.submit-btn {
  width: 100%;
  padding: 16px;
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover:not(:disabled) {
  background: #45a049;
}

.submit-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

/* 响应式设计 */
@media (max-width: 480px) {
  .health-profile-page {
    padding: 16px;
  }

  .goal-cards {
    grid-template-columns: 1fr;
  }

  .input-row {
    grid-template-columns: 1fr;
  }
}
</style>
