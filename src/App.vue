<script setup lang="ts">
// 用一個盒子存放使用者輸入的 GitHub 用戶名稱
// 盒子：一開始是空的
const userName = ref('')

// 用一個盒子存放 GitHub 回傳的資料（包含大頭貼網址）
// 盒子：一開始是空的（還沒搜尋）
const userData = ref<{
  avatar_url: string
  name: string
  bio: string
  followers: number
  following: number
  public_repos: number
  login: string
} | null>(null)

// 用一個盒子存放錯誤訊息
// 盒子：一開始是空的（沒錯誤）
const errorMessage = ref('')

// 用一個盒子記住「現在是不是在等待中」
// 盒子：一開始是 false（沒有在等待）
const isLoading = ref(false)

// 預設大頭貼：當圖片載入失敗時會顯示這個
// 用一個灰色的 SVG 小人當預設圖
const defaultAvatar = 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48Y2lyY2xlIGN4PSI1MCIgY3k9IjUwIiByPSI0NSIgZmlsbD0iI2RkZCIvPjxjaXJjbGUgY3g9IjUwIiBjeT0iMzAiIHI9IjE4IiBmaWxsPSIjYmJiIi8+PC9zdmc+'

// 搜尋功能：按鈕按下去會執行這個函數
async function searchUser() {
  // 如果使用者沒輸入名字，就不要做事
  if (!userName.value.trim()) {
    return
  }

  // 開始等待：把 loading 盒子設成 true
  isLoading.value = true
  // 先把之前的錯誤和結果清掉
  errorMessage.value = ''
  userData.value = null

  try {
    // 用 fetch 去問 GitHub：「這個用戶是誰？」
    // `https://api.github.com/users/${userName.value}` 是請求的網址
    const response = await fetch(`https://api.github.com/users/${userName.value}`)

    // 如果 GitHub 回傳「找不到」（404），就顯示錯誤
    if (!response.ok) {
      if (response.status === 404) {
        // 404 = 找不到這個用戶
        throw new Error('找不到這個用戶！')
      } else if (response.status === 403) {
        // 403 = API 請求次數用完了
        throw new Error('API 請求次數已用完，請稍後再試')
      } else {
        throw new Error('發生錯誤，請稍後再試')
      }
    }

    // 把 GitHub 回傳的 JSON 轉成 JavaScript 可以用的物件
    const data = await response.json()

    // 把取得的資料放進盒子裡
    userData.value = data
  } catch (error) {
    // 如果發生任何錯誤（例如網路斷線、用戶不存在）
    // 把錯誤訊息放進錯誤盒子裡
    errorMessage.value = error instanceof Error ? error.message : '發生錯誤'
  } finally {
    // 不管成功還是失敗，最後都要結束等待狀態
    isLoading.value = false
  }
}

// 下載大頭貼功能
async function downloadAvatar() {
  // 確認盒子裡有資料和大頭貼網址
  if (!userData.value?.avatar_url) {
    return
  }

  try {
    // 用 fetch 拿到圖片的二進位資料
    const response = await fetch(userData.value.avatar_url)
    // 把回應轉成 blob（一種專門放圖片資料的格式）
    const blob = await response.blob()

    // 用 URL.createObjectURL 製造一個假的網址（讓瀏覽器可以下載）
    const url = URL.createObjectURL(blob)

    // 做一個看不見的連結，按下去會下載
    const link = document.createElement('a')
    link.href = url
    // 檔案名稱：GitHub帳號-avatar.png
    link.download = `${userData.value.login}-avatar.png`

    // 假裝按一下那個連結
    link.click()

    // 用完了要清除，否則記憶體會越積越多
    URL.revokeObjectURL(url)
  } catch {
    // 如果下載失敗，顯示錯誤
    alert('下載失敗了！')
  }
}
</script>

<template>
  <!-- 主要的容器 -->
  <div class="container">
    <!-- 標題區域 -->
    <div class="header">
      <h1>🔍 GitHub 偵察機</h1>
      <p>輸入 GitHub 用戶名稱，找到他的大頭貼！</p>
    </div>
    
    <!-- 搜尋框區域 -->
    <div class="search-box">
      <!-- 文字框：使用者輸入 GitHub 用戶名稱 -->
      <!-- 兩層繫結：文字框和盒子連在一起，輸入什麼，盒子裡就是什麼 -->
      <input 
        v-model="userName" 
        type="text" 
        placeholder="例如：octocat、vuejs、torvalds..."
        @keyup.enter="searchUser"
      />
      
      <!-- 搜尋按鈕 -->
      <!-- @click 是「點下去」的事件 -->
      <!-- :disabled="isLoading" 是開關：當 loading 是 true 時，按鈕會變灰不能按 -->
      <button 
        @click="searchUser"
        :disabled="isLoading"
      >
        {{ isLoading ? '🔄 搜尋中...' : '🔍 搜尋' }}
      </button>
    </div>

    <!-- 錯誤訊息區域 -->
    <!-- v-if="errorMessage" 是開關：只有當 errorMessage 盒子不是空的時候才顯示 -->
    <div v-if="errorMessage" class="error-box">
      <span class="error-icon">❌</span>
      <span>{{ errorMessage }}</span>
    </div>

    <!-- 結果顯示區域 -->
    <!-- v-if="userData" 是開關：只有當 userData 盒子有東西的時候才顯示 -->
    <div v-if="userData" class="result">
      <!-- 大頭貼卡片 -->
      <div class="avatar-card">
        <!-- img 的 :src="userData.avatar_url" 把圖片來源連接到盒子裡的 avatar_url -->
        <!-- onerror：當圖片載入失敗時，自動換成預設圖 -->
        <img 
          :src="userData.avatar_url" 
          alt="大頭貼"
          class="avatar"
          @error="(e) => (e.target as HTMLImageElement).src = defaultAvatar"
        />
        
        <!-- 下載按鈕 -->
        <button class="download-btn" @click="downloadAvatar">
          ⬇️ 下載大頭貼
        </button>
      </div>

      <!-- 用戶資訊 -->
      <div class="user-info">
        <h2 class="user-name">{{ userData.name || userData.login }}</h2>
        <p class="user-login">@{{ userData.login }}</p>
        
        <p v-if="userData.bio" class="user-bio">{{ userData.bio }}</p>
        
        <!-- 數據統計 -->
        <div class="stats">
          <div class="stat-item">
            <span class="stat-number">{{ userData.followers }}</span>
            <span class="stat-label">粉絲</span>
          </div>
          <div class="stat-item">
            <span class="stat-number">{{ userData.following }}</span>
            <span class="stat-label">追蹤中</span>
          </div>
          <div class="stat-item">
            <span class="stat-number">{{ userData.public_repos }}</span>
            <span class="stat-label">專案</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 頁面背景：用一個漸層背景 */
body {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

/* 主要容器 */
.container {
  max-width: 500px;
  margin: 0 auto;
  padding: 40px 20px;
  min-height: 100vh;
}

/* 標題區域 */
.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  color: #24292e;
  font-size: 2.5em;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

.header p {
  color: #586069;
  margin-top: 10px;
  font-size: 1.1em;
}

/* 搜尋框區域 */
.search-box {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input {
  flex: 1;
  padding: 15px 20px;
  font-size: 16px;
  border: 2px solid #e1e4e8;
  border-radius: 25px;
  outline: none;
  transition: border-color 0.3s;
}

input:focus {
  border-color: #0366d6;
  box-shadow: 0 0 0 3px rgba(3, 102, 214, 0.1);
}

button {
  padding: 15px 25px;
  font-size: 16px;
  background-color: #0366d6;
  color: white;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: bold;
}

button:hover:not(:disabled) {
  background-color: #0256b9;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(3, 102, 214, 0.3);
}

/* 按鈕變灰時的樣式 */
button:disabled {
  background-color: #94d3a2;
  cursor: not-allowed;
  transform: none;
}

/* 錯誤訊息框 */
.error-box {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 20px;
  background-color: #ffeef0;
  border: 2px solid #f97583;
  border-radius: 15px;
  margin-bottom: 20px;
  animation: shake 0.5s ease-in-out;
}

.error-icon {
  font-size: 1.5em;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-5px); }
  75% { transform: translateX(5px); }
}

/* 結果區域 */
.result {
  background: white;
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  animation: fadeIn 0.5s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 大頭貼卡片 */
.avatar-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 25px;
}

/* 大頭貼的樣式 */
.avatar {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 6px solid #e1e4e8;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
  transition: transform 0.3s;
}

.avatar:hover {
  transform: scale(1.05);
}

/* 下載按鈕 */
.download-btn {
  margin-top: 15px;
  padding: 12px 25px;
  background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
  font-size: 14px;
}

.download-btn:hover {
  background: linear-gradient(135deg, #0f8a7a 0%, #2dd66a 100%);
}

/* 用戶資訊 */
.user-info {
  text-align: center;
}

.user-name {
  color: #24292e;
  font-size: 1.8em;
  margin: 0;
}

.user-login {
  color: #586069;
  margin: 5px 0 15px 0;
  font-size: 1.1em;
}

.user-bio {
  color: #24292e;
  font-size: 1em;
  line-height: 1.5;
  margin-bottom: 20px;
  padding: 15px;
  background-color: #f6f8fa;
  border-radius: 10px;
}

/* 數據統計 */
.stats {
  display: flex;
  justify-content: center;
  gap: 30px;
  padding-top: 20px;
  border-top: 1px solid #e1e4e8;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-number {
  font-size: 1.5em;
  font-weight: bold;
  color: #0366d6;
}

.stat-label {
  font-size: 0.9em;
  color: #586069;
}
</style>
